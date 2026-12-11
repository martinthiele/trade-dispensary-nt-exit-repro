# TD 4.68.0 / Add-On 8.6: pre-reboot test

> Follow-up: the [post-PC-reboot repeat](RETEST-4.68.0-POST-REBOOT.md) is now complete: another 12/12 cases passed, including both shorts. The text below preserves the pre-reboot observations.

Tested December 10, 2026, **20:30–20:47 America/New_York**. Two complete rounds passed all twelve entry/protection/close cases: ten longs and two shorts. Initial short protection and both later price edits now copied correctly. Every destination close filled on its first attempt under unchanged native 1/1 caps; no native rejection or automatic recovery occurred. **Premature mapping closure and pipeline success remain observable. The post-PC-reboot repeat is pending.**

## Setup and reproduction

Official TD **4.68.0**, Add-On **8.6**, NinjaTrader **8.1.9.2**. Runtime versions were confirmed in startup logs and TD's connected Add-On display; installed executable/DLL hashes matched the extracted vendor package. Only NinjaTrader's **Simulated Data Feed** was connected. Native Basic Entry **Sim101 → TD → Sim102**, one **MNQ DEC26**, all five strategies disabled, Sim102 maximum order/position quantities **1/1**. No broker, funded or live destination was used. No vendor code was patched.

1. Start both apps, verify versions, both sim accounts flat, no active native orders and no enabled strategies. Connect only Simulated Data Feed.
2. Use the existing Sim101-to-Sim102 rule: fixed quantity one, OCO enabled, fallback 10-point stop / 15-point target. Preserve native Sim102 caps at 1/1.
3. Each round: four long cases with source ATM 40/60 ticks, then one long and one short with source ATM 48/80 ticks. Use one contract, source GTC, stop-market and target-limit legs. No trailing, breakeven, reversal or chase features.
4. Source entries: Buy Bid / Sell Ask limits. Cancel unfilled attempts without market-entry fallback. TD destination entries are market orders. Check actual native destination legs and prices, allowing the initial fallback-to-source synchronization to finish.
5. On each 48/80 case, move the source stop four ticks tighter, verify the destination stop and unchanged target; then move the source target eight ticks farther and verify both destination prices. These are **sequential** native edits, not a simultaneous atomic edit. Verify the same two destination protection IDs remain.
6. Use native Sim101 Basic Entry Close. Verify the first destination close result, native flat status, all legs terminal, and TD log/status timing separately. Turn copying off between completed cases. Repeat all six cases for round two.
7. Finish both accounts flat, copy rule off, feed disconnected, strategies disabled, source ATM None / DAY, and restore the original daily entry cap without resetting history.

Two isolated source ATM templates (`TD_SIM_TEST_1_MNQ_40_60` and `TD_SIM_TEST_1_MNQ_48_80`) were added because the Custom dialog did not accept field edits through the desktop tools. Existing user templates were unchanged. The fixtures remain available for the reboot repeat.

The configured 18:00 New York session reset naturally moved the entry counter from the previous session's 24 to zero before testing. Only the sim daily entry cap was temporarily raised from 2 to 12. Loss/profit limits remained 60/40, max open one, flatten/stop action and profit rearm off. No manual account/history/counter reset occurred.

## Results

| Check | Round 1 | Round 2 |
|---|---|---|
| Four baseline long entries, protection and closes | 4/4 pass | 4/4 pass |
| Distinct long initial protection, stop edit, target edit | All pass | All pass |
| Distinct short initial protection, stop edit, target edit | All pass | All pass |
| All six copied closes | First attempt | First attempt |
| Rejections / duplicate protective legs | 0 / 0 | 0 / 0 |
| Final positions | Both flat | Both flat |

Destination protection initially used the configured fallback; on each distinct case the same legs synchronized to the source prices within two seconds, before manual changes. Source short protection still appeared as `Buy to cover` and destination protection as `Buy`; matching and updates now succeeded despite that label difference.

| Case | Initial SL / TP, both accounts | After separate edits, both accounts | Match |
|---|---|---|---|
| R1 long | 26569.25 / 26601.25 | 26570.25 / 26603.25 | Pass |
| R1 short | 26595.25 / 26563.25 | 26594.25 / 26561.25 | Pass |
| R2 long | 26572.00 / 26604.00 | 26573.00 / 26606.00 | Pass |
| R2 short | 26598.00 / 26566.00 | 26597.00 / 26564.00 | Pass |

