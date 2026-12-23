# Browser Capture Setup

Start an isolated Chrome debug profile for runtime-error capture. Do not copy,
sync, or debug the user's daily Chrome profile.

---

## Why a separate profile directory?

Chrome **refuses** to enable remote debugging on the default profile directory
as a security measure:

```
DevTools remote debugging requires a non-default data directory.
```

Use the skill's fixed debug profile at `~/.chrome-debug-profiles/mf-obs`.
That directory is empty until Chrome creates it, stays separate from the
user's daily Chrome, and can keep its own cookies across debug runs.

Never:

- `rsync` or otherwise copy `Application Support/Google/Chrome` (or any other
  daily Chrome profile) into a debug directory
- point `--user-data-dir` at the default Chrome profile
- close, restart, or `killall` the user's daily Chrome to free the debug port

If the failing page needs a live login, open it in the isolated debug window
and ask the user to sign in there.

---

## Launch with remote debugging

From the `mf` skill directory:

```bash
node scripts/open-chrome-debug.mjs --url about:blank --json
```

The helper creates and reuses `~/.chrome-debug-profiles/mf-obs`, binds the
debug port to `127.0.0.1`, and leaves the user's daily Chrome alone.

If the helper returns `debug-port-unavailable`, ask the user to close the
`mf-obs` debug Chrome window if it is already open, or choose another debug
port. Do not fall back to the daily profile.

---

## Verify

```bash
curl -s http://127.0.0.1:9222/json/version
```

Should return something like:
```json
{
  "Browser": "Chrome/124.0.0.0",
  "webSocketDebuggerUrl": "ws://127.0.0.1:9222/devtools/browser/..."
}
```

---

## Prerequisites

- **Node.js 21+** — required for built-in WebSocket support

## Usage

```bash
node ../scripts/browser-capture.mjs "<url>" [timeout_ms] [--vars var1,var2,...]
```

- Default timeout: 15 000ms
- Script opens a new tab in the isolated debug profile, navigates to the URL,
  waits for network to settle, then returns logs as JSON
- The tab is automatically closed after capture
- If the page redirects to a login wall, ask the user to sign in inside the
  isolated debug window, then capture again

---

## Troubleshooting

**`DevTools remote debugging requires a non-default data directory`**
→ Chrome blocks debugging on the default profile. Launch the isolated
`mf-obs` profile with `scripts/open-chrome-debug.mjs`. Do not copy the daily
profile and do not point `--user-data-dir` at it.

**Connection refused / port still closed**
→ Run `node scripts/open-chrome-debug.mjs --url about:blank --json`. Do not
restart the user's daily Chrome.

**Page needs login**
→ Ask the user to sign in inside the isolated debug window. Do not import
cookies or sessions from the daily profile.

**`Node.js 21+ required` error**
→ Upgrade Node.js: `nvm install 21 && nvm use 21` (or install from nodejs.org).

**`PUT /json/new` fails (older Chrome)**
→ Try downgrading to Node's `fetch` with `GET /json/new` — edit the `fetch(..., { method: 'PUT' })` line in `browser-capture.mjs` to remove the method option (defaults to GET).

**Page loads but no logs captured**
→ The page may have errored before CDP attached. Try increasing timeout, or check if the error only triggers on user interaction.
