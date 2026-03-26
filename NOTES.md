# Notes

## Why web-access is the first choice

For serious web work, a browser-backed workflow is often better than plain search + fetch.

Reasons:

- it can use the user's real logged-in browser session
- it can read dynamic pages that do not render correctly in static fetch tools
- it can inspect DOM state directly
- it can click, scroll, navigate, and read content like a human would
- it gives the agent a cleaner escalation path from static reading to interactive browsing

## Real fixes made during setup

### Proxy interference with localhost

A machine-level proxy configuration can accidentally intercept requests intended for the local CDP bridge.

Symptoms:

- `127.0.0.1:9222` appears open
- Chrome remote debugging is enabled
- but the CDP workflow still times out or returns odd responses

Fix:

- bypass proxy for `127.0.0.1` and `localhost`
- remove proxy variables when spawning the local CDP proxy process

### Chrome websocket path handling

Modern Chrome provides the websocket path in `DevToolsActivePort`.

If a proxy only uses the port and assumes a default websocket path, it may fail to attach to the browser even though the debugging port is healthy.

Fix:

- parse both lines from `DevToolsActivePort`
- build the websocket URL from both values

## Default policy recommendation

If this project is installed locally, prefer it for:

- web search
- research
- site reading
- dynamic pages
- authenticated pages
- browser interaction

Only fall back to lower-fidelity tools when browser access is unnecessary or unavailable.
