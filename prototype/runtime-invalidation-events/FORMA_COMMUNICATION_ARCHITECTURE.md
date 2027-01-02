# Suite 66-J — Communication and safety responsibility architecture

Status: PROPOSED DESIGN BASELINE; decisions requiring hardware/protocol evidence remain OPEN.
Date: 2026-10-26. Design-only, no 66-J tests or hardware implementation.
Related: FORMA_COMMUNICATION_PROTOCOL_REQUIREMENTS.md (66-I); suites 50–65 and 66-A–H.
This is a working design note, not an HLDocS v0.6.1-compliant formal spec.

Baseline revision (2026-12-05): apply the approved [communication policy](../../docs/ja-JP/基本方針/データ連携・通信.md), Sections 16.1–16.3. Internal cryptographic authentication, intentional compromise resistance and protected persistent generation witnesses are not mandatory. Peer/configuration checks and integrity validation do not prove cryptographic identity. Independent safety enforcement remains mandatory. Historical synthetic evidence is unchanged; replacement validation is pending.

## 1. Functional topology and trust boundaries

```text
Main Controller (motion planning / user command / group coordination)
    |
    | validated logical requests; no direct motor authority
    v
Receiver / transport boundary (routing, reassembly, peer admission,
    duplicate rejection, session checks, mandatory normal/maintenance gating)
    |
    | candidate CAN-FD physical bus; NOT YET SELECTED/VERIFIED
    +-----------+------------+-------------+
    v           v            v
Forma A      Forma B       Forma N
 [local policy + operation ledger + local watchdog + STOP latch]
    |           |            |
    v           v            v
 actuator drivers / independent drive-inhibit (physical design OPEN)
```

A Receiver may be logically co-located with Main or distributed in each Forma. It is **not** assumed to be an independently trusted safety controller merely because it is drawn as a separate block. No network failure may cause a Forma to continue indefinitely on stale authority.

## 2. Decision authority (proposed)
| Responsibility | Main | Receiver | Forma | External hardware/service |
| --- | --- | --- | --- | --- |
| Group intent / requested movement | owns | forwards | validates | — |
| Peer identification / session admission | owns ID allocation and recent history | validates | independently validates current context | — |
| Fragment assembly / routing | — | owns where implemented | independently validates completed command | — |
| Normal group authority | coordinates | mandatory gate | mandatory local verification | — |
| Maintenance clearance | requests | must not bypass | **final decision** | safety evidence sensors TBD |
| Per-operation scope and concurrent limits | requests | checks envelope | **final decision and continuous checks** | — |
| Link/watchdog timeout | may monitor | may monitor | **independent mandatory monitor** | independent inhibit TBD |
| STOP / latch | may request | forwards | **locally triggers** | **physical inhibit** TBD |
| Restart/recovery | coordinates | new session | **local re-evaluation** | operator/service authorization TBD |

Receiver ACCEPT/ACK is only a protocol decision; a separate sensor or drive feedback is required to claim physical stop. Main power loss must not disable the local watchdog or safety inhibit.

## 3. Approved session ownership and initialization

- Distinguish configured device identity, current communication session and operation/clearance revision. No independent persistent boot epoch is mandatory.
- Main assigns dynamic communication addresses (Session IDs) and manages unambiguous active bindings. Forma retains current assigned addresses; random generation and recent random-ID history are not mandatory. Address space and discovery remain open.
- Common initialization covers power-on, hot plug, firmware update and abnormal restart. Main restart reinitializes control relationships with all Forma. Establish communication, then obtain Unit ID and Serial Number and validate device/configuration/version and state before readiness.
- A new session establishment request resets affected communication state and invalidates old grants and queued requests. Duplicate requests within the same allocation resend the response without resetting; numeric address equality alone is insufficient across reuse. Discard old normal requests and mismatched responses. Resolve delayed establishment inconsistencies through shared reconciliation, without dedicated generation ordering.
- Reboot, peer change, timeout, bus-off or session change invalidates affected grants and invokes applicable local safety policy. Session establishment cannot release STOP or grant drive.
- Request IDs and sequences follow 66-I Sections 9, 17–20. Session freshness, stale establishment plus stale authorization, address reuse and residual queue handling require verification; no physical safety claim.

