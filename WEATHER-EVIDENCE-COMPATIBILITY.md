# Weather evidence compatibility gates

Status: design only; no deployment or compatibility certification.

## Pinned starting points
- FCC scaffold: 8f3ac6c7e93039f3867a58cc2fe06ee72a97aa8a
- Flaremarket Oracle research: e610543dbd17361aced3b719a3a3a5195e2c9153
- Financial candidate: 47b14d7e3626068d641445bb95a06891ee3920fa

## Order of work
1. Follow docs/fork.md and docs/extension-guide.md; use the official pinned tooling and run make lint test and fce conformance ./template before modifying the template. Preserve shared scaffold files.
2. Establish the external-api example baseline and signed-result verification on Coston2 using test-only funds.
3. Design a weather observation schema binding chain, verifying contract, instruction, market, provider, station, observation interval, units, rules version and result. Reject stale, mismatched, duplicate and unauthorized evidence. Independently validate source quorum and TEE trust assumptions; neither substitutes for the other.
4. Implement a separately compiled evidence verifier with a minimal ABI boundary. Do not fabricate Web2JSON proofs. The verifier must not control funds or report payouts. Preserve the existing Oracle as the authorized settlement boundary, subject to a reviewed minimal integration change.
5. Test unavailable sources, partial results, retries, replay, invalid signatures, wrong market, wrong observation interval, timeouts, duplicate settlement, refund races and access control. Fail closed; do not silently substitute manual resolution or lower consensus.
6. Preserve Flaremarket Solidity 0.8.26, London, optimizer 200 and viaIR settings. Measure runtime bytecode against the recorded candidate baseline and verify the previously reported 1461-byte headroom; do not assume it is preserved.
7. Run unchanged financial regressions, security checks and targeted new tests. Reconcile actual FCC fees with market economics. Confirm network support independently before any production deployment.

## Execution discipline
Record exact revisions and tool versions; check active runs before starting another. Do not weaken assertions, bypass conformance, modify financial contracts in this branch, or use production keys. Compatibility remains unproven until recorded test evidence passes.
