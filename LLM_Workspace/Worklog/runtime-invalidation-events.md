# Runtime Invalidation Events — Worklog

Updated: 2026-10-22 (JST)
Repository: mayusaki3/open-meriforma
Branch: develop
Status: active technical validation; this Worklog is the authoritative work-state record.

## Current phase
- Completed: synthetic validation suites 1–60 and 62–65 (61 is a design-only review). User confirmed suite 44 and suite 43 regression PASS on 2026-10-17.
- Suites 45–46 confirmed: authority-gated SharedCanBus synthetic queue and mixed heartbeat/ACK/control priority.
- Suite 45 user-confirmed PASS on 2026-10-17: 4/4 checks; suites 44 and 43 regressions 4/4 each PASS.
- Do not equate synthetic suite PASS with hardware safety certification or comprehensive regression.

## Latest authoritative artifacts
- prototype/runtime-invalidation-events/authority_can_scheduler.py
- prototype/runtime-invalidation-events/test_authority_can_scheduler.py
- prototype/runtime-invalidation-events/authority_command_gate.py
- prototype/runtime-invalidation-events/test_authority_command_race.py
- prototype/runtime-invalidation-events/VALIDATION.md
- prototype/runtime-invalidation-events/README.md
- prototype/runtime-invalidation-events/ARCHITECTURE.md (provisional implementation overview)

## Verified results
- Suite 65: 6/6 PASS on Windows Python 3.14.6, with suites 64/50 regressions 10/10 PASS, user-confirmed 2026-10-22. Both receiver and test syntax checks passed; optional group gate remains bypassable when omitted.
- Suite 60: 5/5 PASS, with suites 59/58/57 regressions 13/13 PASS, reported by user on 2026-10-20. Coherent rollback of both untrusted stores remains undetectable.
- Suite 59: 3/3 PASS, with suites 58/57/56 regressions 15/15 PASS, reported by user on 2026-10-20. Subprocess crash boundaries only, not physical power-loss testing.
- Suite 58: 5/5 PASS, with suites 57/56/55 regressions 14/14 PASS, reported by user on 2026-10-20. Simulated monotonic witness detects rollback mismatch; no hardware trust demonstrated.
- Suite 57: 5/5 PASS, with suites 56/55/54 regressions 14/14 PASS, reported by user on 2026-10-19. Demonstrated coherent history rollback vulnerability; this PASS does not establish anti-rollback protection.
- Suite 56: 5/5 PASS, with suites 55/54/53 regressions 14/14 PASS, reported by user on 2026-10-19.
- Suite 55: 4/4 PASS after Windows SQLite connection-close fix, reported by user on 2026-10-19; suites 54/53/52 regressions 15/15 PASS in preceding run.
- Suite 54: 5/5 PASS, with suites 53/52/51 regressions 15/15 PASS, reported by user on 2026-10-19.
- Suite 53: 5/5 PASS, with suites 52/51/50 regressions 15/15 PASS, reported by user on 2026-10-18.
- Suite 52: 5/5 PASS, with suites 51/50/49 regressions 14/14 PASS, reported by user on 2026-10-18.
- Suite 51: 5/5 PASS, with suites 50/49/48 regressions 13/13 PASS, reported by user on 2026-10-18.
- Suite 50: 5/5 PASS, with suites 49/48/47 regressions 12/12 PASS, reported by user on 2026-10-18.
- Suite 49: 4/4 PASS, with suites 48/47/46 regressions 12/12 PASS, reported by user on 2026-10-18.
- Suite 48: 4/4 PASS, with suites 47 and 46 regression 8/8 PASS, reported by user on 2026-10-18.
- Suite 47: 4/4 PASS, with suites 46/45/44/43 regression 16/16 PASS, reported by user on 2026-10-18.
- Suite 46: 4/4 PASS; suites 45/44/43 regression 12/12 PASS, reported by user on 2026-10-18.
- Suite 45: 4/4 PASS, with suites 44 and 43 regressions (8/8 PASS), reported by user on 2026-10-17.
- Suite 44: 4/4 checks PASS, plus suite 43 regression 4/4 PASS, reported by user.
- Suite 43: 4/4 checks PASS; suite 42 regression 4/4 PASS, reported by user.
- Suites 1–42: previously user-confirmed PASS in this validation campaign; see VALIDATION.md for detailed evidence and limitations.
- All tests synthetic Python. No real CAN controller, real-time timing, motor output or physical STOP verified.

