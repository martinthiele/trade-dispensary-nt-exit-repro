# TD 4.66.0 / Add-On 8.5: post-PC-reboot repeat

Tested December 10, 2026, **09:33–09:55 America/New_York**. Two more complete rounds reproduced the earlier result: **all ten long closes passed first try; both shorts failed initial and later stop/target copying and rejected their first copied close. Automatic recovery flattened both shorts. The reboot did not resolve these failures. Acceptance for scaling remains unmet.**

This is an additional run; the [earlier two rounds](RETEST-4.66.0.md) remain unchanged. Across all four rounds on 4.66.0 / 8.5, there are now **20 clean long closes and four shorts with initial/later protection failures and a rejected first close**, each eventually recovered automatically.

## Setup and scope

Same TD **4.66.0**, Add-On **8.5**, NinjaTrader **8.1.9.2** installation. TD restarted after the PC reboot; its startup log confirmed 4.66.0 and the destination UI showed **Add-On 8.5 connected**. The TD executable and installed Add-On DLL hashes matched the earlier verified installation before and after this run. No vendor binary or source changes were made.

Only NinjaTrader's **Simulated Data Feed** was connected. Native Basic Entry **Sim101 → TD → Sim102**, one **MNQ DEC26** contract, all five automated strategies disabled. Sim102's native maximum order and position sizes remained **1/1**. No paid, broker or live destination was used.

Each round contained four baseline longs with **40/60-tick** source ATM protection, then one long and one short with **48/80-tick** source protection. TD's fallback stayed at **10/15 points**, fixed quantity one. On each distinct-level case, the stop moved four ticks tighter and the target eight ticks farther, separately, with native destination verification after each change. Source entries used Buy Bid / Sell Ask limits; **three unfilled attempts were cancelled** and excluded from the twelve completed cases. No source market-entry fallback was used. TD copied entries were market orders. Every source exit used native Basic Entry Close.

The daily entry allowance was temporarily raised from 2 to 24 to preserve the earlier session count of 12 while permitting these twelve cases. The daily loss/profit limits stayed 60/40, maximum one open position, flatten/stop action, profit rearm off. No account, trade history or counter reset occurred. Copying was disabled between completed cases. Round-two preparation was interrupted by physical Escape before an entry; on resume, native logs showed no additional orders, both accounts were flat, and the rule was turned off for setup checks before continuing.

## Results

| Check | Round 1 | Round 2 |
|---|---|---|
| Four baseline long entries, protection and closes | 4/4 pass | 4/4 pass |
| Distinct long initial source prices copied | Pass | Pass |
| Distinct long separate stop/target edits | Both pass | Both pass |
| Distinct long copied close | First try | First try |
| Distinct short initial source prices copied | **Fail: fallback retained** | **Fail: fallback retained** |
| Distinct short separate stop/target edits | **Both fail** | **Both fail** |
| Distinct short first copied close | **Rejected** | **Rejected** |
| Short automatic recovery | Native flatten also rejected; TD retry filled | Native flatten filled |
| Final accounts/orders | Flat; all terminal | Flat; all terminal |

There were **no duplicate protective orders or protective-order rejections**. Each destination trade retained exactly two original protective order IDs. All three native rejections were short close attempts. TD recorded six MOD FAIL rows: the initial update and two later edits for each short.

### Exact protection levels

SL / TP below are native prices. Initial levels were checked before manual edits; later levels were checked after the two separate source changes.

| Case | Source initial | Destination initial | Source after edits | Destination after edits |
|---|---|---|---|---|
| R1 long | 26566.00 / 26598.00 | 26566.00 / 26598.00 | 26567.00 / 26600.00 | 26567.00 / 26600.00 |
| R1 short | 26590.75 / 26558.75 | 26588.75 / 26563.75 | 26589.75 / 26556.75 | 26588.75 / 26563.75 |
| R2 long | 26561.75 / 26593.75 | 26561.75 / 26593.75 | 26562.75 / 26595.75 | 26562.75 / 26595.75 |
| R2 short | 26586.50 / 26554.50 | 26584.50 / 26559.50 | 26585.50 / 26552.50 | 26584.50 / 26559.50 |

The long updates changed the existing destination legs. Both shorts retained their original fallback prices throughout. Source short protection appeared as `Buy to cover`; destination protection appeared as `Buy`. The Add-On reported `SL NOT SET` / `TP NOT SET` after its 1500ms modifiability wait and declined to create duplicate legs. This is a price-copying failure with fallback protection still present. The action distinction and timing are diagnostic observations, not a proven cause.

### Every completed entry and exit

