# SentinelAudit

On-chain commit-reveal vulnerability disclosure and native `ugnot` bounty escrow on Gno.land (`gno.land/r/nym-redteam417/sentinelaudit`).

## Overview

Disclosing security vulnerabilities too early risks front-running and unpatched exploitation, while relying on off-chain channels or ad-hoc timestamps creates disputes over discovery priority, severity, and resolution proof.

**SentinelAudit** implements a tamper-evident commit-reveal disclosure workflow paired with native `ugnot` bounty escrow inside a modular Gno realm:

1. **Commit (`SubmitCommitment`):** A researcher submits target package scope, severity level, metadata summary, and a cryptographic SHA-256 digest of a salted preimage—proving discovery timing on-chain without leaking raw exploit details prematurely, with optional upfront `ugnot` bounty funding.
2. **Fund & Triage (`FundFinding` / `AcknowledgeFinding`):** Sponsors lock or top up `ugnot` bounty funds in realm escrow while maintainers record triage status on-chain.
3. **Reveal & Payout (`RevealAndResolve`):** Once remediation is ready, the submitter provides the secret preimage. The realm verifies the SHA-256 digest on-chain, transitions the finding to `resolved`, automatically disburses escrowed `ugnot` to the reporter, and increments `totalPaidOut` (with `RefundEscrow` for safe fund recovery).
4. **On-Chain Inspection (`Render`):** Anyone can query human-readable realm state, escrowed/paid-out totals, and individual finding records (`finding/1`) directly via `vm/qrender`.

## Architecture

* `realm.gno` — Core commit-reveal state machine, SHA-256 digest verification, `FundFinding` / `RefundEscrow` `ugnot` escrow logic, and readonly banker accounting (`unallocatedUgnot` + `totalPaidOut`)
* `render.gno` — Native Markdown `Render(path string)` views for global protocol summaries, escrow totals, and per-finding audit trails (`finding/<id>`)
* `sentinelaudit_test.gno` — Unit test suite (`TestCommitAndReveal` and `TestEscrowFundingAndPayout`)
* `gnomod.toml` — Realm package configuration (`gno.land/r/nym-redteam417/sentinelaudit`)

## Local Verification

Run the Gno unit test suite from the repository root using `gno test -v .`. Both `TestCommitAndReveal` and `TestEscrowFundingAndPayout` verify end-to-end commitment hashing, preimage verification, `ugnot` escrow deposits, automatic reporter payouts, refunds, and readonly banker balance accounting.

## Deployment & Verification (`onyx-1`)

* **v2 Escrow Realm (`onyx-1`):** `gno.land/r/nym-redteam417/sentinelaudit_v2`
  * **Deployment TX Hash:** `naMtqxTqwwcGnzgq2LOLk+mKnFUAJU9L38I7nexLw00=` (Block Height `1832036`, Gas Used `17808115`)
* **v1 Commit-Reveal Realm (`onyx-1`):** `gno.land/r/nym-redteam417/sentinelaudit`
  * **Deployment TX Hash:** `3VA+0AD/5zQ5IwLoA25EXGIHR+My+7TSs3JhQ8sQ40k=` (Block Height `1695359`, Gas Used `14345350`)
  * **Verified Finding #1:** Target `gno.land/r/nym-redteam417/tavern_demo`, Commitment Digest `cae981c891b3cbb844012c7638d844c70215045f07c3aedec5b3ac106b3fd5c7` (`resolved`)