## Decisions
- Required Forma peers are jointly gated; missing/unready/stale peer denies group authority.
- Reauthorization is explicit, not automatic on recovery.
- Invalidation discards queued synthetic control commands; old generation must not replay.
- Existing suite 44 adapter is a separate scheduler, not SharedCanBus control-path integration.
- HLDocS stable reference is v0.6.1 (HLDocS main); v0.7.0 develop is under reconstruction.
- Maintain Worklog as the source of truth for work continuity, rather than chat memory.

## Pending
- Suite 47 deterministic boundary-injection test user-confirmed PASS (4/4) on 2026-10-18, with four preceding suites PASS (16/16). Injection occurs between protocol dispatch and control eligibility check, not at actual hardware transmit.
- Suite 48 per-control-frame synthetic revocation test user-confirmed PASS (4/4) on 2026-10-18, with suites 47 and 46 regression PASS (8/8). Earlier injection clock regression corrected to 0.06. An already dispatched frame is not retractable; no physical CAN atomicity is claimed.
- Suite 49 test_authority_shared_bus_partial_command.py user-confirmed PASS (4/4) on 2026-10-18, with suites 48/47/46 regressions PASS (12/12). A test-only Reassembler represents the receiver, not actual Forma firmware. It checks complete 110-byte payload versus interrupted two-fragment transfer and partial-buffer discard.
- Suite 50 FormaCommandReceiver test-only model user-confirmed PASS (5/5) on 2026-10-18, with suites 49/48/47 regressions PASS (12/12). It gates each fragment and completed command on generation, deadline, and current link authority; acceptance is abstract and never motor execution.
- Suite 51 synthetic receiver replay and partial timeout test user-confirmed PASS (5/5) on 2026-10-18, with suites 50/49/48 regressions PASS (13/13). Completed transfer IDs and expired partial IDs are retained per receiver instance, with no persistence, wraparound strategy, or real firmware protection claimed.
- Suite 52 bounded replay-history / ID-wrap / fresh-generation receiver test user-confirmed PASS (5/5) on 2026-10-18, with suites 51/50/49 regressions PASS (14/14). No eviction within generation; exhausted receiver denies new commands until a new generation and receiver instance. Default cap 65536 entries; bounded but memory budget and embedded implementation unverified.
- Receiver ID lifecycle review added at prototype/runtime-invalidation-events/RECEIVER_ID_LIFECYCLE.md (2026-10-18). Identified shared global 65536-key budget, per-source namespace, theoretical bitmap sizing, required explicit reauthorization and unverified epoch authenticity. Suite 53 implementation pending design gate.
- Suite 53 receiver_generation_registry.py and test_receiver_generation_registry.py user-confirmed PASS (5/5) on 2026-10-18, with suites 52/51/50 regressions PASS (15/15). Process-local generation registry prevents same-generation history reset, requires explicit authorization before fresh bind, and tests global capacity across two sources. Registry itself is volatile and does not authenticate or persist generations.
- Suite 54 SQLite-backed durable_receiver_generation_registry.py and test_durable_receiver_generation_registry.py user-confirmed PASS (5/5) on 2026-10-19, with suites 53/52/51 regressions PASS (15/15). Explicit initialization, committed generation insert before receiver activation, reopen reuse denial, missing/corrupt schema fail-closed. No physical power-loss durability or cryptographic epoch authenticity verified.
- Suite 55 test_durable_receiver_generation_crash.py user-confirmed PASS (4/4) after contextlib.closing fix on 2026-10-19. Windows WinError 32 during temporary-file cleanup resolved. Forced child exit tests cover before/after SQLite COMMIT and replay refusal after reopen; no physical power-loss or fsync durability claim.
- Suite 56 integrity checks in test_durable_receiver_generation_integrity.py user-confirmed PASS (5/5) on 2026-10-19, with suites 55/54/53 regressions PASS (14/14). Startup validation refuses empty or non-TEXT stored generation values; fixtures also cover truncated database, incompatible schema and valid existing history. SQLite quick_check and schema checks are not a cryptographic anti-rollback guarantee.
- Suite 57 coherent rollback reproduction (test_durable_receiver_generation_rollback.py, GENERATION_ROLLBACK_BOUNDARY.md) user-confirmed PASS (5/5) on 2026-10-19, with suites 56/55/54 regressions PASS (14/14). Restored coherent snapshot passes SQLite validation and permits old generation rebind. Independent witness is a test oracle only, not a production security mechanism.
- Suite 58 simulated independent monotonic witness and guard (monotonic_generation_guard.py, test_monotonic_generation_guard.py) user-confirmed PASS (5/5), with suites 57/56/55 regressions PASS (14/14). Witness advances before SQLite generation+anchor commit; a failed reservation strands the system closed. Fixture witness is assumed independent/non-rollbackable, not trusted hardware; no automatic recovery.
- Suite 59 subprocess crash-window fixture (monotonic_generation_crash_worker.py, test_monotonic_generation_crash.py, MONOTONIC_WITNESS_CRASH_BOUNDARY.md) user-confirmed PASS (3/3), with suites 58/57/56 regressions PASS (15/15). FileWitness is untrusted, process exit is not physical power loss; recovery remains fail-closed and manual policy unspecified.
- Suite 60 witness file validation, malformed/missing/mismatched witness checks, and coherent two-store rollback limitation (test_monotonic_witness_integrity.py, WITNESS_INTEGRITY_BOUNDARY.md) user-confirmed PASS (5/5), with suites 59/58/57 regressions PASS (13/13). Ordinary file witness is not trusted anti-rollback storage.
- Suite 61 requirements draft (TRUSTED_WITNESS_REQUIREMENTS.md) expanded with provisional per-Forma protected witness ownership and all-required-peers group authorization (MULTI_FORMA_WITNESS_DESIGN.md). Hardware feasibility, authentication, group-commit protocol, and service recovery require review; **not** an implemented/tested 61st suite. Suites 1–60 remain the last user-confirmed validation count.
- Suite 62 synthetic multi-Forma group reservation prototype user-confirmed PASS (5/5), with suites 60/59/58 regressions PASS (13/13) on Windows 2026-10-21. This is not authenticated distributed group commit or physical motor inhibition.
- Suite 63 subprocess coordinator crash windows user-confirmed PASS (3/3) on Windows 2026-10-21, with suites 62/60/59 regressions PASS (13/13). Crashes after first and after both local reservations do not restore group authority. **Does not test peer-local group-commit enforcement.**
- Suite 64 peer-local synthetic group-commit gate user-confirmed PASS (5/5) on Windows 2026-10-21, with suites 63/62 regressions PASS (8/8). Dict proof is forgeable and not wired to FormaCommandReceiver.receive().
- Suite 65 optional receiver-local group gate integration and six checks added (forma_command_receiver.py, test_forma_receiver_group_gate.py, FORMA_RECEIVER_GROUP_GATE_BOUNDARY.md); Windows validation confirmed 2026-10-22 (6/6), with suites 64/50 regressions PASS (5/5 each). Optional gate is bypassable in legacy mode; no cryptographic proof or physical motor inhibit.
- Review prototype boundaries and create HLDocS-compliant spec/testspec and traceability documents after checking the complete template/prompt and document-type prerequisites; this Worklog is an operational state record, not a declaration of document compliance.
- Align outdated introductory status text in VALIDATION.md after the documentation consolidation.
- Real hardware integration, authenticated peers, physical STOP, timing, watchdog, CAN bus-off and actuator inhibition remain unverified.


