<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/ruststratum-logo-horizontal-dark.png">
  <img alt="RustStratum" src=".github/assets/ruststratum-logo-horizontal-light.png" width="640">
</picture>

# RustStratum

### A memory-safe Bitcoin Cash (BCH) Stratum server and mining pool, written in Rust

Solo and proportional (PROP) pool · Stratum V1 · opt-in Stratum V2 · relay and proxy modes · HTTP API · signed webhooks

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](COPYING)
[![Rust 1.100](https://img.shields.io/badge/rust-1.100-orange.svg?logo=rust)](#quickstart-preview)
[![unsafe forbidden](https://img.shields.io/badge/unsafe-forbidden-success.svg)](#why-ruststratum)
[![Bitcoin Cash](https://img.shields.io/badge/Bitcoin%20Cash-BCH-0AC18E.svg)](#why-ruststratum)
[![Stratum V1](https://img.shields.io/badge/Stratum-V1-informational.svg)](#why-ruststratum)
[![Stratum V2 opt-in](https://img.shields.io/badge/Stratum%20V2-opt--in-lightgrey.svg)](#stratum-v2-opt-in)
[![Status: heavy development](https://img.shields.io/badge/status-heavy%20development-red.svg)](#project-status)

</div>

> [!WARNING]
> ## 🚧 Under heavy development, not production-ready
>
> RustStratum is a young project and is changing fast. APIs, configuration keys, CLI flags and on-disk formats can change without notice, and there are **no releases yet**.
>
> **Do not point real hashpower or real funds at it.** For production Bitcoin Cash mining today, use its proven sibling, **[CashStratum](https://github.com/cashstratum/cashstratum)**.
>
> ⭐ Star or watch this repository to follow along. This repository holds the README and license for now; source code and full documentation will be published here as each piece passes its public review.

---

## What is RustStratum?

RustStratum is open-source **Bitcoin Cash mining pool software**: a Stratum server you run next to your own Bitcoin Cash Node (BCHN) for **solo mining** or a **proportional (PROP) pool**, from a single Bitaxe up to ASIC farms, proxy rigs and hashpower marketplaces.

It is written from the ground up in **Rust**, with `unsafe` code forbidden across the whole workspace. Every connection has a bounded queue and session state is sharded. Logs, metrics and solve records are structured, so you can see exactly what your pool is doing.

## Why RustStratum?

| | |
|---|---|
| 🦀 **Memory-safe by design** | `unsafe` is forbidden workspace-wide. Each connection gets a bounded queue, session state is sharded, and the daemon fails closed. |
| ⛏️ **BCH-first** | CashAddr and legacy address validation, BCHN `getblocktemplate` / `submitblock`, ZeroMQ `hashblock`, coinbase built in integer satoshis, BIP310/BIP320 version rolling. |
| 🔀 **Seven operating modes** | `solo` and `pool` origins, authenticated TLS trunk edges (`passthrough`, `redirector`, `node`), and upstream aggregation (`proxy`, `userproxy`). |
| 🧾 **Durable proof of every block** | `solve-record/v1` JSON records chained with SHA-256 and never deleted automatically, plus single-line JSON sharelogs. |
| 🌐 **API and webhooks built in** | Authenticated REST and SSE under `/v1/*` with an OpenAPI 3.1 spec, plus a crash-safe outbox of HMAC-SHA256-signed webhooks with secret rotation. |
| 🛠️ **Built for operators** | Hardened systemd units (`Type=notify` with a watchdog), `SIGHUP` reloads, zero-downtime listener handover, Prometheus `/metrics`, and the `ruststratum-ctl` management CLI. |

### Stratum V2 (opt-in)

Stratum V2 is compiled only with `--features sv2` and is **off by default**. It covers the **mining protocol** (`SetupConnection`, Standard, Extended and Group channels, and SV2 upstreams in proxy mode). It does not include job declaration. Default builds include no SV2 dependencies and reject SV2 configuration keys.

## Architecture at a glance

![RustStratum architecture: miners connect through optional edge modes to a pool origin and Bitcoin Cash Node, or through proxy modes to upstream pools. The origin produces mining records and exposes operator interfaces.](.github/assets/ruststratum-architecture.png)

<details>
<summary>Architecture in text</summary>

- **Pool path:** miners connect directly to an origin (`solo`, `pool`) or through optional edge modes (`passthrough`, `redirector`, `node`) over a TLS trunk. The origin integrates with Bitcoin Cash Node through RPC and optional ZMQ.
- **Proxy path:** `proxy` and `userproxy` connect miners to upstream pools.
- **Records and interfaces:** the origin writes solve records and sharelogs, and exposes the HTTP API, SSE, signed webhooks and Prometheus metrics.
- **Stratum V2:** optional mining protocol on supported origin listeners and proxy upstream links.

</details>

Each mode gets its own guide in the documentation, published with the source.

## Project status

| Legend | Meaning |
|---|---|
| ✅ | Covered by unit and integration tests |
| 🧪 | Implemented; live proof under way |
| ⏳ | Planned |

| Subsystem | Status | Notes |
|---|:---:|---|
| Stratum V1 server | 🧪 | Regtest gate passing against BCHN 29.1.0 (26 scenarios, 187 assertions) |
| Operating modes (all 7) | 🧪 | `solo`, `pool`, `node`, `passthrough`, `redirector`, `proxy`, `userproxy` |
| Behaviour compared against CashStratum (C) | 🧪 | Coinbase, share decisions, `submitblock` payloads and payout splits match in live differential runs |
| Sharelogs and solve records | ✅ | Format, integrity chain and retention |
| Control socket and `ruststratum-ctl` | ✅ | Protocol and CLI |
| HTTP REST/SSE API (OpenAPI 3.1) | ✅ | Tested against the spec |
| HMAC-signed webhooks | ✅ | Signing, rotation and outbox |
| Prometheus metrics | ✅ | |
| Fuzzing, loom, Miri | ✅ | 17 fuzz targets |
| Stratum V2 (opt-in) | 🧪 | Interop tests against the Stratum Reference Implementation |
| Multi-node failover and failback | ⏳ | |
| First testnet4 block | ⏳ | |
| Public source and documentation | ⏳ | Published here piece by piece |
| Signed, reproducible releases | ⏳ | |

## Quickstart (preview)

> The source code isn't published here yet, so these steps show how RustStratum will be built and run. They become live with the first source export.

```bash
git clone https://github.com/RustStratum/ruststratum.git
cd ruststratum
cargo build --release --locked              # Rust 1.100, pinned in the repository
cargo build --release --locked --features sv2   # optional: Stratum V2 mining protocol
```

| Binary | Purpose |
|---|---|
| `ruststratum` | The mining pool / Stratum daemon |
| `ruststratum-ctl` | Operator CLI for the control socket and offline maintenance |
| `ruststratum-test-miner` | Synthetic Stratum V1 load and regtest verification miner |

```bash
./target/release/ruststratum print-default-config --mode solo > solo.toml   # starter config
./target/release/ruststratum check-config --config ./solo.toml             # validate
./target/release/ruststratum run --config ./solo.toml                      # start
./target/release/ruststratum-ctl --instance main status                    # inspect
```

The source export will also include ready-made configurations for every mode and systemd, Prometheus and Caddy assets.

## Documentation

Full guides are written and will be published here with the source:

- **Installation**: static musl tarballs, `.deb`/`.rpm` packages, systemd
- **Configuration** and a key-by-key **Configuration Reference**
- **Operating Modes**: the seven modes and how to wire them
- **Operations** and **Monitoring & Health**: supervision, solve retention, metrics, alerting
- **Control API** (JSON-RPC 2.0 over a Unix socket) and **HTTP API** with an OpenAPI 3.1 spec
- **Webhooks**: event catalogue, HMAC-SHA256 signing, rotation, durable outbox
- **Sharelog Specification** and **Log Events** catalogue
- **Security Hardening**, **Upgrading**, **Upgrade & Rollback** and **Verifying Releases**

## RustStratum and CashStratum

RustStratum and **[CashStratum](https://github.com/cashstratum/cashstratum)** are sibling projects, cousins really, by the same developer:

- **CashStratum** is the production C pool. It has found blocks on Bitcoin Cash mainnet, and it is what you should run today.
- **RustStratum** is built from scratch in Rust, with the same Bitcoin Cash focus and a fresh, memory-safe architecture. Its configuration, logs, control socket and HTTP API are its own designs. Its mining behaviour is checked against CashStratum in differential tests, so the two agree on what counts: shares, blocks and payouts.

## Support development

RustStratum is free software built in the open. If it is useful to you, or you want to see it reach production sooner, donations keep the work going. Thank you! 🙏

| Network | Accepts | Address |
|---|---|---|
| **Bitcoin Cash** | BCH | `bitcoincash:qpwf98m6k3ddn4yvkpgtuns6nsscaadvwc3l3y5se0` |
| **Bitcoin** | BTC | `bc1quwu57zv9f8zv3xqa6smf0gl2mnq06jxtuk9ulv` |
| **Ethereum** (ERC-20) | ETH · USDC · USDT · EURC | `0x8222262a6B633c7974c5d7868CFFadA690a657F3` |
| **Solana** (SPL) | SOL · USDC · USDT · EURC | `9MjHQMdD4KHJGvn5DWqcZdzt3fFPQsuZ59aFjgvXWyBW` |
| **BNB Smart Chain** (BEP-20) | BNB · USDC · USDT | `0x8222262a6B633c7974c5d7868CFFadA690a657F3` |

Send only the listed tokens, on the listed network. QR codes for every address are on the **[donate page](https://cashstratum.com/donate/)**, which is shared with CashStratum.

## Contributing

Issues, questions and ideas are very welcome. Code contributions will open once the source is published here; reviews may be slow while the project is under heavy development.

## Security

Please don't report vulnerabilities in public issues. Report them privately through GitHub's [security advisory form](https://github.com/RustStratum/ruststratum/security/advisories/new).

## License

Copyright © 2026 Shirleyson Kaisser.

RustStratum is free software, licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [COPYING](COPYING) for the full text and [NOTICE](NOTICE) for the copyright notice.

<sub>Keywords: Bitcoin Cash mining pool · BCH stratum server · solo mining · PROP pool · Rust mining pool · Stratum V2 · Bitaxe · ASIC · BCHN · CashAddr · open source.</sub>
