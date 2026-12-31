# Digi-Terrarium — Hardware

[Project overview](README.md) · [Software plan](SOFTWARE.md)

**Updated:** December 31, 2026  
**Status:** Requirements and feasibility plan. No panel, controller, processor, schematic, PCB, completed enclosure or tested physical pair is confirmed.

## 1. Physical product vision

Digi-Terrarium comes as two small terrarium-style devices, one per partner. Each presents the same shared digital pet and provides a physical place for the couple's shared world.

The desired front display is a **transparent OLED touchscreen approximately the size of an iPhone 14 display**. This description is an approximate visual target, not a mechanical drawing or selected diagonal measurement. Final active area, outer dimensions and enclosure depth remain open.

Display choice will follow supplier quotes and customer feedback. A cheaper alternative is an option to evaluate, not an accepted replacement for the transparent-screen vision.

## 2. Requirements and unresolved choices

| Area | Direction | Evidence still needed |
|---|---|---|
| Display | Transparent OLED with touch desired | Actual panel, compatible touch assembly, cost and availability |
| Interface | Render a pet, status and basic controls | Resolution, color capability, memory and bandwidth requirements |
| Networking | Internet communication between the pair | Direct Wi-Fi or companion-device bridge |
| Bluetooth | Desired connection to phone/desktop | Purpose, compatibility and provisioning behavior |
| Input | Touch interaction | Controller, interface, calibration and enclosure integration |
| Visual personalization | Screen colors/effects desired | Panel color capability; separate LEDs optional |
| Power | External USB power proposed for early tests | Complete voltage/current budget and power integration |
| Enclosure | Small desktop terrarium-style housing | Mounts, cable routing, stability, light and heat behavior |
| PCB | Off-the-shelf development modules first proposed | Custom board only after interfaces and mechanics stabilize |

Battery power, speakers, microphones, sensors and living plants are not established requirements. Spotify sharing does not by itself mean the box needs speakers.

## 3. Validate the display before selecting a processor

Obtain documentation for the complete usable assembly, not just a bare panel:

- Exact model and active/outer dimensions, connector and mounting details.
- Resolution, color or monochrome capability, brightness and transparency specifications.
- Touch panel/overlay compatibility, controller and optical impact.
- Display controller board, interface timing, driver examples and supported platforms.
- Required rails, logic levels, peak/typical power and operating conditions.
- Sample cost for two complete assemblies, delivery, MOQ and quantity pricing.
- Lead time, availability horizon, warranty and defective-unit policy.
- Lifetime/burn-in guidance and relevant supplier test documentation.

A transparent panel listing does not establish that touch is included or that the assembly can render a colorful pet. Verify those capabilities explicitly.

Test a sample for indoor readability against the intended terrarium background, touch accuracy near edges, refresh behavior, static-image handling, startup and thermal behavior. Establish measurable pass criteria before the test and record results. Do not promise the desired transparent touchscreen at the tentative retail price before these checks.

## 4. Processor decision

STM32, ESP32-S3 and Raspberry Pi platforms are candidates discussed in the project. None is selected. A specific part or board cannot be approved from the family name alone.

| Candidate direction | Investigate | Decision evidence |
|---|---|---|
| STM32-based system | Display interface, rendering memory, touch driver and separate/integrated networking solution | Exact MCU/board and driver demonstration |
| ESP32-S3-based system | Display/touch compatibility, rendering requirements, available memory and networking behavior | Exact board configuration and measured prototype |
| Raspberry Pi/Linux-class system | Display-controller compatibility, boot behavior, power and total cost | Exact board/module, driver path and measured prototype |

Compare the **complete system**: processor, radio, display controller, touch controller, power conversion, cables, storage and software effort. Select the option that satisfies the actual display and product needs at a sustainable cost.

Do not assume a board has the required connector, voltage levels, RAM or driver merely because another board in the family does.

## 5. Proposed prototype bill of materials

Quantities below are for a pair. Prices are intentionally unknown until sourced.

| Item | Pair quantity | Selection status |
|---|---:|---|
| Display assemblies | 2 | Panel and included controller unknown |
| Compatible touch assemblies | 2, unless included above | Confirm whether integrated |
| Processor/development boards | 2 | Unselected |
| Networking modules | Up to 2, unless integrated | Architecture-dependent |
| Power supplies and cables | 2 sets | Determine after power budget |
| Power conversion/interface parts | As required | Determine from datasheets |
| Enclosures and mounts | 2 sets | Prototype design pending |
| Connectors and wiring | As required | Interface-dependent |
| Optional lighting | Undecided | Not required for initial shared-state proof |

Avoid double-counting integrated parts. Include assembly time, failed parts, shipping and taxes where applicable when estimating prototype spending.

## 6. Budget and commercial constraints

- **Prototype target:** approximately $200 total for two devices, flexible if impractical.
- **Tentative retail idea:** approximately $80 per pair, not a committed selling price.
- **Production BOM:** unknown. Prototype spending does not establish manufacturing cost.

The retail model must also cover assembly/test, enclosure, packaging, two-address delivery scenarios, payment fees, returns, warranty, ongoing service, support and acquisition. A display quote alone cannot establish viability.

If the screen assembly and the $80 idea conflict, bring the actual numbers and customer feedback to an explicit price/display/scope decision. Do not silently commit to a more expensive product or abandon the transparent display.

## 7. Bring-up sequence

1. **Documentation review:** confirm interfaces, voltage compatibility, power requirements and complete sample pricing.
2. **One display on a bench:** render a placeholder pet using supported sample code; verify touch separately.
3. **One connected unit:** fetch the shared state and issue one authorized action through the software contract.
4. **Two units:** operate on separate internet connections and verify synchronization.
5. **Recovery:** test boot, Wi-Fi loss, service loss, reconnect and interrupted actions.
6. **Enclosure integration:** verify mounting, strain relief, accessibility, stability and display visibility.
7. **Measured pilot readiness:** record actual power, temperature, setup effort and failure behavior before giving units to couples.

Use a suitable external certified supply for early prototypes where practical; module integration still needs electrical review and testing. A battery-powered version would require a separate power and charging design.

## 8. Do we need a custom PCB?

Not necessarily for the first feasibility prototype. Development boards and interface modules can prove the display, touch, connectivity and software behavior first.

Consider a custom PCB once the following are stable:

- Selected panel/controller and processor.
- Verified interfaces, pin assignments and power budget.
- Connector placement and enclosure dimensions.
- Assembly, test, sourcing and cost requirements.

Before manufacturing, review the schematic, footprints, mechanical fit, power paths and test access. No PCB design or manufacturing order is authorized by this planning document.

## 9. Acceptance evidence

| Area | What to record |
|---|---|
| Display | Part numbers, settings, indoor visibility, rendering and sample photos |
| Touch | Accuracy, missed/false touches and edge behavior |
| Power | Measured operating/peak current and startup behavior |
| Thermal | Test conditions, duration and measured temperatures |
| Networking | Setup success, reconnect behavior and separate-network test |
| Shared state | Both units show the accepted pet state without double rewards |
| Mechanics | Mounting, cable access, stability and serviceability |
| Cost | Supplier quotes, quantities, included parts and delivery assumptions |

No row is marked passed yet. Commercial sale also requires a launch-country-specific review of applicable product obligations, manufacturing consistency and support readiness; a working bench demo is not that review.

## 10. Next hardware task

Collect comparable quotes for complete transparent display/touch/controller assemblies and document the driver path. Use the results to choose a sample experiment and narrow the processor options before purchasing the full pair.
