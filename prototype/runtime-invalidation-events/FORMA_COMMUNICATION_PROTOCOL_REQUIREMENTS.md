# Suite 66-I — Forma communication protocol requirements (design review)

Status: PROVISIONAL / DESIGN ONLY (2026-10-24). No implementation or 66-I PASS claim.
Scope: Main/Receiver ↔ Forma control/maintenance boundary, drawing on suites 50–65 and 66-A–H.
Reference: HLDocS v0.6.1; this review note is **not** a formal HLDocS specification or testspec.

Baseline revision (2026-12-05): apply the approved [communication policy](../../docs/ja-JP/基本方針/データ連携・通信.md), Sections 16.1–16.3. Internal cryptographic authentication, intentional compromise resistance and protected persistent generation witnesses are not mandatory. Peer/configuration checks and integrity validation do not prove cryptographic identity. Independent safety enforcement remains mandatory. Historical synthetic evidence is unchanged; replacement validation is pending.

## 1. Safety and authority boundaries
- Each Forma independently validates maintenance state, clearance, operation scope, mechanical interference, aggregate load, current session and local faults. Main/Receiver may request, never override.
- Normal group control and maintenance control are distinct mutually exclusive modes. Maintenance entry revokes group authority and denies normal drive. Maintenance exit invalidates maintenance clearance and all outstanding grants.
- Suite 65 receiver group gate is optional for legacy compatibility; this is a **bypass risk**. Production paths MUST require the applicable group gate; no absent-gate permissive default.
- Logical acceptance of a command, a stop request, or a timeout does **not** prove actuator power has been removed. A Forma-local watchdog/drive-inhibit path must be verified independently of Main.

## 2. Provisional wire envelope (not frozen)
| Field | Purpose | Mandatory constraint |
| --- | --- | --- |
| protocol_version | reject incompatible peers | exact supported version; fail closed |
| routing/direction | identify communication direction and scope | exact fields open; Unit ID and Serial Number are not mandatory packet fields |
| session_id | dynamic communication address | Main-assigned, unambiguous active binding; no mandatory random ID or persistent epoch |
| message_type | heartbeat, maintenance entry/exit, clearance, authorize/start/finish, stop, ack, fault | strict allowlist; mode-specific |
| request_id | correlate one-shot request and response | unique per validated sender+logical destination+communication session, bounded history |
| sequence | anti-replay/order | monotonic per validated sender + logical destination + session; rollover policy required (Section 17) |
| operation_id, scope | scoped authorization | target/mode/bounds; policy-specific additional constraints |
| deadline / freshness | reject delayed commands | monotonic local receive clock; bounded skew assumptions |
| authorization_reference | bind start to issued approval | binds Forma, session, clearance revision, operation and scope |
| integrity | detect communication corruption | verify **before** state transitions or heartbeat refresh |
| response_status | accepted/rejected/invalidated and reason | ACK is not evidence of physical actuation/stop |

No encoding, bit width, CAN-FD frame fragmentation, cryptographic primitive, key management, or wire compatibility is selected here.

## 3. Message processing order (normative design intent)
1. Validate frame length, version, fragmentation/reassembly completeness and message schema.
2. Validate source, destination, applicable session and integrity; reject invalid messages **without refreshing liveness**.
3. Check Forma-local watchdog deadline using monotonic receive time; at exact deadline, timeout wins.
4. Check current session and replay/sequence/request-ID ledger; reject stale or duplicate messages.
5. Check mode-specific authority: normal group gate **or** maintenance clearance plus scoped one-shot grant.
6. Evaluate Forma-local limits and runtime safety evidence; only then consider control execution.
7. Record result and audit evidence. ACK means protocol decision only, not motor feedback.

### Fragmentation
- A partial CAN-FD transfer is never a command. Bind every fragment to source, session, transfer ID, fragment index/count and payload length/integrity.
- Expired, conflicting, duplicated or incomplete reassembly is discarded; a late final fragment must not revive it.
- Resource exhaustion must fail closed (bounded buffer, per-source quota, timeout).

## 4. Failure and recovery policy
| Condition | Required behavior |
| --- | --- |
| Missing heartbeat / bus-off / link loss | Forma-local watchdog invalidates grants, stops applicable drive; no Main-only dependency |
| Delayed, duplicated, reordered message | reject stale/replayed operation; never extend liveness on invalid traffic |
| Peer/context validation failure / bad integrity | reject without extending watchdog or consuming valid grant |
| Peer restart / session change | invalidate old grants; require explicit rebind and clearance |
| Safety evidence lost / unknown telemetry | stop affected operations only if Forma can prove isolation; otherwise all |
| Stop-latched unit reconnects | remain stopped; reconnection cannot reset latch |
| Safe recovery | physical stop confirmation, fault diagnosis, operator/service policy, fresh session, fresh clearance and new operation grants; no automatic rearm |
| Runtime restart / lost volatile state | common initialization, discard old grants and establish fresh session; no restoration from saved runtime history |

## 5. Gaps found in synthetic prototypes
- 66-F/G/H use caller-supplied strings and counters, no authentication, key rollover, or trusted monotonic epoch.
- 66-H uses strictly increasing integer sequence numbers without wrap handling; its queue is unbounded and its event loop is serialized.
- 66-G's `recover()` swaps in a fresh in-memory fixture after evidence checks. This is **not** a physical recovery protocol, verified drive-inhibit reset, or attestation.
- 66-G `receive()` refreshes activity for successful operations only, while heartbeat has separate handling; the production liveness definition must be explicit.
- 66-F reserves rejected request IDs in a process-local unbounded set; bounded replay policy and session scope require integration.
- 66-H packets do not model authenticated ACK, malicious sources, fragmentation, bus arbitration, bus-off or concurrency.
- Suites 50–65 explore receiver fragments, replay, generation registry, durable witness, group commit; suite 65 gate is optional. Integration into one mandatory production command path is not verified.
- Some runtime controls are checked only at authorize/start; continuous local enforcement and actual motor inhibit need independent tests.

## 6. Design gates before wire/firmware implementation
- [ ] Define topology: Main ↔ Receiver ↔ Forma, trust zones, independent watchdog ownership, power-cut responsibility.
- [ ] Select transport (including CAN-FD bus loading and fragmentation) and maximum payload size.
- [ ] Define peer/configuration checks, Main-owned dynamic address allocation, discovery, reuse boundary and reset handshake.
- [ ] Define numeric protocol fields, byte order, serialization, length bounds, error codes, replay window and wrap/exhaustion.
- [ ] Establish quantitative watchdog/heartbeat/deadline budgets from measured worst-case bus and scheduling delays.
- [ ] Define local safety state machine, verified STOP feedback, independent power inhibit, service recovery authorization.
- [ ] Make normal group and maintenance gates mandatory and non-bypassable in the production receiver.
- [ ] Map suites 50–65 and 66-A–H to a unified end-to-end traceability matrix.
- [ ] Add fault-injection tests for malformed/invalid-context packets, reassembly, replay exhaustion, concurrency, bus-off, brownout, reboot and real hardware stop.
- [ ] Review HLDocS v0.6.1 prerequisites and create formal spec/testspec only after architecture choices are approved.

## 7. Next
66-J should be a **design gate**, not automatic implementation: decide transport/topology, session ownership and watchdog/STOP responsibilities first. No physical safety or cryptographic security claim from 98/98 synthetic PASS.

## 8. Approved shared state reconciliation (2026-11-24)

When continuity or consistency of upper-owned state cannot be established, the lower unit queries its authoritative upper controller. Triggers include detected message gaps (using validated sequence/continuity evidence), link recovery, upper session change, local restart and detected state mismatch. This is shared by normal and maintenance operation, not a maintenance-specific lease.

- Mark affected state unconfirmed and deny dependent operations until validated reconciliation completes. Invalidate affected grants and re-evaluate running operations under the existing local safety policy; if impact cannot be isolated, apply the existing conservative stop policy. A gap is not automatically equivalent to a watchdog timeout.
- Query/response must be validated, fresh, correlated and bound to the applicable peer, session and state scope. Missing/invalid/stale responses cannot establish validity. Reconciliation must not accept a stale snapshot over a newer change.
- State reconciliation does not reset STOP, restore old grants, bypass K2 or replace watchdog enforcement. No user-driven periodic renewal is required.
- Message scope, sequence-gap semantics, response versioning, concurrent changes, retries and encoding remain open design details.

Maintenance example: Main owns session validity; Forma queries it when uncertain. Same confirmed session may retain BENCH; ended/replaced session clears old BENCH. Forma restart never restores old BENCH. Local clearance and final operation authorization remain Forma-local.

## 9. Approved sequence scope (option B, 2026-11-25)

Sequence continuity is managed independently per validated sender, logical destination and applicable session. Opposite directions are independent. Unicast, group and broadcast logical destinations have distinct sequence scopes; message types do not subdivide a scope. A message to another destination must not create a false gap. Apply Section 8 when continuity is lost. Request-ID uniqueness follows Section 19.

Initial sequence baseline, group membership changes, terminal missing messages and heartbeat continuity evidence (resolved in principle by Section 10), wrap/exhaustion, and exact gap/reordering semantics remain open; a heartbeat in another scope alone cannot prove continuity. No wire encoding or implementation is approved here.

## 10. Approved heartbeat continuity evidence (option B, 2026-11-25)

