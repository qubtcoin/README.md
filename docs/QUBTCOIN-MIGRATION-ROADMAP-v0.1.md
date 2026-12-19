# Qubtcoin Migration Roadmap: Solana SPL to Native PQC L1 (v0.1 Draft)

**Status:** Observation & Planning Phase  
**Mechanism:** `1:1 Burn-to-Claim`  
**Total Fixed Supply:** `662,607,015`

## 1. Migration Principle
Holders of the Solana SPL token (`$QUBT`) will transition to the native Qubtcoin Post-Quantum L1 at a strict **1:1 ratio**. No additional supply is created during migration.

## 2. Phased Roadmap
### Phase 1: Observation & Documentation (Current)
- Publish open-source v0.1 specifications (`README`, Wallet PRD, L1 Line, Migration Roadmap).
- Track NIST PQC adoption across major ecosystems (including Solana's post-quantum upgrade timeline).
- Maintain Solana SPL liquidity and community transparency.
### Phase 2: Testnet & Wallet Prototype
- Launch native PQC L1 testnet with NIST FIPS 203/204/205 primitives.
- Validate address versioning (`Q`-prefixed addresses) and signature/consensus decoupling.
- Test non-custodial Qubtcoin Wallet key generation and burn-proof verification.

### Phase 3: `1:1 Burn-to-Claim` Bridge Window
- Users burn Solana `$QUBT` tokens on-chain to an immutable burn address or verified burn program.
- Users submit the cryptographic burn proof to claim an equal amount of native `$QUBT` on the PQC L1.
- Real-time public audit dashboard verifying `Total Claimed on L1 <= Total Burned on Solana`.

### Phase 4: Sovereign Operation
- Complete transition to the native Qubtcoin Post-Quantum L1.
- Ongoing cryptographic agility reviews aligned with NIST standards.

> Disclaimer: Not a stock; no affiliation, partnership, or authorization with Nasdaq-listed Quantum Computing Inc. (`QUBT`).