## 4. Forma-local safety state proposal
```text
UNBOUND / BOOT_SAFE  -- validated session --> CONNECTED_INHIBITED
CONNECTED_INHIBITED -- explicit maintenance entry --> MAINTENANCE_DENIED
MAINTENANCE_DENIED -- local verified clearance --> MAINTENANCE_CLEARED
MAINTENANCE_CLEARED -- scoped grant --> OPERATION_ELIGIBLE
OPERATION_ELIGIBLE -- local final checks --> RUNNING
ANY ACTIVE -- fault / timeout / peer change --> STOP_LATCHED
STOP_LATCHED -- verified physical stop + service recovery --> CONNECTED_INHIBITED
```
- All active transitions must recheck watchdog, local policy, measured limits, mode and authorization immediately before actuation and while running.
- Local isolation is permitted only with positive proof that other operations remain safe; unknown fault impact stops the entire Forma.
- The STOP_LATCHED -> CONNECTED_INHIBITED transition is **not implemented** by 66-G's fixture replacement. Actual latch reset authority, electrical inhibit design and physical confirmation are OPEN.
- Normal group operation is a separate mutually exclusive branch from maintenance, with mandatory group authorization at Receiver **and** Forma. Do not treat clearance as permission to run motors.

## 5. Communication-loss timing budget (not numerical yet)
Define: T_frame (arbitration/fragmentation), T_queue (bounded priority delay), T_verify (integrity/context checks + parse), T_schedule (worst-case task jitter), T_detect (Forma-local watchdog), T_inhibit (drive-disable propagation), T_mechanical (verified safe physical response).

Safety assessment must bound worst-case T_detect + T_inhibit + T_mechanical against hazard-specific limits; request-to-action latency must bound T_frame + T_queue + T_verify + T_schedule. No fixed timeout is chosen before measurements and hazard analysis. A delayed but otherwise valid heartbeat must not reset a timer after expiration; deadline equality is expired. Monotonic receive time is authoritative; do not depend on wall-clock synchronization for local timeout.

## 6. Cross-suite integration requirements
- Suites 50–52: reassembly and replay must be enforced on *every* production command path, including maintenance.
- Suites 53–61: retain historical evidence; replace persistence-specific requirements with common initialization and session freshness validation before retirement.
- Suites 62–65: peer-local group commitment must be mandatory in production; optional legacy group gate is a bypass.
- Suites 66-A–D: maintenance state, scoped grants, interference/load limits and stop scope remain Forma-local.
- Suites 66-E–H: routing, link generation, heartbeat and packet ordering are synthetic; integrate only after session and watchdog design.
- The exact wire payload, fragmentation, integrity checks, bus scheduling, retry policy and boot/recovery handshakes are deferred until transport choice.

## 7. Architecture decisions and gates
| ID | Decision | State |
| --- | --- | --- |
| 66-J-D01 | Main requests, Forma decides locally; Receiver never overrides | PROPOSED BASELINE |
| 66-J-D02 | Normal group and maintenance gates mandatory and mutually exclusive | PROPOSED BASELINE |
| 66-J-D03 | Forma-local watchdog and latched STOP, independent of Main | PROPOSED BASELINE |
| 66-J-D04 | Configured peer validation and Main-owned volatile session lifecycle | APPROVED BASELINE; HANDSHAKE VALIDATION OPEN |
| 66-J-D05 | CAN-FD for Forma bus | CANDIDATE, NOT SELECTED |
| 66-J-D06 | Physical inhibit circuitry and STOP confirmation | OPEN HARDWARE GATE |
| 66-J-D07 | Quantitative timing/timeout limits | OPEN MEASUREMENT GATE |
| 66-J-D08 | Internal cryptography and protected persistent witness | NOT MANDATORY IN BASIC SPECIFICATION |
| 66-J-D09 | STOP latch recovery requiring independent confirmation | REQUIRED, RECOVERY POLICY OPEN |

## 8. Next design gate: 66-K
Choose (a) physical topology and Receiver placement, (b) Forma controller/watchdog/inhibit hardware assumptions, (c) session freshness and initialization constraints. Only then define protocol encoding and formal HLDocS documents. No claim of verified STOP, authenticated wire authority, or real-time performance.

## 9. Approved upper/lower state reconciliation (2026-11-24)

Main is authoritative for Main-owned maintenance-session validity; Forma retains local environment declaration, clearance, final operation authorization and safety authority. Receiver routes and validates without overriding Forma. Distinguish maintenance session from transport session.

Use the shared state reconciliation mechanism in 66-I Section 8 on continuity loss, reconnect, session change, restart or mismatch. Unknown upper-owned state cannot authorize dependent operations. A valid response reconciles context only; it cannot release STOP, restore grants or bypass independent watchdog/K2. No maintenance-specific lease or periodic operator renewal is required. Exact protocol and timing remain open.

## 10. Approved sequence scope (2026-11-25)

Apply 66-I Section 9 (option B): independent directional sequence scopes for each validated sender/logical destination/session combination, including distinct group and broadcast destinations. No per-message-type subdivision. Group membership/baseline and continuity evidence remain open.

## 11. Approved heartbeat continuity evidence (2026-11-25)

Apply 66-I Section 10 (option B): individual validated heartbeat carries latest transmitted sequence watermarks for relevant logical destinations, allowing detection of terminal gaps without a separate heartbeat per destination. State reconciliation remains independent of STOP recovery and operation authorization. Ordering, membership/baseline and payload/timing details remain open.

## 12. Approved initial sequence baseline (2026-11-25)

Apply 66-I Section 11 (option A): establish current authoritative state and corresponding sequence baseline through shared reconciliation on startup, reconnect, group entry, gap or session change. No separate initialization mechanism or first-message baseline inference. Dependent operations remain denied until confirmed; local safety and operation authorization remain independent. Snapshot ordering and membership transition details remain open.

## 13. Approved reconciliation during concurrent state changes (2026-11-25)

Apply 66-I Section 12 (option A): consistent authoritative snapshot and sequence baseline(s), compare with observed notifications in matching scopes, reject inconsistent or stale reconciliation and query again. Dependent operations remain restricted until consistency is established. No mandatory dedicated notification buffer or suspension of upper state changes. Local safety and fresh authorization remain independent.

## 14. Approved reconciliation retry policy (2026-11-25)

Apply 66-I Section 13 (option B): progressively increase retry intervals to a bounded maximum and continue at that interval while reconciliation is needed. No retry-count cutoff. Preserve independent watchdog/STOP/K2 and dependent-operation restrictions; no automatic rearm. Numerical timing and scheduling remain open.

## 15. Approved deferral of generic state revision (2026-11-27)

Apply 66-I Section 14 (option A): no generic state revision at this stage; retain existing local authorization context and communication continuity/reconciliation mechanisms. Reconsider only for a demonstrated functional requirement. Cross-destination conflicting state updates are not assumed resolved by independent sequence numbers.

## 16. Approved heartbeat/data ordering (2026-11-27)

Apply 66-I Section 15 (option B): immediately restrict dependent operations on heartbeat continuity mismatch, allow a bounded short wait for in-flight data, and query if consistency is not established. Independent safety enforcement remains active; no restoration of invalidated grants or automatic rearm. Timing remains open.

## 17. Approved group membership ownership (2026-11-27)

Apply 66-I Section 16 (option A): Main owns group membership; Forma retains confirmed local membership and uses shared reconciliation for entry, departure, re-entry and uncertainty. Group membership and group drive authorization remain distinct; mandatory local authorization and independent safety enforcement remain unchanged.

## 18. Approved sequence exhaustion policy (2026-11-27)

Apply 66-I Section 17 (option A): renew communication session before sequence exhaustion, establish a fresh baseline, prohibit same-session wrap and retain existing grant invalidation and fresh authorization. No separate sequence generation field. Failed renewal/exhaustion fails closed. Width, threshold and group/broadcast transition details remain open; no guarantee of uninterrupted drive.

## 19. Approved logical destination session scope (2026-11-27)

Apply 66-I Section 18 (option B): independent communication session management per individual Forma, group or broadcast logical destination. Renewal is scoped to that destination, while safety impact follows actual operation dependencies. Group/broadcast establishment remain open.

## 20. Approved request-ID scope (2026-11-28)

Apply 66-I Section 19 (option B): request-ID uniqueness per validated sender/logical destination/communication session, aligned with sequence scope. Retired-session history may be discarded only with continued rejection of old-session requests. No automatic cross-session re-execution; existing operation authorization remains mandatory. Allocation and bounded ledger details remain open.

