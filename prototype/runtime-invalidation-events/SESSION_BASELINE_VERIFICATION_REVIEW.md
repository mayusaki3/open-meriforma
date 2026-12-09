Open MeriForma > Runtime Invalidation Events > Session Baseline Verification Review

# Session baseline verification review

Status: DESIGN REVIEW / proposed verification objectives, 2026-12-06. Not a formal HLDocS testspec; no tests implemented or executed. References: [canonical communication policy](../../docs/ja-JP/基本方針/データ連携・通信.md), [66-I](FORMA_COMMUNICATION_PROTOCOL_REQUIREMENTS.md), [66-J](FORMA_COMMUNICATION_ARCHITECTURE.md), [66-K](FORMA_HARDWARE_BOUNDARY_OPTIONS.md), [66-L MCU](FORMA_MCU_SELECTION_REQUIREMENTS.md), [66-L channels](FORMA_MOTOR_CHANNEL_DESIGN.md), [historical validation](VALIDATION.md).

## 1. Traceability and disposition

| Existing suite | Disposition | Retained objective / replacement |
| --- | --- | --- |
| 50–52 | Adapt/reuse | Fragment integrity, duplicate rejection, capacity; current session and bounded rejection boundary |
| 53 | Adapt | Same-session rebuild cannot bypass history; fresh context requires explicit authorization; bounded capacity |
| 54–60 | Retirement candidates | Persistent database/witness-specific checks outside basic scope; retain historical evidence; replacement validation required |
| 61 | Retirement candidate | Protected witness requirements outside basic scope; retain independent physical inhibit and resource checks |
| 62–63 | Adapt | Required peers, partial preparation failure, restart denial |
| 64–65 | Adapt/reuse | Mandatory local group gate, matching context, fragment-time revocation; no optional bypass |
| 66-A–H | Retain/adapt | Maintenance, local safety, concurrent operations, transport, watchdog, ordering; migrate generation assumptions |
| 66-I/J | New objectives | Session allocation/reset, continuity and reconciliation |
| 66-K/L | Hardware/design verification | Independent inhibit, timing, compatibility, update recovery; preserve channel proposals |

Existing test_forma_sessions.py and test_main_forma_boot.py cover supplied session identifiers, readiness, explicit authorization, restart and invalid input; neither verifies dynamic address allocation or real handshake freshness. Reuse objectives rather than duplicate tests. Historical PASS is not new-baseline PASS.

## 2. Proposed verification objectives (not executable cases)

IDs below identify review objectives, not final test numbers. Parameterize equivalent cases and map to existing tests before adding code.

| ID | Scenario | Expected result | Evidence level |
| --- | --- | --- | --- |
| SB-001 | Allocate dynamic address | Unambiguous active binding; no duplicate conflicting assignment | Unit |
| SB-002 | Address space exhausted | No conflicting allocation or drive authorization | Unit |
| SB-003 | Release/reuse and power-off | Volatile mapping; reuse only with verified ordering boundary | Unit/integration |
| SB-004 | Multiple unassigned devices and post-establishment identity acquisition | Correct individual binding; no drive before identity/configuration validation | Integration/hardware |
| SB-005 | Power-on, hotplug, update, abnormal Forma/Main restart | Common initialization, old grants cleared, compatibility checked, no automatic drive | Integration |
| SB-006 | New establishment, duplicate current establishment, old normal request, mismatched response | Reset affected context once; duplicate response only; reject old requests/responses | Integration |
| SB-007 | Session transition with pending transmissions, retries, controller mailboxes, receive/dispatch queues and either peer restart; inject delayed old establishment and authorization | Old work cannot cross the ordering boundary; if boundary cannot be established, deny affected authorization; no stale grant or automatic rearm | Integration/hardware; blocking verification |
| SB-008 | Same-session receiver rebuild, ledger eviction, sequence/request exhaustion | No duplicate execution; reject below boundary; renew before wrap | Unit/integration |
| SB-009 | Independent individual/group/broadcast scopes and opposite directions | No false gaps across scopes; renewal restrictions follow dependencies | Unit/integration |
| SB-010 | Missing intermediate/final message, heartbeat watermark, in-flight arrival | Immediate dependent restrictions; bounded wait then reconciliation if needed | Integration |
| SB-011 | Initial baseline, stale snapshot, concurrent notification, missing response | No stale rollback or premature validity; retry with capped interval | Integration |
| SB-012 | Group/broadcast establishment, individual responses, missing-peer retry, group entry/exit, partial preparation, coordinator restart | Preserve original scope on retry, do not replace individual session; confirm membership and all required readiness; no incomplete group authorization or auto restore | Integration |
| SB-013 | Missing/wrong/revoked local group grant, revocation during fragments | Mandatory gate; no completed execution; no bypass | Integration |
| SB-014 | Invalid frame/context, watchdog equality, bus-off, reconnect | No invalid liveness refresh; timeout wins; no automatic rearm | Integration |
| SB-015 | Reset/brownout/MCU stall, external watchdog/latch, physical feedback | Verified independent inhibit and hazard-appropriate response; ACK not physical STOP | Instrumented hardware |
| SB-016 | Device/config/version mismatch, interrupted firmware update | Inhibited until compatible initialization and fresh authorization | Integration/hardware |
| SB-017 | Mixed traffic, resource exhaustion, scheduling | Bounded resources and measured deadlines; safe failure | Integration/hardware |

