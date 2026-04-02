# USDT/INR Arbitrage Paper Trader

A real-time, browser-based paper trading dashboard that monitors the **USDT/INR arbitrage spread** between CoinDCX's Spot Market (best bid) and Instant Buy price — and automatically simulates trades when a profitable spread threshold is crossed.

> Built as a single self-contained HTML file. No backend. No dependencies to install.

![Dashboard Preview](preview.png)

---

## What is this arbitrage?

On Indian crypto exchanges like CoinDCX, two prices exist for USDT simultaneously:

| Price | What it is |
|---|---|
| **Spot Market Best Bid** | The highest price a buyer on the order book is willing to pay |
| **Instant Buy Price** | A fixed convenience price charged to retail buyers |

The Instant Buy price is typically **1–2% higher** than the spot bid. This creates a spread:

```
Spread (%) = (Spot Bid − IB Price) / IB Price × 100
```

When this spread exceeds total friction (buy fee + sell fee + TDS), a paper trade is simulated: **buy USDT at IB price, immediately sell at spot bid**.

---

## The CORS Problem & OCR Solution

CoinDCX's public API endpoints enforce **CORS restrictions** that block direct `fetch()` calls from a local HTML file (`file://` origin). This is a deliberate browser security policy — not a bug.

### Approach 1 — CORS Proxy Cascade
The app tries up to **6 endpoints** in sequence before giving up:
1. Direct CoinDCX orderbook API
2. CoinDCX orderbook via `corsproxy.io`
3. CoinDCX orderbook via `allorigins.win`
4. Direct CoinDCX ticker API
5. CoinDCX ticker via `corsproxy.io`
6. CoinDCX ticker via `allorigins.win`

Each attempt has a 5-second timeout via `AbortController`. The first successful response wins.

### Approach 2 — Screen OCR (primary for accuracy)
When proxy routes are unreliable or rate-limited, the app uses the **Web Screen Capture API + Tesseract.js OCR**:

```
Browser Tab (CoinDCX)
       │
       ▼
getDisplayMedia()  ←── user shares their browser tab
       │
       ▼
<video> element (hidden, live stream at 2fps)
       │
       ▼
Canvas crop (user-drawn bounding box around price)
       │
       ▼
3× upscale + binary threshold (enhance for OCR)
       │
       ▼
Tesseract.js (digits-only whitelist, single-line mode)
       │
       ▼
Regex extract + range validation (₹50–₹200)
       │
       ▼
spotBid / ibPrice updated every 3 seconds
```

Both Spot Bid and Instant Buy price have **independent crop regions** drawn by the user — but they share one screen stream and one Tesseract worker to avoid redundant permission prompts and memory overhead.

---

## Features

- **Live spread chart** — 120-tick rolling canvas chart with threshold line, signal zones, and time axis
- **Signal detection** — fires when spread ≥ user-defined threshold (default 1.48%)
- **Paper trade engine** — auto-simulates buy/sell with configurable capital, fees, TDS accounting
- **Cost breakdown panel** — real friction, breakeven spread, profit margin buffer
- **Trade log** — timestamped table of all simulated trades with P&L per trade
- **Session stats** — signals/hr rate, average spread on signal, cumulative P&L, deferred TDS
- **Dual price source modes:**
  - `API` — live fetch with CORS proxy fallback chain
  - `SCREEN OCR` — reads price directly from a shared browser tab via Tesseract.js
  - `MANUAL` — type in price manually (IB only)
  - `SIM` — 60-second delayed spot price simulation (IB only)
- **Sound alerts** on signal
- **Auto-trade toggle** — disable to only log signals without simulating trades

---

## How to Use

1. Download `arb_paper_trader.html`
2. Open it in any modern browser (Chrome recommended for `getDisplayMedia`)
3. **For API mode:** the app auto-fetches — check the `LIVE` badge top-left
4. **For Screen OCR mode:**
   - Open CoinDCX in another tab
   - Click `📷 SCREEN` on the Spot or IB price cell
   - Click `▶ Start Capture` and share your CoinDCX tab
   - Drag a tight box around the price number → `Confirm Region`
   - The price updates automatically every 3 seconds

---

## Tech Stack

| Component | Technology |
|---|---|
| UI / Layout | Vanilla HTML + CSS (CSS variables, CSS Grid) |
| Charting | HTML5 Canvas API (hand-drawn, no library) |
| API fetching | `fetch()` with `AbortController` timeout + CORS proxy cascade |
| Screen capture | `navigator.mediaDevices.getDisplayMedia()` |
| OCR | [Tesseract.js v5](https://github.com/naptha/tesseract.js) (loaded from CDN on demand) |
| Fonts | IBM Plex Mono / IBM Plex Sans (Google Fonts) |
| Runtime | Zero dependencies, zero build step — single `.html` file |

---

## Configuration

All settings are adjustable live in the right panel:

| Setting | Default | Description |
|---|---|---|
| Min threshold | 1.48% | Minimum spread to trigger a signal |
| Capital per trade | ₹10,000 | INR amount used per paper trade |
| Buy fee + GST | 0.59% | CoinDCX taker fee including GST |
| Sell fee + GST | 0.59% | CoinDCX maker/taker fee including GST |

TDS (1% on sell proceeds) is tracked separately as a deferred liability — it reduces actual profit but is shown distinctly since it is recoverable via ITR filing.

---

## Limitations & Disclaimers

- **Paper trading only** — no real orders are placed. This tool is for analysis and learning.
- OCR accuracy depends on screen resolution, zoom level, and CoinDCX UI layout. Prices that fail the ₹50–₹200 sanity check are discarded.
- Arbitrage opportunities on Indian exchanges are thin, fast-closing, and subject to withdrawal/liquidity risk not modeled here.
- This project does not constitute financial advice.

---

## License

MIT
