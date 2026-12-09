# Suite 66-L — Forma MCU selection requirements and preliminary shortlist

Status: REQUIREMENTS DRAFT; VARIABLE MOTOR-CHANNEL AND A/B HYBRID CONTROL POLICIES APPROVED (2026-11-05). No selected MCU, purchased part, firmware or test PASS.
Hierarchy: Open MeriForma > Runtime Invalidation Events > Suite 66-L > Forma MCU selection requirements
References: FORMA_HARDWARE_BOUNDARY_OPTIONS.md (66-K), FORMA_COMMUNICATION_ARCHITECTURE.md (66-J), FORMA_COMMUNICATION_PROTOCOL_REQUIREMENTS.md (66-I). Working review document, not yet formal HLDocS v0.6.1 specification.

## 1. Approved baseline
- A: Main Controller hosts logical gateway to a shared candidate CAN-FD bus; Forma independently makes final decision.
- K2: independent external watchdog plus default-off motor-drive inhibit; external watchdog does not itself certify STO or safe joint behavior.
- Apply revised 66-I/J/K and canonical policy §§16.1–16.3. T2-first/T3 security priority is superseded; no mandatory Forma RNG, secure boot, protected keys or persistent witness.
- No electrical or motor safety validation has been completed.

## 2. Mandatory requirements before MCU approval

| ID | Requirement | Evidence / acceptance gate |
| --- | --- | --- |
| L-MCU-001 | Native CAN-FD controller and compatible external transceiver | exact part/package datasheet, bus-off and error state handling |
| L-MCU-002 | Adequate motor-control timers, ADC, PWM, capture, interrupts and GPIO | joint/actuator count and sensing topology first; verify pin mux |
| L-MCU-003 | Independent local monotonic timer and bounded watchdog scheduling | measured worst-case execution and timer drift |
| L-MCU-004 | Default-off drive inhibit through external watchdog/latch K2 | reset, brownout, hang, bus-off, fault injection and electrical feedback |
| L-MCU-005 | RETIRED — mandatory secure boot/authenticated update | historical ID retained; not reused |
| L-MCU-006 | RETIRED — mandatory protected identity/key and peer authentication | historical ID retained; not reused |
| L-MCU-007 | RETIRED — mandatory persistent trusted witness | replacement session validation pending; ID not reused |
| L-MCU-008 | Bounded memory for validated frame/reassembly/duplicate ledger | memory budget based on actual payloads, session count and failure handling |
| L-MCU-009 | Recovery without automatic drive rearm | physical inhibit confirmation, operator/service policy and new clearance/grants |
| L-MCU-010 | Traceable per-unit BOM and development effort | price at 1/10/100/1000 units, tax/shipping/currency/date, programming and PCB assembly |
| L-MCU-011 | Production and debugging toolchain available | programming, flash recovery and documented debugging |
| L-MCU-012 | Power, temperature, dimensions and connector constraints | Forma mechanical and electrical requirements still unspecified |
| L-MCU-013 | Configured device identification and firmware/configuration compatibility | common initialization and mismatch rejection |
| L-MCU-014 | Safe firmware update/reset recovery | drive inhibited, fresh session and authorization; interrupted update recovery |

## 3. Preliminary MCU families (manufacturer evidence, not procurement decision)

| Family | Confirmed official capabilities | Open questions |
| --- | --- | --- |
| STM32H533 | FDCAN; Cortex-M33 TrustZone; hardware cryptography, HUK-protected keys, ST-iRoT secure boot | exact SKU/pinout, PWM/ADC allocation, memory and cost |
| STM32H573 | FDCAN; Cortex-M33 TrustZone; crypto/HUK, ST-iRoT and Secure Manager | additional cost, size, power and functional benefit |
| NXP S32K344 | CAN-FD; automotive-oriented HSE security and safety software ecosystem | per-Forma total cost, package and development burden |

