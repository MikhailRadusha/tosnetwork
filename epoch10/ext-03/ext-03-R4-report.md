Epoch and node name: epoch 10, ext-03 (term 4)

Public pool address: -1:c5f3b2a7e7fb091ef1360c4b4f921b8eea36fe32b7a7be91f255021e939d3700

Election ID and observed UTC interval: 1798156800 (2026-12-25T00:00:00Z), as expected; observed 2026-12-24T11:50:01Z to 2026-12-26T00:16Z, past the end of term 4 (22 snapshots, and our monitoring every minute over the whole interval)

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-24T11:50:01Z: head 576327, wallet 6.05290377 TOS, pool 686.866509925 TOS, free disk 346.9 GiB (-3.8 GiB since the previous cycle's snapshot at 2026-12-23T11:50:01Z; since the handover: 346.5 GiB at 2026-12-25T00:15:00Z, 344.3 GiB at 2026-12-26T00:15:00Z), memory 25.9 GiB, restarts validator 0, elections service 0, services active/active (memory is MemoryCurrent, page cache included)

Stake acceptance (result and public receipt or coordinator reference): PASS (own node: the elections service logged "stake found in elector" at 2026-12-24T12:01:22Z for election 1798156800, validator key id 031bae1cae45cbb4; the pool sent 10,003.1788215 TOS to the Elector at 2026-12-24T12:00:43Z, lt 728375000003, hash Dqhf+S6fsTPJ+Vs8o5pjr22tRa/ruzQ6p0VQwMAPC/E=, and the Elector held 10,002.1788215 TOS of it for our pool)

Handover (result, key-block ID, active term and membership): PASS (own node at 2026-12-25T00:15:00Z: term 2026-12-25T00:00:00Z to 2026-12-26T00:00:00Z, 16 validators, pool is a member; key block 658163 root x2XvXEV1sPX8nsHCmNawkBMxQJgOSPhvv74RA4q6xOA= file QcixuXMIwyRN7bySaztL5ZGr7CZUMvUkiIvZVVj3V+0=; coordinator reference: the review of testnet-reports PR 194 (2026-12-25T08:36:41Z) confirms the same root and file hash for key block 658163, https://github.com/tosnetwork/testnet-reports/pull/194#issuecomment-8061189967). Our node log has our first own notarize and finalize votes under the new set (catchain 1390) at 00:00:00.72Z and 00:00:01.78Z on the masterchain, and at 00:00:03.08Z and 00:00:03.45Z on the basechain

Previous stake recovery (result and receipt, if due): PASS: the term-3 stake was recovered at 2026-12-25T12:00:04Z, without reconfiguring the wallet. The Elector paid our pool 10,785.264929236 TOS (lt 940768000007, hash qEooM/kPLSXzIkC54O9Ug7/VlXGvVFV6MgMYVK424NM=): the term-3 stake of 10,002.1788215 TOS, the reward of 782.889888736 TOS and the 0.196219 TOS that the recover request carried. The elections service, running since 2026-12-21T13:38:42Z, sent that request in its first pass with election 1798243200 open.

Read check (UTC, successes/20, median/p95, first and last heads): PASS (handover runs PASS; quiet check PASS): 2026-12-24T23:30:01Z (before handover): 20/20, median 0.7 ms, p95 1.0 ms, heads 654773 -> 654810; 2026-12-25T00:30:01Z (after handover): 20/20, median 0.8 ms, p95 0.9 ms, heads 661714 -> 661751; 2026-12-25T09:00:00Z (quiet as far as we know, see the next line): 20/20, median 0.7 ms, p95 0.9 ms, heads 719693 -> 719727; 10 more runs from 2026-12-25T06:30:01Z to 2026-12-25T11:30:01Z: each 20/20, worst p95 1.1 ms; no backward move of the head in any of these checks; both services active at all 13 runs

Coordinated load window (if any, host observations before and after): NOT RUN: no window this term (none announced or reported up to 2026-12-26T00:13Z in #public-test, issue 148 or the coordinator's report reviews)

Incident or unresolved item: no incident in term 4; the fee warning that R3 listed as open is resolved, and a restart after the libc6 update of 2026-12-24 is still pending (details below)
  - Fee warning (resolved): the elections service logged ELECTION_FEE_RUNWAY_LOW for the last time at 2026-12-25T02:21:22Z. The coordinator's top-up of 10 TOS (issue 148) reached the operator wallet at 2026-12-25T02:21:35Z (lt 855239000003); the balance was then 14.593907232 TOS.
  - Pending restart: that libc6 update (see R3) still needs a restart of both tos-testnet services and a host reboot. We keep both services running, as the coordinator asked all operators in issue 148 (2026-12-25T02:54:34Z).
  - Concurrent on 2026-12-25: an unattended package update (libexpat1 at 08:43:51Z). Neither tos-testnet service restarted.
  - Uptime in term 4: the public uptime feed of 2026-12-26T00:05Z has ext-03 signed in all 7 assessed samples, 0 missed. In our own signer tally our signature is in 3,589 of 3,600 blocks in the six sample windows (the handover and 00:00 UTC samples share one; signatures not verified). Our node keeps only the first 11 votes that reach it for each block, so a block without ours does not by itself show a missed vote.

Clock (check-clock.py line and its UTC time): 2026-12-26T00:16:23Z: clock ok: ntpd with 1 selected source, offset +0.580 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes
