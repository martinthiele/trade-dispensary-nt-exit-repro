# Retest: TD 4.64.2 / NinjaTrader Add-On 8.2

**The reported exit problem is not resolved in this configuration.** Four additional Sim101 -> Sim102 runs were completed on 2026-12-08. Entries and initial brackets worked in all four. Every first copied close was rejected; one automatic retry filled and three retries were rejected. Those three residual positions were closed independently through native Basic Entry.

The Add-On now reports rejected closes as errors. TD also logs the residual exposure and attempts one retry. However, TD's Orders page still showed **EXIT / OK**, with **Close sent to the NinjaTrader Add-On** and no failure reason, for all four exits, including the three that remained open. The mappings were marked closed before the final outcome.

## Build and setup verification

- Trade Dispensary **4.64.2**, verified in the application UI and startup log.
- Add-On **8.2**, verified by the destination connection indicator, runtime heartbeat and source event version.
- NinjaTrader **8.1.9.2**; Sim101 source, Sim102 destination; **one MNQ DEC26** per run.
- Native Sim102 maximum order size **1** and maximum position size **1**, checked in its account dialog and never increased.
- Same manual Buy Bid limit -> source ATM -> native Sim101 Close workflow as [the original reproduction](REPRODUCTION.md). No market fallback for the source limit.
- Only the Simulated Data Feed was connected, with its Trend control centered. No provider, funded or real account was used.
- Source ATM: 40-tick stop / 60-tick target, quantity 1, GTC, no automatic breakeven or trailing. Destination brackets were accepted/working with a shared OCO identifier before each source close.
- Only the intended fixed-1 copy rule was enabled during each run. Unrelated strategies remained disabled. Copying was disabled after each test, before any independent cleanup.
- Guard: $60 loss, $40 profit, max one open position, flatten and halt on breach, no profit re-arm. The daily entry allowance was temporarily changed from 2 to 4, then restored to 2 with the count of four retained. No account/history reset was performed. The guard session resets at 6 pm New York; these tests were in the new session, after the earlier afternoon reproduction.

The vendor download's published SHA-256 matched the downloaded release archive. The standard NT importer failed twice on temporary import-folder access/cleanup and closed NT. With NT closed and the original files backed up, only the existing vendor DLL was replaced from the verified archive. The adapter `.cs` file was byte-identical, and the existing assembly identity and project reference were unchanged. NT was restarted and runtime 8.2 was verified before testing. No vendor code or permissions were modified.

Installed Add-On DLL SHA-256:
`46ea1e0d56faca815f9f211e9978b603998fd83bdeff90b153f2b4851cf3bf9f`

## Results

All times below are **2026-12-08, America/New_York (UTC-05:00)**. Prices are synthetic test prices, not trading instructions.

| Run | Sim101 entry fill | Sim102 entry fill | Source close fill | First copied close | Automatic retry | Final destination exit |
|---|---|---|---|---|---|---|
| 1 | 23:33:17.173 @ 26580.00 | 23:33:17.415 @ 26580.25 | 23:34:33.626 @ 26580.75 | Rejected | Rejected | Native cleanup 23:35:57.002 @ 26582.00 |
| 2 | 23:36:37.201 @ 26582.00 | 23:36:37.406 @ 26582.00 | 23:37:41.857 @ 26582.00 | Rejected | Rejected | Native cleanup 23:39:00.059 @ 26582.00 |
| 3 | 23:39:20.028 @ 26581.50 | 23:39:20.231 @ 26581.50 | 23:39:51.032 @ 26581.25 | Rejected | Filled | Retry 23:39:51.288 @ 26581.25; no manual cleanup |
| 4 | 23:41:13.182 @ 26581.75 | 23:41:13.378 @ 26581.75 | 23:41:46.420 @ 26577.50 | Rejected | Rejected | Native cleanup 23:42:58.403 @ 26578.50 |

All seven rejected `TD close` orders reported **Exceeds account's maximum position quantity.** Runs 1, 2 and 4 left Sim102 long 1 with its brackets cancelled. Native Close succeeded each time without changing the native limits. Run 3 ended flat through TD's retry, confirmed in the native Positions grid.

## Cancellation and reporting chronology

| Run | TD mapping marked closed | First close rejected | Retry terminal event | Both destination brackets cancelled | Background outcome |
|---|---|---|---|---|---|
| 1 | 23:34:33.649 | 23:34:33.661 | Rejected 23:34:33.752 | 23:34:33.761 / .762 | NOT CLOSED at 23:34:38.271 |
| 2 | 23:37:41.875 | 23:37:41.876 | Rejected 23:37:41.981 | 23:37:41.995 | NOT CLOSED at 23:37:46.496 |
| 3 | 23:39:51.055 | 23:39:51.054 | Filled 23:39:51.288 | 23:39:51.169 | Retry worked / flat at 23:39:51.361 |
| 4 | 23:41:46.431 | 23:41:46.430 | Rejected 23:41:46.534 | 23:41:46.556 | NOT CLOSED at 23:41:51.053 |

The failed retries reached rejection before the destination brackets reached Cancelled. The successful retry filled after those cancellation acknowledgements. These are observed event timings, not proof of the internal cause or a prescription for a fixed delay.

In all four runs, the foreground pipeline recorded success and retired the mapping before the background result. The UI continued showing EXIT OK when inspected after the background outcome. The Add-On's improved error acknowledgement and TD's explicit residual-position log therefore have not yet corrected the visible order status or unresolved-exposure tracking in this tested path.

## Remaining checks

The early `MODIFY SKIP: no open position mapping found` message appeared on all four entries. Source distances still matched the 10/15-point fallback, so this test does **not** establish whether a later update reliably propagated source levels. A separate distinct-level check remains necessary.

Short entries, stop/target-triggered exits, partial exits, breakeven moves, larger quantities, disconnects and real-market execution were not tested. Four runs on one installation do not establish a product-wide failure rate. These results do not support enabling unattended or funded copying.

For review, the remaining acceptance requirements are: wait for the actual relevant cancellation/close outcome; reconcile remaining exposure; reflect rejection or uncertainty in the Orders UI; retain unresolved exposure tracking and stop new risk after a failed exit. See [the verification checklist](VERIFICATION.md).

## Cleanup

- Both native accounts were flat after the last independent cleanup; the Positions grid was empty.
- All **39** orders from this retest session had terminal latest states: **16 Filled, 16 Cancelled, 7 Rejected**.
- No pending files remained in incoming OIF or the command queue. The `results` subdirectory is retained response history, not a pending command.
- Copy rule OFF. Guard restored to 2 entries/day; counter retained at 4. Loss/profit/max-position settings remained 60/40/1.
- Simulated Data Feed disconnected. NT was left disconnected, matching its state at the start of this retest turn.
- No live or funded orders were placed.

Evidence: [sanitized retest excerpts](evidence/retest-4.64.2-excerpts.txt), with original filenames and line numbers. The [original four-run results](RESULTS.md) remain separate and unchanged.
