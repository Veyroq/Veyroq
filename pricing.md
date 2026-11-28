# Pricing — Veyroq

Last updated: 2026-11-28

Veyroq licensing is enforced transparently on-chain via `VeyroqRegistry` (`0x8A1D55E8E07fa49edF4c0a420b8B033ad03B37B3` on Circle Arc Testnet) using manual 30-day passes with zero auto-debit and zero custody of funds.

## Public Proof Verifier (External Auditors)
- Price: $0 (free forever, no account, no wallet, no subscription required)
- Access: https://app.veyroq.xyz/?verify=1
- Features:
  - Upload or paste any Veyroq Cryptographic Audit Certificate JSON
  - Verify leaf hashes, reconstructed `keccak-256` Merkle tree root, record count, and gross USDC total
  - Run read-only `VeyroqRegistry.verifyBatchInclusion()` checks on-chain
  - Inspect organization commitment history and direct Arc Explorer contract links

## Single Org
- Price: $5 / 30 days in testnet USDC (manual renewal, no auto-debit)
- Target: Individual organizations testing local treasury reconciliation
- Features:
  - Local browser zero-custody reconciliation engine
  - Single-organization audit scope
  - QuickBooks, Xero, and NetSuite double-entry CSV exports
  - Self-custodial settlement on Arc Testnet

## Enterprise Treasury (Pilot)
- Price: $50 / 30 days in testnet USDC (planned mainnet rate: $499 / month)
- Target: Startups, fintechs, DAOs, and corporate treasuries closing quarterly USDC books
- Features:
  - Unlimited 30-day on-chain audit proof commitments on `VeyroqRegistry`
  - QuickBooks, Xero, and NetSuite double-entry journal CSV exports
  - Safe Multisig (EIP-1271 / `Safe.isOwner()`) and SIWE treasury ownership verification
  - Downloadable Cryptographic Audit Certificate JSON with shareable public verifier links
  - Selective disclosure toggling (Full Auditor vs. Redacted Client)
  - Manual 30-day renewal with zero auto-debit

## Audit Firm Partner (Pilot)
- Price: $150 / 30 days in testnet USDC (planned mainnet rate: $1,499 / month)
- Target: CPA firms, fractional CFO practices, and digital asset auditors managing multiple client treasuries
- Features:
  - Everything in Enterprise Treasury
  - On-chain delegated third-party auditor authorization with time-scoped expiry and one-click revocation
  - Delegated organization proof commitment rights
  - Full client-side redaction, custom accounting categories, and audit justification notes
  - Dedicated partner onboarding via sales@veyroq.xyz
