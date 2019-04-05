![nRF52840 USB Dongle (pca10059)](images/nRF52840-Dongle.png)

## A word of caution before working with this board

While PBrick supports this board I cannot advise on using it due to the UICR issue. Thus far I've permanently bricked, fried, and smoked more of these boards I care to confess to due to the bootloader not flashing correctly, or not being able to program it due to the bad placement of the SWD pins.

If you insist on using this board I recommend you _do not_ flash the Adafruit nRF52 bootloader. At the present time PBrick doesn't completely depend on the Adafruit nRF52 bootloader, and the only feature you'll be missing out on is DFU OTA updates over Bluetooth.

While you can fix this issue with the $600+ J-Link that can do 3.3v out, this project is designed for those looking to add bluetooth to their models, not for professional programmers.

Information for unbricking the device can be found at the following links:
- https://devzone.nordicsemi.com/tutorials/b/getting-started/posts/nrf52840-dongle-programming-tutorial
- https://www.nordicsemi.com/DocLib/Content/User_Guides/nrf52840_dongle/latest/UG/nrf52840_Dongle/hw_power_ext_reg_source

You have been warned.

## Overview

The nRF52840 USB Dongle is a chip made directly by Nordic Semiconductor.

[Where to Buy?](https://www.nordicsemi.com/About-us/BuyOnline?search_token=nRF52840DONGLE&series_token=nRF52840)

### Pros
- Cheapest nRF52 board available ($10 USD).
- Castellated edges
- Lots of GPIO pins.
- Quickly available in a variety of countries.
- 2 reset methods on chip

### Cons

> Most of my complains about this board specifically have to do with the UICR. If the UICR didn't reset on this board when flashing I'd prefer it to the others.

- Has to be powered over USB unless you modify the board. VIN is only supported via the `VDD_OUT` pin after cutting SB2 and soldering SB1 on the back of the board. The thin cut makes it difficult to _revert_ this state once soldered.
- UICR is reset when flashing the bootloader. Unless you're careful you can easily brick the chip, requiring you to make the aforementioned modifications.
- SWD pads are difficult to contact even with a breakout pad. SB1 pin once soldered can easily block SWD pads making flashing/recovering even more complicated.

## Flashing the Bootloader

> Note that to flash the bootloader you'll need a J-Link, at least until Adafruit publishes a self-installing bootloader.

1. Download the Adafruit nRF52840 Bootloader for this board from https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases.
2. Connect your J-Link to the SWD pads on the bottom of the board.

    > I've found getting J-Link to detect the device to be rather difficult compared to other boards. If J-Link complains about low voltage remove the SWD pin you're using and re-position.

3. Flash the bootloader.

```
# Program the Bootloader
# DO NOT RESET OR REMOVE POWER UNTIL RESETTING THE UICR
nrfjprog --program ./pca10059_bootloader-0.2.10_s140_6.1.1.hex --chiperase -f nrf52

# Reset the UICR so USB works
nrfjprog --memwr 0x10001304 --val 0xFFFFFFFD
```

> DO NOT RESET OR POWER OFF THE CHIP BEFORE RE-RESETTING THE UICR. DOING SO WILL REQUIRE YOU TO SOLDER THE CHIP TO PERMANENTLY ACCEPT POWER FROM `VDD OUT`.

Once in bootloader mode you should see the GREEN led pulsing and a `NRF52BOOT` removable drive appear.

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
    adafruit-nrfutil --verbose dfu serial --package pca10059.zip -p SERIAL_PORT -b 115200  --flowcontrol --singlebank --touch 1200
    ```

    > Make sure you adjust the package name and `SERIAL_PORT` to match the port on your machine.

### Using Git

Assuming all dependencies are satisfied in the [Getting Started Guide](Getting-Started), you can run the following command to flash the board.

```
make BOARD=pca10059 SERIAL_PORT=/dev/ttyACM0 flash
```

> Make sure your board is in DFU mode _before_ flashing, otherwise the flash will fail.