## Suite 66 design decisions (2026-10-23; implementation pending)
- Forma units remain freely interchangeable and combinable; use one common firmware/receiver rather than production/test firmware variants.
- Maintenance entry disables normal group control and starts with motor drive denied.
- Maintenance safety-clearance approval is per-Forma, remains valid until maintenance exit unless invalidated sooner by fault, communication loss, generation change, reboot or loss of safety conditions.
- Each motor-drive operation requires a separate, scope-limited authorization (target, mode, direction/range and applicable limits); an authorization cannot be reused for a different operation.
- Each Forma makes the final decision using its own safety-clearance state and unit-specific limits; Main requests but cannot override.
- Runtime scope, cancellation, concurrent operations and authority proof representation still need detailed design and test cases. Synthetic Python checks cannot establish real actuator safety.
- No implementation or tests for suite 66 have yet been run.

- Suite 66 concurrent maintenance operations decision (2026-10-23): choose option B. Each operation has independent authorization; Forma itself determines simultaneous eligibility against actuator overlap, mechanical interference, aggregate power/current/torque and unit-specific concurrency limits. Re-evaluate when adding operations and while running; revoke affected operations or all when safe isolation cannot be demonstrated. Detailed rules/test cases pending; no code implementation or validation yet.

- Suite 66 stop-scope decision (2026-10-24): conditional local stop with fail-closed fallback. Unit-wide faults, unknown impact, link loss, generation changes and maintenance exit revoke all operations; local faults may revoke only affected operations if the Forma itself positively establishes safe continuation of the others. Stop request is not proof of physical stop. Proceed with 66-A maintenance/clearance synthetic state model and test specification before code.

