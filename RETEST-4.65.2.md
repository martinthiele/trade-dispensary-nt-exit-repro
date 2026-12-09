# Retest: TD 4.65.2 / NinjaTrader Add-On 8.4

**The original copied-close rejection did not recur. Initial source stop/target copying still failed.** On December 9, 2026, all four baseline Sim101 -> Sim102 entries and manual source closes completed successfully. A fifth trade for distinct stop/target prices also closed successfully. No copied close required a retry or independent cleanup.

Every entry produced two additional rejected Sim102 protective orders (`TD SL` and `TD TP`). The original fallback brackets remained accepted/working. On the distinct-price test, those fallback levels differed from the source until a later modification. Subsequent stop and target edits copied correctly on that trade.

## Verified setup

- Trade Dispensary **4.65.2**, confirmed in its startup log; Add-On **8.4**, confirmed in the connected destination UI.
- NinjaTrader **8.1.9.2**, Sim101 -> Sim102, fixed **one MNQ DEC26**. Native Sim102 maximum order and position sizes remained **1 / 1**.
- Only **Simulated Data Feed** connected. Prices below are synthetic. No real or funded account traded; unrelated strategies disabled.
- Manual source Buy Bid limit, GTC, quantity 1, then native Basic Entry Close. No market fallback for an unfilled source limit. TD copied entries as market orders.
- Source ATM: baseline 40-tick stop / 60-tick target; fifth trade 48 / 80 ticks. No automatic breakeven/trailing. TD fallback unchanged at 10 / 15 points.
- Guard retained $60 loss / $40 profit, max one open position, flatten/halt, no profit re-arm. Entry allowance temporarily increased to 9 for five entries after an existing count of four, then restored to 2 with count **9 retained**. No account/history reset.

The official vendor archive matched its published size. No published checksum was available in the release metadata; local hashes were recorded. The installation was backed up and official executable/Add-On DLL replaced with apps closed. Adapter byte-identical; runtime versions verified after restart. No vendor-code or permission changes.

Installed Add-On DLL SHA-256: `3faef3b4da250b3c6b18d4e30cd46005f5e913b8eb9f2ea84d6920afba830c7d`.

## Entry and exit results

Times are **2026-12-09, America/New_York (UTC-05:00)**. Each destination close filled on its first attempt; native positions were checked flat before another entry.

| Run | Sim101 entry | Sim102 entry | Sim101 close | Sim102 copied close |
|---|---|---|---|---|
| 1 | 13:26:11.868 @ 26580.75 | 13:26:12.100 @ 26580.75 | 13:27:28.083 @ 26581.00 | 13:27:28.359 @ 26581.00 |
| 2 | 13:28:34.825 @ 26582.75 | 13:28:35.014 @ 26582.75 | 13:29:24.985 @ 26582.00 | 13:29:25.255 @ 26582.00 |
| 3 | 13:30:14.811 @ 26580.75 | 13:30:15.010 @ 26580.75 | 13:30:59.500 @ 26579.25 | 13:30:59.793 @ 26579.25 |
| 4 | 13:31:29.159 @ 26579.50 | 13:31:29.348 @ 26579.50 | 13:32:08.942 @ 26578.50 | 13:32:09.210 @ 26578.50 |
| 5: distinct levels | 13:33:31.436 @ 26577.25 | 13:33:31.630 @ 26577.25 | 13:44:37.159 @ 26581.75 | 13:44:37.445 @ 26582.00 |

Both destination bracket cancellations were acknowledged **before** each close submission:

| Run | Mapping marked closed | Both brackets cancelled by | Close submitted | Add-On flat confirmation |
|---|---|---|---|---|
| 1 | 13:27:28.105 | 13:27:28.235 | 13:27:28.242 | 13:27:28.406 |
| 2 | 13:29:25.007 | 13:29:25.118 | 13:29:25.131 | 13:29:25.258 |
| 3 | 13:30:59.560 | 13:30:59.678 | 13:30:59.686 | 13:30:59.811 |
| 4 | 13:32:08.957 | 13:32:09.071 | 13:32:09.091 | 13:32:09.257 |
| 5 | 13:44:37.173 | 13:44:37.297 | 13:44:37.325 | 13:44:37.473 |

This differs from the previous failed runs, where closes were rejected before cancellation completed. It is observed timing, not proof of the internal implementation.

After refresh, TD showed EXIT / OK for all five closes, matching their successful final outcomes. Logs still mark mappings closed and the foreground pipeline successful before native close submission/fill. **Rejected-close UI correction, mapping reopening and residual-exposure halt/recovery remain untested:** no close failed here. These successful cases do not establish that the prior false-success failure path is fixed.

## Initial stop/target copying

In all five entries, TD retained the early source MODIFY until its mapping appeared (about 103-104 ms), then attempted to apply it. This improves on the previously dropped MODIFY. However, the extra `TD SL` and `TD TP` orders were rejected with **Exceeds account's maximum position quantity.** There were **10 protective-order rejections and zero close rejections**.

The extra rejected orders had empty OCO fields and GTC time in force. The original fallback legs used a shared OCO and DAY time in force, and reached Accepted/Working. The observed sequence suggests overlap during bracket establishment; the exact cause requires vendor review.

Baseline source distances matched the fallback, concealing any price difference. Run 5 exposed it:

| Stage | Source stop | Source target | Destination accepted stop | Destination working target |
|---|---:|---:|---:|---:|
| Initial entry, before later edits | 26565.25 | 26597.25 | **26567.25** | **26592.25** |
| Source stop raised 4 ticks | 26566.25 | 26597.25 | 26566.25 | 26597.25 |
| Source target raised 8 ticks | 26566.25 | 26599.25 | 26566.25 | 26599.25 |

The source-price extra legs were rejected at 13:33:32.061. Fallback stop accepted at 13:33:32.125; target working at 13:33:32.169. The UI confirmed the mismatch before later edits.

After the stop edit, both destination legs acknowledged the intended levels at 13:43:48.819, including the previously missed source target. After the separate target edit, the destination target reached Working at 13:44:18.884. The same original destination bracket IDs were modified; no additional working pair was observed. Later success does not erase the initial-copy failure.

TD logged `NT PROTECTION REFUSED` and advised assuming no stop/target on each entry. That did **not** describe the eventual native state in these cases: the original fallback pair remained accepted/working. The warning's claim that the refused legs shared one OCO also differs from their empty native OCO fields. Protection reconciliation and warning wording need review.

## Cleanup and scope

Both accounts flat; all **50** test orders terminal: **20 Filled, 20 Cancelled, 10 Rejected**. Copy rule **OFF**. Entry allowance restored to 2 without resetting count 9. Source ATM selection restored to None, quantity 1, DAY. Synthetic feed disconnected; no other connection enabled. Incoming OIF and TradeDispensary command folders empty.

Raw logs and a database copy are retained privately. [Sanitized excerpts](evidence/retest-4.65.2-excerpts.txt) preserve original line references; [provenance](evidence/README.md) describes redaction.

Next acceptance check: repeated initial distinct-level copying without rejected extra legs or stale fallback prices. Failed/unknown closes, shorts, triggered stop/target exits, partial exits, breakeven, disconnect recovery and larger quantities remain untested. The improvement supports further sim testing, not unattended or funded rollout.
