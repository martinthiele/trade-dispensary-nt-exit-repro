# TD 4.68.0 / Add-On 8.6: post-PC-reboot repeat

Tested December 10, 2026, **21:26–21:41 America/New_York**, after a PC reboot at **20:57:33**. Both new rounds passed all twelve entry/protection/close cases: ten longs and two shorts. Initial stop/target copying and later edits passed, and every destination close filled on its first attempt. There were **zero native rejections**. **Premature mapping closure and pipeline success remain observable.**

Together with the [pre-reboot run](RETEST-4.68.0.md), this is **24/24 completed trade cases across four rounds, including four shorts**, with no rejected orders. This result applies to the tested simulation configuration; it does not verify failure recovery or readiness to scale.

## Reboot and reproduction

The PC boot time was verified from Windows. NinjaTrader **8.1.9.2** was signed in. TD was not running after the reboot, so the installed application was started at **21:21:27**. Runtime logs and the connected Add-On display confirmed TD **4.68.0** and Add-On **8.6**. Installed hashes matched the pre-reboot vendor installation. No vendor code was patched.

Repeat the [same seven-step procedure and fixtures](RETEST-4.68.0.md#setup-and-reproduction): native Basic Entry **Sim101 → TD → Sim102**, one **MNQ DEC26**, only **Simulated Data Feed**, all five strategies disabled, native destination caps **1/1**. Source Buy Bid / Sell Ask limit entries, GTC, ATM stop-market and target-limit legs; copied destination market entry. No real or funded account was connected or traded.

Each round contained four long 40/60-tick baseline cases, one long 48/80-tick case and one short 48/80-tick case. TD fallback remained 10-point stop / 15-point target. For each distinct case, verify initial source prices on the destination, then move the source stop four ticks tighter and verify it; move the target eight ticks farther and verify it separately. Finally close Sim101 through native Basic Entry and verify destination fill/flat from NinjaTrader logs. These are sequential edits, not a simultaneous atomic edit.

The daily entry count was **12** from the pre-reboot test. Temporarily changing the sim daily entry cap from **2 to 24** permitted twelve more entries without resetting history. Daily loss/profit limits remained **60/40**, max open one, flatten action, profit rearm off. Copying was turned off between completed cases. One additional source long limit remained unfilled and was cancelled before R2 distinct long; it is excluded from the twelve completed cases. There was no market-entry fallback for that source limit.

## Results

| Check | Round 1 | Round 2 |
|---|---|---|
| Four baseline long entries, protection and closes | 4/4 pass | 4/4 pass |
| Distinct long initial protection, stop edit, target edit | All pass | All pass |
| Distinct short initial protection, stop edit, target edit | All pass | All pass |
| All six copied closes | First attempt | First attempt |
| Rejections / duplicate protective legs | 0 / 0 | 0 / 0 |
| Final positions | Both flat | Both flat |

The destination initially used fallback protection; the same two protective orders synchronized to the source's exact prices within two seconds, before manual changes. All eight subsequent individual price changes across the four distinct cases copied correctly. Each case retained exactly two destination protection IDs, quantity one. No close retry, rejection recovery or independent destination flatten was needed.

| Case | Initial SL / TP, both accounts | After separate edits, both accounts | Match |
|---|---|---|---|
| R1 distinct long | 26567.50 / 26599.50 | 26568.50 / 26601.50 | Pass |
| R1 distinct short | 26589.50 / 26557.50 | 26588.50 / 26555.50 | Pass |
| R2 distinct long | 26564.75 / 26596.75 | 26565.75 / 26598.75 | Pass |
| R2 distinct short | 26587.75 / 26555.75 | 26586.75 / 26553.75 | Pass |

| Case | Source entry fill | Source exit fill | Destination exit fill | Fill-to-fill exit delay |
|---|---|---|---|---|
| R1 baseline 1 | 21:26:14.660 | 21:26:34.725 | 21:26:35.003 | 278ms |
| R1 baseline 2 | 21:27:15.776 | 21:27:27.566 | 21:27:27.830 | 264ms |
| R1 baseline 3 | 21:28:05.780 | 21:28:17.579 | 21:28:17.845 | 266ms |
| R1 baseline 4 | 21:28:47.724 | 21:28:58.571 | 21:28:58.830 | 259ms |
| R1 distinct long | 21:30:01.110 | 21:31:18.904 | 21:31:19.169 | 265ms |
| R1 distinct short | 21:32:24.505 | 21:33:37.458 | 21:33:37.736 | 278ms |
| R2 baseline 1 | 21:34:45.462 | 21:34:59.218 | 21:34:59.476 | 258ms |
| R2 baseline 2 | 21:35:34.409 | 21:35:47.581 | 21:35:47.833 | 252ms |
| R2 baseline 3 | 21:36:17.862 | 21:36:33.988 | 21:36:34.251 | 263ms |
| R2 baseline 4 | 21:37:04.856 | 21:37:14.315 | 21:37:14.577 | 262ms |
| R2 distinct long | 21:38:44.926 | 21:40:09.798 | 21:40:10.061 | 263ms |
| R2 distinct short | 21:40:44.072 | 21:41:55.988 | 21:41:56.249 | 261ms |

## Reporting issue still present

R1 short: source exit filled **21:33:37.458**. TD logged mapping closure at **.469** and pipeline `1/1 succeeded` at **.470**. The native destination close filled at **.736**, native flat followed at **.737**, and TD received the flat acknowledgment at **.770**.

R2 short: source exit filled **21:41:55.988**. TD logged mapping closure at **21:41:56.000** and pipeline success at **.001**. The native destination close filled at **.249**, native flat followed at **.250**, and TD received the flat acknowledgment at **.301**.

The exits ultimately succeeded, but those early mapping/pipeline messages still precede confirmed execution. They should not be used as proof that the destination is already flat. Recovery-specific wording and behavior were **not exercised** because no rejection or recovery occurred in this run.

## Final state and evidence

All **97 native orders** were terminal: **48 Filled, 49 Cancelled, zero Rejected**. The one extra cancelled unfilled source limit accounts for the difference from the pre-reboot run's 98 orders and two unfilled limits. All twelve new TD mappings were closed, twelve entries and twelve exits were recorded filled, no modify-error rows appeared, and both native command folders were empty.

Native logs confirm Sim101 flat at **21:41:55.989** and Sim102 flat at **21:41:56.250**. Final UI checks confirmed an empty Positions grid, all five strategies disabled, copying **OFF**, Simulated Data Feed **disconnected**, and source **Sim101 / ATM None / DAY / quantity 1**. Original daily entry cap **2** was restored while preserving the actual count **24**, session date December 11 under the configured 18:00 New York reset. Other guard settings match preflight. No account, history or counter reset was performed.

[Sanitized log excerpts](evidence/retest-4.68.0-post-reboot-excerpts.txt) contain **739 selected events**, original filenames/line numbers and consistently replaced identifiers. Raw logs, account details and database snapshots remain private. The copied SQLite snapshot passed its integrity check. Database times are UTC; log and report times are New York local. The evidence snapshot was collected after copying was disabled and the cap restored, before final feed disconnection; the latter was verified separately in the native UI.

Triggered stop/target fills, partial exits, multiple contracts/accounts, reconnects, failure recovery and live behavior remain outside this matrix. The test demonstrates that the previously failing short protection and first-close scenarios passed both before and after this PC reboot.

Private snapshot SHA-256 provenance:

- `log.20261210.00003.txt`: `030a2a44fb27d6c9e6838a52208779cc7cf0aeb8fa4bc581ff3fe569cd483868`
- `trade_dispensary.log`: `234b56782786a767986d10e5b200b8cb375411f2f412b060d599bb4310c3fde8`

Installed application SHA-256:

- TD executable: `9bb874d87f4da301cbb6a9fdea8f8d043ccd1b805297766af2610ceeecc4bb13`
- Add-On DLL: `57956c2136691f795f6a067dcaae903c6713f1e84eba7b673c24ef65bb0b1770`
