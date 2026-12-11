# TD 4.70.0 / Add-On 8.7: five-MNQ scale-out retest

December 11, 2026, America/New_York. Trades ran approximately 08:15–08:26 ET. Supervised simulation only.

**Ten of ten trade sequences passed. Full-exit confirmation timing passed in all ten. Partial-exit confirmation timing failed in all ten: TD still reports a confirmed TP1 reduction before the destination fill.**

The two execution failures previously observed once each on TD 4.68.0 / Add-On 8.6 did not recur: Fixed 5 no longer closed all five contracts at TP1, and short breakeven exits did not reverse the destination. This is a bounded regression result, not a production reliability estimate.

Official, unchanged TD 4.70.0 and Add-On 8.7 binaries were installed while both programs were closed. Running TD and the loaded Add-On subsequently reported those versions. NinjaTrader version: 8.1.9.2. The update ZIP's README still mentioned older versions; runtime and binary evidence identify the installed versions above.

| Case | Sizing | Direction | Runner exit | Trade execution | Full-exit reporting | TP1 confirmation early |
|---|---|---|---|---|---|---|
| F-L-TP2 | Fixed 5 | Long | TP2 | PASS | PASS | 86 ms |
| F-S-TP2 | Fixed 5 | Short | TP2 | PASS | PASS | 97 ms |
| F-S-BE | Fixed 5 | Short | BE stop | PASS | PASS | 101 ms |
| F-L-BE | Fixed 5 | Long | BE stop | PASS | PASS | 76 ms |
| M-L-TP2 | Multiplier 1 | Long | TP2 | PASS | PASS | 77 ms |
| M-S-TP2 | Multiplier 1 | Short | TP2 | PASS | PASS | 71 ms |
| M-S-BE | Multiplier 1 | Short | BE stop | PASS | PASS | 95 ms |
| M-L-BE | Multiplier 1 | Long | BE stop | PASS | PASS | 72 ms |
| M-S-BE-repeat | Multiplier 1 | Short | BE stop | PASS | PASS | 66 ms |
| F-S-BE-repeat | Fixed 5 | Short | BE stop | PASS | PASS | 91 ms |

Each case was reconciled against native NinjaTrader order and position events, not just TD mappings. Both accounts followed **5 → 2 → 0** in the intended direction, with exactly three fills per account: entry 5, TP1 exit 3, final exit 2. Stops had the correct price and quantity after entry, after TP1, and after moving to breakeven. The ten cases produced **84 native orders: 60 filled, 24 cancelled, zero rejected**, with no additional fills, reversals or recovery orders.

Four TP2 cases closed the destination runner through TD after the source target filled. In all six BE-stop cases, the destination's own native stop filled and the Add-On subsequently returned `SKIPPED` because Sim102 was already flat. No extra closing order appeared in those cases. Four short BE cases include two observations per sizing mode.

Full closes first logged `0/1 confirmed (1 sent, awaiting confirmation)`. The later `NT CLOSE CONFIRMED` messages followed the native destination-flat event by 37–56 ms. Initial entry dispatches also used pending wording. These observations support the full-close reporting fix.

Partial exits still logged `1/1 confirmed` **66–101 ms before the destination fill**, and **299–351 ms before the Add-On's successful REDUCE response**. All reductions eventually completed correctly; the remaining defect is premature confirmation, not a failed reduction in this run.

Example: Fixed 5 long, first case. All timestamps are December 11 ET:

| Time | Event | Original evidence location |
|---|---|---|
| 08:15:23.662 | Sim101 Target1 filled 3 | Native log, included in excerpts |
| 08:15:23.735 | TD EXIT pipeline reports `1/1 confirmed` | TD log line 11162 |
| 08:15:23.821 | Sim102 reduction filled 3; native position became Long 2 | Native log, linked in timing CSV |
| 08:15:24.085 | Add-On: `OK\|Reduced MNQ 12-26 by 3 - 2 left` | TD log line 11165 |
| 08:15:46.942 | Final exit pipeline reports pending | TD log line 11217 |
| 08:15:47.206 | Sim102 native position became Flat | Native log, included in excerpts |
| 08:15:47.243 | `NT CLOSE CONFIRMED`, actual flat response | TD log line 11220 |

The requested behavior for partial exits is the same distinction now used for full closes: dispatched/pending until the native reduction is confirmed, and only then confirmed. If it cannot be confirmed, report that outcome explicitly. The evidence does not identify the internal code path responsible.

Reproduction fixture and steps:

1. Use NinjaTrader **Sim101 → TD → Sim102**, MNQ DEC26 / `MNQ 12-26`, with both accounts flat and no working orders. Connect only External Data Feed. Keep automated strategies disabled and all other copy routes off. Temporarily allow five contracts on Sim102.
2. Source ATM: quantity 5, GTC, stop 16 ticks; Target1 quantity 3 at 8 ticks; Target2 quantity 2 at 24 ticks. Automatic BE/trailing/reversal/chasing disabled. The source BE action in these tests was manual.
3. TD: source-account filter Sim101; destination Sim102; Fixed 5 or multiplier 1. OCO protection ON; Copy TP **OFF**; source stop updates allowed; Multi Split OFF. Fallback stop/target distances were 10/15 points. Source native targets drive reductions through TD; this fixture does not test native destination TP copying.
4. Enable copying only for the case. Controlled quotes use a 0.25-point bid/ask spread and size 100. Starting bid is 26500. Long: Buy Bid 5 at 26500, then bid 26499.75 to fill. Short: Sell Ask 5 at 26500.25, then bid 26500.25 to fill. Verify both entries and the destination stop: 26496 long or 26504.25 short, quantity 5.
5. Trigger TP1 with bid 26502.25 long or 26497.75 short. Require both positions to become 2 and the destination stop to resize to 2. Compare the TD EXIT pipeline timestamp with native Sim102 reduction-fill/position timestamps and the Add-On REDUCE response.
6. Use the source native BE command. Verify the remaining source and destination stops are quantity 2 at the entry price: 26500 long or 26500.25 short.
7. For TP2, use bid 26506.25 long or 26493.75 short. For a BE-stop exit, use bid 26500 long or 26500.25 short. The two short repeats first approached with bid 26499.75/ask 26500 and confirmed both remained short 2 before the final trigger. Require both accounts flat, every order terminal, and no transient reverse position or extra fill. Compare pending and confirmed full-close messages with actual native flat timestamps.
8. Disable copying between cases. Run both directions and both runner exits in both sizing modes, then repeat the short BE scenarios. Restore the original settings and stop/disconnect the synthetic feed after the last case.

All quote prices are controlled test inputs. BE means moving the stop to the entry price; stop execution can slip and this does not establish a zero-P&L guarantee. This run did not test live data, prop-firm connectivity or rules, multiple destinations, strategy-driven automatic entries/automatic BE, native destination TP copying, or deliberately induced reversal recovery.

Cleanup verified: copying **OFF**, both sims flat, no working test orders, zero open TD mappings, and both command queues empty. Original copy-rule settings and every checked risk-guard setting match the pre-update backup. Sim102 native maximum order/position sizes returned to **1/1**; Basic Entry returned to Sim101, quantity 1, DAY, ATM None. All five listed strategies remained disabled. The synthetic helper stopped and External Data Feed disconnected.

The prior risk-guard trip was explicitly reset while flat before testing. That official reset changed its counter from 29 to 0 and reset its anchors; the completed run counted ten entries. No native account, cash, order history or logs were reset. Original risk limits were restored (loss 60, profit 40, maximum daily entries 2, maximum open positions 1, flatten action, automatic profit rearm off). The restored profit limit tripped while already flat and was left latched; its cleanup flatten response reported zero positions closed and zero orders cancelled.

Evidence:

- [Selected sanitized log excerpts](evidence/scale-out-4.70.0-excerpts.txt): 1,066 events, with original file/line references and consistent identifier replacements.
- [Per-case timing CSV](evidence/scale-out-4.70.0-timing.csv): native fills, flat events, TD confirmation times and source line numbers.
- [Reconciliation results](evidence/scale-out-4.70.0-reconciliation.json): checks of quantities, direction, stops, terminal orders and reporting times.
- [File manifest](evidence/scale-out-4.70.0-manifest.json): hashes for this evidence bundle, raw-log snapshots and installed binaries.

Native timestamps use a colon before milliseconds; TD timestamps use a dot. Both logs come from the same PC and use ET. Raw logs, database snapshots, pre-update backups, quote changes and all intermediate native snapshots are retained privately in the local test workspace. This report and sanitized evidence are provided for vendor review.
