# web-access-openclaw

A practical, patched `web-access` project for OpenClaw / Codex style agents.

This repo packages a working local copy of the `web-access` skill together with the machine-specific fixes and usage guidance needed to make real browser-assisted web access work reliably.

## Why this exists

The upstream `web-access` skill is already powerful: it gives an agent a disciplined workflow for web search, page reading, authenticated browsing, dynamic pages, and browser automation through a local CDP proxy.

On this machine, two real-world issues had to be fixed before it became reliable enough to use as the first choice for web tasks:

1. **Localhost traffic needed to bypass the global proxy**
   - otherwise requests to `127.0.0.1` / `localhost` could be routed into the system proxy stack and fail in strange ways.
2. **The CDP proxy needed to read the full Chrome debug endpoint**
   - Chrome's `DevToolsActivePort` file contains both the port and the browser websocket path.
   - reading only the port is not enough on newer Chrome builds.

After these fixes, the skill became good enough to use as the default path for:

- web access
- Google / web search
- research
- authenticated browsing
- dynamic websites
- DOM extraction
- browser-backed reading and interaction

## What is included

```text
web-access-openclaw/
├── README.md
├── NOTES.md
├── skill/
│   ├── SKILL.md
│   ├── CODEX.md
│   ├── SKILL-CODEX.md
│   ├── scripts/
│   │   ├── check-deps.sh
│   │   ├── cdp-proxy.mjs
│   │   └── match-site.sh
│   ├── references/
│   │   └── cdp-api.md
│   └── docs/
│       └── codex-openclaw-adapter.md
└── examples/
    └── common-commands.md
```

## Key fixes in this repo

### 1) Localhost bypass for the CDP path

`check-deps.sh` now explicitly exports:

```bash
NO_PROXY=127.0.0.1,localhost
no_proxy=127.0.0.1,localhost
```

and starts the proxy process with proxy-related environment variables removed.

### 2) Full Chrome websocket path detection

`cdp-proxy.mjs` now reads **both** lines from `DevToolsActivePort`:

- line 1: port
- line 2: websocket path

and builds the browser websocket URL from both values.

Without this, the proxy may connect to the wrong websocket endpoint and fail even though Chrome remote debugging is enabled.

## Recommended usage

Use this repo's copy as your local default:

```bash
export WEB_ACCESS_HOME=/path/to/web-access-openclaw/skill
bash "$WEB_ACCESS_HOME/scripts/check-deps.sh"
```

Once the proxy is ready, the agent can:

- list tabs
- create a background tab
- navigate
- read DOM content
- click buttons and links
- scroll and trigger lazy loading
- capture screenshots
- work on authenticated pages inside the user's real browser session

## Typical workflow

1. Use `web-access` as the **first choice** for any web task.
2. Start with search / fetch when static access is enough.
3. Escalate to browser/CDP when the task needs:
   - login state
   - dynamic rendering
   - interaction
   - authenticated content
   - media / DOM / browser state inspection
4. Prefer operating on self-created background tabs.
5. Avoid disturbing the user's active tab unless explicitly asked.

## Quick start

### 1. Enable Chrome remote debugging

Open:

```text
chrome://inspect/#remote-debugging
```

Then enable:

- **Allow remote debugging for this browser instance**

Restart Chrome if needed.

### 2. Start / validate the proxy

```bash
export WEB_ACCESS_HOME=$PWD/skill
bash "$WEB_ACCESS_HOME/scripts/check-deps.sh"
```

Expected healthy output:

```text
node: ok (...)
chrome: ok (port 9222)
proxy: ready
```

### 3. Create and inspect a tab

```bash
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/new?url=https://openai.com"
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/targets"
NO_PROXY=127.0.0.1,localhost curl -s "http://127.0.0.1:3456/info?target=<TARGET_ID>"
```

## What this project is good for

This project is especially useful if you want an agent to do real web work like:

- browse X / Twitter with your real logged-in session
- read GitHub pages and interact with them
- open background tabs without disrupting your flow
- navigate dynamic sites
- inspect DOM text directly
- use browser-backed workflows instead of brittle scraping

## Notes

- This repo is meant as a **practical working package**, not just a theory doc.
- It is intentionally optimized for real agent usage on a local machine.
- For local browser-based agent work, this is often more useful than pure search APIs.

## Credits

Original `web-access` workflow and structure come from the upstream `web-access` skill. This repo packages a patched, tested local variant for OpenClaw/Codex-style use.
