<div align="center">

<img src="docs/assets/banner.svg" alt="openclaw-web-search banner" width="100%">

# openclaw-web-search

**一个 OpenClaw skill，为 agent 提供联网搜索与网页抓取，不需要任何付费 API key。**

搜索拿到链接 · fetch 读正文 · 干净的 Markdown 或 JSON · 带溯源的 envelope · 用退出码做决策

**简体中文** · [**English**](README.md)

<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT"></a>
<a href="scripts/web_search.py"><img src="https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
<a href=".github/workflows/tests.yml"><img src="https://github.com/LeoLin990405/openclaw-web-search/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
<a href="https://github.com/LeoLin990405/openclaw-web-search/releases"><img src="https://img.shields.io/badge/version-1.7.0-22D3EE?style=flat-square" alt="Version 1.7.0"></a>

</div>

> [!NOTE]
> **当前状态。** 本仓库是一个 skill 包：两个独立 CLI 脚本、一份面向 agent 的清单
> （[`SKILL.md`](SKILL.md)）、后端部署说明，以及一套不依赖外网的测试。没有常驻服务、daemon、
> 数据库或模型组件。

## ✨ 特性

- **两个脚本，一个闭环。** `web_search.py` 返回标题、URL 与摘要；`web_fetch.py` 读这些链接背后的页面。
- **不需要付费 API key。** 两个搜索后端与正文抽取链路都是开源的，无需注册、token 或账单账号。
- **后端自动选择。** 设了 `SEARXNG_URL` 就走你的 SearXNG 实例，没设就走
  [`ddgs`](https://github.com/deedy5/ddgs) 的 DuckDuckGo 路径。
- **纯标准库的 SearXNG 客户端。** 该后端只用 `urllib` 发一个 `GET /search?format=json`，
  因此 Python 3.10+ 不装任何第三方包也能跑。
- **零配置兜底。** DuckDuckGo 路径不需要 URL、key 或配置文件。
- **带溯源的 envelope。** `--format json` 与 `--json` 把数据包在元数据里：后端、状态码、
  `final_url`、`elapsed_ms`、字符数。
- **默认输出即可读。** 搜索结果是带编号的 Markdown 列表；抓取结果是保留链接的正文 Markdown。
- **编码处理。** 字符集依次取响应头、UTF-8、GBK、latin-1；`gzip`/`deflate` 自动解压；
  非 ASCII URL 自动百分号编码。
- **二进制护栏。** PDF、图片、压缩包、音视频直接以退出码 `2` 拒绝，并说明 content type，
  不会吐出乱码。
- **瞬时故障重试。** `429`/`5xx`/网络错误按线性退避重试，`--retries 0` 可关闭。
- **退出码即决策。** `0` 成功，`2` 用法错误，`3` 空结果，`4` 后端或网络错误。
- **确定性测试。** 60 条断言全部打在本地 mock server 上，不访问外网。

## 🧠 架构

```mermaid
flowchart LR
    subgraph agent["OpenClaw agent"]
        Task["需要实时数据的任务"]
    end

    subgraph skill["web-search skill"]
        Search["web_search.py<br/>查询转结果"]
        Fetch["web_fetch.py<br/>URL 转正文"]
    end

    subgraph backends["后端，均无需付费 key"]
        Searxng[("自托管 SearXNG<br/>JSON API")]
        DDG[("DuckDuckGo<br/>经 ddgs")]
        Web[("任意 http(s) URL")]
    end

    subgraph output["给 agent 的输出"]
        MD["带编号的 Markdown 列表"]
        SearchEnv["搜索 envelope"]
        Content["干净的 Markdown / text / JSON"]
        FetchEnv["抓取 envelope"]
    end

    Task -->|查询| Search
    Search -->|已设 SEARXNG_URL| Searxng
    Search -->|兜底| DDG
    Search --> MD
    Search --> SearchEnv
    Task -->|"结果中的 URL"| Fetch
    Fetch --> Web
    Fetch --> Content
    Fetch --> FetchEnv
```

两个脚本之间没有共享包，也没有统一入口。每个都是单文件，shebang 块里带
[PEP 723](https://peps.python.org/pep-0723/) 内联依赖声明，所以 `uv run` 首次执行时会自己解析并装好
依赖。SearXNG 后端与所有抓取请求的 HTTP 都走标准库 `urllib`；`ddgs` 与 `trafilatura` 在真正
需要它们的代码路径里才 import，这也是 SearXNG 后端在零安装状态下仍能工作的原因。
[`tests/mock_server.py`](tests/mock_server.py) 是一个固定路由的 `http.server`，
[`tests/run_tests.sh`](tests/run_tests.sh) 直接驱动真实 CLI 打它。

## 🚀 快速开始

**要求：** `PATH` 上有 [`uv`](https://github.com/astral-sh/uv)。或者 Python 3.10+ 加
`pip install ddgs trafilatura`，用普通 `python3` 运行。访问搜索后端和目标 URL 需要网络；
测试套件不需要。

克隆到 skills 目录：

```sh
git clone https://github.com/LeoLin990405/openclaw-web-search ~/.openclaw/skills/web-search
```

把两个脚本串起来用——先搜索，再读那个看起来权威的链接：

```sh
S=~/.openclaw/skills/web-search/scripts

uv run "$S/web_search.py" "your query" -n 5
uv run "$S/web_fetch.py" "https://example.com/article"
```

给程序消费时带上溯源元数据：

```sh
uv run "$S/web_search.py" "breaking news" --recent d --region us-en --format json
uv run "$S/web_fetch.py" "https://arxiv.org/abs/1706.03762" --json
```

有自托管 SearXNG 时让它接管搜索：

```sh
export SEARXNG_URL="http://localhost:8080"
uv run "$S/web_search.py" "your query"        # 现在由 SearXNG 提供结果
```

五分钟就能起一个实例的 `docker compose` 配方（含实例必须开启的 `formats: [html, json]`）见
[`references/backends.md`](references/backends.md)。

## 🤖 OpenClaw 集成

这是 [OpenClaw](https://docs.openclaw.ai/) 的 skill，从所在目录被发现。`SKILL.md` 的 frontmatter
就是 OpenClaw 读取的内容：skill 名、版本、必需二进制、帮助命令，以及可选环境变量。

| 字段 | 值 |
|---|---|
| `name` | `web-search` |
| `version` | `1.7.0` |
| `requires.bins` | `uv` |
| `cliHelp` | `uv run scripts/web_search.py --help` |
| `env` | `SEARXNG_URL`、`SEARXNG_LANGUAGE`、`SEARXNG_CATEGORIES`，全部可选 |

清单里的 description 列举了它适用的场景：实时信息、当前事件、天气、行情与股价、最新文档、
事实核查，以及“先读页面再作答”。两个文件写的是同一个闭环：先 search 找权威链接，再 fetch 该
链接拿到摘要给不了的确切数值。

> [!TIP]
> 不设 `SEARXNG_URL` 就是在用 DuckDuckGo 的共享限流。搜索频繁、长期常驻的 agent 应该自己跑一个
> SearXNG——脚本不变，只加一个环境变量。

## 🗂️ 用法

| 任务 | 命令 |
|---|---|
| 普通搜索，5 条结果 | `uv run "$S/web_search.py" "query"` |
| 调整结果数 | `uv run "$S/web_search.py" "query" -n 8` |
| 只看最近的 | `uv run "$S/web_search.py" "query" --recent d` |
| 指定地域 | `uv run "$S/web_search.py" "query" --region jp-jp` |
| 强制某个后端 | `uv run "$S/web_search.py" "query" --backend ddg` |
| 读文章页 | `uv run "$S/web_fetch.py" "https://example.com/article"` |
| 读数据接口 | `uv run "$S/web_fetch.py" "https://api.example.com/data.json"` |
| 过防盗链 `Referer` | `uv run "$S/web_fetch.py" "URL" -H "Referer: http://example.com/"` |
| 截断长输出 | `uv run "$S/web_fetch.py" "URL" --max-chars 8000` |

两个脚本都接受 `--timeout` 与 `--retries`：`web_search.py` 默认超时 15 秒，`web_fetch.py` 默认
20 秒。完整参数表、取值矩阵、envelope 字段定义见 [`docs/reference.md`](docs/reference.md)
（英文）。详细文档（docs/*）当前以英文为主。

> [!WARNING]
> `web_fetch.py` 面向文章页、内容页与数据接口。网站首页和重 JS 的 SPA 抽取会比较稀疏，因为这里
> 没有浏览器引擎——请改打其背后的 JSON 接口，或换用 browser 类工具。PDF 等二进制内容按设计直接
> 拒绝。

## 📊 输出契约与退出码

| Code | 含义 | 下一步动作 |
|---|---|---|
| `0` | 拿到了结果或正文。 | 直接用。 |
| `2` | 用法错误或不支持的输入：空查询、`-n` 超出 `1`–`50`、坏 header、非 http(s) scheme、二进制内容。 | 修正调用；同样的输入会再次失败。 |
| `3` | 调用成功但没有内容：无搜索结果、空 body、`204 No Content`。 | 换关键词或换 URL。 |
| `4` | 后端或网络错误：超时、连不上、HTTP 错误状态、依赖缺失。 | 检查 `SEARXNG_URL`、网络，或装依赖。 |

两个脚本的 JSON envelope 是对称的：

| Envelope | 字段 |
|---|---|
| `web_search.py --format json` | `query`、`backend`、`recent`、`count`、`elapsed_ms`、`results[{title,url,content}]` |
| `web_fetch.py --json` | `url`、`final_url`、`status`、`content_type`、`kind`、`chars`、`truncated`、`elapsed_ms`、`content` |

两个搜索后端的结果都归一成 `{title, url, content}`。单条结果的 `content` 可能为空；
`title` 与 `url` 始终存在。

## 📁 仓库结构

| 路径 | 内容 |
|---|---|
| [`SKILL.md`](SKILL.md) | 面向 agent 的清单：description、必需二进制、环境变量、用法 |
| [`scripts/web_search.py`](scripts/web_search.py) | 搜索 CLI：DuckDuckGo 与 SearXNG 后端、Markdown 与 JSON 输出 |
| [`scripts/web_fetch.py`](scripts/web_fetch.py) | 抓取 CLI：解码、解压、JSON 检测、trafilatura 正文抽取、截断 |
| [`references/backends.md`](references/backends.md) | 后端选择、SearXNG 的 JSON 开关、docker-compose、输出 schema |
| [`tests/run_tests.sh`](tests/run_tests.sh) | 60 条断言，驱动真实 CLI 打 mock server |
| [`tests/mock_server.py`](tests/mock_server.py) | 确定性 `http.server`，固定路由并模拟故障 |
| [`docs/reference.md`](docs/reference.md) | 完整 CLI 参考、envelope、内容处理、重试与测试覆盖 |
| [`.github/workflows/tests.yml`](.github/workflows/tests.yml) | CI：先字节编译脚本，再跑测试套件 |
| [`LICENSE`](LICENSE) | MIT 许可证文本 |

## 🛠️ 开发

```sh
bash tests/run_tests.sh      # 在 127.0.0.1:8977 起 mock server；打印 PASS/FAIL，失败则退出码非 0
python3 -m py_compile scripts/web_search.py scripts/web_fetch.py tests/mock_server.py
```

测试套件是自包含的：绑定 `127.0.0.1:8977`，对 stdout、stderr 和退出码做断言，不访问公网。
不过在新环境里第一次 `uv run` 仍要从 PyPI 解析 `ddgs` 与 `trafilatura`，所以首次运行需要包索引
访问；之后即可离线。

CI 在 `ubuntu-latest` 上跑同样两步：每次 push、每个 pull request，以及手动 `workflow_dispatch`。

## 🧭 范围、限制与非目标

本仓库明确不提供的东西：

- **不做 JS 渲染。** 没有 headless 浏览器，客户端渲染的页面与交互式 SPA 不在范围内。
- **不解析二进制。** PDF、office 文档、图片、压缩包一律拒绝而非转换，请交给专门的解析器。
- **不缓存、不落盘。** 每次调用都实时抓取，运行之间不保留任何内容。
- **不爬站。** 一次查询进、一个结果列表出；一个 URL 进、一份文档出。没有链接跟随、sitemap
  遍历或翻页循环。
- **不做登录流程。** Cookie 与 `Authorization` 可以通过 `-H` 传入，但脚本不会登录、刷新 token
  或保存凭据。
- **不对搜索质量作声明。** 排序是后端返回什么就是什么；本仓库不做重排、过滤或评测。
- **限流是后端的事。** DuckDuckGo 路径受其共享限流约束；SearXNG 的限制取决于你实例的配置。

仓库里没有发布路线图，这里也不代为声明。

## 🤝 参与贡献

欢迎 Issue 与 PR。提交前请：

1. 运行 `bash tests/run_tests.sh` 并保持全绿；
2. 新行为往现有套件里加断言，而不是再建一套 harness；
3. 测试保持确定性——不打真实网络、不用真实凭据、不含个人数据；
4. 两个脚本既要能 `uv run`，也要能用普通 `python3` 跑。

如果这个 skill 帮你省掉了一次搜索接入，点个 ⭐ 能让更多人找到它。

## 📄 许可证与署名

以 [MIT License](LICENSE) 发布——Copyright (c) 2026 Leo Lin。仓库中没有 `NOTICE` 文件，
也没有内联的第三方源码。它依赖 [`ddgs`](https://github.com/deedy5/ddgs) 与
[`trafilatura`](https://github.com/adbar/trafilatura)，也可以对接自托管的
[SearXNG](https://github.com/searxng/searxng)；这些项目各自按其自身许可证分发，该许可证只约束
对应项目，不约束本仓库。

## ⭐ Star 历史

<div align="center">

<a href="https://star-history.com/#LeoLin990405/openclaw-web-search&Date">
  <img src="https://api.star-history.com/svg?repos=LeoLin990405/openclaw-web-search&type=Date" alt="Star history" width="640">
</a>

</div>
