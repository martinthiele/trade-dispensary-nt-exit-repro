# Suggested verification for a corrected build

These are proposed acceptance checks, not completed tests or an implementation prescription. Vendor guidance is needed on the supported close path.

**Retest status:** Four further long manual-close runs on 4.64.2 / 8.2 did not meet acceptance: all first closes were rejected; one retry recovered, three required native cleanup, and all four UI exits remained OK. See [the retest evidence](RETEST-4.64.2.md). The additional cases below remain untested unless explicitly documented there.

Keep the route limited to Sim101 -> Sim102, quantity 1, with native maximum order and position sizes still 1. Record the exact TD/Add-On/NT versions and feed type. Preserve trade history and report any deliberate test-setting changes.

| Case | Required observation |
|---|---|
| Repeat the reported long manual-close case at least three times | Correct copied exit; native destination flat; all bracket/close orders terminal; success only after verification |
| Bracket cancellations are delayed | Close logic coordinates actual cancellation/order states without premature flat acknowledgement |
| Close is rejected or its outcome is unknown | No false OK/flat; unresolved mapping and exposure remain tracked; new entries halt; explicit recovery path |
| Independent cleanup after a failed close | Native flatten succeeds; pending/retried commands cannot reopen or reverse the position |
| Bracket fills while close is in flight | Actual remaining position is reconciled; no excessive exit quantity, reversal or orphan order |
| Duplicate exit/reconnect events | No duplicate closing order or reopening; authoritative state is reconciled |
| Short position and stop/target-triggered exits | Symmetric correct handling; do not extrapolate the long manual-close result |
| Early source MODIFY before mapping save | Update retained or serialized and applied after entry mapping is established |
| Source levels differ from fallback | Actual destination stop/target equal the intended source levels, not merely fallback distances |

For the last case, for example, use a 32/48-tick source ATM against the unchanged 10/15-point TD fallback. This is a proposed diagnostic variation; the four recorded runs all used 40/60 ticks.

Record source/destination fills, order IDs, cancellation acknowledgements, rejection/timeout details, mapping lifecycle and final native position. A submitted command, green status, or source account being flat alone is not a successful destination close.

Finish each case with independent native position/order inspection. On failure, disable copying and flatten the simulation destination directly before another case. No live rollout is supported by these four failed reproduction tests.
