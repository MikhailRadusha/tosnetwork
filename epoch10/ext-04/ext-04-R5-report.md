Epoch and node name: epoch 10, ext-04 (UTSA)

Public pool address: -1:627a431e919ead2cf2ffeff88135c5134e01267012b856a68490fec328eae60e

Election ID and observed UTC interval: 1798243200; election window 2026-12-25 12:00–22:00 UTC; Term 5 scheduled for 2026-12-26 00:00 UTC to 2026-12-27 00:00 UTC. Observed through 2026-12-26 11:24 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-25 07:47:40 UTC; masterchain head 711477; operator wallet 14.595191725 TOS; pool balance 1444.37148782 TOS; free disk 3.2 TiB; available memory 96 GiB; NRestarts 0/0.

Stake acceptance (result and public receipt or coordinator reference): PASS — 10002.1788215 TOS confirmed in the Elector for election 1798243200, including at 21:59:55 UTC on December 25 before election closure.

Handover (result, key-block ID, active term and membership): PENDING — masterchain advanced normally across the Term 5 handover. Both services remained active with zero restarts. Exact key-block ID and ext-04 membership await independent confirmation. Term 4 membership was confirmed by the coordinator in PR #194 at key block 658163.

Previous stake recovery (result and receipt, if due): PENDING — Election 5 stake acceptance and the pool balance increase from 1444.37148782 to 2228.619327553 TOS are consistent with Term 3 stake recovery. Exact recovery amount and transaction were not captured in the available logs.

Read check (UTC, successes/20, median/p95, first and last heads): PASS — PRE 2026-12-25 23:55:00–23:55:19 UTC: 20/20, 0.7/1.1 ms, 822169 to 822205. POST 2026-12-26 00:05:00–00:05:19 UTC: 20/20, 0.7/1.0 ms, 823353 to 823391. No backward head movement.

Coordinated load window (if any, host observations before and after): NOT RUN — no coordinated load window observed.

Incident or unresolved item: No unplanned service restarts or current synchronization issues observed. Cumulative block-download network failures increased from 4999 to 5051 and refusal answers from 225 to 388. UDP error counters remained unchanged. The requested upgrade to commit 68fd7a20b78e04cfbdbc01c657b53f4cb23d5945 has been built successfully; installation is pending an allowed restart window.

Clock (check-clock.py line and its UTC time): 2026-12-26 11:24:09 UTC — clock ok: ntpd with 1 selected source, offset +0.036 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.

Additional observations:

- Masterchain head: 900465.
- Masterchain head age: 1.813 seconds.
- Operator wallet balance: 13.15035732 TOS.
- Staking pool balance: 2228.619327553 TOS.
- Validator database: 58 GiB.
- Free disk: 3.2 TiB.
- Available memory: 91 GiB.
- Both services active and running, NRestarts 0/0.
