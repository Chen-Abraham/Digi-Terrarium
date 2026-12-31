# Digi-Terrarium — Hardware

[Project overview](../README.md) · [Software](../software/README.md) · [Parts and links](PARTS.md)

**Status:** Planning and testing. Final parts have not been selected.  
**Updated:** December 31, 2026

## What we want to build

Two small terrarium-style boxes, one for each partner. Both show the same shared digital pet.

For the prototype targeted before **March 10, 2027**, aim for a **conventional color display around 6.1 inches** per box. We are provisionally treating 6.1 inches as the diagonal measurement.

Transparent OLED is deferred until after this milestone. Touch is still desired; no specific display or controller board has been selected.

## Main parts

- **Screen:** shows the pet and its world.
- **Controller board:** the small computer that runs each box.
- **Internet connection:** keeps the two boxes updated.
- **Power supply:** USB power is the proposed starting point.
- **Enclosure:** holds the parts and gives the product its terrarium appearance.

STM32, ESP32-S3, and Raspberry Pi are options we have discussed. None has been chosen. We can start with ready-made boards before deciding whether a custom circuit board is needed.

## Display options

**Current priority:** find an available conventional display near the 6.1-inch target with a supported controller and, ideally, touch. The earlier 4.3-inch option is smaller than this target. Transparent displays and reflected-image experiments below are future research, not dependencies for March.

| Option | Benefit | Tradeoff |
|---|---|---|
| Phone-sized transparent touchscreen | Closest to the original vision | Price, availability, and compatibility still need checking |
| Small transparent OLED | Lets us test a see-through pet display | Smaller graphics; affordable candidates discussed are monochrome and lack a touchscreen |
| Regular color touchscreen | Lets us test touch and colorful pet graphics | Not transparent |
| Reflected-image effect | Could make the pet appear to float inside the box | An illusion rather than a transparent screen; needs optical testing |

The larger conventional display is the current prototype direction. Exact parts and dimensions still need checking.

## Next steps

1. Get quotes and confirm what each screen includes.
2. Test one screen with a simple pet image and controls.
3. Choose a compatible controller board.
4. Connect two working units over the internet.
5. Test readability, touch, power, temperature, and reconnection.
6. Build enclosures after the parts and dimensions are confirmed.
