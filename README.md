# NinjaTrader copied exit rejected but reported flat

A simulation-only reproduction report for Trade Dispensary support.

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

## What needs review

1. **Rejected copied close:** NinjaTrader reported `Exceeds account's maximum position quantity.` A native Basic Entry Close on Sim102 later succeeded under unchanged native limits.
2. **Incorrect success reporting and bookkeeping:** The Add-On claimed flat and TD closed its mapping without a successful destination exit. This is independently wrong even if the order rejection itself is valid native risk enforcement.
3. **Related early MODIFY race:** A source bracket update was skipped before the entry mapping was saved, in all four runs. Matching fallback distances concealed any price-level impact; a distinct-level test has not been run.

The copied close was rejected while destination bracket cancellation was still pending in all four runs. That is a consistent timing observation, **not a proven root cause**. No vendor source inspection or binary patch was performed.

## Review package

- [Reproduction setup and steps](REPRODUCTION.md)
- [Four-run results and event chronology](RESULTS.md)
- [Sanitized log excerpts](evidence/sanitized-excerpts.txt)
- [Evidence provenance and redaction](evidence/README.md)
- [Suggested corrected-build verification](VERIFICATION.md)
- [Draft note to support](VENDOR-NOTE.md)

This is a manual reproduction package, not a standalone executable test or a replacement copier. It contains no vendor binaries, credentials, raw log files, strategy code, or live account details. No external trading strategy is needed to reproduce the tested path.

## Final state

Each leftover Sim102 position was independently flattened. After the four tests, all 36 test orders were terminal: 16 Filled, 16 Cancelled and 4 Rejected. Both accounts were flat, incoming OIF and pending command folders had no pending files, and the copy rule was OFF.

The temporary daily-entry allowance was restored from 4 to 2 without resetting the counter. The original data connection was restored after the synthetic tests. No real or funded account was traded. The installed software remains unchanged; this report does not claim a fix.
