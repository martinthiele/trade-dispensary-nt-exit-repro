# Evidence provenance

## TD 4.70.0 / Add-On 8.7, December 11

[scale-out-4.70.0-excerpts.txt](scale-out-4.70.0-excerpts.txt) contains **1,066 selected events** from ten five-MNQ sequences. All ten execution paths passed; partial-exit confirmation was premature in all ten. Full-exit confirmation followed native flat in all ten. [Timing CSV](scale-out-4.70.0-timing.csv) and [reconciliation JSON](scale-out-4.70.0-reconciliation.json) provide per-case timestamps and checks; [manifest](scale-out-4.70.0-manifest.json) records file and private source-snapshot hashes. Manifest bundle paths are relative to the repository root.

Native source: `log.20261211.00000.txt`; TD source: `trade_dispensary.log`. Original file/line references and consistently replaced IDs are retained. A whitelist of webhook trade fields establishes source quantities and remaining positions. Raw payloads, account metadata, balances, credentials, local paths and unrelated records are excluded. Native timestamps use a colon before milliseconds, TD a dot; both are America/New_York on the same PC. Raw logs and database snapshots remain private. [Full report and reproduction](../SCALE-OUT-4.70.0.md).

## Five-MNQ scale-out, December 10 at 22:26–22:31 ET

[scale-out-4.68.0-excerpts.txt](scale-out-4.68.0-excerpts.txt) contains 522 selected events for five additional sequences: three passed, fixed-size TP1 and short BE-stop/copy-close race failed. Original native/TD filenames and line numbers are preserved. Unlike the earlier excerpts, a small whitelist of webhook trade fields is included to establish source exit quantity and remaining position. Raw payloads, account metadata, balances, credentials, local paths and unrelated records remain excluded; identifiers are consistently replaced. See [the dated report](../SCALE-OUT-4.68.0.md) for reproduction, exact race chronology, limitations and private snapshot hashes. Each failing variant has been observed once so far; this evidence is prepared for vendor review.

## Post-PC-reboot 4.66.0 / 8.5 repeat

[retest-4.66.0-post-reboot-excerpts.txt](retest-4.66.0-post-reboot-excerpts.txt) contains 742 selected lines for the twelve additional cases at 09:33–09:55 ET on December 10, plus three cancelled unfilled source limits. Native source: `log.20261210.00001.txt`; TD source: `trade_dispensary.log`. Times are America/New_York; original line numbers and consistently replaced identifiers are retained. The same redaction policy applies. Earlier run evidence is unchanged.

Private raw snapshots and an integrity-checked SQLite snapshot were retained after cleanup. Native checks found 102 terminal orders (48 filled, 51 cancelled, 3 rejected), exactly two destination protective IDs per completed case, and both accounts flat. Database checks found twelve new closed mappings, twelve entries and twelve exits marked filled, six modify errors, copying OFF, entry cap 2 and preserved session count 24. Database timestamps are UTC (five hours ahead of the local log/UI times); queries were bounded to this post-reboot run. Exit status alone was not treated as proof of a native fill. UI cleanup also confirmed no connected feed and source ATM None / DAY.

Private source snapshot SHA-256 values (provenance only):

- `log.20261210.00001.txt`: `b87615abac4a0150664d82a5a7307a3b581aa333c20e0f0dc465a4e180358ed4`
- `trade_dispensary.log`: `a24303af4935aae9fdc0ad328a2441ec2f7714ddd6d44865c2870bcff0800771`

## TD 4.66.0 / Add-On 8.5 two-round retest

[retest-4.66.0-excerpts.txt](retest-4.66.0-excerpts.txt) contains 736 selected lines from the December 10 twelve-case session, including both short scenarios and two cancelled unfilled source attempts. Native source: `log.20261210.00000.txt`; TD source: `trade_dispensary.log`. Times are America/New_York; prefix line numbers refer to private source snapshots captured after cleanup. Identifier placeholders are consistent within this file. Native order states, quantities, prices, rejection wording and TD response/mapping timing are preserved.

Raw snapshots and the integrity-checked SQLite snapshot remain private. Final database checks independently confirmed twelve closed mappings, twelve entry and twelve exit records marked filled, six modify errors, copying OFF, the restored two-entry cap and preserved counter of twelve. Database timestamps are UTC, five hours ahead of the displayed local test times. Final UI status was inspected directly; raw screenshots containing other application content are not distributed.

Private source snapshot SHA-256 values (provenance only, not vendor release verification):

- `log.20261210.00000.txt`: `ccf707a3513f4927771fcaa94777bbcf3e536a32563b7229ddb07aa24187c832`
- `trade_dispensary.log`: `cfd70ef96615046839bd290bf557541aad42a7d7c9ca71ece93c022fd373a413`

## Original December 8 session

The accompanying [sanitized excerpts](sanitized-excerpts.txt) are selected from the local NT and TD logs for the four observed simulation runs on 2026-12-08.

Original sources:
- `log.20261208.00002.en.txt` â€” NinjaTrader native order and position events.
- `trade_dispensary.log` â€” TD mapping lifecycle, MODIFY handling and Add-On responses.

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

## TD 4.65.2 / Add-On 8.4 retest

[retest-4.65.2-excerpts.txt](retest-4.65.2-excerpts.txt) contains 270 selected lines covering the five December 9 sim runs and guard restoration. Native source: `log.20261209.00001.txt`; TD source: `trade_dispensary.log`. Raw snapshots and the database copy remain private. The same redaction rules apply; placeholder numbering is local to this file. UI observations were read directly during the tests and checked against native order events.

Private source snapshot SHA-256 values (for provenance, not vendor release verification):

- `log.20261209.00001.txt`: `38324f9b66aacfb40c866b652b4af80eb7e2a99c5c5bc810b518b3772917661e`
- `trade_dispensary.log`: `2c8bee01b05386a6d9a77339722ffd6a7df569df4e59fed0f21f82fff7de761b`

## Second 4.65.2 repeat

[retest-4.65.2-repeat-2-excerpts.txt](retest-4.65.2-repeat-2-excerpts.txt) covers the second five-run session at 14:16-14:23 ET, with 271 selected lines. Same filenames, redaction rules and local timezone; line numbers refer to the larger snapshots retained after this repeat. Placeholder numbering is local to the file. Raw data stays private. Snapshot SHA-256 values:

- `log.20261209.00001.txt`: `9d6762f66d130c6ba7615720b596c38813d9aa77ace07701ddfa3b3b816f32ca`
- `trade_dispensary.log`: `2fff3f39067a10cdc16c47d095af47b3206945bea39ae015276f5d0967fae3cd`