Reuse the individual validated heartbeat to carry the latest transmitted sequence watermark for each relevant logical destination scope (including group and broadcast). Compare against the receiver's established continuity state for the same scope/session. Evidence of a missing message triggers the shared reconciliation mechanism in Section 8, including when no further message is sent in that scope. Separate periodic heartbeat per logical destination and acknowledgement of every state-change notification are not mandatory.

A watermark is evidence of sender progress, not proof of receipt or state validity. A stale watermark cannot roll back receiver state or establish reconciliation. Scope membership, initial baseline, ordering between heartbeat and data, precise watermark semantics, bounded payload and timing remain open. Integrity validation, local watchdog and STOP/K2 requirements remain unchanged. No implementation or test execution.

## 11. Approved initial sequence baseline (option A, 2026-11-25)

Use the shared upper/lower state reconciliation mechanism (Section 8) to establish the initial sequence baseline at startup, reconnect, group entry, detected gap or session change. Obtain authoritative current state and its corresponding sequence baseline for the applicable logical destination/session. Do not infer the baseline from the first received message or require a separate initialization notification. Until state and baseline consistency is established, dependent operations remain denied. A baseline does not restore grants or release STOP/K2. Exact snapshot consistency, concurrent updates, ordering and membership transition mechanics remain open.

## 12. Approved reconciliation during concurrent state changes (option A, 2026-11-25)

The upper authority obtains a consistent snapshot of current state and corresponding sequence baseline(s). The lower unit compares validated, correlated snapshot responses and observed change notifications within their respective logical destination/session scopes. Apply only when consistency can be established; never roll back a newer observed state or treat a known outstanding gap as resolved by an older snapshot. If consistency cannot be established, query again and maintain dependent-operation restrictions. No dedicated notification buffer or suspension of upper state changes is mandatory. Snapshot application does not restore grants or release STOP/K2. Cross-scope consistency, exact comparison rules, retry bounds and timing remain open; no implementation or test execution.

## 13. Approved reconciliation retry policy (option B, 2026-11-25)

Progressively increase the reconciliation retry interval up to a bounded maximum, then continue at that interval while reconciliation remains necessary. No retry-count cutoff or operator action is required for context reconciliation itself. Maintain dependent-operation restrictions until consistency is established; watchdog, STOP and K2 remain independent. Reconciliation never automatically rearms drive. Initial interval, increase algorithm, maximum interval and quantitative timing remain subject to communication performance and safety validation. No implementation or test execution.

## 14. Approved deferral of generic state revision (option A, 2026-11-27)

Do not introduce a generic state revision at this stage. Preserve clearance revision, session, sequence and request-ID responsibilities; independent persistent epoch/generation is not mandatory. Use existing local mode/authorization gates and shared reconciliation for uncertainty. Reconsider a state revision only when a concrete functional requirement cannot be satisfied by existing mechanisms. Cross-destination sequence numbers are not directly comparable; this decision does not establish ordering of conflicting writes across destinations. Such cases require explicit functional design before being allowed. No implementation or test execution.

## 15. Approved heartbeat/data ordering (option B, 2026-11-27)

When an validated heartbeat watermark indicates missing data in a matching scope/session, immediately mark affected state unconfirmed and apply Section 8 restrictions, grant invalidation and running-operation safety evaluation. Allow a bounded short wait for in-flight data before initiating reconciliation queries. If validated contiguous data arrives and establishes consistency within the wait, a query is unnecessary; otherwise initiate shared reconciliation and apply Section 13 retry policy. The wait must not delay independent watchdog, STOP or K2, or restore invalidated grants or automatically rearm. Quantitative wait duration and scheduling bounds remain open pending communication and safety validation. No implementation or test execution.

## 16. Approved group membership ownership (option A, 2026-11-27)

Main owns group membership information; Forma retains confirmed membership for itself. Use shared reconciliation to establish membership and the corresponding sequence baseline on entry or re-entry. Deny group-dependent operations until confirmed. On departure invalidate group-dependent grants and stop monitoring the group's sequence scope after departure is confirmed. Unknown membership triggers shared reconciliation and dependent-operation restrictions. Membership is distinct from group drive authorization and never grants drive by itself. No dedicated synchronization mechanism is required. Exact membership transition and wire details remain open. No implementation or test execution.

## 17. Approved sequence exhaustion policy (option A, 2026-11-27)

Renew the communication session before sequence exhaustion and establish a new sequence baseline through shared reconciliation. Never wrap a sequence within the same session; no dedicated sequence generation field is introduced. Preserve existing session-transition grant invalidation, reconciliation and fresh authorization requirements. If renewal fails or exhaustion is reached, fail closed for affected operations. Uninterrupted drive during session renewal is not guaranteed. Sequence width and renewal threshold remain open pending CAN-FD payload design; exact group/broadcast session transition mechanics remain open. No implementation or test execution.

## 18. Approved logical destination session scope (option B, 2026-11-27)

