## BKB standard

The "BKB standard" is a standard pinout that was defined by a committee of designers on the BastardKB Discord server when the first RP2040 were created in 2022.

![BKB standard pinout, on the Sea-picro](https://github.com/joshajohnson/sea-picro/raw/master/documentation/pinout/sea-picro-top-pinout-rory-render.png)

These boards are designed to be a drop-in replacement for keyboards wanting an upgrade from ATmega32u4 based pro micros (_eg._ Elite-C).

They are using the [RP2040 microcontroller chip](https://www.raspberrypi.com/products/rp2040/) designed by [Raspberry Pi](https://www.raspberrypi.com/), which features dual M0+ processors at up to 133MHz

## Pinout compatibility

Controller | Pin-compatible | Flash size | Vbus detection | Notes
---------- | -------------- | ---------- | -------------- | -----
[0xB2 Splinky](https://github.com/plut0nium/0xB2/) | Yes | _varies_ (up to 16MB) | Yes | Included in [Bastard Keyboards](https://bastardkb.com) kits
[Elite-Pi](https://docs.keeb.io/elite-pi-guide) | Yes | 2MB | Yes | Available at [SplitKB](https://splitkb.com/collections/featured-products/products/elite-pi)
[Sea-picro](https://github.com/joshajohnson/sea-picro) | Yes | 16MB | Yes | [One-button Reset / Bootloader circuit](https://github.com/joshajohnson/sea-picro#one-button-reset--bootloader-circuit)
[Frood](https://github.com/piit79/Frood) | Unconfirmed (not tested yet) | 2MB | Yes |
[0xCB Helios](https://github.com/0xCB-dev/0xCB-Helios) | Unconfirmed (not tested yet) | 16MB | Yes | Also with a One-button Reset / Bootloader circuit, and with ESD protection. Available at [Keeb Supply](https://keeb.supply/products/0xcb-helios).
[Liatris](https://splitkb.com/products/liatris) | Unconfirmed (not tested yet) | 16MB | Yes | Available at [SplitKB](https://splitkb.com/collections/featured-products/products/liatris).
[SparkFun Pro Micro - RP2040](https://www.sparkfun.com/products/18288) | No* (correct pinout, but no bottom row) | 16MB | No | The QWIIC connector causes tolerance issues with the BKB adapter, and the reset buttons collide with the pin headers
[Adafruit KB2040 - RP2040 Kee Boar Driver](https://www.adafruit.com/product/5302) | No (different pinout) | 8MB | No |
[Blok](https://peg.software/docs/blok) | No (different pinout, namely i2c pins) | 16MB | Unspecified |

## Firmware compatibility

All controllers above marked as pin-compatible, and using the same second-stage bootloader as the Splinky) should be compatible out-of-the-box with the [Bastard Keyboard firmwares](https://github.com/bastardkb/bastardkb-qmk/releases) targeting the Splinky v3, _ie._ `splinky_3` firmwares.

### Bootloader

See [QMK's RP2040 second stage bootloader selection](https://qmk.github.io/qmk_docs_devel/#/platformdev_rp2040?id=rp2040-second-stage-bootloader-selection) documentation.

## USB-C port compatibility

For the USB-C port to align perfectly in the Bastard Keyboard cases, the controller needs to use a USB-C connector of specific dimensions, otherwise it might be slightly offset on the Z axis.

The Splinky controller sold as part of the Bastard Keyboard kits are using a compatible port. If you are sourcing your own controller, make sure that the USB-C port dimensions are correct.