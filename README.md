<div align="center">
  <img src="https://raw.githubusercontent.com/luxaecosystem/luxa-logo/main/logos/LUXA_ECOSYSTEM.png" alt="LUXA Ecosystem" width="600">
</div>

<div align="center">

**Sovereign Cosmos SDK Layer-1 Blockchain, Interchain Liquidity & Non-Custodial Infrastructure.**

[![Website](https://img.shields.io/badge/Website-luxaecosystem.xyz-00FFCC?style=flat-square&logo=googlechrome&logoColor=black)](https://luxaecosystem.xyz)
[![Scan Explorer](https://img.shields.io/badge/Scan_Explorer-scan.luxaecosystem.xyz-facc15?style=flat-square)](https://scan.luxaecosystem.xyz)
[![Ping.pub](https://img.shields.io/badge/Explorer-Ping.pub-38bdf8?style=flat-square)](https://explorer.luxaecosystem.xyz/luxa)
[![Sponsor](https://img.shields.io/badge/Support-LUXA_Ecosystem-f43f5e?style=flat-square&logo=githubsponsors&logoColor=white)](https://luxaecosystem.xyz/donate.html)

</div>

LUXA Ecosystem is an open-source, community-driven Layer-1 blockchain architecture engineered on **Cosmos SDK v0.50.10**, **CometBFT v0.38.12**, and **CosmWasm (`wasmd v0.50.0`)**. Designed to remove traditional Web3 onboarding barriers, LUXA pairs fast finality and low-cost transactions with native IBC interoperability, verifiable DEX liquidity, and client-side encrypted self-custody.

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

> ⚠️ Always verify links at [luxaecosystem.xyz/official-verification.html](https://luxaecosystem.xyz/official-verification.html). The LUXA team will never ask for your seed phrase or private keys, and will never DM you first with offers.

---

### Core Ecosystem Architecture

- **LUXA Layer-1 (`luxa-1`):** Sovereign Cosmos SDK mainnet (`luxa` Bech32 prefix, SLIP-0044 coin type `118`) featuring a fixed maximum supply of **1,002,500,000 LUXA** (`uluxa`) with **0% inflation**, 21-day unbonding, and enabled CosmWasm smart contracts.
- **LDEX Hybrid Exchange ([ldex.luxaecosystem.xyz](https://ldex.luxaecosystem.xyz)):** CosmWasm-powered hybrid Automated Market Maker (AMM) and order-book trading terminal with verifiable on-chain reserves.
- **Spider Vault:** Non-custodial, multi-platform wallet mesh (Web, Chrome Web Store extension, and Android APK) secured by client-side **PBKDF2 & AES-256-GCM** encryption.
- **LUXA Lang (`luxac`) & Studio:** Domain-specific smart contract language, compiler toolchain, and browser IDE built for compiling and deploying contracts across CosmWasm and EVM targets.
- **Multilingual Telegram Web3 Gateway:** Zero-barrier mobile onboarding across 6 languages (English, Arabic, French, Spanish, Russian, and Turkish) integrating ecosystem quests, mining, and partner campaigns.

---

### Native IBC Interoperability

`luxa-1` maintains 9 active ICS-20 (`ics20-1`) mainnet IBC transfer channels connecting native LUXA liquidity across the Interchain:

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
| Secret Network | `secret-4` | `channel-10` | `channel-256` | 

---

### Public Network Endpoints & Explorers

- **Official Website:** [luxaecosystem.xyz](https://luxaecosystem.xyz)
- **Scan Explorer (Multi-Chain & DeFi Hub):** [scan.luxaecosystem.xyz](https://scan.luxaecosystem.xyz)
- **CometBFT RPC:** https://rpc.luxaecosystem.xyz
- **Cosmos REST API (LCD):** https://api.luxaecosystem.xyz
- **Ping.pub Explorer:** [explorer.luxaecosystem.xyz/luxa](https://explorer.luxaecosystem.xyz/luxa)
- **LUXA Native Explorer:** [luxaecosystem.xyz/explorer.html](https://luxaecosystem.xyz/explorer.html)

---

### Official Telegram Ecosystem

- **Global Mini App & Wallet Gateway:** [@LuxaEcosystemBot](https://t.me/LuxaEcosystemBot)
- **Arabic Mini App (`بوت لوكسا العربي`):** [@LuxaArabic_bot](https://t.me/LuxaArabic_bot)
- **LUXA Galaxy Quest Hub:** [@Luxa_Galaxy_bot](https://t.me/Luxa_Galaxy_bot)
- **Official Announcement Channel:** [t.me/LuxaToken_Official](https://t.me/LuxaToken_Official)
- **Global Community Group:** [t.me/LuxaCommunity](https://t.me/LuxaCommunity)

---

### Featured Repositories

- [`luxaecosystem/luxa-chain`](https://github.com/luxaecosystem/luxa-chain): Core Cosmos SDK Layer-1 blockchain node (`luxad`), mainnet parameters, validator reference, and IBC channel registry.
- [`luxaecosystem/luxa-explorer`](https://github.com/luxaecosystem/luxa-explorer) / [`luxa-network/Scan-Explorer`](https://github.com/luxa-network/Scan-Explorer): Open-source zero-backend block explorer & DeFi Hub for `luxa-1` and Cosmos chains, built with React and Vite.
- [`luxaecosystem/luxa-lang`](https://github.com/luxaecosystem/luxa-lang): LX smart contract language, compiler and VS Code extension.
- [`luxaecosystem/luxa-token-registry`](https://github.com/luxaecosystem/luxa-token-registry): Official token registry for LUXA assets.
- [`luxaecosystem/.github`](https://github.com/luxaecosystem/.github): Organization-wide community health files and sponsorship configuration.

---

### Support & Security

- **Support Open Infrastructure:** Contribute via [luxaecosystem.xyz/donate.html](https://luxaecosystem.xyz/donate.html) (`LUXA`, `Noble USDC`, `ATOM`, `USDT`, `SOL`) or via the **Sponsor** button on our repositories.
- **General & Partnership Inquiries:** [info@luxaecosystem.xyz](mailto:info@luxaecosystem.xyz)
- **Security & Vulnerability Disclosures:** Please report security issues privately to [info@luxaecosystem.xyz](mailto:info@luxaecosystem.xyz) rather than opening public GitHub issues.
