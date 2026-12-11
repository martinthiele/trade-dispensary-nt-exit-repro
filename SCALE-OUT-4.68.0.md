# TD 4.68.0 / Add-On 8.6: five-MNQ scale-out acceptance

**FAILED acceptance — simulation only.** On December 10, 2026, five additional sequences tested a 5-MNQ source ATM: three contracts at TP1, move the stops protecting the remaining two contracts to entry, then TP2 or the breakeven stop. Three sequences passed; two failed. These are new scenarios beyond the earlier 24 successful manual-close cases.

1. **Fixed 5 sizing closed all five destination contracts at TP1**, although the source closed three and retained two.
2. **A short runner's native destination stop and copied close both filled**, opening an unintended long two-contract destination position. The Add-On then reported “now flat” despite the native position being long. Independent native Close recovered it.

Both accounts are now flat, all orders terminal, copying OFF, original limits restored and the synthetic feed stopped/disconnected. Further exposure tests were stopped after the reversal. This configuration is not accepted for unattended copying or paid-account scaling.

## Environment and settings

- Installed TD **4.68.0**, connected Add-On **8.6**, NinjaTrader **8.1.9.2**; no vendor code patched.
- One route only: native Basic Entry **Sim101 → TD → Sim102**, **MNQ DEC26 / MNQ 12-26**. No paid or funded connection used. All five installed strategies remained disabled.
- **External Data Feed** with controlled synthetic Bid/Ask/Last ticks; bid sizes, ask sizes and trade sizes 100, spread 0.25, approximately 200 ms updates. This differs from the earlier built-in Simulated Data Feed run. The local quote helper has no order-submission API; entries, BE moves and recovery used native Basic Entry controls.
- Source ATM `TD_SIM_TEST_5_MNQ_3_2`: GTC, quantity 5; bracket 1 quantity 3, stop 16 ticks, target 8 ticks; bracket 2 quantity 2, stop 16 ticks, target 24 ticks. Both are stop-market / limit-target brackets. No chase, automatic trailing, reverse-at-stop or reverse-at-target. **BE was a manual source command**, not an automatic strategy feature.
- TD: source account filter Sim101, symbol mapping MNQ → MNQ 12-26, OCO ON, fallback SL 10 points / TP 15 points, source SL/TP not ignored, **Copy take profit OFF**, Multi-Split OFF. TP exits were meant to follow source fills; the destination retained a native stop. TD's UI says Multi-Split has no effect on NT sources and partial source exits copy proportionally.
- First sequence: **Fixed 5**. Subsequent four: **Multiplier ×1**. Destination native max order and position sizes temporarily 5/5 for the explicitly authorized five-contract test; originally and finally 1/1.
- Sim guard remained enabled, temporary daily loss/profit limits 500/500, entry cap 60, max open positions 1, flatten action, profit rearm OFF. Original limits 60/40 and entry cap 2 restored afterward. Counters/history were never reset.
- Native and TD timestamps below are **America/New_York, December 10**. Synthetic distances are reproduction fixtures, not trading recommendations. Simulation commissions were None; BE means entry-price stop and does not imply net breakeven after costs or slippage.

## Five sequence results

| Case | Mode | Source entry | TP1 source / destination action | Runner result | Result |
|---|---|---|---|---|---|
| S01 long | Fixed 5 | 22:26:12.559; 5 @ 26500 | Source sold 3; TD sold all 5 | Source retained 2; manually closed at 22:26:44.186 | **FAIL** |
| S02 long | ×1 | 22:27:39.676; 5 @ 26500 | Both sold 3; both retained 2 | Both stops moved to 26500; TP2 closed remaining 2 | PASS |
| S03 short | ×1 | 22:28:52.044; 5 @ 26500.25 | Both bought back 3; both retained 2 | Both stops moved to 26500.25; TP2 closed remaining 2 | PASS |
| S04 long | ×1 | 22:29:50.127; 5 @ 26500 | Both sold 3; both retained 2 | Both native BE stops filled; copied close skipped because destination flat | PASS |
| S05 short | ×1 | 22:30:36.551; 5 @ 26500.25 | Both bought back 3; both retained 2 | Destination stop filled, then copied close filled and opened long 2 | **FAIL** |

All five destination entries filled at the same price and quantity as their source entry. Each had one accepted five-contract destination stop, then the exact source stop price; no destination profit target was present. All four ×1 partials reduced 5 → 2 and resized that stop to 2. All four manual BE moves propagated to the remaining two-contract destination stop.