- Suite 66-A Windows user-confirmed PASS (2026-10-24): py_compile for forma_maintenance_state.py and test_forma_maintenance_state.py succeeded; all 10/10 synthetic maintenance/clearance state checks PASS (66-A-01..10); git status clean on develop at 142e6e5. These tests do not validate hardware drive inhibit, authenticated clearance or actual STOP. Next: design 66-B per-operation authorization with scope, one-shot consumption, generation/session binding and revocation; test-first.

- Suite 66-B Windows user-confirmed PASS (2026-10-24): py_compile of 66-A/66-B model and tests succeeded; 66-A regression 10/10 PASS and 66-B operation authorization 11/11 PASS (21/21 total). Git status clean at develop a113b70. Includes scope equality, one-shot grant, session/generation binding and clearance revision checks. This is synthetic authorization state only, not motor actuation, safety monitoring, concurrent-operation evaluation or authenticated wire authority. Next: design/test 66-C unit-specific FormaSafetyPolicy interface, with test-first cases and fail-closed behavior.

- Suite 66-C Windows user-confirmed PASS (2026-10-24): py_compile for 66-A/B/C models and tests succeeded; 66-A 10/10, 66-B 11/11, 66-C 10/10, total 31/31 synthetic checks PASS; git status clean on develop at 0edcf19. FormaSafetyPolicy covers fixture-specific clearance conditions, actuator/mode/bounds and fail-closed exceptions via PolicyGuardedOperations. No hardware sensors, actuator drive, physical STOP, concurrent-interference or aggregate-load proof. Next: design 66-D concurrency, interference, aggregate-load and stop-scope checks test-first.

- Suite 66-D Windows user-confirmed PASS (2026-10-24): 14/14 synthetic concurrent-operation tests passed at develop 2da2998; git status clean. Includes aggregate load, interference, local isolation, fail-closed stop, grant revocation and latched halt. Prior 66-A 10/10, 66-B 11/11, 66-C 10/10 separately confirmed; cumulative 45 checks confirmed across runs, not a fresh full-suite run on 2da2998. No hardware, true parallelism, real physical stop, authenticated transport or measured real load. Next: 66-E receiver integration, test-first.

- Suite 66-E Windows user-confirmed PASS (2026-10-24): receiver integration 12/12 synthetic checks PASS at develop 5dac115; git status clean. 66-A 10/10, 66-B 11/11, 66-C 10/10, 66-D 14/14 previously confirmed; 57/57 cumulative across runs, not fresh full-suite execution at 5dac115. Receiver routes requests; per-Forma maintenance/policy/one-shot grant/concurrency gate makes final synthetic decision; unapproved Forma fixture isolated from independent Forma test. No real receiver firmware, authentication, transport, hardware interlock, physical actuation or real-world safety proof. Next: receiver–Forma communication boundary, request identity, invalidation on disconnect (test-first).

- Suite 66-F Windows user-confirmed PASS (2026-10-24): py_compile 66-F model/test succeeded; 66-F 13/13, regression 66-A 10/10, 66-B 11/11, 66-C 10/10, 66-D 14/14, 66-E 12/12; total 70/70 synthetic checks PASS in one Windows run at develop 748fa17; git status clean. Synthetic boundary checks explicit link state, request-ID replay prevention, generation mismatch, per-Forma disconnect invalidation, reconnection without authority revival, and independent Forma routes. Not actual network transport, authentication, timing, concurrency or hardware STOP. Next: 66-G timeout detection and explicit safe recovery protocol (test-first).

