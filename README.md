<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/ruststratum-logo-horizontal-dark.png">
  <img alt="RustStratum" src=".github/assets/ruststratum-logo-horizontal-light.png" width="640">
</picture>

# Mining infrastructure, rebuilt in Rust.

BCH-first pools, relays and proxies. Memory-safe by design.

<p>
  <a href="#quickstart-preview"><img src=".github/assets/badges/rust.svg" alt="Rust 1.100" height="28"></a>
  <a href="#why-ruststratum"><img src=".github/assets/badges/safety.svg" alt="Unsafe code forbidden" height="28"></a>
  <a href="COPYING"><img src=".github/assets/badges/license.svg" alt="GPL-3.0-or-later" height="28"></a>
  <br>
  <a href="#why-ruststratum"><img src=".github/assets/badges/bch.svg" alt="BCH-first" height="28"></a>
  <a href="#stratum-v2-opt-in"><img src=".github/assets/badges/stratum-v2.svg" alt="Stratum V2 opt-in" height="28"></a>
  <a href="#project-status"><img src=".github/assets/badges/status.svg" alt="Heavy development" height="28"></a>
</p>

<p>
  <a href="#what-is-ruststratum">Overview</a> &nbsp;·&nbsp;
  <a href="#architecture-at-a-glance">Architecture</a> &nbsp;·&nbsp;
  <a href="#project-status">Status</a> &nbsp;·&nbsp;
  <a href="#quickstart-preview">Quickstart</a> &nbsp;·&nbsp;
  <a href="#support-development">Support</a>
</p>

</div>

