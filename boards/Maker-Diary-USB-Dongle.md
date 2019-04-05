![Maker Diary nRF52840 USB Dongle](images/mdk-usb-dongle-pingout.png)

## Overview

The MDK USB Dongle is a small USB chip made my Maker Diary.

> This is currently my recommended board. Unless you need more pinouts, this little board can take care of all of your needs.

[Github](https://github.com/makerdiary/nrf52840-mdk-usb-dongle/)
[Where to Buy?](https://github.com/makerdiary/nrf52840-mdk-usb-dongle/#how-to-get-nrf52840-micro-dev-kit-usb-dongle)

### Pros
- Dedicated SWD pins.
- Combination of through holes and castellated edges for soldering two headers to each row.
- Power over USB _or_ through VIN pin without require soldering.
- SWD flashing doesn't reset UIRC (unlike [pca10059](nRF52840-Dongle)).
- At around $12, it's only slightly more expensive than pca10059.

### Cons
- Less pinouts than most other boards.
- Only has a single button which will be used by Adafruit nRF52 bootloader for reset.
- Ships from China, and generally less available unless you're willing to pay a premium for US vendors who stock it at Amazon for nearly twice the price.

## Flashing the Bootloader

> Note that to flash the bootloader you'll need a J-Link, at least until Adafruit publishes a self-installing bootloader.

1. Download the Adafruit nRF52840 Bootloader for this board from https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases.
2. Connect your J-Link to the SWD pins on the right side of the board. You'll need to connect the following pins from top to bottom:

| J Link | MDK |
|--------|-----|
| VREF   | 3V3 |
| GND    | GND |
| RST    | RST |
| SWIO   | IO  |
| SWCLK  | CLK |

> If you don't want to solder the board just yet, the through hole pins provide sufficient pressure and contact to connect a jumper cable.

3. Program the bootloader.

```
nrfjprog --program ./mdk_nrf52840_dongle_bootloader-0.2.10_s140_6.1.1.hex --chiperase -f nrf52 --reset
```

Once in bootloader mode you should see the RED led pulsing and a `MDK840DONGL` removable drive appear.

### Reset Methods

Single the dongle only has 1 button, there's only two ways to reset the board.

1. Double tap the RESET button (twice within 500ms).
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
    adafruit-nrfutil --verbose dfu serial --package mdk-usb-dongle.zip -p SERIAL_PORT -b 115200  --flowcontrol --singlebank --touch 1200
    ```

    > Make sure you adjust the package name and `SERIAL_PORT` to match the port on your machine.

### Using Git

Assuming all dependencies are satisfied in the [Getting Started Guide](Getting-Started), you can run the following command to flash the board.

```
make BOARD=mdk-usb-dongle SERIAL_PORT=/dev/ttyACM0 flash
```

> Make sure your board is in DFU mode _before_ flashing, otherwise the flash will fail.