- Suite 66-G Windows user-confirmed PASS (2026-10-24): py_compile 66-G model/test succeeded; 66-G 14/14 and regressions 66-A 10/10, 66-B 11/11, 66-C 10/10, 66-D 14/14, 66-E 12/12, 66-F 13/13; 84/84 synthetic checks PASS in one Windows run at develop d12f8fa; git status clean. Logical-clock heartbeat, per-Forma timeout, latched stop, fresh-generation fixture replacement and fresh grants validated synthetically. No real clock scheduling, delayed/lost packets, network authentication, firmware, physical STOP or actual recovery safety proof. Next: delayed/lost packet and timeout boundary tests (test-first).

- Suite 66-H Windows user-confirmed PASS (2026-10-24): py_compile 66-H model/test succeeded; 66-H 14/14 plus regression 66-A 10/10, 66-B 11/11, 66-C 10/10, 66-D 14/14, 66-E 12/12, 66-F 13/13, 66-G 14/14; total 98/98 synthetic checks PASS in one Windows run at develop 4feb349; git status clean. Deterministic packet arrival/loss/reorder, duplicate sequence rejection, deadline-priority timeout, stale traffic rejection, per-Forma isolation. No authenticated physical transport, sequence wrap, actual packet scheduling or hardware STOP. Next: protocol requirements and security/fault-model gap review before implementation.

- Suite 66-I design-only protocol review added (2026-10-24): prototype/runtime-invalidation-events/FORMA_COMMUNICATION_PROTOCOL_REQUIREMENTS.md. Documents provisional envelope, authenticated processing order, timeout/STOP ownership, replay/fragmentation, maintenance/group-gate integration, trusted epoch gaps and architecture gates. **No 66-I tests run; no wire/firmware implementation or physical safety claim.** 66-A–H remain user-confirmed 98/98 synthetic checks. Next: 66-J design gate on transport topology, authenticated epoch ownership and Forma-local watchdog/physical STOP responsibilities.

- Suite 66-J design-only architecture proposal added (2026-10-26): prototype/runtime-invalidation-events/FORMA_COMMUNICATION_ARCHITECTURE.md. Proposes Main-request/Receiver-gate/Forma-final-authority topology, independently owned Forma watchdog and STOP latch, separate device identity/boot epoch/session/clearance, recovery gates, cross-suite integration, and open CAN-FD/physical inhibit/authentication/timing decisions. **No 66-J tests or hardware work performed; no physical STOP proof.** 66-A–H remain user-confirmed 98/98 synthetic checks. Next 66-K hardware/topology/trust-anchor design gate.

- Suite 66-K design options added (2026-10-29): prototype/runtime-invalidation-events/FORMA_HARDWARE_BOUNDARY_OPTIONS.md. Provisional topology A (Main gateway + shared CAN-FD), stop architecture K2 (external watchdog + default-off inhibit), and trust-anchor comparison T2/T3; all require explicit approval and hardware evidence. K1 is insufficient as an independent safety mechanism; external watchdog alone does not prove STO or safe mechanical stop. **No 66-K tests, component selection or physical validation.** User-confirmed 66-A–H remains 98/98 PASS. Next: approve architecture options, then derive measurable 66-L interfaces and tests.

- Suite 66-K architecture direction user-approved (2026-11-04): A (Main gateway + shared CAN-FD), K2 (external watchdog + default-off drive inhibit), T2-first (MCU-protected keys/boot/epoch where verified), with T3 external secure element retained for full-cost and security comparison. Updated FORMA_HARDWARE_BOUNDARY_OPTIONS.md with manufacturer reference pricing and STM32H5 feature caveats. **No part selected, no physical safety proof; 66-L MCU/watchdog/inhibit requirements and concrete BOM comparison pending.**

- Suite 66-L requirements draft added (2026-11-04): prototype/runtime-invalidation-events/FORMA_MCU_SELECTION_REQUIREMENTS.md. A+K2+T2-first baseline; manufacturer-backed shortlist STM32H533, STM32H573, NXP S32K344; mandatory CAN-FD, motor I/O, external watchdog/inhibit, secure boot, protected epoch and comparable BOM gates. No exact SKU selected or tests performed. Next confirm per-Forma motor/sensor configuration before pin allocation and unit cost.