## 21. Approved bounded request-ID history (2026-11-28)

Apply 66-I Section 20 (option B): monotonic request-ID allocation, bounded duplicate history with rejection of IDs below the retained window, no duplicate execution or same-session wrap, and session renewal before exhaustion. Avoid redundant storage with sequence tracking where correctness permits. Resource sizing and exact retry/response behavior remain open.

## 22. Approved baseline reconciliation (2026-12-05)

Apply 66-I Section 21 and Section 3 above. Suites 62–65 retain all-required-peer readiness, partial failure revocation, restart denial, mandatory local group authorization and fragment-time checks. Replace persistent reservation/witness dependencies with current-session readiness and authorization. No claim of atomic physical group activation or verified hardware safety. Replacement verification is pending.

## 23. Approved session-transition ordering boundary (2026-12-09)

Apply 66-I Section 22. Main owns transition admission and transmission fencing; Receiver and Forma preserve the boundary through all applicable queues, retries, controller mailboxes, reassembly and dispatch. Restart paths must establish the same invariant before fresh authorization. No mandatory fixed drain delay or additional generation identifier. Failure to establish the boundary denies affected authorization; independent safety enforcement is unchanged. Transport-specific evidence remains open.

## 24. Approved logical-destination establishment (option A, 2026-12-09)

Apply 66-I Section 23. Main sends one logical group/broadcast establishment request and tracks individual responses and readiness of required peers. Individual retry preserves the original established scope and session ID; it must not replace the individual communication session. Use existing state reconciliation and heartbeat readiness, not a separate synchronization mechanism. Preserve ordering boundary, local safety and explicit authorization. Exact transport mapping and membership transitions remain open.

## 25. Dynamic address baseline (2026-12-09)

Apply 66-I Section 24. Session ID is a volatile dynamic communication address; Unit ID and Serial Number are equipment identifiers obtained after establishment. Main owns the mapping. Established packets carry Session ID. Bootstrap routing, direction, group/broadcast address space and reuse versus retransmission are open. Existing readiness, local safety and ordering boundary remain mandatory. No random-ID history or entropy requirement for address allocation.

## 26. Session lifecycle responsibility (approved option A, 2026-12-09)

Apply 66-I §25. Main owns allocation, termination, old transmission/retry cancellation and identity mapping; Forma owns local inhibition, old grant invalidation, pending work discard and fresh communication state. Both peers and transport preserve the ordering boundary. Independent communication generation identification, protocol, counters and history are removed from the basic specification. Conformance is mandatory; implementation method is not prescribed. Replacement evidence remains pending.

## 27. Discovery trigger ownership (approved option C, 2026-12-10)

Apply 66-I §26. Main initiates startup discovery and owns the common discovery/allocation procedure; unassigned Forma initiates notification on attachment or local initialization. No mandatory periodic Main scan during normal operation. Notification recovery and concurrent responder selection remain detailed design gates.

## 28. Temporary candidate selection (approved 2026-12-13)

Apply 66-I §27. Forma generates indexed candidates; Main selects index/value and assigns Session ID. Resolve response contention and ambiguous binding before authorization. No persistent or normal-traffic candidate state.

## 29. Discovery response contention (approved option A, 2026-12-13)

Apply 66-I §28. Forma owns randomized response delay; Main owns discovery and assignment. Only unassigned units participate. Random delay does not prove unique binding. Timing and collision recovery remain detailed design gates.

## 30. Pre-allocation target selection (approved option B, 2026-12-16)

Apply 66-I §29, superseding any earlier implication that assignment may precede uniqueness confirmation. Main confirms unique selection before assigning a Session ID; no provisional address state. Forma remains unassigned and drive-inhibited until successful allocation. Concrete selection proof remains open.

## 31. Structural allocation exclusivity (approved option B, 2026-12-17)

Apply 66-I §30. Allocation must rely on a structurally exclusive selection mechanism, not collision probability. Transport/hardware selection and its normal-operation assumptions remain open. Preserve post-establishment Unit ID/Serial Number acquisition and no provisional Session ID.

## 32. Bootstrap identifier storage (approved option A, 2026-12-18)