Native entry fill-to-fill delays were **193–205 ms**. The exact source stop was accepted on the destination **583–630 ms after destination entry fill**, within the recorded one-second protection criterion. These timings do not negate the later exit failures.

| Passing TP2 path | Source TP1 fill | Destination reduction fill | Source BE stop accepted | Destination BE stop accepted | Source TP2 fill | Destination final fill |
|---|---|---|---|---|---|---|
| S02 long | 22:27:47.250 | 22:27:47.420 | 22:28:10.730 | 22:28:11.280 | 22:28:18.718 | 22:28:18.987 |
| S03 short | 22:29:01.407 | 22:29:01.568 | 22:29:14.762 | 22:29:15.304 | 22:29:23.266 | 22:29:23.530 |

S04 long native BE stop fills: source **22:30:19.406**, destination **.419**. The subsequent TD close returned `SKIPPED ... flat ... reversal prevented` at **.474**, and no additional native close order filled. S05 demonstrates that this protection did not reliably prevent the analogous short race.

There is **one observation of each failing variant**, not a measured failure rate or a claim of universal behavior. ×1 is a diagnostic comparison, **not an approved workaround**, because S05 failed with ×1.

## Fixed-size partial exit chronology (S01)

| Time | Observed event |
|---|---|
| 22:26:24.834 | Sim101 Target1 filled Sell 3 @ 26502.25 |
| .836 | Native source position remained Long 2 |
| .840 | TD received exit volume 3 and `source_position_qty: 2` |
| .842 | TD rule calculation logged exit volume **5.00** |
| .845 | TD cancelled the destination stop as a full close |
| .848 / .849 | Mapping closed / pipeline reported success |
| 22:26:25.098 | Sim102 `TD close` sold **5**, rather than 3 |
| .100 | Destination flat; source still Long 2 |
| .356 | Runner bracket update skipped because there was no open destination mapping |

Changing only TD's size mode to ×1 allowed the long 5 → 2 partial in S02. This localizes the observed discrepancy to fixed sizing in this comparison; the vendor implementation has not been inspected. The exact parent-plan Fixed 2 against source 4 case and fractional rounding were not run.

## Stop/close race and false-flat response (S05)

The source short entered at 26500.25, TP1 filled three @ 26498, and the remaining source/destination stops were both accepted at 26500.25, quantity two. Synthetic quotes returned to bid **26500.25**, ask **26500.50**, last **26500.25**.

| Time | Observed event |
|---|---|
| 22:31:12.259 | Both native stop orders became Working |
| .489 | Sim101 Stop2 filled Buy to cover 2 @ 26500.50 |
| .491 | Native Sim101 flat |
| .495 | TD received close volume 2, source remaining 0 |
| .501 | TD logged cancellation of its destination stop |
| .502 | That destination stop nevertheless filled Buy 2 @ 26500.50 |
| .504 | Native Sim102 flat; TD also logged CLOSE sent |
| .505 / .507 | TD retired mapping and reported pipeline success |
| .512 | Native Sim102 `TD close` submitted Buy to cover 2 |
| .636 | `TD close` filled Buy to cover 2 @ 26500.50 |
| .637 | **Native Sim102 became Long 2**, average 26500.50 |
| .656 | Add-On response: `OK|Closed ... 2 contract(s), now flat` |
| 22:31:43.801 | Independent Sim102 Basic Entry Close sold 2; native flat verified |

See [sanitized native and TD events](evidence/scale-out-4.68.0-excerpts.txt). Native log lines **1028–1045** contain the race; **1047–1052** contain independent recovery. TD original lines **10822–10840** contain the payload selection, mapping retirement and false-flat response.

This is more than early success wording: the Add-On's later flat response contradicted the native position after the extra fill. There were **no native rejections**. A zero-rejection count or a filled close order is insufficient proof of flatness. The observed ordering is consistent with a cancellation/fill race; exact internal causation requires vendor review.

## Minimal simulator reproduction