Manage communication sessions per logical destination: individual Forma, group, or broadcast scope. Session renewal is limited to the target logical destination; safety and authorization dependencies may require wider operation restrictions under existing local safety rules. Preserve session binding, sequence continuity, grant invalidation and reconciliation requirements. Group/broadcast session establishment mechanics remain open. No implementation or test execution.

## 19. Approved request-ID scope (option B, 2026-11-28)

Request-ID uniqueness is scoped to validated sender, logical destination and communication session, aligned with the sequence scope. Request IDs correlate requests/responses and prevent duplicate request processing; sequence numbers retain their independent continuity role. Independent allocation per destination is permitted. Retired-session duplicate history may be discarded only when old-session requests remain rejected. Existing operation authorization governs cross-session operation validity; never automatically re-execute old-session requests in a new session. Allocation, bounded ledger retention and exhaustion details remain open. No implementation or test execution.

## 20. Approved bounded request-ID history (option B, 2026-11-28)

Allocate monotonically increasing request IDs within each approved scope. Maintain bounded duplicate detection history and a rejection boundary: IDs older than the retained window must not become eligible for new execution after eviction. Never execute a duplicate request. Renew the communication session before ID exhaustion; no same-session wrap. Preserve sequence continuity and authorization checks independently; share storage with sequence tracking where correctness permits. Window size, ID width, data structure and exact response/retry behavior remain open pending resource and communication design. No implementation or test execution.

## 21. Common initialization and dynamic address lifecycle (revised 2026-12-09)

Apply canonical policy Sections 16.2–16.3. Main assigns dynamic Session IDs; Unit ID and Serial Number are obtained after communication establishment. Active bindings must be unambiguous. Random allocation, recent random-ID history and collision regeneration are no longer mandatory. Establishment does not imply readiness or drive authorization. Preserve ordering boundary, old grant invalidation, local safety and reconciliation. Discovery, address reuse, reserved values and allocation capacity remain open.

## 22. Approved session-transition ordering boundary (2026-12-09)

Preserve transmission and processing order across session transitions for each affected logical destination and dependency. Main stops admission of old-session work, cancels queued transmissions and retries, and confirms completion or cancellation of in-flight transmissions (including controller mailboxes and intermediate queues) before sending the new establishment request. Receiver and Forma preserve the boundary through receive queues, reassembly and dispatch; old work must not execute after the boundary. Apply the same invariant to restart, hotplug and update paths, including residual controller state. No mandatory fixed drain delay or additional generation identifier. If the boundary cannot be established, deny affected operation authorization; independent STOP/watchdog/K2 remain effective. Ordinary traffic priority and independent scopes remain permitted where the boundary is preserved. Establishment and reconciliation do not grant drive. Exact transport-specific completion/cancellation evidence and restart handling require design and SB-007 validation; physical serial transmission alone is insufficient.

## 23. Approved logical-destination establishment (option A, 2026-12-09)

Use a common establishment request/response for individual, group and broadcast sessions. Main sends to the logical destination; each required Forma responds individually. Retry only missing peers using the same session ID and original logical scope, with individual delivery distinct from the scope being established. Duplicate establishment must be idempotent within the same allocation; distinguish reuse of the same numeric address. Correlation and bootstrap routing require reassessment; no separate establishment request ID is mandated. Logical fields: message type, source, delivery destination, established logical scope, protocol version, session ID, integrity, and response result/reason. Encoding may share fields when unambiguous. Apply Section 22 ordering boundary before establishment, obtain and validate device identity/configuration/version after communication establishment and use existing reconciliation for state and baseline; readiness reported through existing heartbeat. No drive authorization until all required peers are confirmed ready and fresh authorization is granted. Group membership remains Main-owned; exact membership transition, retry timing and wire encoding remain open. No implementation or test execution.

## 24. Dynamic address baseline (2026-12-09)

Session ID is the dynamic address on established-session packets, not a physical identity or generation token. Main manages active bindings. Sections 9–23 retain their functional safety and scope objectives; any assumption that a changed numeric ID alone proves a new session, or that identity is known before initial establishment, is superseded. Bootstrap discovery and assignment, address reuse versus retransmission, group/broadcast addressing, direction encoding and sequence exhaustion renewal mechanics require detailed design. No implementation or test execution.

## 25. Mandatory session lifecycle conformance (approved option A, 2026-12-09)

Independent communication generation identifiers, generation identification protocol, counters and history are removed from the basic specification. Session lifecycle replaces their functional purpose. Forma must inhibit drive before establishment, invalidate old grants and discard pending old work at termination, initialize communication state on new establishment (including reuse of the same numeric address), never restore old grants on restart/update, and require fresh explicit authorization. Duplicate requests within the same allocation remain idempotent. Main must stop old admission/transmission/retries and never transfer old grants to a replacement. Integration must verify the Section 22 boundary across both peers and transport, including replacement and address reuse. If not established, deny affected authorization. Refer to mandatory conformance objectives in SESSION_BASELINE_VERIFICATION_REVIEW.md §5. No implementation or test execution.

