# Digi-Terrarium — Software

[Project overview](../README.md) · [Hardware](../hardware/README.md)

**Software engineer:** Zai  
**Status:** Planned; a working application has not yet been verified.  
**Updated:** December 31, 2026

## What the software does

The software connects two partners to **one shared digital pet**. When either partner completes an activity, both screens should show the updated pet.

The companion app is intended to let users customize their pet and each box's appearance. The activity rules and app features are still being decided.

## Start with a simple browser demo

Before building the physical boxes, Zai can test the idea using two browser sessions with separate user accounts.

The first demo needs:

- One pet image.
- A hunger indicator.
- A background color.
- A “Complete activity” button.
- Saved progress shared between both partners.

Placeholder artwork is enough. The first goal is to prove that the shared pet works reliably.

## Possible tools

| Tool | What it would be used for |
|---|---|
| VS Code | Writing and editing the software |
| TypeScript | Writing the browser app with checks that help catch mistakes |
| Vite | Running and preparing the browser app |
| Supabase | A possible service for accounts, saved progress, and live updates |

These were explored in an earlier guide and are **candidates, not final choices**. Software for the physical boxes will depend on the hardware selected; browser code will not run directly on every controller board.

## How the boxes stay connected

The proposed approach is to save the pet's progress in an online service that both partners use. Each screen receives updates from that service.

Bluetooth is for nearby connections, such as setup with a phone. Communication between distant partners needs the internet. The exact connection method is still open.

## What must work before moving on

1. An activity on one screen updates the other.
2. Refreshing a screen keeps the saved progress.
3. Both partners can act at the same time without losing progress.
4. Retrying the same action does not give an extra reward.
5. Reconnecting restores the latest progress.
6. Other users cannot access the couple's pet.

Zai should record actual test results and add setup instructions with the working code. Passwords and private service keys must stay out of GitHub.

## March prototype target

Aim to run the shared-pet experience on two physical devices before March 10, 2027, using conventional displays around 6.1 inches. Start with the browser demo, then adapt to the selected hardware. Transparent OLED is deferred beyond this milestone. The date is a development target, not a guaranteed delivery or launch date.

## Later features

More pet customization, activities, animations, and the full companion app can follow the first demo. Spotify sharing remains a desired feature whose feasibility still needs checking.
