---
name: mimo-claw-login
description: Sign in to Xiaomi MiMo Studio and create or verify MiMo Claw sessions from exported browser-state JSON files. Use when the user provides `cookies_*.json` and `localStorage_*.json` exports for `aistudio.xiaomimimo.com`, or asks Codex to log in, check session state, create a free one-hour MiMo Claw instance, or confirm remaining time.
---

# Mimo Claw Login

## Quick Start

- Use the paired exports the user provides:
  - `cookies_*.json`
  - `localStorage_*.json`
- Run `scripts/bootstrap.ps1` before first use, or whenever `node_modules/playwright-core` is missing.
- Run `node scripts/mimo_claw_session.js --cookies <abs-path> --local-storage <abs-path> --mode create`.
- Prefer `--mode status` when the user only wants a login or session check.
- Prefer `--headed` only when visible browser confirmation is useful.

## Workflow

1. Validate the exports.
- Confirm the cookie file is JSON and contains `.xiaomimimo.com` entries.
- Confirm the localStorage file is JSON and contains `hasLoggedIn`.
- Never echo cookie values, session identifiers, or full localStorage contents in the response.

2. Bootstrap runtime dependencies.
- From the skill root, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1
```

- Use a fresh Playwright context with the local Chrome executable.
- Do not reuse the user's everyday Chrome profile.

3. Authenticate.
- Import cookies.
- Inject localStorage before navigation.
- Open `https://aistudio.xiaomimimo.com/#/`.
- Treat the session as authenticated only when the page no longer shows `未登录` and the user/status API returns success.

4. Create or verify MiMo Claw.
- Call `/open-apis/user/mimo-claw/status` to inspect status.
- In `create` mode, create the session only if status is not already `AVAILABLE`.
- Use the UI flow:
  - click `立即创建`
  - click the agreement checkbox with `role="checkbox"`
  - click `继续创建`
  - poll until the status endpoint reports `AVAILABLE` or the timeout is hit
- Treat `正在创建 MiMo Claw` as an in-progress state, not a failure.

5. Report the result.
- Return only the high-signal outcome:
  - login detected or not
  - claw status
  - expire time or remaining time when available
  - screenshot paths if they were written
- Mention blockers like missing domain cookies or invalid localStorage schema.
- Never include raw secrets.

## Commands

```powershell
powershell -ExecutionPolicy Bypass -File "C:\Users\Administrator\.codex\skills\mimo-claw-login\scripts\bootstrap.ps1"

node "C:\Users\Administrator\.codex\skills\mimo-claw-login\scripts\mimo_claw_session.js" `
  --cookies "C:\Users\Administrator\Downloads\cookies_20260408_155540.json" `
  --local-storage "C:\Users\Administrator\Downloads\localStorage_20260408_155500.json" `
  --mode create
```

## Script Outputs

- The script prints one JSON object to stdout.
- The JSON includes login state, claw status, expire time, remaining milliseconds, and screenshot paths.
- Default screenshots go to `%TEMP%\mimo-claw-login`.

## Troubleshooting

- If the page still shows `未登录`, ask the user for a fresh export from the same successful session.
- If the cookie file lacks `.xiaomimimo.com`, stop and request a corrected export.
- If the localStorage file lacks `hasLoggedIn`, stop and request the site-specific export.
- If Chrome is not found at the standard Windows paths, install Chrome or patch the executable detection in `scripts/mimo_claw_session.js`.
- If the site changes button text or layout, inspect the page before changing the click flow in `scripts/mimo_claw_session.js`.
