# Digi-Terrarium

### A little world you care for together, even when you're apart.

Digi-Terrarium is a product in development for long-distance couples: **two connected physical terrariums, one shared digital pet**. Each partner keeps a device in their own space, creating a small shared world they can personalize and care for together.

The goal is to make everyday connection feel tangible through a playful routine between messages, calls, and visits.

> **Project status:** Concept development and feasibility validation. The features below describe the intended experience, not a finished or available product. No release date has been announced.

## The experience

Imagine a small terrarium on your desk showing a pet you share with your partner. Your partner has another terrarium in their home, displaying the same pet. Completing an activity together helps care for that shared companion, and both devices reflect the updated state.

The experience should be easy to return to during an ordinary day. We are exploring how to make shared care enjoyable without turning it into another obligation.

## Planned features

| Feature | Intended experience | Current status |
|---|---|---|
| One shared pet | Both partners care for the same customizable companion | Core product direction; working implementation not yet verified |
| Paired physical devices | A terrarium in each partner's home | Hardware feasibility stage |
| Internet synchronization | Pet state stays consistent across different locations | Architecture and live testing pending |
| Couple activities | Shared activities contribute to pet care | Activity and reward rules still being defined |
| Companion app | Personalize the pet and each device's appearance | Planned; platform and scope undecided |
| Transparent touchscreen | Display the digital world on a transparent OLED with touch interaction | Desired direction; panel, touch integration, cost, and drivers unverified |
| Color personalization | Customize screen colors and visual effects | Planned |
| Bluetooth connectivity | Connect with a phone or desktop for a role such as setup or interaction | Exact role undecided |
| Spotify sharing | Explore sending music to a partner's Spotify experience | Feasibility and commercial integration unverified |

Bluetooth would provide a nearby connection. Communication between distant partners requires an internet connection; whether that comes directly through Wi-Fi or through a companion device remains an open decision.

## Display and hardware vision

The current display goal is a **transparent OLED touchscreen approximately the size of an iPhone 14 display**, integrated into a small terrarium-style enclosure.

This is a design goal rather than a selected component. Before choosing hardware, we need to establish:

- A real panel and compatible touch solution.
- The complete display/controller cost and availability.
- Readability, transparency, and contrast in normal indoor lighting.
- Touch performance, power requirements, and enclosure constraints.
- Processor compatibility, driver support, and rendering requirements.

STM32, ESP32-S3, and Raspberry Pi platforms have been discussed, but **no processor has been selected**. A custom PCB is also not yet selected for the first prototype. Display choice will follow supplier quotes and customer feedback.

## First prototype

The first software milestone is deliberately small: prove that two people can reliably interact with the same pet.

1. Display one pet, a hunger indicator, a background color, and a “Complete activity” button.
2. Connect two separately authenticated browser sessions to the same pet.
3. Make a valid activity update visible in both sessions.
4. Preserve authoritative pet state after refreshing either session.
5. Handle simultaneous actions, interrupted connections, and repeated requests correctly.
6. Prevent unrelated users from accessing another couple's pet.

A repeated request must not award food twice. Reconnecting a device must not overwrite newer state.

A prior browser prototype guide explored **TypeScript, Vite, and Supabase**. That is a candidate implementation path, not a verified deployed application. Browser code also cannot run directly on a microcontroller; the eventual device interface may require a different rendering stack.

## Development roadmap

| Phase | Focus | Evidence needed to move forward |
|---|---|---|
| 1. Understand the customer | Interview long-distance couples about existing routines, purchases, and unmet needs | Repeated problems supported by concrete examples |
| 2. Validate the shared-pet software | Build and test the two-session browser prototype | Demonstrated synchronization, persistence, access isolation, and recovery |
| 3. Establish hardware feasibility | Compare display assemblies and bring up sample hardware | Documented costs, compatible interfaces, and measured display/touch behavior |
| 4. Build a physical pair | Integrate display, input, connectivity, power, and enclosure | Two working devices with reliable setup and reconnection |
| 5. Run a small pilot | Observe voluntary use by real couples | Both-partner participation, reliability results, support effort, and feedback |
| 6. Evaluate a commercial launch | Refine manufacturing, pricing, fulfillment, and support | Sustainable costs, customer demand, and launch readiness |

These phases are a proposed sequence, not delivery commitments.

## Building a business

The goal is to develop a product people want to buy **and continue using**.

Early work will test whether a physical shared terrarium adds enough value beyond existing calls, messages, relationship apps, and shared-pet apps. Interest in the concept alone will not establish demand.

Current planning targets:

| Item | Initial target | Meaning |
|---|---|---|
| Minimum prototype | Approximately **$200 total for the pair**, with flexibility | A prototype goal, not an established manufacturing cost |
| Potential retail price | Approximately **$80 per pair** | An initial hypothesis to test, not a confirmed offer |

A viable selling price must account for both devices, assembly, packaging, delivery, payment fees, returns, warranty, ongoing service, support, and customer acquisition. These costs have not yet been established.

Instagram and TikTok are intended channels for sharing development and finding interested couples. Concept visuals and simulated demonstrations will be clearly labeled, and product claims will follow verified progress.

## Getting started with the project

Start with the two engineering documents:

- [Software plan](SOFTWARE.md) — requirements, proposed architecture, tools, shared-state behavior, and acceptance tests.
- [Hardware plan](HARDWARE.md) — display requirements, processor decisions, prototype BOM, budget, and bring-up sequence.

These are planning documents; application source and hardware design files have not yet been added. Other business planning documents and selected third-party references remain in the working project files.

For the first engineering session:

1. Agree on the smallest shared-pet state and activity behavior.
2. Choose and document the browser prototype setup.
3. Run the two-session test before adding complex artwork or integrations.
4. Record what passed, what failed, and the exact setup needed to reproduce it.
5. Use actual display documentation before committing to a hardware platform.

There is no confirmed build or installation command in this repository yet. Setup instructions should be added alongside the actual implementation and verified against a clean environment.

## Team

- **Abraham** — project owner.
- **Zai** — software engineer.

## Feedback

Useful feedback includes a recent example of how you and your partner stay connected, a shared routine you stopped using and why, or a reason a dedicated device would or would not fit your daily life.

Please keep personal relationship details, contact information, and credentials out of public issues.

---

**Last updated:** December 31, 2026.