## 26. Unassigned unit discovery triggers (approved option C, 2026-12-10)

Combine Main-initiated discovery at power-on/Main restart with Forma-initiated unassigned notification on attachment or local initialization. Both triggers enter the same Main-managed discovery and dynamic address assignment procedure. Periodic Main discovery during normal operation is not mandatory; lost notifications must be recoverable. Unit ID and Serial Number are acquired only after session establishment. Concurrent unassigned responders, temporary selection, collision resolution, notification retry and transport mapping remain open. No drive authorization during discovery. No implementation or test execution.

## 27. Multiple temporary discovery candidates (approved 2026-12-13)

Unassigned Forma generates and reports multiple indexed temporary values. Main selects an index/value pair unique among received lists and broadcasts it with proposed Session ID. Matching unassigned Forma participates in establishment. Candidates are volatile, bootstrap-only, not physical identity or generation. Count, width, response contention, identical lists and unseen responders remain open. Received-list uniqueness alone does not establish unique binding; inhibit drive until binding and readiness are verified.

## 28. Random discovery response delay (approved option A, 2026-12-13)

Unassigned Forma waits a randomized interval after discovery request before reporting indexed temporary candidates. Established Forma does not participate. Unassigned responders retry; random delay reduces contention but does not guarantee unique binding. Timing, retry intervals, transport-specific collision detection and ambiguous assignment recovery remain open. Existing drive inhibition remains mandatory.

## 29. Pre-allocation uniqueness (approved option B, 2026-12-16)

Confirm unique target selection using temporary discovery identifiers before assigning a Session ID. Duplicate assignment even temporarily is prohibited. No provisional Session ID state. If uniqueness cannot be confirmed, do not assign; retry discovery or selection. Unit ID and Serial Number remain post-establishment information. Random delay and candidate-list uniqueness alone do not prove unique physical selection. Concrete uniqueness mechanism and transport verification remain open.

## 30. Structural uniqueness requirement (approved option B, 2026-12-17)

Under normal operation, Session ID assignment must be structurally exclusive even when all temporary random candidates coincide. Random candidates and randomized delay remain discovery efficiency mechanisms, not proof of uniqueness. No assignment when exclusive selection cannot be established. Define transport/hardware assumptions and verify the mechanism before implementation; no specific mechanism selected.

## 31. Bootstrap unique identifier (approved option A, 2026-12-18)

Use a unique per-Forma bootstrap identifier for structurally exclusive selection before Session ID allocation. MCU-native UID is not required; ROM, OTP or provisioned nonvolatile storage are permitted. Uniqueness must be guaranteed within the supported connection domain by the identifier provisioning scheme. Unit ID and Serial Number remain post-establishment information. Bootstrap identifier format, provisioning and discovery transport details remain open. Reassess the need for random candidate lists; no removal approved yet.

## 32. Bootstrap identifier simplification and duplicate fault (approved 2026-12-18)

Remove multiple temporary discovery candidates, candidate indices and candidate regeneration from the basic discovery design, superseding §27 and related candidate references. Retain randomized response delay and discovery triggers. Use the unique bootstrap identifier for target selection. Duplicate bootstrap identifiers are provisioning faults requiring detection and a safety-stop mechanism; do not assign an ambiguous target. Human operators are responsible for correcting provisioning errors; no automatic identifier rewriting or reissuance. Detection mechanism, stop scope and recovery procedure remain open. Identical simultaneous responses on a shared bus cannot by themselves prove absence of duplicates; transport-specific detection capability must be verified.

## 33. Duplicate bootstrap identifier handling (approved 2026-12-18)

Detect duplicates by counting responses per bootstrap identifier within discovery and comparing against existing allocations. Retransmissions must not be mistaken for distinct responders. At startup or among unassigned responders, prohibit assignment to all units sharing a duplicate identifier. On hot attachment, preserve the established session and prohibit assignment to the newly attached duplicate. Duplicate-specific stop scope is limited to affected units; existing machine safety control handles dependent hazards. Human operators correct provisioning faults. Identical simultaneous frames may be indistinguishable; transport-specific detection and retransmission discrimination are mandatory verification gates. No assignment when exclusive selection is unconfirmed.

## 34. Duplicate identifier recovery (approved option A, 2026-12-19)

The operator disconnects the affected Forma, checks and corrects the provisioning fault, and reconnects it. Reuse normal discovery and common initialization; no dedicated fault-clear command or mandatory periodic recovery scan. Recheck duplicate status before assignment; unresolved duplicates remain inhibited. Preserve existing sessions of unaffected units and require fresh operation authorization. Transport-specific duplicate detection verification remains mandatory.

