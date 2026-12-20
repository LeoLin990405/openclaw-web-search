<div align="center">

<img src="docs/assets/banner.svg" alt="openclaw-web-search banner" width="100%">

# openclaw-web-search

**An OpenClaw skill that gives agents web search and page fetch, with no paid API key.**

Search returns links · fetch reads the page · clean Markdown or JSON · provenance envelopes · exit codes as control flow

[**简体中文**](README.zh-CN.md) · **English**

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT"></a>
<a href="scripts/web_search.py"><img src="https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
<a href=".github/workflows/tests.yml"><img src="https://github.com/LeoLin990405/openclaw-web-search/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
<a href="https://github.com/LeoLin990405/openclaw-web-search/releases"><img src="https://img.shields.io/badge/version-1.7.0-22D3EE?style=flat-square" alt="Version 1.7.0"></a>

</div>

> [!NOTE]
> **Current state.** This repository is a skill package: two standalone CLI scripts, an agent-facing
> manifest ([`SKILL.md`](SKILL.md)), backend setup notes, and a network-free test suite. There is no
> service, daemon, database, or model component.

## ✨ Features

- **Two scripts, one loop.** `web_search.py` returns titles, URLs, and snippets; `web_fetch.py` reads
  the page behind one of those links.
- **No paid API key.** Both search backends and the extraction path are open-source; nothing requires
  a signup, a token, or a billing account.