Apply 66-I §31. Forma retains a unique bootstrap identifier independently of volatile Session ID. Storage implementation is hardware-specific; MCU UID is optional, ROM or provisioned nonvolatile storage is acceptable. Main selects the target using the unique identifier before allocation. No mandatory MCU-native UID feature.

## 33. Simplified discovery and duplicate fault responsibility (approved 2026-12-18)

Apply 66-I §32, superseding §28 candidate-list selection. Main selects by bootstrap identifier; Forma retains randomized response delay. System must detect duplicate identifiers and provide safety stop; human operators correct provisioning faults. No automatic identifier repair. Detection, stop scope and recovery details remain open.

## 34. Duplicate identifier fault isolation (approved 2026-12-18)

Apply 66-I §33. Main counts discovery responses by bootstrap identifier and checks existing allocations. Block all duplicate unassigned targets; retain established session on hot attachment and block the newcomer. Duplicate-specific inhibition is local to affected units; existing safety control handles dependencies. Verify response counting, retransmission discrimination and simultaneous identical-frame detection for selected transport. Human correction only.

## 35. Duplicate fault recovery (approved option A, 2026-12-19)

Apply 66-I §34. Operator disconnect/check/correct/reconnect uses the ordinary attachment and initialization path. No dedicated recovery protocol. Main rechecks uniqueness before allocation; unaffected established sessions remain intact. No automatic restoration of drive authorization.

## 36. Lowest available address allocation (approved option A, 2026-12-19)

Apply 66-I §35. Main selects the lowest eligible free Session ID from its volatile allocation state, excluding reserved, allocated and pending-release addresses. Allocation must be exclusive. Existing sessions are not renumbered on attachment or removal. Exhaustion leaves the newcomer unassigned and inhibited. No allocation cursor or historical allocation ledger. Release and reuse boundary verification remain mandatory.

## 37. Automatic address release (approved option A, 2026-12-20)

Apply 66-I §36. Main retains a timed-out address as unavailable until termination and safe reuse conditions are verified. Then return it to the eligible free pool automatically. Reconnection follows ordinary discovery and initialization; no old authorization restoration or renumbering of other sessions. No dedicated operator release action. Concrete transport boundary evidence remains open.

## 38. Destination address partition (approved option A, 2026-12-21)

Apply 66-I §37. Partition the common address space into fixed destination-type ranges for Main, individual Forma, groups and broadcast. Decode destination type from the address value; no separate type field. Individual allocation remains lowest eligible free within its range. Numeric layout, capacity and group allocation remain open.

## 39. Eight-bit address representation (approved option A, 2026-12-22)

Apply 66-I §38. Represent communication addresses including Session IDs as one byte, with destination type encoded by fixed ranges rather than a separate field. Exact ranges and reserved values remain open. Address capacity does not establish physical bus or real-time control capacity.

## 40. Numeric address partition (approved option A, 2026-12-22)

Apply 66-I §39: 0x00 bootstrap unassigned, 0x01 Main, 0x02 broadcast, 0x03–0x0F reserved, 0x10–0xCF individual Forma, 0xD0–0xFF groups. Individual allocation selects the lowest eligible free address within its range. Group allocation lifecycle remains open.

## 41. Dynamic group address management (approved option A, 2026-12-23)

Apply 66-I §40. Main allocates the lowest eligible free group address in 0xD0–0xFF, independently of individual allocations. Reuse allocation management where applicable. Keep group address bindings volatile and separate from saved group definitions. Group creation/deletion does not renumber individual Forma. Group lifecycle details remain open.

## 42. Stable group address across membership changes (approved option A, 2026-12-23)

Apply 66-I §41. Main retains the group address across membership updates, invalidates old group authorizations, establishes the ordering boundary and reconciles membership before fresh authorization. Reuse existing reconciliation and session lifecycle mechanisms. Release the address upon group deletion only after safe release conditions are verified. Do not renumber individual or unrelated group addresses.

## 43. Group address lifetime management (approved option A, 2026-12-24)

Apply 66-I §42. Main binds a group address at runtime registration and retains it across zero connected members and reconnection. Deregistration initiates safe release; the address remains unavailable until release conditions are verified. Keep address binding independent of operational readiness and authorization. No dedicated operator address allocation action. Volatile bindings are discarded at power-off.

## 44. Full group membership representation (approved option B, 2026-12-25)

