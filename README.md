# Tangjie Wang, Ph.D. (`@wtjjacobj`)

**Web3 / DeFi Systems, Quantitative Research & AI Agent Engineer** · Relocating to Hong Kong  
Ph.D. in Road & Railway Engineering (Chang'an University, 2025) · ORCID [`0000-0001-5992-3772`](https://orcid.org/0000-0001-5992-3772)

Building **Rust (`alloy`, `revm`, `tokio`) + Solidity (Foundry)** on-chain research and shadow-mode execution systems, **causal quantitative backtesting pipelines**, and **read-only / guardrailed Model Context Protocol (MCP) & multi-agent tooling**.

---

### Selected Open-Source Systems

| Repository | Domain | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[liquidation-forensics](https://github.com/wtjjacobj/liquidation-forensics)** | DeFi Research & Shadow Execution | Read-only-first multi-chain liquidation stack (HyperEVM, Base, Arc — Morpho Blue, HyperLend, Aave V3; `live_trading: false` dual-lock): `AtomicLiquidator.sol` with UniV3/Algebra callbacks & early-exit guards (`73/73` local Foundry + `5/5` HyperEVM fork tests), Rust hot-path engine (`alloy 2.10`, `revm 43.0`, multi-tick quoter, HyperSync/`Multicall3`; `17/17` tests, `0` clippy warnings), and Python shadow reconciler (`279/279` `pytest`). | `Rust` `Solidity` `Python` `Foundry` `SQLite` |
| **[uniswap-v4-rebalancer](https://github.com/wtjjacobj/uniswap-v4-rebalancer)** | Uniswap V4 / DeFi Keeper | Single-`unlock()` flash-accounting V4 LP rebalancer (`burn -> 14-step SqrtPriceMath impact-aware binary-search swap -> mint`) with multi-pool principal isolation, owner/keeper role split, and 5-layer circuit-breaker keeper (`DRY_RUN=true` default; mainnet-fork verified, pre-deployment). | `Solidity` `Foundry` `TypeScript` `Bun` `viem` |
| **[ai-scout](https://github.com/wtjjacobj/ai-scout)** | MCP Server & Discovery | Capability discovery MCP server indexing AI tools, skills & MCP servers with quality-weighted retrieval and automated GitHub Actions enrichment. | `Python` `MCP` `SQLite` `GitHub Actions` |
| **[astock-industry-analysis](https://github.com/wtjjacobj/astock-industry-analysis)** | Quantitative Equity Research | Cross-sectional momentum signal detection (`C5+A2`), multi-factor Rank-IC sector-rotation diagnostics, and backtesting across 337 Level-3 industries. | `Python` `Quant` `Factor Research` |
| **[lido-stvaults-risk-mcp](https://github.com/wuhuplus-svg/lido-stvaults-risk-mcp)** *(secondary handle)* | DeFi Risk MCP | Non-custodial MCP server, CLI & live IPFS Merkle audit feed for Lido V3 stVaults (`VaultHub`, `OperatorGrid`, `LazyOracle`), WithdrawalQueue vs. multi-DEX exit routing, and Dual Governance risk. | `Python` `FastMCP` `DeFi Risk` |
| **[uniswap-session-pricing](https://github.com/wuhuplus-svg/uniswap-session-pricing)** *(secondary handle)* | Uniswap V4 Hook Research | Session-Aware Pricing & Contingent Escrow Hook Standard prototype (`#26297`) with Solidity contracts, calibration scripts, and SDK. | `Solidity` `Uniswap V4` `TypeScript` `Python` |

---

### Core Technical Stack

- **Systems & Smart Contracts**: Rust (`alloy`, `revm`, `tokio`, `axum`, `rusqlite`), Solidity (`Foundry`), TypeScript (`Bun`, `viem`)
- **Quantitative & Data Engineering**: Python (`pandas`, `numpy`, `scipy`, `LightGBM`, `PyTorch`, `pytest`), DuckDB, SQLite WAL, Pine Script
- **AI Agents & Tooling**: Model Context Protocol (`FastMCP`), deterministic FSM + LLM hybrid harnesses, schema & evaluation gates, Apple Silicon MLX / LoRA, Atlassian Forge (zero-egress SaaS)
