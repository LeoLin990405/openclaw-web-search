# Reference — CLI, output contracts, and behavior

Full reference for the two scripts in this skill. The agent-facing short guide is
[`../SKILL.md`](../SKILL.md); backend deployment notes are in
[`../references/backends.md`](../references/backends.md).

- [web_search.py](#web_searchpy)
- [web_fetch.py](#web_fetchpy)
- [Output envelopes](#output-envelopes)
- [Exit codes](#exit-codes)
- [Backends](#backends)
- [Content handling](#content-handling)
- [Retry behavior](#retry-behavior)
- [Test coverage](#test-coverage)

## web_search.py

Source: [`../scripts/web_search.py`](../scripts/web_search.py).

```
web_search.py QUERY [-n N] [--format md|json] [--backend auto|searxng|ddg]
                    [--recent d|w|m|y] [--region REGION]
                    [--safesearch on|moderate|off] [--timeout SECONDS]
                    [--retries N]
```

| Flag | Default | Accepted values | Effect |
|---|---|---|---|
| `QUERY` (positional) | — | non-empty string | Search terms. An empty or whitespace-only query exits `2`. |
| `-n`, `--num` | `5` | `1`–`50` | Maximum number of results returned. Out-of-range values exit `2`. |
| `--format` | `md` | `md`, `json` | `md` prints a numbered Markdown list; `json` prints the provenance envelope. |
| `--backend` | `auto` | `auto`, `searxng`, `ddg` | `auto` resolves to `searxng` when `SEARXNG_URL` is set, otherwise `ddg`. |
| `--recent` | unset | `d`, `w`, `m`, `y` | Time filter for the last day/week/month/year. Mapped to `timelimit` on ddg and `time_range` on SearXNG. |
| `--region` | `wt-wt` | ddg region codes | ddg region, e.g. `us-en`, `cn-zh`, `jp-jp`. Ignored by the SearXNG backend. |
| `--safesearch` | `moderate` | `on`, `moderate`, `off` | ddg safe-search level. Ignored by the SearXNG backend. |
| `--timeout` | `15` | integer seconds | Per-request timeout. |
| `--retries` | `2` | integer ≥ `0` | Retries on the SearXNG path for `429`/`5xx`/network errors. `0` disables retries. The ddg path handles its own retries. |

Environment variables read by the SearXNG backend:

| Variable | Default | Effect |
|---|---|---|
| `SEARXNG_URL` | unset | Base URL of a self-hosted instance, e.g. `http://localhost:8080`. Also the switch that makes `--backend auto` choose SearXNG. |
| `SEARXNG_LANGUAGE` | unset | Language parameter sent to the instance, e.g. `zh-CN`, `en`. |
| `SEARXNG_CATEGORIES` | `general` | SearXNG category selector. |

Result objects are normalized to the same shape on both backends:

```json
{"title": "...", "url": "https://...", "content": "snippet ..."}
```

`content` may be empty for individual results; `title` and `url` are always present.
Every backend failure — missing dependency, connection refused, timeout, unparseable
response — is caught and reported as exit `4`.

## web_fetch.py

Source: [`../scripts/web_fetch.py`](../scripts/web_fetch.py).

```
web_fetch.py URL [--format md|text] [--json] [--max-chars N] [--timeout SECONDS]
                 [--retries N] [-H 'Name: Value']...
```

| Flag | Default | Accepted values | Effect |
|---|---|---|---|
| `URL` (positional) | — | `http://` or `https://` URL | Any other scheme exits `2`. Non-ASCII paths are percent-encoded; existing `%XX` escapes are left alone. |
| `--format` | `md` | `md`, `text` | `md` keeps links in the extracted Markdown; `text` returns plain text without links. |
| `--json` | off | flag | Emit the provenance envelope instead of bare content. |
| `--max-chars` | `0` | integer ≥ `0` | Truncate output. `0` means no limit. In plain mode a `[... truncated at N chars]` marker is appended. |
| `--timeout` | `20` | integer seconds | Per-request timeout. |
| `--retries` | `2` | integer ≥ `0` | Retries on `429`/`5xx`/network errors with linear backoff. `0` fails fast. |
| `-H`, `--header` | none | `'Name: Value'`, repeatable | Extra request headers. Values may contain additional colons; a repeated name keeps the last value. A header without `:` exits `2`. |

Caller headers win over the defaults, which are:

```
User-Agent: Mozilla/5.0 (compatible; openclaw-web-fetch/1.0)
Accept: */*
Accept-Encoding: gzip, deflate
```

## Output envelopes

Both scripts return the same idea: an envelope with the payload plus provenance
metadata. This is what an agent should consume when it needs to attribute a claim.

`web_search.py --format json`:

| Key | Type | Meaning |
|---|---|---|
| `query` | string | The query as submitted. |
| `backend` | string | Resolved backend, `searxng` or `ddg`. |
| `recent` | string \| null | The `--recent` value, or `null` when unset. |
| `count` | integer | Number of results in `results`. |
| `elapsed_ms` | integer | Wall-clock duration of the search. |
| `results` | array | `{title, url, content}` objects. |

`web_fetch.py --json`:

| Key | Type | Meaning |
|---|---|---|
| `url` | string | The URL as requested. |
| `final_url` | string | URL after redirects. |
| `status` | integer | Final HTTP status code. |
| `content_type` | string | `Content-Type` header. |
| `kind` | string | `json`, `markdown`, or `text`. |
| `chars` | integer | Character count after truncation. |
| `truncated` | boolean | Whether `--max-chars` actually cut the output. |
| `elapsed_ms` | integer | Wall-clock duration of the fetch. |
| `content` | string | The extracted content. |

## Exit codes

| Code | Meaning | Typical agent reaction |
|---|---|---|
| `0` | Success with results or content. | Use the output. |
| `2` | Usage error or unsupported input: empty query, `-n` outside `1`–`50`, negative `--retries`, malformed header, non-http(s) scheme, binary content. | Fix the call; retrying unchanged will fail the same way. |
| `3` | The call succeeded but produced nothing: no search results, empty body, `204 No Content`. | Rephrase the query or pick another URL. |
| `4` | Backend or network error: timeout, unreachable host, HTTP error status, missing dependency, unparseable backend response. | Check `SEARXNG_URL`, connectivity, or install the dependency. |

These codes are part of the contract and are asserted in the test suite.

## Backends

Selection order for `--backend auto`:

1. `SEARXNG_URL` is set → SearXNG.
2. Otherwise → DuckDuckGo through [`ddgs`](https://github.com/deedy5/ddgs).

The SearXNG path calls:

```
GET {SEARXNG_URL}/search?q=...&format=json&categories=general[&language=..][&time_range=..]
```

and reads `results[].{title,url,content}`. It uses only the Python standard library, so
that backend runs on any Python 3.10+ without third-party packages.

The instance must serve JSON. Enable it in the instance's `settings.yml`:

```yaml
search:
  formats:
    - html
    - json
```

A docker-compose recipe and the full setup steps are in
[`../references/backends.md`](../references/backends.md).

The DuckDuckGo path imports `ddgs` (falling back to the older `duckduckgo_search` import
name) and is subject to DuckDuckGo's own rate limiting under heavy use. For an
always-on agent, prefer a self-hosted SearXNG.

## Content handling

**Charset detection** tries, in order: the `charset` parameter of the `Content-Type`
header, UTF-8, GBK, then latin-1, and finally a lossy UTF-8 decode. The GBK step is
what makes common Chinese sites readable when no charset is declared.

**Compression.** `gzip` and `deflate` response bodies are decompressed before decoding.
Raw deflate streams are retried without the zlib header.

**Classification** happens before extraction:

| Response | Handling |
|---|---|
| `Content-Type` or body looks like JSON | Pretty-printed JSON, `kind: "json"`. A JSON body served as `text/plain` is still detected by inspecting the first non-space character. |
| HTML | Main content extracted with [`trafilatura`](https://github.com/adbar/trafilatura) into Markdown or text. If extraction yields nothing meaningful, the whole page is converted with `html2txt`; if that is also empty, the decoded body is returned as text. |
| Other text | Returned as-is, `kind: "text"`. |
| Binary: PDF, image, audio, video, font, archive, octet-stream | Rejected with exit `2` and a message naming the content type. When the content type is missing or ambiguous, a NUL byte in the first 1 KB marks the body as binary. |

Extracted text must contain at least 30 non-formatting characters to count as content;
shorter extractions fall through to the next strategy.

**URLs.** A URL is validated as `http(s)` and then percent-encoded, keeping URL-legal
ASCII and any existing `%XX` escapes intact. This turns non-ASCII paths (CJK, Arabic,
Cyrillic) into a request URI that `urllib` can send.

## Retry behavior

The SearXNG search path and the fetch path both retry on HTTP `429`, `500`, `502`, `503`,
`504`, and on network-level failures (`URLError`, `TimeoutError`, `OSError`). The wait
before retry *n* is `0.5 × n` seconds. With the default `--retries 2` that is at most two
extra attempts; `--retries 0` disables retries entirely. The DuckDuckGo search path is
left to `ddgs`'s own retry handling.

The test suite exercises this with a mock route that returns `503` twice and then `200`.

## Test coverage

`bash tests/run_tests.sh` starts [`../tests/mock_server.py`](../tests/mock_server.py) on
`127.0.0.1:8977` and runs 60 assertions against it. No external network is used.

| Area | What is asserted |
|---|---|
| Search, happy path | Markdown list output, `-n` respected in JSON, envelope schema, result caps (`-n 10` of 30, `-n 50` of 30), query with spaces and CJK characters, `--recent w` mapped to `time_range=week`, empty `time_range` without `--recent`, provenance fields (`backend`, `elapsed_ms`, `count`, `query`) |
| Search, error paths | Empty query, `-n 0`, `-n 51`, invalid `--recent`, forced `searxng` without `SEARXNG_URL`, dead SearXNG host, empty result set, unparseable backend JSON |
| Fetch, content types | HTML → article text, Markdown keeps links, `--format text`, JSON pretty-printing, JSON served as `text/plain`, GBK decoded from the header charset, GBK with no header charset, undeclared UTF-8, latin-1 header charset |
| Fetch, transport | gzip and deflate decompression, 302 redirect followed, 404, 403, timeout, empty body, `204 No Content`, non-http scheme |
| Fetch, binary guard | PDF and PNG rejected with exit `2` and a message naming the content type |
| Fetch, headers | Referer-gated 403 then success with `-H`, malformed header, default User-Agent, colon inside a header value, duplicate header name last-wins |
| Retry | Fetch recovers from two `503`s, `--retries 0` fails fast on `503`, SearXNG search recovers from two `503`s |
| Options | `--max-chars` truncation plus marker, `--max-chars 0` = no limit, limit larger than content leaves output untouched, envelope `truncated`/`chars` fields |
| Envelopes | Search envelope shape, fetch envelope shape and content, `final_url` resolved through a redirect, `kind: "json"` for data APIs |
| URLs | Non-ASCII URL percent-encoded, pre-encoded `%XX` not double-encoded |
| End to end | A URL extracted from search output is fetched successfully; 5 parallel fetches all succeed |

CI runs the byte-compile step and this suite on every push, pull request, and manual
dispatch: [`../.github/workflows/tests.yml`](../.github/workflows/tests.yml).
