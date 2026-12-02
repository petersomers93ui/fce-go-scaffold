# Weather evidence interruption and recovery gates

Design/test specification only; no passing results claimed. Control: scaffold 8f3ac6c7e93039f3867a58cc2fe06ee72a97aa8a; tooling 338ad9dda4794a4dc754451abda43c5384de2a69. Do not change shared code before shutdown diagnosis. No production keys or funds.

## Source review
The example uses context-bound HTTP requests with five-second source deadlines, concurrent source workers, a mutex-protected in-memory answered map, and context-bound signing. The shared server cancels jobs on return from Serve without joining them. A cancelled result post may be dropped. These are not durable recovery guarantees. A restart may change TEE identity; do not assume an old instruction can be resumed or signed by a replacement TEE.

## Acceptance matrix
| ID | Fault injection | Required assertion |
|---|---|---|
| R1 | Block mock weather HTTP response, cancel job | Request context cancelled, workers exit, no successful evidence produced after cancellation |
| R2 | Cancel after one source result | No final success below configured quorum; partial never authorizes settlement |
| R3 | Block mock signing endpoint, cancel | No valid final evidence or payout; bounded cancellation |
| R4 | Drop result-post acknowledgement | Reconcile authoritative receipt before retry; no duplicate settlement |
| R5 | Restart after pending instruction | Recover pending record from durable consumer ledger; expire or issue explicitly linked replacement only under approved policy |
| R6 | Restart after accepted evidence | Reconcile chain receipt; reject replay, wrong TEE, wrong instruction, wrong market and stale observation |
| R7 | Concurrent refund and late result | Existing Oracle enforces mutually exclusive terminal outcomes; no funds controlled by adapter |
| R8 | SIGTERM with active HTTP and jobs | Stop admission, cancel work, record unresolved state, exit zero within strict five-second conformance deadline |

Use deterministic local fake sources and signer, synchronization barriers rather than sleeps for cancellation tests, race detector, and unchanged official strict conformance. Test ledger atomicity and receipt reconciliation independently from transport. Do not retry an instruction by silently selecting a new observation or signer. Keep source and TEE quorum distinct. No automatic manual resolution or weakened consensus. Implement tests after reviewing diagnostic output and shared ABI; final financial regression remains mandatory.
