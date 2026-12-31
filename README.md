<div align="center">
  <img src="https://raw.githubusercontent.com/luxaecosystem/luxa-logo/main/logos/LUXA_ECOSYSTEM.png" alt="LUXA Ecosystem" width="600">
</div>

<div align="center">

**Sovereign Architecture. Unified Multichain Infrastructure. True Self-Custody.**

[![Website](https://img.shields.io/badge/Website-luxaecosystem.xyz-00FFCC?style=flat-square&logo=googlechrome&logoColor=black)](https://luxaecosystem.xyz)
[![Spider Vault](https://img.shields.io/badge/Spider_Vault-spidervault.app-2ea8e6?style=flat-square)](https://spidervault.app)
[![Spider Hub](https://img.shields.io/badge/Spider_Hub-hub.spidervault.app-0ea5e9?style=flat-square)](https://hub.spidervault.app)
[![Spider Perps](https://img.shields.io/badge/Spider_Perps-perps.spidervault.app-0284c7?style=flat-square)](https://perps.spidervault.app)
[![Spider Scan](https://img.shields.io/badge/Spider_Scan-scan.spidervault.app-38bdf8?style=flat-square)](https://scan.spidervault.app)
[![Spider API](https://img.shields.io/badge/Spider_API-Scalar_Docs-6366f1?style=flat-square)](https://api.spidervault.app)
[![Security](https://img.shields.io/badge/Security-Disclosure_Policy-22c55e?style=flat-square)](https://spidervault.app/security)
[![Sponsor](https://img.shields.io/badge/Support-LUXA_Ecosystem-f43f5e?style=flat-square&logo=githubsponsors&logoColor=white)](https://luxaecosystem.xyz/donate.html)

</div>

An autonomous Layer-1 consensus protocol and multichain Web3 product suite powered by **Cosmos SDK v0.50.10**, **CometBFT v0.38.12**, **CosmWasm (`wasmd v0.50.0`)**, **IBC v10 interoperability**, and the client-side **Spider Vault** ecosystem (**Wallet · Hub · Scan · API**).

---

## 🌐 Official Channels

These are the **only official LUXA Ecosystem pages**. Any other page, group or account using the LUXA name is **not** affiliated with us.

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-luxaecosystem-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/luxaecosystem)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@LuxaEcosystem)
[![X](https://img.shields.io/badge/X-Follow-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/luxaecosystem)
[![Telegram](https://img.shields.io/badge/Telegram-Community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/LuxaCommunity)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/d9sXkQ7g8a)

</div>

> ⚠️ Always verify links at [luxaecosystem.xyz/official-verification.html](https://luxaecosystem.xyz/official-verification.html). The LUXA / Spider Vault team will **never** ask for your seed phrase or private keys, and will never DM you first with offers.

---

## 🕸️ Live Ecosystem Services

Every service listed below is live in production and verified active:

| Service | Live URL | Description |
| :--- | :--- | :--- |
| **LUXA Ecosystem** | [luxaecosystem.xyz](https://luxaecosystem.xyz) | Official Layer-1 portal, genesis, verification & community hub |
| **Spider Vault** | [spidervault.app](https://spidervault.app) | Non-custodial multichain wallet portal ([Download](https://spidervault.app/get) · [Privacy](https://spidervault.app/privacy) · [Support](https://spidervault.app/support)) |
| **Spider Hub** | [hub.spidervault.app](https://hub.spidervault.app) | Unified multichain trading terminal: live charts, cross-chain swaps (Cosmos IBC, Circle CCTP, EVM) & Arbitrum markets (`ARB/USDC`, `ARB/ETH`) |
| **Spider Perps** | [perps.spidervault.app](https://perps.spidervault.app) | On-chain perpetuals trading interface with live order books & funding rates |
| **Spider Portfolio** | [hub.spidervault.app/portfolio](https://hub.spidervault.app/portfolio) | Multichain portfolio & staking dashboard with **IBC v10** denom resolution & **Arbitrum Multicall3** ERC-20 balance scanning |
| **Spider Status** | [hub.spidervault.app/status](https://hub.spidervault.app/status) | Live network & ecosystem service status page |
| **Spider Scan** | [scan.spidervault.app](https://scan.spidervault.app) | 41 mainnet multichain explorer (40 Cosmos IBC + [Pi Network](https://scan.spidervault.app/pi), Token Market Card, real Perps OI & [Spider Hub Showcase](https://scan.spidervault.app/luxa/defi)) |
| **Spider API** | [api.spidervault.app](https://api.spidervault.app) | Interactive **Scalar API Reference (OpenAPI 3.1.0 `v1.2.0`)** — [openapi.json](https://api.spidervault.app/openapi.json) |
| **Security & Disclosure** | [spidervault.app/security](https://spidervault.app/security) | Security architecture, honest audit status, and RFC 9116 [security.txt](https://spidervault.app/.well-known/security.txt) |
| **LDEX** | [ldex.luxaecosystem.xyz](https://ldex.luxaecosystem.xyz) | CosmWasm hybrid AMM & order-book interface on `luxa-1` |
| **LUXA Scan / Ping.pub** | [scan.luxaecosystem.xyz](https://scan.luxaecosystem.xyz) | Legacy LUXA explorer · [explorer.luxaecosystem.xyz/luxa](https://explorer.luxaecosystem.xyz/luxa) |

---

### Core Architecture & Recent Upgrades

- **LUXA Layer-1 (`luxa-1`):** Sovereign Cosmos SDK mainnet (`luxa` Bech32 prefix, SLIP-0044 coin type `118`) featuring a fixed maximum supply of **1,002,500,000 LUXA** (`uluxa`) with **0% inflation**, deterministic mathematical halving, 21-day unbonding, and CosmWasm smart contracts (`v0.50.0`).
- **Spider Vault (`v2.0.9` — Chrome, Edge, Firefox & Android `v2.0.6`):**
  - **Multi-chain self-custody:** **Cosmos IBC** (built-in core chains + 200+ Cosmos Directory chains + pinned `LUXA L1` + `All Chains (incl. Unlisted)` toggle), **EVM** (Ethereum, Arbitrum One, Optimism, Base, Polygon, BNB Chain, Avalanche), **Bitcoin Native SegWit (`bc1q...`)**, and **Pi Network (`G...`, pure-JS RFC 8032 Ed25519 + SLIP-0010 `m/44'/314159'/0'`)**.
  - **Client-side encryption:** **AES-256-GCM** & **PBKDF2 (210,000 iterations)** — keys remain strictly on the user's device with zero tracking.
  - **Global Gas & Fees engine:** on-chain gas simulation (`Auto · 1.45×` default), automatic retry on `out of gas` / `insufficient fee`, and user-editable **`Settings → Advanced → Gas & Fees`** (`Low / Average / High` + `Custom Limit`) across Cosmos, IBC, LUXA, Swap, and EVM.
  - **Native cross-chain swaps:** accurate provider detection (**Circle CCTP v2**, **Circle CCTP**, **IBC**, **Axelar**, **Hyperlane**, **Stargate**, **LayerZero**) plus zero-gas EVM warnings.
  - Releases & binaries: [github.com/luxaecosystem/Spider-Vault](https://github.com/luxaecosystem/Spider-Vault)
- **Spider Hub (`hub.spidervault.app`):** Next.js Edge platform on Cloudflare Pages integrating multichain markets, Arbitrum One ERC-20 `Multicall3` scanning (292+ Skip Go tokens), IBC v10 (`/ibc/apps/transfer/v1/denoms/`) resolution for Neutron & Cosmos Hub, staking, perpetuals, and live status monitoring.
- **Spider Scan (`scan.spidervault.app`):** Multi-chain explorer covering **40+ mainnets** with mainnet-first filtering, human-readable relative transaction timestamps, comma-formatted block/gas metrics, and integrated wallet staking/governance.
- **Spider API (`api.spidervault.app`):** Production Cloudflare Worker serving OpenAPI 3.1.0 docs powered by **Scalar API Reference**.
- **Developer Tooling & Open-Source Repos:**
  - [`luxa-chain`](https://github.com/luxaecosystem/luxa-chain) — Sovereign Layer-1 node repository
  - [`luxa-lang`](https://github.com/luxaecosystem/luxa-lang) — LX smart contract language (CosmWasm + EVM compiler & VS Code extension)
  - [`ibc-rescue-hub`](https://github.com/luxaecosystem/ibc-rescue-hub) — Client-side tool to trace & unwind stuck multi-hop IBC tokens
  - [`Luxa-Bank`](https://github.com/luxaecosystem/Luxa-Bank) — Web3 neo-banking portal (Public Beta / Sandbox)
  - [`luxa-token-registry`](https://github.com/luxaecosystem/luxa-token-registry) & [`chain-registry`](https://github.com/luxaecosystem/chain-registry) — Chain & asset metadata

---

### Native IBC Interoperability

`luxa-1` maintains **10 active ICS-20 (`ics20-1`)** mainnet IBC transfer channels connecting native LUXA liquidity across the Interchain:

| Counterparty Chain | Chain ID | LUXA Channel | Counterparty Channel |
| :--- | :--- | :--- | :--- |
| **Osmosis** | `osmosis-1` | `channel-1` | `channel-111100` |
| **Cosmos Hub** | `cosmoshub-4` | `channel-2` | `channel-1941` |
| **Celestia** | `celestia` | `channel-3` | `channel-709` |
| **Noble** | `noble-1` | `channel-4` | `channel-640` |
| **Injective** | `injective-1` | `channel-5` | `channel-513` |
| **Akash** | `akashnet-2` | `channel-6` | `channel-145` |
| **Neutron** | `neutron-1` | `channel-7` | `channel-7526` |
| **Kava** | `kava_2222-10` | `channel-8` | `channel-164` |
| **GenesisL1** | `genesis_29-2` | `channel-9` | `channel-2` |
| **Secret Network** | `secret-4` | `channel-10` | `channel-256` |

---

### Public Network Endpoints & Explorers

- **Primary Explorers:** [scan.spidervault.app](https://scan.spidervault.app) · [scan.luxaecosystem.xyz](https://scan.luxaecosystem.xyz) · [explorer.luxaecosystem.xyz/luxa](https://explorer.luxaecosystem.xyz/luxa) · [luxaecosystem.xyz/explorer.html](https://luxaecosystem.xyz/explorer.html)
- **Community Explorers:**
  - OneNov: [explorer.onenov.xyz/luxa](https://explorer.onenov.xyz/luxa)
  - UTSA: [explorer.utsa.tech/networks/luxa-mainnet](https://explorer.utsa.tech/networks/luxa-mainnet)
  - ANODE.TEAM: [explorer.anode.team/main/luxa](https://explorer.anode.team/main/luxa)
- **CometBFT RPC:** `https://rpc.luxaecosystem.xyz`
  - Mirrors: `https://luxa-rpc.validatorsg.com`, `https://luxa-rpc.onenov.xyz`, `https://rpc.nodesafe-app.xyz/luxa`, `https://luxa.rpc.m.anode.team`, `https://luxa-rpc.vickypulsican.com`
- **Cosmos REST API (LCD):** `https://api.luxaecosystem.xyz`
  - Mirrors: `https://luxa-api.validatorsg.com`, `https://luxa-api.onenov.xyz`, `https://api.nodesafe-app.xyz/luxa`, `https://luxa.api.m.anode.team`, `https://luxa-api.vickypulsican.com`
- **gRPC Endpoints:** `grpc-luxa.nodesafe-app.xyz:443`, `luxa.grpc.m.anode.team:443`
- **Genesis File:** [luxaecosystem.xyz/genesis.json](https://luxaecosystem.xyz/genesis.json)

---

### Fast Node Sync (State Sync)

Configure `[statesync]` in `$HOME/.luxa/config/config.toml` to bootstrap a new `luxad` (`v1.0.0`) node in minutes:

```toml
[statesync]
enable = true
rpc_servers = "https://rpc.nodesafe-app.xyz/luxa,https://rpc.luxaecosystem.xyz,https://luxa-rpc.onenov.xyz"
trust_height = 658000
trust_hash = "791B10DBFAC5DCDCC310F171BC7F4491BDEDD0B608D022E29BF8A17129A685C2"
# 2/3 of 21-day unbonding time
trust_period = "168h"
```

---

### Security & Responsible Disclosure

We operate transparently and report security posture honestly without unverified claims:

- **Security Portal:** [spidervault.app/security](https://spidervault.app/security)
- **RFC 9116 Policy:** [spidervault.app/.well-known/security.txt](https://spidervault.app/.well-known/security.txt)
- **Report a Vulnerability:** `security@spidervault.app`
- **Privacy Policy:** [spidervault.app/privacy](https://spidervault.app/privacy)

---

<div align="center">
  Built by <strong><a href="https://luxaecosystem.xyz">LUXA Ecosystem</a></strong> · Powered by <strong><a href="https://spidervault.app">Spider Vault</a></strong>
</div>
