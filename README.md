# NinjaTrader copy-trade regression reports

A simulation-only reproduction report for Trade Dispensary support.

**Latest — December 11, 08:15–08:26 ET, TD 4.70.0 / Add-On 8.7:** all **10/10 five-MNQ trade sequences passed**, including Fixed 5 and ×1 sizing, long/short TP2 and breakeven-stop exits, plus repeated short BE cases. Both accounts followed **5 → 2 → 0** with correct stop resizing and BE moves; no reversals, duplicate exits or rejections. **Full-exit reporting passed all ten checks. Partial exits still reported `1/1 confirmed` 66–101 ms before the native destination fill in all ten cases.** Both sims finished flat, copying OFF, original limits restored and test feed disconnected. [Results and reproduction steps](SCALE-OUT-4.70.0.md) · [Sanitized logs](evidence/scale-out-4.70.0-excerpts.txt) · [Per-case timing](evidence/scale-out-4.70.0-timing.csv). These supervised sim results do not establish readiness for unattended or paid-account copying.

**Earlier — December 10, 22:26–22:31 ET, TD 4.68.0 / Add-On 8.6:** five additional 5-MNQ scale-out sequences produced **three passes and two failures**. Fixed sizing closed all five at TP1 instead of three. With ×1 sizing, long/short TP2 paths and long BE-stop passed, but the short BE-stop and copied close both filled, opening an unintended long two-contract destination position. The Add-On then falsely reported flat. Independently recovered; both accounts flat, copying OFF, original settings restored, feed disconnected. Remaining exposure tests blocked. [Detailed findings and reproduction](SCALE-OUT-4.68.0.md) · [Sanitized logs](evidence/scale-out-4.68.0-excerpts.txt). Each failing variant has been observed once so far; no failure rate or confirmed internal cause is claimed.

**Earlier — TD 4.68.0 / Add-On 8.6, December 10:** two rounds before the PC reboot and two after it passed **24/24 entry/protection/manual-close cases, including four shorts**, with zero native rejections. Initial protection and later stop/target edits copied correctly; all manual closes filled first try. **Premature mapping closure and pipeline success remained observable; triggered-stop races were outside that matrix.** [Post-reboot results and reproduction](RETEST-4.68.0-POST-REBOOT.md) · [Pre-reboot comparison](RETEST-4.68.0.md) · [Post-reboot sanitized logs](evidence/retest-4.68.0-post-reboot-excerpts.txt).

**Earlier 4.66.0 post-PC-reboot repeat, December 10, 09:33–09:55 ET:** two additional rounds reproduced the same result. Ten long cases passed; both shorts failed initial/later protection copying and rejected their first copied close, then recovered automatically. Premature success/mapping retirement persisted. All 102 native orders terminal, both sim accounts flat, copying OFF, feed disconnected, original entry cap restored. Across all four 4.66.0 / 8.5 rounds: 20 clean long closes; four short first-close and protection failures. [Post-reboot results](RETEST-4.66.0-POST-REBOOT.md) · [Sanitized logs](evidence/retest-4.66.0-post-reboot-excerpts.txt).

**Earlier December 10 — TD 4.66.0 / Add-On 8.5:** two complete rounds including shorts are finished. All ten long closes passed first try; distinct long initial protection and later edits passed twice. Extra protective orders disappeared. Both shorts still retained fallback stop/target prices, failed later edits, and rejected the first copied close. Automatic recovery flattened both; premature success/mapping retirement remains observable. Both accounts flat, copying OFF. [Full results and short reproduction steps](RETEST-4.66.0.md) · [Sanitized logs](evidence/retest-4.66.0-excerpts.txt).