## 35. Dynamic Session ID allocation (approved option A, 2026-12-19)

Main assigns the lowest available Session ID to an exclusively selected unassigned Forma. Exclude reserved, allocated, and not-yet-safely-released addresses. Preserve existing allocations on attachment or removal. No allocation cursor or historical allocation ledger is required. If no eligible address exists, prohibit new assignment. Keep allocation state volatile. Reuse requires the previously approved session termination, authorization invalidation and communication ordering boundary. Release procedure, address space and wire details remain open.

## 36. Automatic Session ID release (approved option A, 2026-12-20)

After communication timeout, Main automatically releases the Session ID only after old-session termination and verified safe reuse conditions, including invalidation of old authorizations and requests and the communication ordering boundary. Timeout alone is insufficient. Ensure the former Forma cannot resume communication using the old binding. Hold the address unavailable if the boundary cannot be established. Reconnection uses ordinary discovery and allocation without restoring old authorization. Other allocations remain unchanged. No dedicated operator release action. Transport-specific release evidence remains a verification gate.

## 37. Fixed address ranges by destination type (approved option A, 2026-12-21)

Use one common address space with fixed ranges by destination type. Main Controller and broadcast use reserved fixed values; individual Forma and groups use separate dedicated ranges. The address value identifies the destination type without a separate type field. Preserve lowest eligible free address allocation for individual Forma. Maximum supported counts, numeric ranges, group allocation details, reserved bootstrap values and address width remain open.

## 38. Eight-bit communication address (approved option A, 2026-12-22)

Use an 8-bit common communication address space (256 values), including Session IDs, with fixed destination-type ranges per §37. Address capacity is distinct from achievable simultaneous control capacity, which depends on transport bandwidth, control period and processing resources. Exact range allocation and reserved values remain open; the illustrative 192 individual / 48 group / 16 other split is not yet normative.

## 39. Numeric address allocation (approved option A, 2026-12-22)

Assign 0x00 to unassigned Forma bootstrap traffic only (not an established Session ID), 0x01 to Main, 0x02 to broadcast, 0x03–0x0F reserved, 0x10–0xCF to individual Forma (192), and 0xD0–0xFF to groups (48). Reserved values are unavailable for normal communication. Group allocation lifecycle remains open. Address capacity is not guaranteed real-time control capacity.

## 40. Dynamic group address allocation (approved option A, 2026-12-23)

Main assigns the lowest eligible free group address within 0xD0–0xFF. Group definitions are independent of volatile communication addresses; saving a group definition does not persist its allocated address. Group creation and deletion do not renumber individual Forma sessions. Share allocation management with individual addresses where applicable. Group establishment, membership changes, release and safe reuse remain subject to existing reconciliation and ordering requirements; detailed lifecycle remains open.

## 41. Group membership changes (approved option A, 2026-12-23)

Preserve the group address when adding, removing or replacing members. Reuse existing membership update and reconciliation mechanisms. Invalidate operation authorizations for the old group composition and verify the communication ordering boundary so old requests cannot apply to the new composition. Permit fresh authorization only after confirmation of the new composition. Delete the group address binding only upon group deletion and verified safe release. Individual addresses and unrelated group addresses remain unchanged. Existing safety dependencies remain applicable.

## 42. Group address lifetime (approved option A, 2026-12-24)

Allocate the lowest eligible free group address upon registration of a group definition in the runtime. Retain the address even when no member Forma is connected. Release upon runtime deregistration only after verified safe release conditions. Address allocation is independent of operational readiness and authorization. No dedicated operator address management or group activation/deactivation action is required for allocation. Volatile bindings are discarded at power-off. Existing membership reconciliation and safety requirements remain applicable.

## 43. Full group membership notification (approved option B, 2026-12-25)

Main notifies each affected Forma of its complete current group membership using a 48-bit (6-byte) bitmap covering 0xD0–0xFF. Reuse the same representation for initialization, membership changes, reconnection and shared state reconciliation. No differential membership tracking or dedicated synchronization protocol is required. Preserve ordering, confirmation, grant invalidation and fresh authorization requirements. Exact bit ordering and wire encoding remain open.

## 44. Group membership update acknowledgement (approved option A, 2026-12-26)

Forma returns only the update result (success or failure) using the common response mechanism, without echoing the membership bitmap. Success means validated application of the notified membership, not mere receipt. Preserve response correlation, ordering, reconciliation and authorization restrictions. Exact bitmap bit ordering remains open.

## 45. Safe group address release (approved option B, 2026-12-27)

On group deregistration, require each former member's successful application of updated membership or verified safe termination of its individual session. Invalidate old group authorizations and requests and establish the communication ordering boundary before release. Timeout alone is insufficient. Retain the address unavailable while any required evidence is missing. Reuse individual session termination and ordinary reconciliation; no dedicated group deletion timeout mechanism.