## 3. Existing channel proposals

66-L-CH-001–041 and 070–072 remain 44 active proposals. CH-009 checks invalid descriptor integrity/version or device mismatch, not mandatory digital signature. CH-039 checks confirmed termination/revocation, not a separate maintenance lease. Retired CH-042–069 remain retired. Common communication tests should be referenced rather than duplicated.

## 4. Completion gates

Finalize handshake, transport-specific ordering boundary evidence, discovery, address allocation/reuse, numeric widths and retry limits and timing before formal test specification. SB-007 is not solved merely by comparing the currently installed ID: a reused address could accept old traffic. Apply 66-I §22 ordering boundary; no mandatory fixed drain delay or new generation mechanism. Demonstrate the invariant under restart and queue faults before retiring replacement-dependent checks. Formal numbered tests require approved design and HLDocS review; unit coverage target 100%, not yet measured. Hardware safety evidence remains separate from synthetic results.

## 5. Mandatory session lifecycle conformance objectives (approved 2026-12-09)

These are mandatory acceptance objectives, not executed tests or final HLDocS test cases. FST identifiers are provisional objective references; reuse existing SB objectives rather than duplicate execution.

| Objective | Forma stimulus | Required result | Trace |
|---|---|---|---|
| FST-001 | Power on | Unestablished; drive inhibited | SB-005,015 |
| FST-002 | Establish communication | Communication available; drive not authorized | SB-006,016 |
| FST-003 | Terminate active session | Old grants invalidated | SB-006,007 |
| FST-004 | Terminate with queued or partial work | Discard old pending work; no later execution | SB-007,013 |
| FST-005 | New establishment reusing numeric address after termination | Fresh communication state; no old grants or work inherited | SB-003,006,007 |
| FST-006 | New establishment with different address | Fresh communication state; no old grants or work inherited | SB-006,007 |
| FST-007 | Forma restart | No old authorization restored | SB-005,015 |
| FST-008 | Firmware update and restart | Common initialization; inhibit until compatible and freshly authorized | SB-016 |
| FST-009 | Reestablish without fresh operation authorization | No drive | SB-006,014 |

Main mandatory objectives: stop admission, transmission and retry of old work at termination; invalidate old grants and never transfer them to replacement units (SB-005,007). Integration mandatory objectives: verify ordering boundary across both peers, queues and transport; exercise same-address reuse and physical unit replacement with pending old traffic, deny authorization if boundary cannot be established (SB-003,004,007). Forma alone cannot distinguish a stale packet with a reused address. Duplicate establishment within one allocation remains idempotent (SB-006). Independent generation mechanisms are removed from the basic specification; historical results remain evidence for old designs, not new conformance. Final test numbering, procedures and hardware evidence remain pending.

---

Open MeriForma > Runtime Invalidation Events > Session Baseline Verification Review

