# TD 4.66.0 / Add-On 8.5: two rounds including shorts

Tested December 10, 2026, 06:11–06:28 America/New_York. **Long protection copying improved and all ten long closes passed first try. Both short tests still failed initial and later protection copying, and both first copied short closes were rejected. Automatic recovery eventually flattened both shorts. This build has not passed acceptance for scaling.**

## Setup and version verification

Trade Dispensary **4.66.0**, NinjaTrader Add-On **8.5**, NinjaTrader **8.1.9.2**. TD was restarted; startup logs confirmed 4.66.0. NinjaTrader was restarted after the official Add-On DLL replacement; TD's destination UI explicitly showed **Add-On 8.5 connected**. Both components were active before testing. No vendor code was patched.

Only NinjaTrader's built-in **Simulated Data Feed** was connected. Route: native Basic Entry **Sim101 → TD → Sim102**, one **MNQ DEC26** contract. All automated strategies remained disabled. No broker, funded or live account was used.

Sim102's native maximum order size and maximum position size remained **1/1**. TD retained a fixed quantity of one, 10-point stop / 15-point target fallback bracket, $60 daily loss limit, $40 daily profit target, maximum one open position, and flatten/stop action. The daily entry allowance was temporarily 12 for the twelve completed cases, then restored to 2. No account, history or counter reset was performed. Entries used Buy Bid or Sell Ask limits; two unfilled source attempts were cancelled and excluded from the twelve completed cases. Destination copied entries were TD market orders. All source exits used native Basic Entry Close.

## Results across both rounds

| Check | Round 1 | Round 2 |
|---|---|---|
| Four baseline long entries and copied closes | 4/4 clean | 4/4 clean |
| Distinct long initial source stop/target copied | Pass | Pass |
| Distinct long later stop and target edits | Both pass | Both pass |
| Distinct long copied close | First try | First try |
| Distinct short initial source stop/target copied | **Fail: fallback retained** | **Fail: fallback retained** |
| Distinct short later stop and target edits | **Both fail** | **Both fail** |
| Distinct short first copied close | **Rejected** | **Rejected** |
| Short recovery | Add-On flatten also rejected; TD retry filled | Add-On native flatten filled |
| Final accounts/orders | Flat; all terminal | Flat; all terminal |

There were **no extra protective orders and no protective-order rejections** in either round, an improvement over 4.65.2 / 8.4. Each destination trade had exactly two original protective order IDs. The three native rejections in this retest were close attempts on the two shorts.

### Initial levels and later edits

The diagnostic source ATM used **48 stop ticks / 80 target ticks** (12/20 points), deliberately different from TD's unchanged 10/15-point fallback. This makes successful copying distinguishable from a bracket merely existing.

| Case | Source initial SL / TP | Destination before manual edits | Source later SL / TP | Destination after edits |
|---|---|---|---|---|
| R1 long | 26568.00 / 26600.00 | 26568.00 / 26600.00 | 26569.00 / 26602.00 | 26569.00 / 26602.00 |
| R1 short | 26592.50 / 26560.50 | **26590.50 / 26565.50** | 26591.50 / 26558.50 | **Unchanged 26590.50 / 26565.50** |
| R2 long | 26575.75 / 26607.75 | 26575.75 / 26607.75 | 26576.75 / 26609.75 | 26576.75 / 26609.75 |
| R2 short | 26599.50 / 26567.50 | **26597.50 / 26572.50** | 26598.50 / 26565.50 | **Unchanged 26597.50 / 26572.50** |

For each diagnostic long, TD first placed its fallback legs, then moved those same order IDs to the source levels before any manual edit. Both levels matched within approximately 0.9 seconds of the source fill. Later stop and target edits were performed separately, with an independent native check after each. No duplicate legs were submitted.

For each short, the source's protective actions were `Buy to cover`, while the destination OIF legs appeared natively as `Buy`. The destination stop was above the short entry and target below it, but the requested source prices never reached those legs. Initial updates and both later edits returned `ERROR|SL NOT SET ...; TP NOT SET ...`, with wording that NinjaTrader had not made the existing legs modifiable within 1500ms and that no duplicate would be placed. TD's Orders page correctly showed **six MOD FAIL rows** across the two shorts. The fallback orders were still present; this was a price-copying failure, not an absence of all protection.

The `Buy` versus `Buy to cover` distinction and the order chronology are useful diagnostic observations. They do not establish a root cause without vendor investigation.

### Every completed entry and exit

Times below are local, on December 10. Duration measures **source exit fill → destination exit fill**, not button-click or network latency.

