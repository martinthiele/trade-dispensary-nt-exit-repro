# Draft note to Trade Dispensary support

**Subject: Reproducible NinjaTrader sim exit rejection with false flat acknowledgement — TD 4.64.1 / Add-On 8.1**

Hi Trade Dispensary support,

I tested Sim101 -> Trade Dispensary -> Sim102 with one MNQ contract before connecting any paid accounts.

The entry and brackets copied. When I closed Sim101, NinjaTrader rejected the Sim102 "TD close" order with "Exceeds account's maximum position quantity." The brackets then cancelled, leaving Sim102 long one contract without protection. TD showed EXIT OK and the Add-On replied "now flat."

I repeated the test three more times before writing this. All three repeats did the same thing: four observed failures including the original run. Native Basic Entry Close on Sim102 worked each time without changing the one-contract limits.

The original used delayed provider data; the repeats used NinjaTrader's Simulated Data Feed. This is one installation and one tested workflow, not a claim about all users.

The isolated report includes the setup, reproduction steps, timestamps and sanitized excerpts:
https://github.com/martinthiele/trade-dispensary-nt-exit-repro

Could you review:
1. Why the copied close is rejected while bracket cancellations are pending?
2. Why the Add-On reports flat and TD closes the mapping without a successful exit?
3. How an early source MODIFY should be handled when it arrives before the entry mapping is saved?

Copying is off and both sim accounts are flat. Nothing was tested on a live or funded account. Please let me know if you need a specific diagnostic or have a corrected build to test.

Thanks,
Martin

---
Draft only. This file is part of the review package; no email or support ticket has been sent.
