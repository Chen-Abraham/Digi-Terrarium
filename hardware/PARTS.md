# Digi-Terrarium — Parts and Links

[Hardware](README.md) · [Project overview](../README.md)

**Updated:** December 31, 2026

A shortlist of hardware candidates discussed so far. Nothing here has been selected or ordered. Confirm compatibility and availability with the supplier before purchasing.

## Current prototype priority

Aim for a conventional color display around **6.1 inches** for the prototype before **March 10, 2027**. Diagonal sizing is a working assumption. A matching panel has not yet been shortlisted or selected. Touch remains desired. The 4.3-inch board linked below is an earlier smaller comparison, not a match for the new size target.

## Future research: transparent display candidates

| Part | Link | Notes |
|---|---|---|
| Grahowlet 5-inch display, HX0501802 | [Product page](https://www.grahtouch.com/touch-screen-module/transparent-oled-touch-display.html) | Touch is listed, but the page's OLED title conflicts with TFT/IPS specifications. Confirm whether the whole screen is actually see-through. |
| WINSTAR 1.51-inch OLED, WEO012856A | [Product page](https://www.winstar.com.tw/products/oled-module/transparent-oled-display/1-51inch-128x56-transparent-oled.html) | Small monochrome transparent display; no integrated touchscreen listed. Ask about a complete evaluation board. |
| Waveshare 1.51-inch transparent OLED | [Product page](https://www.waveshare.com/product/displays/oled/1.51inch-transparent-oled.htm) | Driver-equipped monochrome display module; requires a separate controller board and input solution. |
| M5Stack Glass2 | [Product page](https://shop.m5stack.com/products/glass-2-unit-w-1-51inch-transparent-oled) | Small transparent OLED module with I²C connection; no touchscreen. |
| LILYGO T-TV | [Product page](https://lilygo.cc/products/t-tv) | Small transparent OLED with ESP32, wireless connectivity, and enclosure. Touch button rather than touchscreen; confirm stock. |
| New Vision custom transparent AMOLED | [Supplier page](https://www.newvision-cn.com/transparent-amoled-display-demos_p166127.html) | Custom full-color display lead. Ask about working samples, touch, controller electronics, and minimum order quantities. |

## Nontransparent touchscreen alternative

| Part | Link | Notes |
|---|---|---|
| Waveshare ESP32-S3 4.3-inch LCD board | [Product page](https://www.waveshare.com/product/esp32-s3-touch-lcd-4.3.htm) | Color display with controller and wireless connectivity. Select the touch version. Useful for testing interaction, but not transparent. |

## Documentation and supplier contacts

- [WINSTAR WEO012856A datasheet](https://www.winstar.com.tw/uploads/files/f8772fac89b45c9963854596b739356c.pdf)
- [WINSTAR transparent OLED background](https://www.winstar.com.tw/transparent-oled-toled-display.html)
- [Waveshare transparent OLED setup guide](https://www.waveshare.com/wiki/1.51inch_Transparent_OLED)
- [Waveshare ESP32-S3 touchscreen documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3)
- Grahowlet: use the inquiry/contact options on its product page.
- WINSTAR: use the inquiry/contact options on its product page.
- New Vision: **info@newvision-cn.com**
- LILYGO product inquiries: **orders@lilygo.cc**
- M5Stack support: **support@m5stack.com**

## Reflected-image option

- [Pepper's ghost explanation](https://en.wikipedia.org/wiki/Pepper%27s_ghost) — background on an optical effect that could make a pet appear to float. This is not a transparent OLED component or a selected design.

## Still to choose

Controller boards, power supplies, cables, input controls, and enclosure materials depend on the selected display. Add exact part numbers and purchase links once compatibility has been checked.