## 46. Transport-independent logical protocol and transport-specific mapping (approved option C, 2026-12-28)

Define common logical packet semantics independently of physical transport. Permit transport-specific encoding, framing, fragmentation/reassembly, priority mapping and transmission integrity mechanisms, provided all common protocol semantics, safety, ordering and duplicate detection requirements are preserved. No universal binary representation is mandatory. CAN-FD remains a candidate, not a selected transport.

## 47. Minimal common logical header (approved option B, 2026-12-29)

Use Source Address (8 bits), Destination Address (8 bits) and Message Type (width open) as the minimal common logical header. Define additional mandatory fields by message type, including sequence and request correlation wherever required. No independent Session ID field; preserve the original logical destination on individual retries. Preserve version compatibility, integrity, safety and ordering requirements. Version representation and concrete field widths remain open.

## 48. Protocol version verification at session establishment (approved option B, 2026-12-29)

Verify exact protocol version compatibility at session establishment and reestablishment, including restart and firmware update. Normal packets need no per-packet version field; interpret them only under a verified current compatible session. On mismatch prohibit normal operation and permit only minimal compatible maintenance communication. Preserve interoperable bootstrap and minimal maintenance formats. Version width and concrete maintenance encoding remain open. Supersedes the per-packet version interpretation of Sections 2–3.

## 49. Hybrid message type and command organization (approved option C, 2026-12-30)

Identify basic communication directly by Message Type (discovery, session establishment/termination, heartbeat, STOP, common response). Identify functional operations by Message Type plus Command ID (state queries, configuration, motor control, sensors, firmware update and Forma-specific functions). These categories are illustrative; exact taxonomy, identifiers and widths remain open. Preserve mandatory type-specific fields, compatibility gates and local safety checks.

## 50. Message Type identifier allocation (approved option A, 2026-12-31)

Use an 8-bit Message Type (0x00–0xFF), allocating numeric ranges by purpose without fixed upper/lower bit semantics. Keep logical identifiers independent of transport priority. Functional operations continue to use Command ID. Finalize concrete ranges after inventorying required messages; capacity adequacy remains subject to review.

## 51. Command ID namespace (approved option B, 2027-01-01)

Allocate Command IDs independently within each functional Message Type. Identify commands by the pair of Message Type and Command ID; reuse numeric Command IDs across different types. Basic communication does not require Command ID. Preserve mandatory validation and safety gates. Concrete command inventory, identifiers and widths remain open.

## 52. Fixed 8-bit Command ID (approved option A, 2027-01-01)

Use a fixed 8-bit Command ID (0x00–0xFF) within each functional Message Type. Keep target channel, Local Device ID, configuration item and operation parameters separate as command-specific data. Basic communication omits Command ID. Confirm capacity against the concrete command inventory before finalizing allocations. Physical encoding remains transport-specific.

## 53. Common and Forma-specific functional commands (approved option C, 2027-01-02)

Define common functional commands in MeriForma and permit Forma-specific extensions. Common functional commands are implemented according to supported capabilities, not universally mandatory; mandatory basic communication requirements remain unchanged. Apply existing session, authorization, safety and ordering requirements to all applicable commands. Extension identification, allocation and capability representation remain open.

## 54. Forma-specific command namespaces (approved option B, 2027-01-02)

Define independent extension command namespaces per Forma type. Permit numeric reuse across types without overriding common commands. Main identifies the applicable compatible command schema from verified device information and capabilities after session establishment; no mandatory per-packet manufacturer identifier. Main must not send unknown commands and Forma must reject unsupported commands. Group extension commands require verified compatible semantics and data formats across targets. Existing safety and authorization requirements apply. Type/schema identification and version representation remain open.

## 55. Independent Command Profile identification (approved option B, 2027-01-02)

Identify Forma-specific command schemas by independent Command Profile ID and Profile Version, separate from Unit ID and Firmware Version. Different Forma types may implement the same profile. Verify profile information during device information acquisition after session establishment; no mandatory profile field in ordinary packets. Forma without extensions may omit profile information. Use verified profile compatibility for group extension commands while preserving capability, authorization and safety requirements. Identifier format, version compatibility rules and multiple-profile support remain open.

## 56. Multiple Command Profiles mapped to Message Types (approved option C, 2027-01-02)

Allow multiple Command Profiles per Forma. Associate verified profiles with extension Message Types after session establishment, without adding a mandatory profile selector to ordinary packets. Preserve common Message Type meanings. Group extension communication requires compatible profile semantics, formats and consistent Message Type mappings across targets. Mapping allocation, lifecycle and capacity remain open.

## 57. System-wide dynamic Command Profile mapping (approved option A, 2027-01-02)

