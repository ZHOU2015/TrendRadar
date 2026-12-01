# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TrendRadar is a hot-news aggregation and analysis tool. It crawls trending data from Chinese platforms (Toutiao, Baidu, Weibo, etc.), RSS feeds, and web search results, then filters, analyzes (via LLM), generates HTML reports, and pushes notifications to multiple channels (Feishu, Telegram, DingTalk, WeCom, Email, Slack, etc.). An MCP server exposes querying capabilities to AI clients.

## Common Commands

### Python (main app + MCP server)

```bash
# Install dependencies (requires uv and Python >= 3.12)
uv sync --frozen --no-dev

# Run the crawler/analyzer
uv run python -m trendradar

# CLI subcommands
uv run python -m trendradar --doctor           # health check
uv run python -m trendradar --show-schedule     # display schedule
uv run python -m trendradar --test-notification  # test notification channels

# Run MCP server (stdio mode by default, HTTP via start-http scripts)
uv run python -m mcp_server.server

# Run all Python tests
uv run python -m unittest discover tests/

# Run a single Python test file
uv run python -m unittest tests/test_time.py
```

### Editor (React/TypeScript SPA in `editor/`)

```bash
cd editor
npm ci                    # install dependencies
npm run dev               # dev server on port 5178
npm run build             # typecheck + vite build + SEO generation
npm run build:single      # single-file build (for embedding)
npm run test              # unit tests (Node.js built-in test runner)
npm run test:components   # component integration tests
npm run typecheck         # tsc --noEmit only
```

## Architecture

The repo contains two independent sub-projects sharing the `config/` directory:

### Python Application (`trendradar/` + `mcp_server/`)

Built with Hatch (`pyproject.toml`), dependencies managed by **uv** with a lockfile.

- **`trendradar/__main__.py`** — The monolithic entry point (~2080 lines). Contains the `NewsAnalyzer` class that orchestrates the entire pipeline: config loading → crawl → filter → AI analysis → report generation → notification dispatch. Three operating modes: `incremental`, `current`, `daily`.
- **`trendradar/context.py`** — `AppContext` encapsulates all configuration-dependent operations; passed through the pipeline.
- **`trendradar/ai/`** — LLM integration via LiteLLM (`client.py`). Includes analysis (`analyzer.py`), AI-powered filtering (`filter.py`, `filter_pipeline.py`), translation (`translator.py`), and prompt loading.
- **`trendradar/core/`** — Config parsing (`config.py`, `loader.py`), keyword frequency matching (`frequency.py`), time-based scheduling (`scheduler.py`), news weighting/stats (`analyzer.py`).
- **`trendradar/crawler/`** — Platform data fetching (`fetcher.py`), RSS parsing (`rss/`), web search (`search/`).
- **`trendradar/notification/`** — Multi-channel dispatch. `dispatcher.py` routes to channel-specific senders in `senders.py`. Handles message splitting, batching, and formatting.
- **`trendradar/report/`** — HTML report generation from crawled/analyzed data.
- **`trendradar/storage/`** — SQLite local storage + S3-compatible remote sync.
- **`mcp_server/server.py`** — FastMCP 2.0 server (~1300 lines). Singleton tool instances initialized on first request. 9 tool modules in `mcp_server/tools/`.

### Config Editor (`editor/`)

React 19 + TypeScript 5.8 + Vite 6 + Tailwind CSS 4 SPA. Deployed to GitHub Pages. Features a guided config wizard, CodeMirror YAML editor, drag-and-drop, report preview, and i18n (8 languages). Uses Radix UI components (`editor/src/components/ui/`). Global state in `editor/src/store/editor-store.tsx`.

### Configuration Files (`config/`)

YAML-based config shared by both sub-projects. Bilingual pairs: `config.yaml`/`config.en.yaml`, `timeline.yaml`/`timeline.en.yaml`, plus `.txt` files for keywords, search queries, AI prompts. User overrides go in `config/custom/`.

### Deployment

- **GitHub Actions**: `crawler.yml` (cron-based crawl + optional Cloudflare Pages deploy), `deploy-editor.yml` (editor to GitHub Pages), `docker.yml` (multi-arch Docker images on tag push)
- **Docker**: `docker/Dockerfile` (crawler, uses supercronic), `docker/Dockerfile.mcp` (MCP server). Compose files in `docker/`. Supports `RUN_MODE=cron` (default) and `RUN_MODE=once`.

## Key Patterns

- No linter or formatter is configured for Python. The editor uses TypeScript strict mode as its only lint gate.
- Python tests use `unittest.TestCase` (no pytest). The editor uses Node.js built-in test runner (no Jest/Vitest).
- Commit messages are written in Chinese, using conventional commit prefixes: `feat`, `fix`, `docs`, `test`, `refactor`, etc.
- Versions are tracked in plain files at the repo root: `version` (app), `version_mcp` (MCP server), `version_configs` (config schema).