- **Backend auto-selection.** With `SEARXNG_URL` set the search uses your SearXNG instance; without
  it, the DuckDuckGo path via [`ddgs`](https://github.com/deedy5/ddgs).
- **Standard-library SearXNG client.** That backend issues a plain `GET /search?format=json` with
  `urllib`, so it runs on Python 3.10+ with no third-party packages installed.
- **Zero-config fallback.** The DuckDuckGo path needs no URL, key, or setup file.
- **Provenance envelopes.** `--format json` and `--json` wrap the payload with backend, status,
  `final_url`, `elapsed_ms`, and character counts.
- **Readable by default.** Search output is a numbered Markdown list; fetch output is main-content
  Markdown with links preserved.
- **Encoding handling.** Charset comes from the header, then UTF-8, GBK, and latin-1 fallbacks;
  `gzip`/`deflate` bodies are decompressed; non-ASCII URLs are percent-encoded.
- **Binary guard.** PDFs, images, archives, audio, and video are rejected with exit `2` and a message
  naming the content type, instead of emitting mojibake.
- **Retry on transient failures.** `429`/`5xx`/network errors are retried with linear backoff, and
  `--retries 0` turns that off.
- **Exit codes as decisions.** `0` success, `2` usage, `3` empty, `4` backend or network error.
- **Deterministic tests.** 60 assertions run against a local mock server with no external network.

## 🧠 Architecture

```mermaid
flowchart LR
    subgraph agent["OpenClaw agent"]
        Task["Task that needs live data"]
    end

    subgraph skill["web-search skill"]
        Search["web_search.py<br/>query to results"]
        Fetch["web_fetch.py<br/>URL to content"]
    end

    subgraph backends["Backends, no paid key"]
        Searxng[("Self-hosted SearXNG<br/>JSON API")]
        DDG[("DuckDuckGo<br/>via ddgs")]
        Web[("Any http(s) URL")]
    end

    subgraph output["Output for the agent"]
        MD["Numbered Markdown list"]
        SearchEnv["Search envelope"]
        Content["Clean Markdown / text / JSON"]
        FetchEnv["Fetch envelope"]
    end

    Task -->|query| Search
    Search -->|SEARXNG_URL set| Searxng
    Search -->|fallback| DDG
    Search --> MD
    Search --> SearchEnv
    Task -->|"URL from results"| Fetch
    Fetch --> Web
    Fetch --> Content
    Fetch --> FetchEnv
```

The two scripts do not share a package or an entry point. Each is a single file with
[PEP 723](https://peps.python.org/pep-0723/) inline dependency metadata in its shebang block, so
`uv run` resolves and installs its dependency on first use. HTTP for the SearXNG backend and for all
fetching goes through `urllib` from the standard library; `ddgs` and `trafilatura` are imported
lazily inside the code path that needs them, which is why the SearXNG backend works with nothing
installed. [`tests/mock_server.py`](tests/mock_server.py) is a `http.server` instance with fixed
routes, and [`tests/run_tests.sh`](tests/run_tests.sh) drives the real CLIs against it.

## 🚀 Quick start

**Requirements:** [`uv`](https://github.com/astral-sh/uv) on `PATH`. Alternatively Python 3.10+ with
`pip install ddgs trafilatura` and plain `python3`. Network access is needed to reach the search
backend and the target URL; the test suite needs none.

Clone it into the skills directory:

```sh
git clone https://github.com/LeoLin990405/openclaw-web-search ~/.openclaw/skills/web-search
```

Run the pair — search first, then read the link that looks authoritative:

```sh
S=~/.openclaw/skills/web-search/scripts

uv run "$S/web_search.py" "your query" -n 5
uv run "$S/web_fetch.py" "https://example.com/article"
```

Programmatic consumption, with provenance metadata attached to each call:

```sh
uv run "$S/web_search.py" "breaking news" --recent d --region us-en --format json
uv run "$S/web_fetch.py" "https://arxiv.org/abs/1706.03762" --json
```

Point the search at a self-hosted SearXNG instance when you have one:

```sh
export SEARXNG_URL="http://localhost:8080"
uv run "$S/web_search.py" "your query"        # now served by SearXNG
```

A five-minute `docker compose` recipe, including the `formats: [html, json]` setting the instance
must enable, is in [`references/backends.md`](references/backends.md).

## 🤖 OpenClaw integration

This is a skill for [OpenClaw](https://docs.openclaw.ai/), and it is discovered from its directory.
`SKILL.md` carries the frontmatter OpenClaw reads: skill name, version, required binaries, help
command, and the optional environment variables.

| Field | Value |
|---|---|
| `name` | `web-search` |
| `version` | `1.7.0` |
| `requires.bins` | `uv` |
| `cliHelp` | `uv run scripts/web_search.py --help` |
| `env` | `SEARXNG_URL`, `SEARXNG_LANGUAGE`, `SEARXNG_CATEGORIES` — all optional |

The manifest's description enumerates the cases it is meant for: real-time lookups, current events,
weather, quotes and market data, recent docs, fact-checking, and reading a page before generating an
answer. Both files state the same loop: search to find the authoritative link, then fetch that link
to get the exact values a snippet omits.

> [!TIP]
> With no `SEARXNG_URL` you are on DuckDuckGo's shared rate limits. A long-running agent that
> searches often should run its own SearXNG instance — same scripts, no code change, just the
> environment variable.

## 🗂️ Usage

| Task | Command |
|---|---|
| Plain search, 5 results | `uv run "$S/web_search.py" "query"` |
| More or fewer results | `uv run "$S/web_search.py" "query" -n 8` |
| Only recent results | `uv run "$S/web_search.py" "query" --recent d` |
| Regional results | `uv run "$S/web_search.py" "query" --region jp-jp` |
| Force a backend | `uv run "$S/web_search.py" "query" --backend ddg` |
| Read an article | `uv run "$S/web_fetch.py" "https://example.com/article"` |
| Read a data API | `uv run "$S/web_fetch.py" "https://api.example.com/data.json"` |
| Send a `Referer` past a hotlink gate | `uv run "$S/web_fetch.py" "URL" -H "Referer: http://example.com/"` |
| Cap long output | `uv run "$S/web_fetch.py" "URL" --max-chars 8000` |

Both scripts accept `--timeout` and `--retries`. `web_search.py` defaults to a 15-second timeout
and `web_fetch.py` to 20 seconds. Full flag tables, matrix of accepted values, and envelope field
definitions: [`docs/reference.md`](docs/reference.md).

> [!WARNING]
> `web_fetch.py` reads article pages, content pages, and data APIs. Site homepages and JavaScript-heavy
> SPAs can extract sparsely, because there is no browser engine here — request the backing JSON API
> instead, or use a browser tool. PDFs and other binary payloads are rejected by design.

## 📊 Output contracts & exit codes

| Code | Meaning | What to do next |
|---|---|---|
| `0` | Results or content returned. | Use it. |
| `2` | Usage error or unsupported input: empty query, `-n` outside `1`–`50`, malformed header, non-http(s) scheme, binary content. | Fix the call; the same input will fail again. |
| `3` | Nothing to return: no search results, empty body, `204 No Content`. | Rephrase the query or pick another URL. |
| `4` | Backend or network error: timeout, unreachable host, HTTP error status, missing dependency. | Check `SEARXNG_URL`, connectivity, or install the dependency. |

The JSON envelopes are symmetric between the two scripts:

| Envelope | Keys |
|---|---|
| `web_search.py --format json` | `query`, `backend`, `recent`, `count`, `elapsed_ms`, `results[{title,url,content}]` |
| `web_fetch.py --json` | `url`, `final_url`, `status`, `content_type`, `kind`, `chars`, `truncated`, `elapsed_ms`, `content` |

Results are normalized to `{title, url, content}` on both search backends. `content` may be empty for
individual results; `title` and `url` are always present.

## 📁 Repository layout

| Path | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | Agent-facing manifest: description, required binaries, env vars, usage |
| [`scripts/web_search.py`](scripts/web_search.py) | Search CLI: DuckDuckGo and SearXNG backends, Markdown and JSON output |
| [`scripts/web_fetch.py`](scripts/web_fetch.py) | Fetch CLI: decoding, decompression, JSON detection, trafilatura extraction, truncation |
| [`references/backends.md`](references/backends.md) | Backend selection, SearXNG JSON setup, docker-compose, output schema |
| [`tests/run_tests.sh`](tests/run_tests.sh) | 60-assertion suite driving the real CLIs against the mock server |
| [`tests/mock_server.py`](tests/mock_server.py) | Deterministic `http.server` with fixed routes and failure simulation |
| [`docs/reference.md`](docs/reference.md) | Full CLI reference, envelopes, content handling, retry and test coverage |
| [`.github/workflows/tests.yml`](.github/workflows/tests.yml) | CI: byte-compile the scripts, then run the suite |
| [`LICENSE`](LICENSE) | MIT license text |

## 🛠️ Development

```sh
bash tests/run_tests.sh      # mock server on 127.0.0.1:8977; prints PASS/FAIL, non-zero exit on failure
python3 -m py_compile scripts/web_search.py scripts/web_fetch.py tests/mock_server.py
```

The suite is self-contained: it binds `127.0.0.1:8977`, asserts on stdout, stderr, and exit codes,
and never touches the public internet. The first `uv run` in a fresh environment still resolves
`ddgs` and `trafilatura` from PyPI, so the very first run needs package-index access; after that,
runs are offline.

CI runs the same two steps on `ubuntu-latest` for every push, every pull request, and manually via
`workflow_dispatch`.

## 🧭 Scope, limits & non-goals

What the repository does not provide, stated plainly:

- **No JS rendering.** No headless browser, so client-rendered pages and interactive SPAs are out of
  scope.
- **No binary parsing.** PDFs, office documents, images, and archives are rejected, not converted.
  Hand those to a dedicated parser.
- **No caching or persistence.** Every invocation fetches live; nothing is stored between runs.
- **No crawling.** One query in, one result list out; one URL in, one document out. There is no link
  following, sitemap walking, or pagination loop.
- **No authentication flow.** Cookies and `Authorization` can be passed through `-H`, but the scripts
  do not log in, refresh tokens, or store credentials.
- **No search-quality claims.** Result ranking is whatever the backend returns; this repository does
  not re-rank, filter, or evaluate it.
- **Rate limits are the backend's.** The DuckDuckGo path is subject to DuckDuckGo's shared limits;
  SearXNG limits are whatever your instance enforces.

No roadmap is published in the repository, so none is asserted here.

## 🤝 Contributing

Issues and pull requests are welcome. Before opening a PR:

1. run `bash tests/run_tests.sh` and keep it green;
2. add assertions for new behavior to the existing suite rather than a second harness;
3. keep tests deterministic — no live network calls, no real credentials, no personal data;
4. keep the two scripts runnable with `uv run` and with plain `python3`.

If this skill saves you a search integration, a ⭐ helps others find it.

## 📄 License & attribution

Released under the [MITNC-1.0 (`LicenseRef-MITNC-1.0`)](LICENSE) — Copyright (c) 2026 Leo Lin. The repository contains no
`NOTICE` file and no vendored third-party source. It depends on
[`ddgs`](https://github.com/deedy5/ddgs) and
[`trafilatura`](https://github.com/adbar/trafilatura), and can talk to a self-hosted
[SearXNG](https://github.com/searxng/searxng); each project is distributed under its own license,
which applies to that project and not to this repository.

## ⭐ Star history

<div align="center">

<a href="https://star-history.com/#LeoLin990405/openclaw-web-search&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/openclaw-web-search&type=Date" alt="Star history" width="640">
</a>

</div>
