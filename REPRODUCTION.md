# Reproduction setup and steps

Use local simulation accounts only. These steps describe the tested configuration; they are not instructions for a funded account.

## Setup

| Setting | Tested value |
|---|---|
| TD / Add-On / NT | 4.64.1 / 8.1 / 8.1.9.2 |
| Source | NinjaTrader Sim101 only |
| Destination | NinjaTrader Sim102 only |
| Copy rules | Exactly one enabled route during each test; fixed quantity 1 |
| Native Sim102 caps | Maximum order size 1; maximum position size 1 |
| Instrument | MNQ DEC26 in NT; MNQ 12-26 in TD |
| Symbol map | Source MNQ -> MNQ 12-26 |
| Allowed symbols | MNQ, MNQ 12-26, MNQZ26, MNQZ6 |
| Add-On pending copying | Disabled: copy fills only |
| Add-On filters | MNQ; source/rule account filter Sim101 |
| Add-On options | Detailed logging; skip startup fill replay |
| Integration | Local loopback webhook to TD; destination OIF folder; Add-On connected |
| NT automated trading interface | Enabled; default account Sim101; duplicate OIF files ignored |
| Source ATM | Quantity 1, stop 40 ticks, target 60 ticks; no trailing/breakeven behavior used |
| Source TIF / copied TIF observed | GTC / DAY |
| TD protection | Copy source SL/TP; fallback stop 10 points, target 15 points |
| TD destination guard | Enabled; loss 60 USD, profit 40 USD, max open positions 1, flatten and halt on breach, no profit re-arm |
| TD entry allowance | Original: 2/day. Repeat session: temporarily 4/day to accommodate original + 3 repeats; then restored to 2/day |
| Other modes | No reverse, price translation, mirror-net exposure or split routing |

The entry counter and simulated account history were not reset. Native order/position caps were never raised.

The original test used a connected provider feed explicitly marked delayed by NT. To perform the three repeats during the session break, that feed was disconnected and **Simulated Data Feed** was connected. Its Trend control was left centered. The same software, accounts, native caps and order workflow were used. Synthetic prices are not real market prices.

## Steps for each run

1. With copying OFF, verify Sim101 and Sim102 are flat and that neither has working orders. Ensure no pending OIF/command files remain.
2. Verify that the only route is Sim101 -> Sim102, fixed quantity 1, on the intended MNQ contract. Keep unrelated strategies disabled.
3. In Basic Entry select **Sim101**, quantity **1**, MNQ, and the 40/60-tick ATM.
4. Enable the single copy rule.
5. Click **Buy Bid** once to submit a buy limit. Wait for its fill. Do not submit another entry or change an unfilled order to market.
6. Confirm the copied Sim102 market buy filled and both destination stop/target orders are present. Record their states and OCO association.
7. While the destination brackets remain working/accepted, click native **Close** in Basic Entry with **Sim101** selected.
8. Compare TD's Orders page and Add-On response with NT's native order states and Sim102 position. Do not infer destination flatness from source flatness or TD's green status.
9. If the copied close is rejected, record the error and residual position, then turn the copy rule OFF. Select **Sim102** and use native Basic Entry **Close** for independent cleanup.
10. Verify both accounts flat and all associated orders terminal before another run. Leave copying OFF after the last run.

Use a currently valid contract and fresh simulated quotes when repeating later. Historical prices in the results are evidence, not reusable order instructions.

## Expected versus observed

Expected: a successful destination exit is confirmed by an actual fill and flat position readback, with no associated working orders. A rejection or unknown outcome stays visible as failure/unknown, retains unresolved exposure tracking and blocks new risk.

Observed: all four copied closes were rejected; destination brackets then cancelled. The Add-On claimed flat, TD displayed EXIT OK and closed the mapping, while Sim102 remained long 1. Independent native Close succeeded every time.
