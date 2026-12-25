# TaskTiva design task — Earnings page with tokens on two networks

A single self-contained screen for a marketplace like TaskTiva: the earnings page shows
payouts on two networks in two different tokens, and never adds different tokens together.

## Files

- `index.html` — the screen. Inline CSS, inline SVG and a small inline script; no outside files.
- `earn-1280.png`, `earn-390.png` — light theme screenshots at 1280 and 390 px wide.
- `earn-1280-dark.png`, `earn-390-dark.png` — dark theme screenshots.

Open `index.html` in any browser (no server, no network). Add `?theme=dark` to the URL to
start in the dark theme.

## What it shows

- Two total cards, one per network and token: **Tempo Testnet — 118.0 OUSD** (23 paid tasks)
  and **Base Sepolia — 42.50 USDC** (6 paid tasks).
- A note that the two numbers are not added together: OUSD and USDC are different tokens on
  different networks, so there is no single combined total.
- A payouts table (example data, 10 rows): date, task, token, network, amount, status
  (Paid / Pending).
- A filter (All / Tempo Testnet / Base Sepolia) that shows only the rows of that network.
- A theme toggle button (aria-pressed).

## Acceptance points

- **Opens in a browser without outside files**: `index.html` is one file — inline CSS, inline
  SVG, inline script; no external requests, no fonts, no images.
- **Contrast meets WCAG 2.2 AA in light and dark, with measured values** (also in the page
  under "Measured contrast"):
  - Body text on page: light 17.63:1, dark 15.54:1
  - Muted text on page: light 5.98:1, dark 8.33:1
  - Muted text on panel: light 5.48:1, dark 7.53:1
  - Text on panel: light 16.15:1, dark 14.05:1
  - Accent link on page: light 6.39:1, dark 8.97:1
  - Button text on accent: light 6.39:1, dark 8.24:1
  - Paid chip: light 7.20:1, dark 8.62:1
  - Pending chip: light 7.27:1, dark 9.68:1
- **Controls work with the keyboard**: skip link, 3 px visible focus outline, native button
  and table; the filter buttons use aria-pressed; the theme toggle is a real button.
- **Pictures have a text alternative**: the logo SVG has role="img" and
  aria-label="TaskTiva mark: a check inside a rounded square"; everything else is text.
- **Drawings are our own**: the check-mark logo is original SVG; no third-party assets.

## Screenshots

- 1280 px, light: earn-1280.png
- 1280 px, dark: earn-1280-dark.png
- 390 px, light: earn-390.png
- 390 px, dark: earn-390-dark.png
