![SparkFun Pro nRF52840](images/nrf52840-mini-graphical-datasheet-board-only-1000w.png)

## Overview

The SparkFun Pro nRF52840 Mini is a board made by SparkFun.

While not cheap, this board provides a lot of options most other boards don't have.

[Hookup Guide](https://learn.sparkfun.com/tutorials/sparkfun-pro-nrf52840-mini-hookup-guide)
[Where to Buy?](https://www.sparkfun.com/products/15025)

### Pros
- Lots of GPIO pins
- Lots of spare grounding pins
- QWICC connector
- SWD pins on the bottom and secondary CLK/IO pins on the bottom back provide lots of options for flashing and recovery.
- Can be powered over USB Mini, VIN pin, _or_ lipo battery via dedicated attachment.
- 2 reset methods.
- If powered over USB, attached lipo battery can be recharged.

### Cons
- Stock bootloader is _based_ off of the Adafruit Bootloader, but isn't exactly.
- At nearly $30 USB, this board is pricey. You can get 3 MDK or PCA10059 boards for the same price, and for only $5-10 more you can get a development kit from Maker Diary or Nordic. At this price point I'd expect there to be an integrated debugger.
- Soldering and connecting to a board will either block acces to the front switch for power, or block access to the SWD CLK/IO pins on the back. If you want a backup recovery method, make sure you have the SWIO/CLK pins soldered to something before connecting to your project.

## Flashing the Bootloader

> Note that to flash the bootloader you'll need a J-Link, at least until Adafruit publishes a self-installing bootloader.

1. Download the Adafruit nRF52840 Bootloader for this board from https://github.com/adafruit/Adafruit_nRF52_Bootloader/pull/62.
2. Connect your J-Link to the SWD pins on the bottom of the board, or manually connect to the SWIO/CLK pins on the bottom.
3. Program the bootloader.

```
nrfjprog --program ./sparkfun_pro_nrf52840_mini_bootloader-0.2.10_s140_6.1.1.hex --chiperase -f nrf52 --reset
```

Once in bootloader mode you should see the RED led pulsing and a `SRPKFNP840M` removable drive appear.

### Reset Methods

The dongle has 3 reset methods

1. Double tap the RESET button (twice within 500ms).
2. Press and hold both RESET and the white button.
2. Initiate a OTA DFU via the nRF Connect or custom application.

## Flashing the Application

### Using Releases

If you're just looking to flash the board:

1. Download the mdk-usb-dongle release from the Github releases page.
2. Install `adafruit-nrfutil`

    ```
    pip3 install --user adafruit-nrfutil
    ```
3. Run the following command to flash the board.

    ```
    adafruit-nrfutil --verbose dfu serial --package sparkfun-pro-mini.zip -p SERIAL_PORT -b 115200  --flowcontrol --singlebank --touch 1200
    ```

    > Make sure you adjust the package name and `SERIAL_PORT` to match the port on your machine.

### Using Git

Assuming all dependencies are satisfied in the [Getting Started Guide](Getting-Started), you can run the following command to flash the board.

```
make BOARD=sparkfun-pro-mini SERIAL_PORT=/dev/ttyACM0 flash
```

> Make sure your board is in DFU mode _before_ flashing, otherwise the flash will fail.