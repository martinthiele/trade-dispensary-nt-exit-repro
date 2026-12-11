# Suggested verification for a corrected build

## Current status — December 11, TD 4.70.0 / Add-On 8.7

The [ten-case scale-out retest](SCALE-OUT-4.70.0.md) passed all execution checks, including Fixed 5 proportional TP1 exits and repeated short BE-stop races. Full-close pending/confirmed reporting passed. **Partial-exit reporting remains open:** all ten TP1 pipelines reported confirmed before the native destination fill.

The next targeted check is to repeat that exact matrix after a reporting correction and require the partial-exit pipeline to remain pending until the reduction is confirmed. Preserve the passing execution behavior: 5 → 2 → 0, stop resizing, source BE propagation and no duplicate close or reversal. Use only Sim101/Sim102 and leave copying off between tests and afterward.

This run used source native targets with Copy TP OFF, manual BE and synthetic External Data Feed. The earlier 24/24 initial/later stop-and-target/manual-close checks apply to 4.68.0 / 8.6; they were not rerun as that full matrix on 4.70.0. Reconnects, duplicate signals, controlled failures, guard-while-exposed, multiple destinations and unattended strategy behavior still require separate acceptance.

## Historical guidance and earlier results

The sections below retain the earlier build-specific findings and proposed checks. They are not the current 4.70.0 result.

These are proposed acceptance checks, not completed tests or an implementation prescription. Vendor guidance is needed on the supported close path.

**Post-PC-reboot repeat:** two additional rounds on December 10 reproduced the same long passes and short protection/first-close failures. Both shorts recovered automatically; premature success persisted. The reboot did not satisfy acceptance. [New results and logs](RETEST-4.66.0-POST-REBOOT.md).

**Earlier December 10:** Two rounds on **4.66.0 / 8.5** completed twelve cases. Ten long entries/exits and both distinct-long initial/later protection checks passed without native rejections. Both shorts failed initial and later source-price copying and rejected their first copied close; automatic recovery flattened them. Premature mapping retirement and success logging remain observable. No duplicate protection orders were submitted. [Results and exact short reproduction steps](RETEST-4.66.0.md).

Next corrected-build acceptance must repeat both distinct short cases under unchanged 1/1 native caps, verify exact source prices on the original destination legs, obtain clean copied closes, and retain pending/failure state until native position confirmation. Triggered and partial exits, reconnects and unresolved recovery still need separate tests. Eventual automatic flattening alone does not pass the clean-close check.

**Second repeat:** The same four baseline cases and distinct-level case were repeated at 14:16-14:23 ET with unchanged results: 10/10 first-attempt closes across both rounds, initial distinct-level copying failed twice. [Repeat evidence](RETEST-4.65.2.md#second-complete-repeat-december-9-at-1416-1423-et).

**Previous-build status, December 9:** On **4.65.2 / 8.4**, all four baseline copied closes and a fifth diagnostic close filled on their first attempt. Initial source-level protection still failed: ten extra stop/target orders rejected, and distinct source prices did not reach the destination until a later edit. Later individual stop and target edits passed on one trade. Rejected-close reporting/recovery, shorts, triggered exits and partial exits remain untested. See [latest retest](RETEST-4.65.2.md).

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

For the last case, the December 9 retest used a 48/80-tick source ATM against the unchanged 10/15-point fallback. Initial copying failed; repeat that distinct-level check after a vendor correction. Earlier baseline runs used 40/60 ticks.

Record source/destination fills, order IDs, cancellation acknowledgements, rejection/timeout details, mapping lifecycle and final native position. A submitted command, green status, or source account being flat alone is not a successful destination close.

Finish each case with independent native position/order inspection. On failure, disable copying and flatten the simulation destination directly before another case. Live rollout remains unsupported while initial protection copying and the other acceptance cases are unresolved.