**Second complete repeat, December 9:** the same result recurred. Across both 4.65.2 / 8.4 rounds, 10/10 copied closes filled first try, while all 10 entries produced rejected extra protection legs and both distinct-level initial-copy checks failed. [Repeat details](RETEST-4.65.2.md#second-complete-repeat-december-9-at-1416-1423-et).

**Previous retest, 2026-12-09:** TD **4.65.2** / Add-On **8.4** completed four baseline copied closes plus a fifth diagnostic close without retries or manual cleanup. Initial stop/target copying still produced two rejected extra legs per entry; a distinct-level test confirmed stale fallback prices until a later edit. Later stop and target edits copied correctly. Both accounts flat, copying OFF. [Read the latest results](RETEST-4.65.2.md). Failed-close reporting/recovery was not exercised in this successful-close retest.

**Updated-build retest, 2026-12-08:** TD **4.64.2** and Add-On **8.2** were verified and tested in four further sim runs. Every first copied close was rejected; one retry filled and three required independent cleanup. The Add-On now returns errors, but TD still showed EXIT OK and retired the mappings. Both accounts were left flat, copying OFF. [Read the updated-build results](RETEST-4.64.2.md).

**Observed on 2026-12-08:** Trade Dispensary copied a one-contract MNQ entry from Sim101 to Sim102. When Sim101 was closed, the Sim102 `TD close` order was rejected. Its brackets were cancelled, leaving the destination long one contract. The Add-On nevertheless replied `OK|Closed ... now flat`, and TD's Orders page showed `EXIT OK`.

**Reproduced in all three requested repeat tests, as well as the original test: four observed failures on one installation.** The original used delayed provider data; the three repeats used NinjaTrader's built-in Simulated Data Feed. This is evidence for these configurations, not a claim that all users or all exits are affected.

| Component | Version / setting |
|---|---|
| Trade Dispensary | 4.64.1 |
| TD NinjaTrader Add-On | 8.1 |
| NinjaTrader | 8.1.9.2 |
| Route | Sim101 -> local TD -> Sim102 |
| Instrument and quantity | MNQ DEC26 / MNQ 12-26, one contract |
| Native Sim102 limits | Maximum order size 1; maximum position size 1 |
| Source action | Manual Buy Bid limit with ATM; then native Basic Entry Close |
| Account type | Local simulation only |

## Original findings (4.64.1)

1. **Rejected copied close:** NinjaTrader reported `Exceeds account's maximum position quantity.` A native Basic Entry Close on Sim102 later succeeded under unchanged native limits.
2. **Incorrect success reporting and bookkeeping:** The Add-On claimed flat and TD closed its mapping without a successful destination exit. This is independently wrong even if the order rejection itself is valid native risk enforcement.
3. **Related early MODIFY race:** A source bracket update was skipped before the entry mapping was saved, in all four runs. Matching fallback distances concealed any price-level impact; a distinct-level test has not been run.

The copied close was rejected while destination bracket cancellation was still pending in all four runs. That is a consistent timing observation, **not a proven root cause**. No vendor source inspection or binary patch was performed.

## Review package

- [4.70.0 / 8.7: ten execution passes and remaining partial-exit reporting issue](SCALE-OUT-4.70.0.md)
- [Five-MNQ scale-out and short stop/close race](SCALE-OUT-4.68.0.md)
- [Reproduction setup and steps](REPRODUCTION.md)
- [Four-run results and event chronology](RESULTS.md)
- [4.68.0 / 8.6 post-PC-reboot repeat](RETEST-4.68.0-POST-REBOOT.md)
- [4.68.0 / 8.6 pre-reboot comparison](RETEST-4.68.0.md)
- [4.64.2 / 8.2 retest results](RETEST-4.64.2.md)
- [4.65.2 / 8.4 retest results and remaining protection issue](RETEST-4.65.2.md)
- [4.66.0 / 8.5 post-PC-reboot repeat](RETEST-4.66.0-POST-REBOOT.md)
- [4.66.0 / 8.5 two-round retest including short failures](RETEST-4.66.0.md)
- [Sanitized log excerpts](evidence/sanitized-excerpts.txt)
- [Evidence provenance and redaction](evidence/README.md)
- [Suggested corrected-build verification](VERIFICATION.md)
- [Draft note to support](VENDOR-NOTE.md)

This is a manual reproduction package, not a standalone executable test or a replacement copier. It contains no vendor binaries, credentials, raw log files, strategy code, or live account details. No external trading strategy is needed to reproduce the tested path.

## Original test final state

Each leftover Sim102 position was independently flattened. After the four tests, all 36 test orders were terminal: 16 Filled, 16 Cancelled and 4 Rejected. Both accounts were flat, incoming OIF and pending command folders had no pending files, and the copy rule was OFF.

The temporary daily-entry allowance was restored from 4 to 2 without resetting the counter. The original data connection was restored after the original synthetic tests. No real or funded account was traded. The original report involved no software changes; the later vendor update and its failed acceptance test are documented separately in [the retest](RETEST-4.64.2.md).