- Suite 66-L user-approved motor-channel policy (2026-11-05): Option B, variable motor-control channel count by Forma type, with shared firmware behavior/protocol and Forma-specific hardware descriptors. Updated FORMA_MCU_SELECTION_REQUIREMENTS.md. No per-Forma channel numbers or MCU part numbers fixed; no new tests. Next determine direct MCU motor control versus external driver/controller peripheral architecture before exact pin budgeting.

- Suite 66-L user-approved A/B hybrid motor control (2026-11-05): direct Forma MCU control (A) and driver-assisted control (B) may coexist within a single Forma and vary by channel. Forma-local authorization/STOP and external K2 inhibit remain mandatory. Updated FORMA_MCU_SELECTION_REQUIREMENTS.md; no MCU/driver selected or tests performed. Next: channel capability descriptor and hardware inhibit test requirements.

- Suite 66-L user-approved per-loop control ownership (2026-11-05): each motor channel may assign current, velocity and position loops independently to Forma MCU or capable driver/controller IC; mixed ownership within a channel is allowed, unsupported/conflicting assignments rejected without arming. Updated FORMA_MOTOR_CHANNEL_DESIGN.md. Descriptor details and numbered test cases remain proposals; no tests executed. Next decide explicit DISABLED representation for absent loops before schema freeze.

- Suite 66-L user-approved explicit disabled loop policy (2026-11-05): each current/velocity/position owner field is mandatory and takes FORMA_MCU, DRIVER_IC or DISABLED; omitted field invalid; disabled loops cannot receive matching commands or silently fall back. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-013–015 tests (15 total proposals). No test implementation or execution; next define valid command modes and cross-loop compatibility before schema freeze.

- Suite 66-L user-approved command-capability validation (2026-11-05): each command mode requires an explicitly supported and verified loop/drive path; commands targeting disabled/unsupported loops rejected at descriptor and runtime; no implicit fallback. Current loop DISABLED may be viable only with separately verified electrical protection/drive. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed compatibility matrix and 66-L-CH-016–018 (18 test proposals total). No tests executed. Next decide explicit allowlist plus derived capability intersection.

- Suite 66-L approved environment/safety/channel separation (2026-11-06): BENCH/SUPPORTED/FREE_STANDING environment is independent of NORMAL/DEGRADED/PROTECTIVE_ACTION/INHIBITED Forma state and AVAILABLE/UNAVAILABLE/FAULTED channel state. Bench mode alone never bypasses fixture checks, grants or K2 inhibit. Earlier recommendation of mandatory entire-Forma rejection on any unsupported allowlisted command superseded; verified safe isolation needed. Updated FORMA_MOTOR_CHANNEL_DESIGN.md; proposed 66-L-CH-023–027 (27 total), no tests run. Next approve evidence requirements for bench fixture/support verification.

- Suite 66-L approved BENCH fixture declaration option A (2026-11-07): operator explicitly declares BENCH via authenticated maintenance-style command; no mandatory hardware fixture detector. Declaration is context only, not physical proof, motor authorization or K2 bypass. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-028–031 (31 total, not executed). Next: agree BENCH declaration lifetime/revocation behavior.

- Suite 66-L approved BENCH lifetime A+B (2026-11-07): operator declaration persists until explicit revocation but invalidates on Forma restart or termination of its maintenance session; no inheritance across sessions and no automatic rearm. Transient message delay alone does not revoke BENCH, while independent communication safety gates remain active. Updated FORMA_MOTOR_CHANNEL_DESIGN.md; proposed 66-L-CH-032–036 (36 total, none executed). Next: session-end evidence versus communication-loss policy.

- Suite 66-L approved BENCH communication-loss behavior (2026-11-09): loss/delay alone retains BENCH context; Forma-local communication watchdog independently restricts drive, no automatic rearm after reconnect; confirmed maintenance session expiry/revocation/end clears BENCH, as does Forma reboot. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-037–041 (41 total, none implemented/executed). Open: locally verifiable session termination/expiry during partitions.

- Suite 66-L approved locally verifiable maintenance-session expiry (2026-11-16): authenticated session validity/expiry delivered to Forma at establishment; local expiry works during link loss, authenticated end/revocation clears BENCH upon receipt, renewal requires validation, watchdog/K2 independent. No expiry duration or clock model selected. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-042–047 (47 total; none executed). Next choose monotonic lease vs absolute expiry and reset/clock assumptions.

