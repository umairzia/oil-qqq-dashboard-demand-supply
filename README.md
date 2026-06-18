# Oil → QQQ Transmission Simulator

An interactive, single-file dashboard that visualizes how shocks to expected oil supply flow through interest-rate expectations into the price of QQQ (the Nasdaq-100 ETF) — built as a hands-on way to understand the economics behind headline-driven market moves, like the recent Iran-related oil and equity swings.

**[Live demo →](#)** (https://umairzia.github.io/oil-qqq-dashboard-demand-supply/)

## What it shows

Two linked supply-and-demand charts:

1. **Oil market** — a shock to *expected* oil supply (e.g. escalation risk around the Strait of Hormuz, or a de-escalation/output increase) shifts the oil supply curve and moves the equilibrium price.
2. **QQQ market** — that oil price change feeds into inflation and interest-rate expectations, which shifts the *demand* curve for QQQ (a higher discount rate lowers the present value of tech companies' future earnings). Since QQQ's share supply is roughly fixed in the short run, the demand shift shows up almost entirely as a price move.

A breakdown panel decomposes the net QQQ move into:
- the oil → rate channel,
- AI/earnings outlook,
- risk sentiment,

so you can see when other forces are **softening** an oil shock (e.g. strong earnings offsetting a rate scare) versus **amplifying** it (e.g. risk-off fear stacking on top of higher rates).

## Why this matters

QQQ tends to react more sharply than broader indices like the Dow to the same news, because its holdings (Nvidia, Microsoft, Amazon, and other large-cap tech/AI names) are valued on long-dated future earnings, making them more sensitive to discount-rate changes — similar to how long-maturity bonds swing more than short-maturity ones when rates move.

## Using it

Open the page and:
1. Drag the **expected oil supply** slider from expansion (de-escalation, more output) to contraction (escalation risk) and watch both charts respond.
2. Adjust the four **modifier sliders** (Strait of Hormuz severity, Fed stance, AI/earnings outlook, risk sentiment) to see how they soften or amplify the move.
3. Read the **breakdown bars** and verdict line for a plain-language summary of what's driving the net result.

## Tech notes

- Single self-contained HTML file — no build step, no external dependencies, works fully offline.
- Pure HTML/CSS/vanilla JS; charts are hand-drawn inline SVG driven by simple linear-algebra (ray–rectangle clipping) to redraw supply/demand lines live as sliders move.

## Disclaimer

This is a simplified **teaching model** with stylized coefficients meant to illustrate direction and relative magnitude — not a calibrated forecasting tool. Real markets layer many overlapping effects (liquidity, buybacks, index reconstitution, momentum/algorithmic flows) on top of the mechanism shown here, and the relationships are noisy in practice. Nothing in this project is financial advice.

---

Built with [Claude](https://claude.ai).