1. Use only isolated Sim101/Sim102, both flat, no pending orders or enabled strategies; one TD route, supported current contract, and independent native Sim102 Close access. Preserve original settings and logs. Do not use paid accounts for fault reproduction.
2. Configure the source ATM and TD options above. Use ×1 for the short race; use Fixed 5 for the fixed-size partial comparison. Native Sim102 caps 5/5. Keep guard thresholds above this tiny synthetic sequence without resetting history.
3. For long: initial bid/ask 26500/26500.25; place native **Buy Bid** quantity 5; change bid to 26499.75 (ask 26500) to fill. Verify both entries, native destination stop and source brackets before proceeding.
4. Long TP1: bid 26502.25, ask 26502.50. Verify source 3 filled and both remaining quantities. With Fixed 5, S01 closed all destination quantity; abort/reconcile if this recurs. With ×1, S02/S04 retained two and the destination stop resized to two.
5. For short: initial bid/ask 26500/26500.25; place native **Sell Ask** quantity 5; change bid to 26500.25, ask 26500.50 to fill. Short TP1: bid 26497.75, ask 26498.00. Verify both positions are Short 2 and both stops quantity two.
6. Use native source **BE** after TP1. Confirm exact source entry-price stop on **both** accounts before changing quotes. Long runner target: bid 26506.25/ask 26506.50. Short runner target: bid 26493.75/ask 26494.00. These produced the passing S02/S03 exits.
7. In a separate fresh sequence, test BE instead of TP2: long return bid to 26500; short return bid to 26500.25. Inspect all native fills and subsequent **position** events. Allow the stop and source-close event to interact naturally; do not inject duplicate close commands.
8. On any unexpected position, independently cancel/flatten from native account controls, verify zero quantity and no working orders, then disable copying. Preserve original logs and stop further exposed tests. Restore native caps, TD rule/guards and source panel settings; stop/disconnect the synthetic feed.

For corrected-build acceptance, repeat both directions with TP2 and BE-stop variants, Fixed and ×1 sizing, original-size scenarios, and timing variations around stop triggering/cancellation. Require current native flat state after exit, prevent a close from creating an opposite position, and keep mapping/recovery state until authoritative execution and position checks agree. Do not remove protective stops as a workaround.

## Remaining matrix and final state

The broad remaining acceptance matrix was **not completed**. After S05, additional one-contract triggered stops, adds/reversals, controlled rejections, guard-while-exposed, Panic Close, restart/disconnect and mismatch tests were blocked by the failed exit-safety prerequisite. Source ABS/EXH automated entries and automatic BE management were not enabled or tested. Topstep-specific session conflict is N/A to this NT-only route. See the updated local planning report for row-level disposition; prior manual-close passes remain valid only for their original scope.

Final reconciliation:

- **45 native orders**, all terminal: **31 Filled, 14 Cancelled, zero Rejected**; both accounts flat and native Positions grid empty. Counts include both independent recoveries.
- Five new TD mappings closed; no open mappings and both native command folders empty. S05 proves mapping closure alone is not proof of native flatness.
- Rule OFF; original **Fixed 1 / Copy TP ON / OCO ON**, account/symbol filters and other rule fields restored. Original guard settings restored and compared with the private preflight snapshot.
- Guard entry count **24 → 29**, preserved. Restoring the original $40 target caused a **profit guard trip while already flat**, because synthetic test P&L exceeded it. The halt was left latched. This is not a pass of the exposed profit-guard or restart/reset tests.
- Native Sim102 caps restored to **1/1**. Basic Entry restored to **Sim101 / ATM None / DAY / quantity 1**. All five strategies disabled; synthetic helper stopped; External Data Feed disconnected; no broker connection active.

## Evidence and limitations

The [522 sanitized event excerpts](evidence/scale-out-4.68.0-excerpts.txt) preserve source filenames, 1-based line numbers, timestamps, quantities, prices and states. IDs are consistently replaced. Selected webhook trade fields are whitelisted to show exit quantities; raw payloads, account metadata, credentials, balances, local paths and unrelated records are excluded. Raw logs and an integrity-checked database snapshot remain private.

Private snapshot provenance (not vendor release verification):

- `log.20261210.00003.txt`: `a05109297ad4f645b0cb93b540e7a014e7a49e169cd244ccfbf2e31fca2f18bc`
- `trade_dispensary.log`: `6df4d8ea91a1b9f8dcdfadb95580724598dd45c0a8e00a3377438454a2b9eb50`

These results verify only these supervised simulation sequences. They do not establish real data quality, broker-held protection, prop-firm permissions, fill economics, failure frequency or readiness for multiple paid accounts. Each failing variant has been observed once so far. This report and the sanitized evidence are provided for vendor review; no vendor source code was available to confirm the internal cause.