| Case | Source entry fill | Source exit fill | Destination exit fill | Fill-to-fill exit delay |
|---|---|---|---|---|
| R1 baseline 1 | 20:30:23.251 | 20:30:55.328 | 20:30:55.604 | 276ms |
| R1 baseline 2 | 20:31:26.357 | 20:31:42.387 | 20:31:42.654 | 267ms |
| R1 baseline 3 | 20:32:21.440 | 20:32:31.187 | 20:32:31.436 | 249ms |
| R1 baseline 4 | 20:33:00.849 | 20:33:13.172 | 20:33:13.432 | 260ms |
| R1 distinct long | 20:34:41.938 | 20:35:58.477 | 20:35:58.726 | 249ms |
| R1 distinct short | 20:36:29.570 | 20:37:41.907 | 20:37:42.185 | 278ms |
| R2 baseline 1 | 20:38:38.319 | 20:38:47.620 | 20:38:47.876 | 256ms |
| R2 baseline 2 | 20:39:41.974 | 20:39:52.228 | 20:39:52.484 | 256ms |
| R2 baseline 3 | 20:40:31.972 | 20:40:35.869 | 20:40:36.127 | 258ms |
| R2 baseline 4 | 20:41:14.959 | 20:41:28.601 | 20:41:28.853 | 252ms |
| R2 distinct long | 20:42:18.600 | 20:45:54.280 | 20:45:54.560 | 280ms |
| R2 distinct short | 20:46:28.579 | 20:47:44.034 | 20:47:44.313 | 279ms |

Exactly two additional source limits remained unfilled and were cancelled; they are excluded from the twelve completed cases. In R2 baseline 3, a working limit filled just before Close was issued intending to cancel it. Logs confirm both brackets were established before that close; its initial protection was verified retrospectively from the native events. It is counted as a completed entry/exit, not an unfilled cancellation.

## Reporting issue still present

R1 short: source exit filled **20:37:41.907**. TD logged mapping closure at **.920** and pipeline `1/1 succeeded` at **.922**. Destination protection finished cancelling at **20:37:42.041**, the first copied close was submitted at **.068**, filled and became flat at **.185**, and TD received the flat acknowledgment at **.222**.

R2 short: source exit filled **20:47:44.034**. TD logged mapping closure at **.048** and pipeline success at **.049**. Destination legs cancelled at **.188–.189**, first close submitted at **.198**, filled/flat at **.313**, and flat acknowledgment arrived at **.350**.

Thus the trading results improved, but the early mapping/pipeline reporting is not fixed. The final database exit comments still say `Close sent to the NinjaTrader Add-On`; that text alone is not proof of a native fill. Recovery-specific UI wording was **not exercised**, because no rejection or recovery happened in this run. Do not mark that behavior verified from these clean exits.

## Cleanup, evidence and next run

All **98 native orders** were terminal: **48 Filled, 50 Cancelled, zero Rejected**. All twelve new TD mappings were closed, twelve entries and twelve exits recorded filled, and no modify-error rows appeared. Both native command folders were empty. Both accounts are flat, copying **OFF**, feed **disconnected**, all strategies disabled, source **Sim101 / ATM None / DAY**. Entry cap restored to **2**, actual session count **12** preserved (session date December 11 under the 18:00 reset). Other guard settings match preflight. TD and NinjaTrader remain installed and running for the user's reboot.

[Sanitized log excerpts](evidence/retest-4.68.0-excerpts.txt) contain **743 selected events** with original filenames/line numbers and consistently replaced identifiers. Raw logs, database snapshots, account details and binaries remain private. The copied SQLite snapshot passed its integrity check. Database times are UTC; log and table times here are New York local.

After the user's PC reboot, verify loaded versions and sim isolation again, then repeat the same two rounds. Preserve this run as the comparison baseline. Triggered stop/target exits, partial exits, multiple contracts/accounts, reconnects, failure recovery and live behavior are outside this completed matrix. These results do not establish readiness to scale.

Private snapshot SHA-256 provenance:

- `log.20261210.00002.txt`: `42b8d2842ec757a04c79b672800ed7879955384621c710e4dc6e463aefa470ff`
- `trade_dispensary.log`: `1359bac0f5801c4a35ed967a42c472f6a8f215d3b9fea70a8b7b4e1ab9784a09`
