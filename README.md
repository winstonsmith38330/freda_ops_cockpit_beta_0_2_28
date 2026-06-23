# Freda Ops Cockpit — Beta 0.2.28

This package keeps the 0.2.23 reporting.site busy-hours POST parser and adds forced Playwright/Chromium browser diagnostics for Render connection resets.

## Main purpose

Reporting.site may reset Render server-side requests with `ECONNRESET`. Beta 0.2.28 adds a browser-only POS sync endpoint and explicit diagnostics so we can prove whether Chromium is installed, launched, and able to submit the reporting.site date-range forms.

## Render build

```text
Root Directory: server
Build Command: npm install && npx playwright install chromium
Start Command: node server.js
Health Check Path: /health
```

## Key endpoints

```text
/health
/api/config/status
/api/diagnostics/browser-sync
/api/sync/pos/day-browser
/api/sync/pos/day
/api/sync/pos/benchmarks
```

## Notes

- POS remains sync-first from reporting.site; uploaded POS files are backup only.
- Uber, Frieda/Square and production still use uploaded files unless explicitly synced.
- Do not commit real cookies, session IDs or API keys.
