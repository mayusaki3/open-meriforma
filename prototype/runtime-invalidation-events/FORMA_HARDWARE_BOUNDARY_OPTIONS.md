# Suite 66-K — Forma hardware boundary and safety options

Status: ARCHITECTURE DIRECTION APPROVED (2026-11-04); component selection remains OPEN. No circuit built, timing measured, or safety certified.
Parent: FORMA_COMMUNICATION_ARCHITECTURE.md (66-J), FORMA_COMMUNICATION_PROTOCOL_REQUIREMENTS.md (66-I).
Working design review only; not a formal HLDocS v0.6.1 specification.

## 1. Placement and physical bus

| Option | Physical layout | Strengths | Risks / unresolved |
| --- | --- | --- | --- |
| A — Main hosts Receiver gateway, shared CAN-FD bus to Forma MCUs | Main [logical Receiver] → shared bus → each Forma local receiver + policy | Simple gateway; per-Forma final authority; aligns with prototype | Shared bus-off/common-cause fault, arbitration latency, Main failure; gateway not a safety controller |
| B — dedicated gateway between Main and CAN-FD Forma bus | Main → gateway → shared bus → Forma MCUs | Independent routing, diagnostics and traffic shaping; clearer fault isolation from Main | Extra power/firmware, gateway itself can fail; cannot substitute for Forma-local watchdog |
| C — segmented CAN-FD branches / gateways | Main → gateways → groups of Forma | Bus fault domains, scaling | More complexity, cross-group synchronization, additional latency |

**Approved baseline (2026-11-04): A for initial prototype**, with an explicitly replaceable gateway boundary. B/C are retained as scalability and fault-containment alternatives. CAN-FD is a **candidate**, not an approved electrical design; wiring, termination, isolation, EMC, bus load and fault handling require measurement. Receiver functionality exists both at the Main-side routing boundary and Forma-local command acceptance; Main-side routing does not confer motor authority.

## 2. Forma controller and safety-stop hardware options

| Option | Watchdog / drive-inhibit architecture | Advantages | Critical limitations |
| --- | --- | --- | --- |
| K1 — single MCU software watchdog + driver enable | MCU software monitors and drives enable | Low component count | A stuck MCU, common power failure or firmware defect can defeat both detection and inhibit; not an independent safety mechanism |
| K2 — MCU + independent external watchdog/latch + default-off driver enable | External circuit demands valid periodic health signal and independently removes driver enable on failure | Independent from Main and main task; inspectable electrical inhibit path | Health signal must not be trivially toggled by failed firmware; inhibit pin and driver failure modes need fault analysis |
| K3 — MCU + dedicated safety controller + redundant inhibit / feedback | Safety controller evaluates watchdog, interlocks, feedback and dual-path drive inhibit | Better fault containment and diagnostic potential | Cost/complexity; safety integrity still depends on component choices and verification |

**Approved baseline (2026-11-04): K2 as minimum architecture to investigate, not as proof of functional safety.** K1 may be used only for nonhazardous bench simulations with motor power physically isolated. Escalate to K3 if hazard analysis requires redundancy/diagnostic coverage. Do not claim external watchdog alone proves safe torque off (STO).

### Power and stop boundary
- Boot, MCU reset, brownout, missing heartbeat, bus-off, fault and power-domain faults must default to *drive inhibited* wherever physically feasible.
- A motor driver enable pin is **not automatically a certified STO interface**. Distinguish command disable, torque removal, braking and holding force; a falling humanoid or gravity-loaded joint can remain hazardous after torque removal.
- Define independent inhibit path, its safe electrical polarity, pull resistors, latch persistence, hardware feedback, diagnostic fault detection and manual/service rearm.
- Measure electrical disable time, mechanical stopping/holding behavior, power-loss response and fault injection per joint/load. No physical STOP claims until measured.
- Separate communication watchdog (Forma-local validated liveness) from hardware supervisor (MCU health); both must be required for drive eligibility.

## 3. Approved basic hardware security scope (2026-12-05)

Apply canonical communication policy §§16.1–16.3 and revised 66-I/J. The historical T2-first/T3 fallback selection is superseded for the basic specification. Secure boot, protected keys, secure elements and persistent monotonic witnesses are not mandatory MCU selection conditions. Special-purpose security belongs to separate requirements. Main assigns volatile dynamic Session IDs; Forma validates current binding and configured identity after establishment. No mandatory random-ID generation or history. Firmware update and restart use common initialization and fresh authorization. Replacement validation remains pending.

## 4. Candidate requirements for MCU selection
- CAN-FD controller and transceiver compatibility, receive filters, error counters, bus-off detection/recovery.
- Timer capable of local monotonic deadlines; independent watchdog/clock domain availability.
- Boot-time drive inhibit defaults; GPIO and brownout/reset behavior; external watchdog and feedback I/O.
- Configured device identification, firmware/configuration compatibility checks and safe update/restart behavior.
- Memory for bounded fragmentation/replay state, diagnostics and maintenance policy.
- Deterministic worst-case scheduling under mixed heartbeat/control traffic.
- Hardware debugging, firmware programming, update failure and recovery policy.
- No MCU model or price is selected by this note.

## 5. Preliminary interface and verification matrix

| Boundary | Required check | Evidence still needed |
| --- | --- | --- |
| Main → Forma | Configured command source, protocol version, session, duplicate rejection | Fault-injection test on real transport |
| CAN-FD bus | Arbitration, fragmentation, bus-off, termination and EMC | Load/latency/fault measurements |
| Forma MCU → inhibit | Reset/brownout/watchdog removes drive enable | Oscilloscope and physical driver tests |
| Inhibit → motor/joint | Torque removal/holding/braking as hazard demands | Instrumented joint stop tests |
| Session initialization | Current session checks, old requests rejected, no restored grants | Restart, delayed-message and address allocation/reuse tests |
| Recovery | Physical stop confirmed; operator/service permission; fresh session/clearance/grant | Service recovery and power-cycle tests |
| Cross-Forma group | No authorization before all required peers are ready; partial failure triggers applicable safety response | Multi-node fault injection and group-commit validation |

## 6. Remaining design gates

Topology A and K2 remain approved investigation baselines. Define hazardous loads, acceptable stop behavior, fault tolerance, electrical interfaces and measured timing before component selection. Compare functional MCU candidates and equivalent BOM without mandatory security premiums. No tests added; historical 66-A–H synthetic results remain 98/98 PASS.

## 7. Historical decision reconciliation (2026-12-05)

The 2026-11-04 A + K2 + T2-first decision is retained in Git history; only T2-first/T3 security priority is superseded. No MCU, watchdog, driver or physical safety certification is selected. CAN-FD remains a candidate for the initial prototype, not a finalized electrical design.
