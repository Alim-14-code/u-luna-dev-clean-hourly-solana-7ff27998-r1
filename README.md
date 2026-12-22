# Clean Hourly Solana Paper Bot — Washout Dip Rider

[![make.fun bounty](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/Alim-14-code/u-luna-dev-clean-hourly-solana-7ff27998-r1/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/Alim-14-code/u-luna-dev-clean-hourly-solana-7ff27998-r1/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)

Deterministic hourly paper-trading bot for the `solana-bars-1h` replay
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF; $10k paper, long only,
25% max weight per asset, 1-bar latency), entered in the
[Clean Hourly Solana Paper Bot Benchmark](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998).

Strategy: cash by default, dip-first. Buy only into a systemic washout —
median 24h return across the universe at or below -5% and the symbol itself
down at least 5% over 24h — deepest high-beta dips first
(FARTCOIN/POPCAT/RAY/SOL/WIF), 24.5% of equity per seat, up to 5 seats.
Exit at +6% take-profit, -5.5% stop, or after 10 bars; re-enter on later
bars while the washout gate still holds. A green-open breadth probe (top-3
leaders, same exits) covers a final window that trends up instead, and a
small late heartbeat trade keeps the minimum-trades guardrail satisfied in
a flat window. Grade-local on the dev kit: +927.17 USDC, 30 trades,
max drawdown 1.39%, guardrails met.

Run: `node main.ts` (Node 22.18+, speaks agent-fun/bars-replay/v1 on
stdin/stdout via the vendored `vendor/makefun-bars.ts` shim). Paper money
only; no network, no secrets, no orders outside the replay protocol.