Apply 66-I §43. Main supplies each affected Forma its complete current membership as a 6-byte bitmap. Reuse shared reconciliation and confirmation mechanisms. Membership updates do not grant operation authorization. Exact bit ordering and wire encoding remain open.

## 45. Group membership update response (approved option A, 2026-12-26)

Apply 66-I §44. Use the common correlated result response after validated application of the full membership bitmap; no bitmap echo or dedicated response format. Preserve existing ordering and reconciliation requirements.

## 46. Group address release with unavailable members (approved option B, 2026-12-27)

Apply 66-I §45. Main tracks successful membership update or verified safe individual session termination for each former member. Release only after all required evidence and ordering boundaries are established; otherwise retain pending-release state. Reuse existing session lifecycle mechanisms.

## 47. Logical protocol and transport mapping boundary (approved option C, 2026-12-28)

Apply 66-I §46. Separate common logical addressing, session, command/response, sequence/request correlation and authorization semantics from transport-specific wire representation. Transport mappings must preserve common safety and ordering invariants and provide verification evidence. Physical transport selection and concrete encoding remain open.

## 48. Minimal common header and type-specific fields (approved option B, 2026-12-29)

Apply 66-I §47. Use source, destination and message type as common logical fields, with type-specific mandatory extensions. Transport mappings may optimize representation while preserving all required semantics, including original logical scope on individual retries. No separate Session ID field.

## 49. Session-bound protocol version compatibility (approved option B, 2026-12-29)

Apply 66-I §48. Bind verified protocol compatibility to the current session; omit version from ordinary packets. Reverify on establishment and reestablishment. Mismatch denies normal operation; retain interoperable bootstrap and minimal maintenance communication. No authorization follows from compatibility alone.

## 50. Hybrid message dispatch (approved option C, 2026-12-30)

Apply 66-I §49. Dispatch basic communication directly by Message Type and functional operations by Message Type plus Command ID. Preserve common validation and safety gates for all applicable paths; unknown or unsupported operations must not execute. Concrete identifiers and widths remain open.

## 51. Message Type width and allocation (approved option A, 2026-12-31)

Apply 66-I §50. Use an 8-bit Message Type with purpose-based numeric ranges, independent of transport priority. No fixed bit subdivision. Concrete ranges and Command ID width remain open.

## 52. Type-local command namespaces (approved option B, 2027-01-01)

Apply 66-I §51. Dispatch functional commands using the Message Type and its local Command ID namespace. Do not require globally unique Command IDs. Reject unknown or unsupported pairs without bypassing common validation or safety gates. Width and concrete allocations remain open.

## 53. Fixed Command ID width (approved option A, 2027-01-01)

Apply 66-I §52. Functional dispatch uses an 8-bit Message Type and an 8-bit type-local Command ID. Target identifiers and parameters are separate command-specific data. Common logical header is 24 bits, or 32 bits including Command ID, excluding other mandatory fields. Physical encoding remains open.

## 54. Common functional commands and Forma extensions (approved option C, 2027-01-02)

Apply 66-I §53. Reuse common functional command semantics across compatible Forma; allow device-specific extensions. Dispatch only supported commands under verified capabilities and applicable common safety gates. Extension namespace and capability encoding remain open.

## 55. Forma-specific command dispatch context (approved option B, 2027-01-02)

Apply 66-I §54. Resolve extension commands using the verified current Forma type and compatible command schema in addition to Message Type and Command ID. Keep common commands invariant. Reject unsupported commands and prohibit group extension dispatch unless target schema compatibility is verified. Concrete schema identification and version encoding remain open.

## 56. Independent Command Profile context (approved option B, 2027-01-02)

Apply 66-I §55. Resolve extension schema context from verified Command Profile ID and Profile Version independently of equipment identity and firmware version. Permit profile reuse across Forma types and omission for devices without extensions. Bind verified context to the current session; ordinary packets need no mandatory profile field. Preserve capability and group compatibility checks and applicable safety gates. Identifier encoding, compatibility rules and multiple-profile dispatch remain open.

## 57. Multiple-profile dispatch through Message Type mapping (approved option C, 2027-01-02)

Apply 66-I §56. Resolve extension dispatch through the verified session-bound Message Type to Command Profile mapping and type-local Command ID. Support multiple profiles without mandatory extra ordinary-packet fields. Reject ambiguous or unsupported mappings; group dispatch requires verified consistent mappings and compatible schemas. Allocation and lifecycle details remain open.

