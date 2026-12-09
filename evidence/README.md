# Evidence provenance

The accompanying [sanitized excerpts](sanitized-excerpts.txt) are selected from the local NT and TD logs for the four observed simulation runs on 2026-12-08.

Original sources:
- `log.20261208.00002.en.txt` — NinjaTrader native order and position events.
- `trade_dispensary.log` — TD mapping lifecycle, MODIFY handling and Add-On responses.

Each excerpt retains the original filename and 1-based line number. Timestamps, quantities, prices, order states and error/response wording are preserved. NT uses a colon before milliseconds; TD uses a period. Both logs use the same local time, America/New_York.

Redaction:
- Native order, execution and OCO identifiers are replaced with consistent `[ID-nnn]` placeholders.
- TD source/destination aliases become `SOURCE_SIM` and `DEST_SIM`.
- TD generated order identifiers become `[MANAGED-nnn]`.
- No webhook payloads, license records, credentials, machine identifiers, local user paths, balances or unrelated account records are included.
- Sim101, Sim102 and MNQ identifiers are retained because they are necessary to describe this simulation test.

These are transformed, selected excerpts, not unedited raw logs. Raw logs and vendor binaries are not distributed. The UI observations in RESULTS.md were read directly during each run; no screenshot of unrelated applications is included.

The public repository is standalone. It does not copy the private trading-plan repository's files, history or strategy.

## Updated-build retest

[retest-4.64.2-excerpts.txt](retest-4.64.2-excerpts.txt) covers the later four-run TD 4.64.2 / Add-On 8.2 session. Its native source is `log.20261208.00005.txt`; its TD source is `trade_dispensary.log`. A private snapshot of both source files was retained after cleanup. The same redaction rules apply, with local NT paths replaced by `[NT_USER_DIR]`. Placeholder numbering is local to the retest file. UI results were observed directly during the tests; the excerpts independently support fills, rejections, cancellation chronology, acknowledgement changes, mapping retirement and final guard restoration.