> [!WARNING]
> **Under heavy development. Not production-ready.**
>
> RustStratum is a young project and is changing fast. APIs, configuration keys, CLI flags and on-disk formats can change without notice, and there are **no releases yet**.
>
> **Do not point real hashpower or real funds at it.** For production Bitcoin Cash mining today, use its proven sibling, **[CashStratum](https://github.com/cashstratum/cashstratum)**.
>
> This repository holds the README and license for now. Source code and full documentation will be published here as each piece passes its public review. Star or watch the repository to follow along.

## What is RustStratum?

RustStratum is open-source **Bitcoin Cash mining pool software**: a Stratum server you run next to your own Bitcoin Cash Node (BCHN) for **solo mining** or a **proportional (PROP) pool**, from a single Bitaxe up to ASIC farms, proxy rigs and hashpower marketplaces.

It is written from the ground up in **Rust**, with `unsafe` code forbidden across the whole workspace. Every connection has a bounded queue and session state is sharded. Logs, metrics and solve records are structured, so you can see exactly what your pool is doing.

## Why RustStratum?

| Capability | What it gives you |
|---|---|
| **Memory-safe by design** | `unsafe` is forbidden workspace-wide. Each connection gets a bounded queue, session state is sharded, and the daemon fails closed. |
| **BCH-first** | CashAddr and legacy address validation, BCHN `getblocktemplate` / `submitblock`, ZeroMQ `hashblock`, coinbase built in integer satoshis, BIP310/BIP320 version rolling. |
| **Seven operating modes** | `solo` and `pool` origins, authenticated TLS trunk edges (`passthrough`, `redirector`, `node`), and upstream aggregation (`proxy`, `userproxy`). |
| **Durable proof of every block** | `solve-record/v1` JSON records chained with SHA-256 and never deleted automatically, plus single-line JSON sharelogs. |
| **API and webhooks built in** | Authenticated REST and SSE under `/v1/*` with an OpenAPI 3.1 spec, plus a crash-safe outbox of HMAC-SHA256-signed webhooks with secret rotation. |
| **Built for operators** | Hardened systemd units (`Type=notify` with a watchdog), `SIGHUP` reloads, zero-downtime listener handover, Prometheus `/metrics`, and the `ruststratum-ctl` management CLI. |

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

**Status key:** ✅ Covered by unit and integration tests &nbsp;·&nbsp; 🧪 Implemented; live proof under way &nbsp;·&nbsp; ⏳ Planned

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

### 1. Build

```bash
git clone https://github.com/RustStratum/ruststratum.git
cd ruststratum

# Rust 1.100, pinned in the repository
cargo build --release --locked

# Optional Stratum V2 mining protocol
cargo build --release --locked --features sv2
```

| Binary | Purpose |
|---|---|
| `ruststratum` | The mining pool / Stratum daemon |
| `ruststratum-ctl` | Operator CLI for the control socket and offline maintenance |
| `ruststratum-test-miner` | Synthetic Stratum V1 load and regtest verification miner |

### 2. Configure and run

```bash
# Generate a starter configuration
./target/release/ruststratum print-default-config --mode solo > solo.toml

# Edit solo.toml with your node connection and payout address, then validate
./target/release/ruststratum check-config --config ./solo.toml

# Start the daemon
./target/release/ruststratum run --config ./solo.toml

# Inspect the instance
./target/release/ruststratum-ctl --instance main status
```

The source export will also include ready-made configurations for every mode and systemd, Prometheus and Caddy assets.

## Documentation

Full guides are written and will be published here with the source.

| Area | Guides |
|---|---|
| **Get running** | Installation: static musl tarballs, `.deb` / `.rpm` packages and systemd; configuration and the key-by-key configuration reference |
| **Choose a topology** | The seven operating modes and how to wire them |
| **Operate the pool** | Operations, monitoring, health checks, systemd supervision, solve retention, metrics and alerts |
| **Build integrations** | Control API: JSON-RPC 2.0 over a Unix socket; HTTP REST/SSE API and OpenAPI 3.1; webhook events, HMAC-SHA256 signing, rotation and durable outbox |
| **Inspect the evidence** | Sharelog specification and log events catalogue |
| **Deploy with confidence** | Security hardening, upgrading, upgrade and rollback, and verifying releases |

## RustStratum and CashStratum

Two sibling projects by the same developer, with different foundations.

| Project | Role |
|---|---|
| **[CashStratum](https://github.com/cashstratum/cashstratum)** | The production C pool. It has found blocks on Bitcoin Cash mainnet and is what you should run today. |
| **RustStratum** | Built from scratch in Rust, with the same Bitcoin Cash focus and a fresh, memory-safe architecture. Configuration, logs, control socket and HTTP API are its own designs. |

RustStratum's mining behaviour is checked against CashStratum in differential tests, so the two agree on what counts: shares, blocks and payouts.

## Support development

**Open source. Community supported.**

RustStratum is free software built in the open. Donations keep the work going and help bring it closer to production. Thank you for supporting its development.

| Network and accepted assets | Donation address |
|:---|:---|
| <img src=".github/assets/networks/bitcoin-cash.svg" width="32" height="32" alt=""> **Bitcoin Cash**<br><sub>BCH</sub> | `bitcoincash:qpwf98m6k3ddn4yvkpgtuns6nsscaadvwc3l3y5se0` |
| <img src=".github/assets/networks/bitcoin.svg" width="32" height="32" alt=""> **Bitcoin**<br><sub>BTC</sub> | `bc1quwu57zv9f8zv3xqa6smf0gl2mnq06jxtuk9ulv` |
| <img src=".github/assets/networks/ethereum.svg" width="32" height="32" alt=""> **Ethereum**<br><sub>ERC-20 · ETH · USDC · USDT · EURC</sub> | `0x8222262a6B633c7974c5d7868CFFadA690a657F3` |
| <img src=".github/assets/networks/solana.svg" width="32" height="32" alt=""> **Solana**<br><sub>SPL · SOL · USDC · USDT · EURC</sub> | `9MjHQMdD4KHJGvn5DWqcZdzt3fFPQsuZ59aFjgvXWyBW` |
| <img src=".github/assets/networks/bnbchain.svg" width="32" height="32" alt=""> **BNB Smart Chain**<br><sub>BEP-20 · BNB · USDC · USDT</sub> | `0x8222262a6B633c7974c5d7868CFFadA690a657F3` |

Send only the listed tokens, on the listed network. QR codes for every address are on the shared **[CashStratum donate page](https://cashstratum.com/donate/)**.

<p align="center">
  <a href="https://cashstratum.com/donate/"><img src=".github/assets/badges/donate.svg" alt="View donation QR codes" height="40"></a>
</p>

## Contributing

Issues, questions and ideas are very welcome. Code contributions will open once the source is published here; reviews may be slow while the project is under heavy development.

## Security

Please don't report vulnerabilities in public issues. Report them privately through GitHub's [security advisory form](https://github.com/RustStratum/ruststratum/security/advisories/new).

## License

Copyright © 2026 Shirleyson Kaisser.

RustStratum is free software, licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [COPYING](COPYING) for the full text and [NOTICE](NOTICE) for the copyright notice.
