# Qubtcoin Wallet PRD (v0.1 Draft)

**Status:** Observation & Architecture Draft  
**Project:** Qubtcoin (`$QUBT`)  
**Fixed Supply Reference:** `662,607,015`

## 1. Overview
Qubtcoin Wallet is a non-custodial, post-quantum-ready wallet concept designed to bridge the current Solana SPL asset (`$QUBT`) with the future native Qubtcoin Post-Quantum Layer 1 (PQC L1).

## 2. Core Design Principles
- **Post-Quantum Standards (NIST PQC):**
  - Key Encapsulation: NIST FIPS 203 (`ML-KEM`)
  - Digital Signatures: NIST FIPS 204 (`ML-DSA`) & FIPS 205 (`SLH-DSA`)
  - Hashing: 256-bit+ algorithms (`SHA-256`, `SHA-3`, `BLAKE3`) to mitigate Grover's algorithm acceleration.
- **Crypto-Agility:** Address versioning (`Q`-prefixed addresses on native L1) to support future algorithm upgrades without breaking wallet identity.
- **Hardware-Agnostic:** Independent of specific quantum hardware vendors (Google, IBM, Quantinuum, IonQ are tracked only as external industry barometers).

## 3. Functional Scope (Target)
- **Seed & Key Management:** 24-word mnemonic phrase support with versioned post-quantum key derivation.
- **Multi-Chain Compatibility:** Support for Solana (current `$QUBT` SPL), Bitcoin, Ethereum, and future native Qubtcoin L1.
- **Swap & Migration Ready:** Built-in interface for DEX swaps on Solana and future `1:1 Burn-to-Claim` migration portal.

## 4. Boundaries (v0.1)
- **In Scope:** Architecture specification, cryptographic standard tracking, and UX flow design.
- **Out of Scope (Current Stage):** Production mainnet wallet binaries, custodial key storage, and proprietary hardware binding.

> Disclaimer: Not a stock; no affiliation, partnership, or authorization with Nasdaq-listed Quantum Computing Inc. (`QUBT`).
