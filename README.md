# Awesome Prop AMMs (Solana)

List of **Proprietary AMMs** (propAMM/darkAMM) on Solana and related open-source tooling. Prop AMMs use their own capital and algorithms to provide liquidity with oracle + solver pricing—no LPs, no impermanent loss; spreads instead of incentives.

## Prop AMMs

| Name | Notes | Program |
|---------------|---------------|-------------------|
| HumidiFi| Temporal  | [9H6tua7j...](https://solscan.io/account/9H6tua7jkLhdm3w8BvgpTn5LZNU7g4ZynDmCiNN3q6Rp) |
| Tessera | Wintermute| [TessVdML9...](https://solscan.io/account/TessVdML9pBGgG9yGks7o4HewRaXVAMuoVj4x83GLQH) |
| SolFi | Ellipsis Labs | [SV2EYYJy...](https://solscan.io/account/SV2EYYJyRz2YhfXwXnhNAevDEui5Q6yrfyo13WtupPF) |
| GoonFi | Closed? 🅰️🧢? | [goonERTd...](https://solscan.io/account/goonERTdGsjnkZqWuVjs73BZ3Pb9qoCUdBUL17BnS5j) |
| ZeroFi |  | [ZERor4xh...](https://solscan.io/account/ZERor4xhbUycZ6gb9ntrhqscUcZmAbQDjEAtCf4hbZY) |
| BisonFi | $FWDind | [BiSoNHVp...](https://solscan.io/account/BiSoNHVpsVZW2F7rx2eQ59yQwKxzU5NvBcmKshCSUypi) |
| Aquifer |        | [AQU1FRd....](https://solscan.io/account/AQU1FRd7papthgdrwPTTq5JacJh8YtwEXaBfKU3bTz45) |

## Tooling

- [pmm-sim](https://github.com/LimeChain/pmm-sim) — simulation & benchmark environment for Solana prop AMMs. LiteSVM-based; single/multi-route and direct swaps, benchmarks, CPI spoofing (Jupiter, Okx, Dflow, Titan).
- [Magnus](https://github.com/LimeChain/magnus) — modular Solana meta-aggregator: offchain service + onchain router; integrates HumidiFi, SolFiV2, ObricV2, TesseraV, GoonFi, Raydium.

*Both by [Limechain.tech](https://limechain.tech)*

## Prop AMM primitives

- [Hadron](https://docs.hadron.fi/) — PropAMM primitive for professional market makers on Solana: explicit updatable pricing curve, spread and inventory-aware pricing, tools to monitor and react to toxic flow. Operators can plug any quoting logic.

## Oracles
- [Doppler](https://github.com/blueshift-gg/doppler) — ultra-low-CU oracle on Solana: **21 CUs** per update by Blueshift. [Pinocchio](https://github.com/anza-xyz/pinocchio) by Anza.

- [peephole](https://github.com/ergonia/peephole) — zero-copy account parsing for programs (replaces `deserialize` allocation/copy). Used in production for ultra-low-CU patterns.

## Program restore / resurrect

- [gg-program-resurrect](https://github.com/tryghostxyz/gg-program-resurrect) — reconstruct historical Solana program binaries from upgrade buffer writes, even after programs have been upgraded. Useful for auditing, replay, or analyzing past prop AMM program versions.

## Dashboards

- [Sandwiched.me](https://sandwiched.me/experiments) — dashboards: bid/ask depth for Prop DEX SOL/USDC markets, market info.
- [Dune: Prop AMMs](https://dune.com/the_defi_report/prop-amms) — prop AMM metrics and dashboards.
- [Dune: Dark AMMs (Solana)](https://dune.com/solana_team/darkammsmarkedoutbyscheduler) — dark AMMs marked out by scheduler (Solana team).
- [Blockworks: Solana DEX activity](https://blockworks.com/analytics/solana/solana-dex-activity) — volume and swap patterns across major Solana DEXes; track which protocols gain volume and compare prop AMM share over time.

## Articles

- [Understanding Proprietary AMMs](https://solana.com/news/understanding-proprietary-amms) — Solana Foundation.
- [Prop AMMs and execution quality](https://chorus.one/reports-research/market-making-propamms-and-solana-execution-quality-landscape) — Chorus One.
- [HumidiFi: Solana’s largest prop AMM](https://solanacompass.com/learn/Lightspeed/how-humidifi-became-solanas-largest-prop-amm) — Solana Compass.


- [@moonshiesty on prop AMMs (X)](https://x.com/moonshiesty/status/2019803058750824710) — Reverse Engineering propAMMs Pricing Curves.
- [HostDeFi](https://hostdefi.com) - Token-safety scanner and multi-chain DEX front-end: free A+–F risk grades on Solana and 8 EVM chains plus a keyless REST API.


---

*If you see something missing - please submit a PR 🙏 or twitter dm [@captorix](https://x.com/captorix)*

# awesome-solana-prop-amms
# awesome-solana-prop-amms
