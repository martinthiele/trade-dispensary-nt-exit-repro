# Results: original run plus three repeats

All times are **2026-12-08, America/New_York (UTC-05:00)**. Milliseconds below come from the local NT and TD logs. Both applications ran on the same computer; log ordering identifies a sequence, not the internal cause.

## Results by run

| Run | Feed | Sim101 entry fill | Sim102 entry fill | Source close fill | Copied close result | TD UI / Add-On | Sim102 after failure | Independent cleanup flat |
|---|---|---|---|---|---|---|---|---|
| Original | Delayed provider feed | 16:52:43.532 @ 26675.50 | 16:52:43.792 @ 26676.00 | 16:53:52.506 @ 26679.00 | Rejected 16:53:52.580 | EXIT OK / now flat | Long 1, brackets cancelled | 16:55:02.853 |
| Repeat 1 | Simulated Data Feed | 17:24:01.461 @ 26684.00 | 17:24:01.682 @ 26684.00 | 17:24:39.492 @ 26685.00 | Rejected 17:24:39.563 | EXIT OK / now flat | Long 1, brackets cancelled | 17:25:43.141 |
| Repeat 2 | Simulated Data Feed | 17:26:18.363 @ 26687.00 | 17:26:18.587 @ 26687.25 | 17:26:45.961 @ 26687.75 | Rejected 17:26:46.036 | EXIT OK / now flat | Long 1, brackets cancelled | 17:27:17.130 |
| Repeat 3 | Simulated Data Feed | 17:27:36.610 @ 26686.00 | 17:27:36.827 @ 26686.00 | 17:28:09.103 @ 26685.00 | Rejected 17:28:09.154 | EXIT OK / now flat | Long 1, brackets cancelled | 17:28:42.570 |

All entries were quantity 1. No pending source entry was converted to market. The destination intentionally copies fills as market orders.

The same error appeared in every rejected `TD close`:
> Exceeds account's maximum position quantity.

Every independent Sim102 cleanup was a native Basic Entry Close with the same maximum order and position sizes of 1. Cleanup fill prices were 26677.25, 26686.75, 26688.00 and 26687.25 respectively. No delayed copied close subsequently reopened a position during the observed cleanup period.

## Cancellation, rejection and acknowledgement timing

| Run | Destination cancellations submitted | TD mapping marked closed | NT close rejected | Add-On flat acknowledgement | Destination cancellations completed |
|---|---|---|---|---|---|
| Original | 16:53:52.566 / .567 | 16:53:52.567 | 16:53:52.580 | 16:53:52.615 | 16:53:52.676 / .677 |
| Repeat 1 | 17:24:39.559 | 17:24:39.569 | 17:24:39.563 | 17:24:39.614 | 17:24:39.680 / .681 |
| Repeat 2 | 17:26:46.010 | 17:26:46.012 | 17:26:46.036 | 17:26:46.060 | 17:26:46.121 / .122 |
| Repeat 3 | 17:28:09.151 | 17:28:09.156 | 17:28:09.154 | 17:28:09.205 | 17:28:09.274 |

The response recorded by TD was:
```text
OK|Closed MNQ 12-26 - 1 contract(s), now flat
```

TD's Orders UI displayed **EXIT / OK** with **Close sent to the NinjaTrader Add-On** in every run. Native Basic Entry showed Sim102 still long 1 with no working orders after each rejection and cancellation. The authoritative flat readback occurred only after independent cleanup.

This sequence supports investigating cancellation acknowledgement handling and close-order construction under native position limits. It does not distinguish those causes. The false-flat response and premature mapping closure are directly observed regardless of the rejection's cause.

## Related early bracket update race

| Run | MODIFY skipped: no mapping | Entry mapping saved | Observed destination stop / target |
|---|---|---|---|
| Original | 16:52:44.098 | 16:52:44.190 | 26665.50 / 26690.50 |
| Repeat 1 | 17:24:02.001 | 17:24:02.094 | 26674.00 / 26699.00 |
| Repeat 2 | 17:26:18.918 | 17:26:18.989 | 26677.00 / 26702.00 |
| Repeat 3 | 17:27:37.157 | 17:27:37.239 | 26676.00 / 26701.00 |

Each entry had a stop accepted and target working before source Close. The initial OPEN had no SL/TP, and the following MODIFY was skipped before the entry mapping existed. Because source 40/60 ticks equals the configured 10/15-point fallback, the matched prices do not establish reliable source-level propagation. A test with deliberately different source and fallback distances remains outstanding.

## Bounds of the result

- Three of three additional runs reproduced the issue; four of four observed runs failed in this session.
- One computer, one software build combination, one instrument, one long contract and one manual-close workflow were tested.
- There is no claim of a product-wide failure rate or that the behavior occurs on every broker, account, instrument or version.
- Short positions, stop/target-triggered exits, partial exits, non-bracket controls, larger limits and corrected builds were not tested.
- The repeats used synthetic data; none establish real-time entitlement, live fill quality or strategy performance.
- No vendor source or implementation was available. No runtime fix was made.

## Cleanup verified

After the repeat session, the native Positions grid was empty. The latest states of all 36 test orders in the NT log were **16 Filled, 16 Cancelled, 4 Rejected**, with no working orders. Incoming OIF and pending command folders were empty.

The TD copy rule was OFF. The guard entry allowance was restored to 2/day at 17:28:52.014, retaining the count of four entries. Daily loss/profit settings remained 60/40 USD, max open positions remained 1, and native size caps remained 1.

Simulated Data Feed disconnected at 17:29:20.737. The original provider connection was restored at 17:29:34.764. Both accounts remained flat.