| Round / case | Source entry fill | Source exit fill | Destination exit fill | Duration | Destination close rejections |
|---|---|---|---|---|---|
| R1 baseline 1 | 06:11:38.540 | 06:12:05.156 | 06:12:05.435 | 279ms | 0 |
| R1 baseline 2 | 06:13:11.680 | 06:13:22.169 | 06:13:22.460 | 291ms | 0 |
| R1 baseline 3 | 06:13:44.631 | 06:13:55.655 | 06:13:56.029 | 374ms | 0 |
| R1 baseline 4 | 06:14:29.684 | 06:14:39.589 | 06:14:39.856 | 267ms | 0 |
| R1 distinct long | 06:15:42.975 | 06:19:12.213 | 06:19:12.478 | 265ms | 0 |
| R1 distinct short | 06:19:46.149 | 06:21:13.822 | 06:21:15.593 | 1,771ms | **2** |
| R2 baseline 1 | 06:22:19.867 | 06:22:30.046 | 06:22:30.387 | 341ms | 0 |
| R2 baseline 2 | 06:22:57.747 | 06:23:08.461 | 06:23:08.758 | 297ms | 0 |
| R2 baseline 3 | 06:23:33.167 | 06:23:52.901 | 06:23:53.169 | 268ms | 0 |
| R2 baseline 4 | 06:24:24.373 | 06:24:38.057 | 06:24:38.325 | 268ms | 0 |
| R2 distinct long | 06:26:19.710 | 06:27:10.338 | 06:27:10.622 | 284ms | 0 |
| R2 distinct short | 06:27:39.663 | 06:28:26.309 | 06:28:26.570 | 261ms | **1** |

### Short close chronology and status reporting

**Round 1:** Sim101 closed at 06:21:13.822. Sim102's `TD close` was rejected at **06:21:13.847**, followed by a native `Close` rejection at **06:21:13.855**, both with `Exceeds account's maximum position quantity.` TD had already logged `MAPPING CLOSED` at **06:21:13.847** and pipeline success at **06:21:13.849**. At **06:21:15.462**, the Add-On reported that the position was still holding one contract and protective orders had been cancelled; TD logged an automatic retry. That retry filled at **06:21:15.593**, and the flat acknowledgement followed at **06:21:15.668**. No manual destination cleanup was needed.

**Round 2:** Sim101 closed at 06:28:26.309. The first `TD close` was rejected at **06:28:26.329** with the same maximum-position error. The Add-On's native `Close` fallback filled at **06:28:26.570**. Its **06:28:26.631** response correctly acknowledged flat and described the original refusal and fallback. TD had already logged mapping closure at **06:28:26.329** and pipeline success at **06:28:26.331**.

The final TD UI still showed **EXIT OK — Close sent to the NinjaTrader Add-On** for both shorts. The private database snapshot likewise retained both exit records as `filled`, timestamped before the native successful exit. All twelve mappings were closed at cleanup, which agrees with the eventual flat state but does not validate the earlier timing. **The premature success/mapping issue remains observable.** Recovery did work on these two shorts, so this report does not claim that either position remained stranded at the end.

## Reproduce the remaining short failure

1. Use these verified versions, local Simulated Data Feed, Sim101 source and Sim102 destination, fixed one MNQ, native destination caps 1/1, and TD's 10/15-point fallback OCO bracket.
2. Start flat with no working orders. Enable only the Sim101 → Sim102 rule. On Sim101 use a one-contract 48/80-tick ATM and submit Sell Ask. Cancel an unfilled limit rather than converting it to market.
3. After both fills, compare native source and destination stop/target prices and order IDs. In both observed cases the destination kept 10/15-point fallback prices and TD recorded MOD FAIL.
4. Move the source stop down four ticks, check the destination, then move the target down eight ticks and check again. Both updates failed in both rounds despite valid source orders.
5. Use native Sim101 Close. Record each native destination rejection, fallback/retry fill, cancellation state, actual flat event, Add-On response, TD status and mapping timing. Do not count eventual recovery as a first-attempt pass.
6. Disable copying, independently verify both accounts flat and all orders terminal before another case. If automatic recovery leaves exposure, resolve the sim position directly before continuing.

## Cleanup and evidence

Both accounts were independently verified flat. All **101 native test orders** were terminal: **48 Filled, 50 Cancelled, 3 Rejected**. This includes the two unfilled source limit attempts. All twelve mappings were closed; both native command folders were empty. Copying was **OFF**, synthetic data disconnected, Basic Entry restored to **Sim101 / ATM None / DAY**, and the original maximum of **2 entries** restored while preserving the counter at **12**. Other risk guard limits stayed unchanged. NinjaTrader and TD were left running with no data connection.

[Sanitized native and TD excerpts](evidence/retest-4.66.0-excerpts.txt) contain 736 selected lines with original source filenames and line numbers. [Provenance](evidence/README.md#td-4660--add-on-85-two-round-retest) records private snapshot hashes. Raw logs, database snapshots, vendor binaries and unrelated account information remain private.

These are controlled simulator results on one installation. Triggered stop/target exits, partial exits, multiple contracts/accounts, reconnects and unrecoverable-close handling were not validated here. The immediate acceptance blockers are **short protection copying, first-attempt short closing under 1/1 caps, and truthful pending/failure reporting until native confirmation**.