- Suite 66-L approved Forma-local monotonic maintenance lease option B (2026-11-17): authenticated duration measured from Forma acceptance using local monotonic time, no absolute clock synchronization; expiry invalidates session/BENCH, reboot discards lease, verified renewal only, clock-integrity failure fails closed, watchdog/K2 independent. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-048–053 (53 total; none implemented/executed). Next: lease duration bounds and renewal/drift policy.

- Suite 66-L approved configurable bounded maintenance lease option B (2026-11-18): operator-initiated explicit authenticated renewal only, configurable duration capped by system maximum, expired session cannot be revived, heartbeat does not extend, renewal cannot rearm motors or override STOP/K2. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-054–059 (59 total; none implemented/executed). Next decide renewal deadline calculation; numerical limits still open.

- Suite 66-L approved lease renewal deadline option A (2026-11-22): authenticated renewal accepted before expiry sets new deadline to Forma monotonic acceptance time plus bounded duration, discarding unused prior lease; invalid/replayed renewals do not change deadline. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-060–064 (64 total, none implemented/executed). Next decide cumulative maximum session lifetime versus indefinite explicit renewals.

- Suite 66-L approved no cumulative maintenance-session lifetime cap option A (2026-11-23): session may continue through repeated authenticated explicit renewals while each bounded lease remains valid; no cumulative session maximum. Expiry, revocation/end, Forma restart invalidate BENCH; watchdog/STOP/K2 and motor grants remain independent. Updated FORMA_MOTOR_CHANNEL_DESIGN.md with proposed 66-L-CH-065–069 (69 total; none implemented/executed). Next: who configures and distributes per-lease maximum/default duration.

- Suite 66-L approved common communication-loss safety behavior (2026-11-23): normal and maintenance/BENCH modes share Forma-local communication watchdog and validated safe-stop policy; recovery never automatically rearms. Maintenance is an authorization/environment concern, not a separate communications safety mechanism. Sections 12–16 lease design flagged for duplication review against existing session/authorization lifecycle; no lease removal approved. Updated FORMA_MOTOR_CHANNEL_DESIGN.md; proposed 66-L-CH-070–072 (72 total; none implemented/executed). Next inspect current session code/spec and propose simplification.

- Suite 66-L lease simplification approved and applied (2026-11-23): reviewed current develop synthetic 66-A maintenance state, 66-C/D grants/stop, 66-E receiver, 66-F link invalidation/replay, and 66-G logical timeout. Removed former mandatory design Sections 12–16 lease/renewal rules from FORMA_MOTOR_CHANNEL_DESIGN.md, replaced with Section 12 reconciliation and retained Section 17 common safety policy. Retired never-implemented 66-L-CH-042–069 (IDs not reusable); 44 active proposed IDs remain (001–041, 070–072), none implemented/executed. Authentication, disconnected remote revocation and reconnection authority are OPEN 66-I/J/K security/interface work, not proven by synthetic code or watchdog.

- Approved shared upper/lower state reconciliation (2026-11-24): 66-I §8, 66-J §9, 66-L §18 updated. Main owns maintenance-session validity; Forma queries upper authority on detected message gaps, reconnect, epoch change, restart or mismatch. Unconfirmed dependent authority fails closed; local safety and STOP recovery remain independent. No separate lease. 44 active 66-L proposed tests unchanged; common protocol tests to be specified in 66-I/J. Next review existing continuity/ordering design for minimal gap detection and reconciliation scope; no implementation.

- Approved sequence scope option B (2026-11-25): 66-I §2/§9 and 66-J §3/§10 updated. Independent authenticated sender + logical destination + session/epoch sequence scopes, including group/broadcast; no message-type subdivision. Request-ID scope unchanged. Next resolve continuity evidence for terminal gaps across scopes and initial/group membership baseline; no implementation or test execution.

- Approved heartbeat continuity evidence option B (2026-11-25): 66-I §9/§10 and 66-J §11 updated. Individual authenticated heartbeat carries latest transmitted sequence watermarks for relevant logical destination scopes, including group/broadcast. Terminal gaps trigger common reconciliation; no mandatory separate heartbeat per scope or ACK per state change. Next resolve ordering and initial/group membership baseline; payload and timing open. No implementation or test execution.

