# Digi-Terrarium — Hardware

[Project overview](README.md) · [Software](SOFTWARE.md)

**Status:** Planning and testing. Final parts have not been selected.  
**Updated:** December 31, 2026

## What we want to build

Two small terrarium-style boxes, one for each partner. Both show the same shared digital pet.

The display goal is a **transparent OLED touchscreen around the size of an iPhone 14 screen**. We will decide what is practical after comparing supplier quotes and customer feedback.

## Main parts

- **Screen:** shows the pet and its world.
- **Controller board:** the small computer that runs each box.
- **Internet connection:** keeps the two boxes updated.
- **Power supply:** USB power is the proposed starting point.
- **Enclosure:** holds the parts and gives the product its terrarium appearance.

STM32, ESP32-S3, and Raspberry Pi are options we have discussed. None has been chosen. We can start with ready-made boards before deciding whether a custom circuit board is needed.

## Display options

| Option | Benefit | Tradeoff |
|---|---|---|
| Phone-sized transparent touchscreen | Closest to the original vision | Price, availability, and compatibility still need checking |
| Small transparent OLED | Lets us test a see-through pet display | Smaller graphics; affordable candidates discussed are monochrome and lack a touchscreen |
| Regular color touchscreen | Lets us test touch and colorful pet graphics | Not transparent |
| Reflected-image effect | Could make the pet appear to float inside the box | An illusion rather than a transparent screen; needs optical testing |

These are options to investigate, not accepted changes to the product.

## Budget

- **Prototype goal:** about $200 total for both boxes, with flexibility.
- **Possible selling price:** about $80 per pair, still an idea to test.

Actual costs are unknown. Include the complete working screen, electronics, enclosure, power supplies, and delivery when comparing options. A prototype budget does not establish a profitable selling price.

## Next steps

1. Get quotes and confirm what each screen includes.
2. Test one screen with a simple pet image and controls.
3. Choose a compatible controller board.
4. Connect two working units over the internet.
5. Test readability, touch, power, temperature, and reconnection.
6. Build enclosures after the parts and dimensions are confirmed.