Main Controller dynamically allocates extension Message Types system-wide. Reuse the same mapping for compatible Command Profiles across Forma, including newly connected devices after compatibility verification. Preserve common Message Type meanings and group compatibility and safety requirements. Allocation range, release/reuse conditions and profile version compatibility remain open.

## 58. Command Profile mapping lifecycle (approved option C, 2027-01-02)

Retain extension Message Type mappings while required by system configuration, including temporary disconnection and zero connected supporting Forma. Reuse existing mappings after compatibility verification. When a profile is no longer required by configuration, release its mapping only after safe release verification, invalidation of affected old requests and authorizations, and establishment of the communication ordering boundary. Keep mappings volatile and discard on power-off. Do not introduce independent persistent history or generation identifiers. Concrete release evidence and allocation ranges remain open.

## 59. Safe profile mapping release (approved option C, 2027-01-02)

Require each affected Forma to confirm application of the mapping removal or have verified safe session termination. Invalidate affected old requests and authorizations and establish the communication ordering boundary before release/reuse. Timeout alone is insufficient; retain pending release when evidence is missing. Preserve unrelated profiles and common functions unless existing safety dependencies require restrictions. Reuse group/session lifecycle mechanisms where applicable.

## 60. UUID profile identity and collision handling (approved option B, 2027-01-02)

Use 128-bit UUIDs for Command Profile IDs, provisioned during development without mandatory runtime UUID generation. Detect conflicting reuse of a UUID by distinct command schemas; legitimate sharing of the same profile is not a collision. Apply first-valid-registration-wins: preserve the existing registered profile and reject conflicting later registration without overwriting the existing mapping. Do not enable a later profile when identity or compatibility cannot be verified. UUID is not authentication or proof of schema compatibility. Concrete collision detection evidence, version rules and encoding remain open.

## 61. Profile definition hash collision detection (approved option B, 2027-01-02)

Compare development-generated hashes of standardized profile definitions. Identical UUID and Profile Version with differing definition hashes constitute a registration conflict. Preserve first valid registration, reject conflicting later profiles, record and notify the conflict for human correction. Store the hash in firmware or equivalent; runtime hash computation is not mandatory. Obtain hashes during post-establishment profile verification, not ordinary packets. A definition hash does not prove firmware implementation correctness. Hash algorithm, canonical definition format and cross-version compatibility remain open.

## 62. Explicit profile version compatibility (approved option C, 2027-01-02)

Use exact UUID, version and definition hash matching as the baseline. Permit cross-version interoperability only within explicitly verified compatibility definitions. Legitimate noncompatible versions may coexist with separate Message Type allocations. Do not infer compatibility from version ordering or major version equality. Preserve first-valid-registration-wins for identical UUID/version with conflicting hashes; withhold unverified later profiles. Cross-version identity evidence and compatibility definition format remain open.

## 63. Central profile definition management with optional Forma retrieval (approved option C, 2027-01-02)

Main Controller centrally manages profile definitions and compatibility information. Forma provides UUID, version and definition hash; storage and transfer of complete definitions by Forma are optional. Allow external registration or retrieval from supporting Forma for unknown profiles. Verify acquired definitions against reported hashes; prohibit automatic overwrite of registered definitions and use of unverified extension commands. Retrieval alone does not establish legitimate cross-version identity or compatibility. Definition format, hash algorithm and compatibility evidence remain open.

## 64. Registered cross-version profile identity (approved option A, 2027-01-02)

Determine legitimate cross-version profile identity from version relationships registered in Main Controller's profile definitions. Withhold unverified versions until their identity is confirmed and registered. Preserve first-valid-registration-wins for UUID conflicts. Distinguish profile identity from command compatibility. Do not mandate additional developer identifiers, historical hash chains, signatures or certificate management. Registered relationships are not automatic proof of developer authenticity.

## 65. Profile-wide and command-level compatibility (approved option C, 2027-01-02)

Support both profile-wide compatibility declarations and individual command compatibility declarations. Normalize profile-wide declarations to command-level checks. Treat unverified command compatibility as incompatible. Group dispatch requires verified compatibility and capabilities for every target Forma. Shared Message Type mappings must preserve unambiguous command interpretation. Existing authorization, safety and session requirements remain applicable. Concrete declaration syntax remains open.

## 66. Profile definition hash scope (approved option C, 2027-01-02)

Include UUID, Profile Version and normative command definitions (Command ID, request and response formats, behavior and applicability conditions) in the definition hash. Exclude version relationships, compatibility declarations and nonnormative metadata such as display names, supplementary descriptions, developer information and reference URLs. Manage compatibility independently in Main using verified registered information, without requiring Forma firmware updates solely for compatibility metadata changes. Distinguish normative behavior from explanatory text. Preserve existing safety and authorization requirements. Canonical representation and hash algorithm remain open.