**Working priority:** withdrawn pending functional comparison. Existing families remain candidates, not a ranked shortlist. Include lower-cost non-security-oriented CAN-FD MCUs when exact peripheral budgets are available. Manufacturer evidence below is historical, not refreshed pricing or availability.

Manufacturer references (accessed 2026-11-04):
- https://www.st.com/en/microcontrollers-microprocessors/stm32h523-533.html
- https://www.st.com/en/microcontrollers-microprocessors/stm32h563-573.html
- https://wiki.st.com/stm32mcu/wiki/Security:Secure_Boot_for_STM32H5
- https://www.st.com/resource/en/datasheet/stm32h533ce.pdf
- https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-A-S32K344

## 4. Cost model: compare equivalent capability, not MCU unit price alone

Basic BOM = MCU + CAN-FD transceiver + external watchdog/latch + drive inhibit + power/passives + PCB/assembly + programming + development/maintenance allocation.

Compare exact part/package, peripheral allocation, memory, timing, power, temperature and quantity pricing at equivalent functional and safety requirements. No mandatory security premium. No defensible cost ranking without matched BOM and quantities.

## 5. Safety and timing gaps
- Specify number and types of motors per Forma, PWM frequency, ADC sampling, encoder inputs, sensors, braking/holding requirements, supply voltage/current, and size before fixing pin count or MCU.
- Establish T_detect + T_inhibit + T_mechanical for each hazardous actuator from measurements. Do not set a watchdog deadline by guessing.
- Distinguish communication liveness from MCU-health supervisor; valid packet reception is not proof that motor-control firmware is healthy.
- Verify common initialization, current-session rejection, update interruption and no automatic rearm; dynamic address allocation and discovery are separate Main/protocol requirements.

## 6. Required verification sequence
1. Confirm per-Forma actuator, sensor, power and physical constraints (requirements gate).
2. Produce pin/peripheral allocation and bus-load estimate for exact MCU SKUs (design gate).
3. Define numbered unit and integration tests for CAN-FD, watchdog, reset/brownout, session initialization, update recovery and motor inhibit (test specification gate).
4. Only after approved design and tests, implement firmware/driver integration and execute instrumented tests.
5. Preserve distinction between existing 66-A–H synthetic 98/98 PASS and any future hardware evidence.

## 7. Approved motor-channel policy and next decision
**Approved 2026-11-05: Option B — motor-control channel count varies by Forma type.** Common firmware behavior and protocol remain the baseline; per-Forma hardware descriptors declare available motor channels, timer/PWM/ADC/encoder assignments, electrical and mechanical limits. No specific motor-channel counts or MCU SKUs are approved yet. Next design gate: define the per-channel A/B capability descriptor and hardware inhibit verification, then build a per-Forma peripheral budget.

## 8. Approved A/B hybrid motor-control allocation (2026-11-05)
- **A: direct MCU control** is permitted for channels where Forma MCU performs timing, PWM, current and/or position/velocity loops, subject to driver and sensing design.
- **B: driver-assisted control** is permitted where an external motor-driver IC supports PWM generation, current regulation, protection or motion loops; delegate only capabilities explicitly verified for the selected IC.
- **Hybrid within one Forma is permitted:** assign A or B independently per motor channel. No uniform allocation or fixed motor count is assumed.
- A common per-channel hardware descriptor shall identify control mode, actuator type, PWM/timer/ADC/encoder requirements, driver interface, feedback availability, limits and safety inhibit/feedback route. A descriptor is configuration, not a substitute for runtime authorization or physical safety checks.
- For both modes, Forma-local policy and stop-latch remain authoritative; K2 external watchdog/default-off inhibit must be able to prevent drive despite MCU firmware hang or driver command acceptance. The actual electrical stop mechanism and failure coverage require hardware tests.
- **Open gate:** whether delegated drivers accept closed-loop position commands, current commands, PWM duty commands or combinations is device-specific; no driver or MCU selected. Determine a minimal channel capability model and test cases before implementation.

---
Open MeriForma > Runtime Invalidation Events > Suite 66-L > Forma MCU selection requirements