- Approved initial sequence baseline option A (2026-11-25): 66-I §11 and 66-J §12 updated. Shared reconciliation obtains authoritative current state and corresponding sequence baseline on startup, reconnect, group entry, gap or epoch change; no separate initialization notification or first-message baseline inference. Dependent operations denied until confirmed. Next resolve snapshot/notification ordering and concurrent changes; no implementation or test execution.

- Approved concurrent state reconciliation option A (2026-11-25): 66-I §12 and 66-J §13 updated. Obtain consistent authoritative state/baseline(s), compare with observed notifications in matching scopes, reject inconsistent/stale snapshots and query again while dependent operations remain restricted. No mandatory dedicated notification buffer or upper-state freeze. Cross-scope consistency, retry bounds and timing remain open; no implementation or test execution.

- Approved reconciliation retry option B (2026-11-25): 66-I §13 and 66-J §14 updated. Progressively increase retry intervals to a bounded maximum, then continue while reconciliation is necessary; no retry-count cutoff. Maintain dependent-operation restrictions and independent watchdog/STOP/K2; no automatic rearm. Numerical timing remains open. Next review cross-scope consistency and heartbeat/data ordering; no implementation or test execution.

- Approved generic state revision deferral option A (2026-11-27): 66-I §14 and 66-J §15 updated. Existing clearance revision/session/epoch/generation/sequence/request-ID mechanisms retained; introduce generic state revision only for a concrete unmet requirement. Cross-destination conflicting writes remain a functional design concern, not proven resolved. Next review heartbeat/data ordering and scope membership. No implementation or test execution.

- Approved heartbeat/data ordering option B (2026-11-27): 66-I §15 and 66-J §16 updated. Immediately restrict dependent operations on heartbeat watermark mismatch, allow bounded short wait for in-flight data, query if consistency is not established. Independent watchdog/STOP/K2 and grant invalidation remain effective. Timing open; no implementation or test execution.

- Approved group membership ownership option A (2026-11-27): 66-I §16 and 66-J §17 updated. Main owns membership, Forma retains confirmed membership; shared reconciliation establishes membership and sequence baseline, departure invalidates dependent grants. Membership does not grant drive. No implementation or test execution.

- Approved sequence exhaustion policy option A (2026-11-27): 66-I §17 and 66-J §18 updated. Renew authenticated session before exhaustion, prohibit same-session wrap, use existing reconciliation and fresh authorization. Width/threshold and group/broadcast session transition details remain open. No implementation or test execution.

- Approved logical destination session scope option B (2026-11-27): 66-I §18 and 66-J §19 updated. Individual Forma/group/broadcast sessions independently managed; renewal scope distinct from safety impact. Group/broadcast authentication and establishment remain open. No implementation or test execution.

- Approved request-ID scope option B (2026-11-28): 66-I §2/§19 and 66-J §3/§20 aligned. Authenticated sender/logical destination/communication session uniqueness; retired-session history discard conditional on old-session rejection. No automatic cross-session re-execution. Allocation and bounded ledger details remain open. No implementation or test execution.

- Approved bounded request-ID history option B (2026-11-28): 66-I §20 and 66-J §21 updated. Monotonic allocation, bounded history and rejection boundary, no duplicate execution or same-session wrap, renew before exhaustion. Share sequence tracking storage where correctness permits. Sizing and exact retry/response behavior open. No implementation or test execution.

- User approved general-purpose fault-oriented baseline and common power-on initialization option A (2026-11-29). Internal cryptographic authentication/signatures/key management and intentional compromise resistance are not mandatory; external communication security belongs at its boundary. Reassess independent persistent generation management, trusted witness and durable generation history for removal, only reconsider on a concrete unmet requirement. Common initialization covers power-on, hot plug, firmware update and abnormal restart; old grants invalidated, fresh session and reconciliation required, no automatic drive. Stale queued messages and session-ID reuse remain unresolved. Canonical Japanese communication policy updated; prior detailed design notes require reconciliation. Historical test evidence retained; no implementation or test execution.

## Next action
1. Read latest develop design notes and VALIDATION.md; preserve existing regression evidence.
2. Review suites 53–61 fault objectives against common initialization and session freshness; then review 62–65 and reconcile 66-I/J/K/L with the approved baseline.
3. Keep hardware/security validation separate from synthetic results and prepare HLDocS specification/testspec after design approval.