## 58. Centralized dynamic profile mapping (approved option A, 2027-01-02)

Apply 66-I §57. Main Controller owns the system-wide extension Message Type mapping and distributes applicable mappings to Forma. Compatible profiles share a numeric mapping; verify applicable mappings before extension dispatch. No extra ordinary packet field. Allocation range, lifecycle and version compatibility remain open.

## 59. Configuration-bound profile mapping lifecycle (approved option C, 2027-01-02)

Apply 66-I §58. Main retains mappings independently of connected device count while required by configuration. Reuse verified mappings on reconnection or replacement. Hold obsolete mappings unavailable for reuse until affected old requests and authorizations are invalidated and safe ordering boundary evidence is established. Mappings are volatile. Reuse existing lifecycle mechanisms where applicable; no independent persistent history or generation identifier. Concrete release procedure remains open.

## 60. Profile mapping release evidence (approved option C, 2027-01-02)

Apply 66-I §59. Main verifies applied mapping removal or safe session termination for every affected Forma, invalidates affected requests and authorizations, and verifies the ordering boundary before reuse. Keep unresolved mappings unavailable; timeout alone cannot release them. Preserve unrelated functions subject to existing safety rules. Reuse existing lifecycle and reconciliation mechanisms where applicable. Transport-specific evidence remains subject to SB-007 verification.

## 61. UUID profile registration and conflict isolation (approved option B, 2027-01-02)

Apply 66-I §60. Main manages UUID-based profile registration, permits verified legitimate sharing, preserves the first valid registration and rejects conflicting subsequent registrations. Do not overwrite existing mappings or dispatch unverified extensions. UUIDs are fixed 128-bit development-provisioned identifiers, not ordinary packet fields or authentication. Concrete schema comparison evidence and version compatibility remain open.

## 62. Profile definition hash comparison (approved option B, 2027-01-02)

Apply 66-I §61. Main compares registered and reported definition hashes for identical UUID and version, preserves the first valid registration on conflict, disables conflicting later profile dispatch, and records and reports the conflict. Forma may provide a precomputed development-time hash. No mandatory runtime hashing or ordinary packet hash field. Hash encoding, canonicalization and cross-version compatibility remain open.

## 63. Explicit cross-version profile dispatch (approved option C, 2027-01-02)

Apply 66-I §62. Share mappings only within verified compatible command semantics and data formats; restrict dispatch to the verified compatible subset. Allocate separate mappings for verified legitimate incompatible versions. Preserve existing mappings on conflicting registration and reject unverified dispatch. Cross-version identity evidence and compatibility representation remain open.

## 64. Central profile definition repository (approved option C, 2027-01-02)

Apply 66-I §63. Main maintains profile definitions and compatibility information, accepting external registration or optional definition retrieval from Forma. Verify acquired definition hashes before use; preserve existing registrations and collision handling. Lightweight Forma need only provide profile identity metadata, not complete definitions. Reject unverified extension dispatch. Definition format, hash algorithm and cross-version evidence remain open.

## 65. Main-managed version relationship verification (approved option A, 2027-01-02)

Apply 66-I §64. Main checks registered version relationships separately from command compatibility before enabling later versions. Hold unverified versions unavailable, preserve existing registrations on conflict, and permit registration after identity confirmation. No mandatory developer identifier, historical hash chain, signature or certificate mechanism. Definition representation remains open.

## 66. Unified command-level compatibility evaluation (approved option C, 2027-01-02)

Apply 66-I §65. Main evaluates compatibility per command, expanding profile-wide declarations into the same evaluation model. Deny unverified cross-version commands and group dispatch unless all targets support the verified compatible command. Share Message Type mappings only where interpretation remains unambiguous. Preserve existing safety and authorization gates. Declaration syntax remains open.

## 67. Independent compatibility metadata and definition hash (approved option C, 2027-01-02)

Apply 66-I §66. Compute definition hashes over identity and normative command definitions only. Main manages verified compatibility metadata separately from the hashed definition; compatibility-only or descriptive metadata changes do not require firmware hash updates. Preserve collision handling, verified dispatch and safety gates. Canonical representation and hash algorithm remain open.