Times are local on December 10. Duration measures **source exit fill → destination exit fill**, not button-click latency. A recovered close is not counted as a first-attempt pass.

| Case | Source entry fill | Source exit fill | Destination exit fill | Duration | Destination close rejections |
|---|---|---|---|---|---|
| R1 baseline 1 | 09:33:24.674 | 09:33:38.592 | 09:33:38.863 | 271ms | 0 |
| R1 baseline 2 | 09:34:17.270 | 09:34:49.341 | 09:34:49.609 | 268ms | 0 |
| R1 baseline 3 | 09:35:16.918 | 09:35:36.410 | 09:35:36.691 | 281ms | 0 |
| R1 baseline 4 | 09:36:01.816 | 09:36:23.912 | 09:36:24.180 | 268ms | 0 |
| R1 distinct long | 09:37:17.839 | 09:38:20.147 | 09:38:20.413 | 266ms | 0 |
| R1 distinct short | 09:39:25.179 | 09:40:31.801 | 09:40:33.619 | 1818ms | 2 |
| R2 baseline 1 | 09:50:07.020 | 09:50:27.346 | 09:50:27.611 | 265ms | 0 |
| R2 baseline 2 | 09:50:43.352 | 09:50:56.412 | 09:50:56.664 | 252ms | 0 |
| R2 baseline 3 | 09:51:18.768 | 09:51:27.490 | 09:51:27.744 | 254ms | 0 |
| R2 baseline 4 | 09:51:43.462 | 09:51:58.697 | 09:51:58.966 | 269ms | 0 |
| R2 distinct long | 09:52:46.107 | 09:53:31.317 | 09:53:31.579 | 262ms | 0 |
| R2 distinct short | 09:54:33.615 | 09:55:22.229 | 09:55:22.482 | 253ms | 1 |

### Short close chronology and premature success

**Round 1:** source close filled at **09:40:31.801**. TD logged `MAPPING CLOSED` at **09:40:31.825** and pipeline success at **09:40:31.827**. The native destination `TD close` was rejected at **09:40:31.848**, followed by native `Close` rejection at **09:40:31.854**, both with `Exceeds account's maximum position quantity.` Destination protective cancellations completed at **09:40:31.951–.952**. At **09:40:33.489**, TD logged the Add-On's still-holding error and initiated its automatic retry. The retry filled at **09:40:33.619**; native flat followed at **09:40:33.620**, and TD acknowledged recovery at **09:40:33.695**. Total fill-to-fill recovery: **1,818ms**. No manual destination cleanup was used.

**Round 2:** source close filled at **09:55:22.229**. Native `TD close` was rejected at **09:55:22.244**. TD logged mapping closure at **09:55:22.244** and pipeline success at **09:55:22.245**. The destination protective cancellations completed at **09:55:22.350**; the Add-On's native `Close` fallback filled at **09:55:22.482**, with flat at **09:55:22.483**. TD acknowledged flat and described the refused first close at **09:55:22.497**. Total fill-to-fill recovery: **253ms**. No manual destination cleanup was used.

The final TD Orders UI still showed **EXIT OK — Close sent to the NinjaTrader Add-On** for both shorts, without reflecting the rejected attempts in the exit row. The private database retained both exits as `filled` and both mappings as closed; the timestamped log chronology above shows mapping retirement before native successful exit confirmation. Eventual flat status was real, but **premature success and mapping retirement remain observable**.

## Cleanup and evidence

Both accounts were independently verified flat and all **102 native orders** terminal: **48 Filled, 51 Cancelled, 3 Rejected**. This includes three cancelled unfilled source limits. All twelve new TD mappings were closed; both native command folders were empty. Copying is **OFF**, the simulated feed is **disconnected**, all strategies remain disabled, and Basic Entry is restored to **Sim101 / ATM None / DAY**. The entry cap is restored to **2**, preserving the session counter at **24**; all other risk-guard fields match preflight. TD and NinjaTrader remain running.

[Sanitized logs](evidence/retest-4.66.0-post-reboot-excerpts.txt) contain **742 selected lines**, with original source filenames and line numbers. [Provenance](evidence/README.md#post-pc-reboot-4660--85-repeat) records private snapshot hashes. Raw logs, database copies, binaries and unrelated account/application information remain private.

The [same short reproduction steps](RETEST-4.66.0.md#reproduce-the-remaining-short-failure) remain applicable. Next acceptance requires exact source protection on shorts, clean copied closes under unchanged native 1/1 caps, and pending/failure status until native confirmation. Triggered stop/target exits, partial exits, multiple contracts/accounts, reconnects and unrecoverable close handling still require separate tests. These controlled simulator results do not establish live-account behavior or readiness to scale.
