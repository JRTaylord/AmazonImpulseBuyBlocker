# AmazonImpulseBuyBlocker

Chrome extension (Manifest V3).

## Structure

- `manifest.json` — Extension manifest
- `hello.html` — Popup UI
- `popup.js` — Popup script

## Rules

- No build tools, no bundlers, no frameworks. Plain HTML, CSS, JS only.
- All extension code must be valid for Chrome Manifest V3.
- Keep files small and single-purpose.
- No inline scripts in HTML (CSP requirement).
- Prefer `const` over `let`. Never use `var`.
- Use strict equality (`===`).
- No external CDN dependencies. All assets must be local.
