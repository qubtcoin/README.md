# Qubtcoin Native L1 Execution Line (v0.1 Draft)

**Status:** Clean-Slate Architecture Specification  
**Project:** Qubtcoin (`$QUBT`)  
**Fixed Supply:** `662,607,015`

## 1. Strategic Objective
Establish a sovereign, clean-slate post-quantum Layer 1 blockchain built on standardized NIST cryptography rather than vendor-specific quantum hardware.

## 2. Cryptographic Stack
- **Key Encapsulation:** NIST FIPS 203 (`ML-KEM`)
- **Primary Signatures:** NIST FIPS 204 (`ML-DSA`)
- **Fallback / Stateless Signatures:** NIST FIPS 205 (`SLH-DSA`)
- **Hash Functions:** 256-bit+ (`SHA-256`, `SHA-3`, `BLAKE3`)

## 3. Architectural Constraints & Three Red Lines
1. **Fixed Supply Cap:** Total supply on native L1 is strictly locked at `662,607,015` (mirroring the Solana SPL supply). No hidden inflation or unbacked minting.
2. **Signature / Consensus Decoupling:** Transaction signature verification is decoupled from the consensus engine to allow seamless upgrades to new PQC primitives via address versioning.
3. **Hardware-Agnostic Neutrality:** The protocol must never bind itself to any single quantum computing vendor. External breakthroughs (Google, IBM, Quantinuum, IonQ) serve strictly as observation milestones.

## 4. Current Asset Separation
- **Current Phase:** `$QUBT` exists as an SPL token on Solana (`8wukpm4tDB1Mn9JU2ZVsCYwMdXbRvbyr55hzHjNPQubt`).
- **Future Phase:** Native Qubtcoin PQC L1 launches independently and transitions holders via a verifiable `1:1 Burn-to-Claim` mechanism.

> Disclaimer: Not a stock; no affiliation, partnership, or authorization with Nasdaq-listed Quantum Computing Inc. (`QUBT`).
