Within this section is documentation for getting a development environment set-up to compile PBrick on your own machine.

## Software Requirements

Before you get started, you'll need to download and install a few dependencies.

1. First, you need to download the latest [ARM toolchain](https://developer.arm.com/tools-and-software/open-source-software/gnu-toolchain/gnu-rm/downloads)

  > PBrick has been tested with `2018-q4-major`. Support for other toolchains is at the developers discretion.

  After downloading and extracting the toolchain, add the `bin/` directory to your `$PATH` environment variable.

2. Download and install [Nordic SDK 15.3.0](https://www.nordicsemi.com/Software-and-Tools/Software/nRF5-SDK)

  Extract the Nordic SDK and set `NORDIC_SDK_PATH` environment variable to the extracted directory.

  > Note that you may need to adjust `components/toolchain/gcc/Makefile.posix` with the path to `gcc-arm-none-eabi-7-2018-q2-update/bin/`.

3. Download or port the [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) to your board and flash.

  > You'll need a J-Link/SWD debugger to flash the bootloader. More information about flashing the bootloader is available on the board specific page.

4. The [nRF Command Line Tools](https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF5-Command-Line-Tools) provide `mergehex` and `nrfjprog`, which you may need in the event of a bad flash or bootloader change.

5. Install [adafruit-nrfutil](https://github.com/adafruit/Adafruit_nRF52_nrfutil)

  > pip3 install --user adafruit-nrfutil

### Debugging

Primary development is done using Visual Studio Code. However Segger Studio or any other IDE can be used.

< Add information about debugging with VSCode >

### Hardware Recommendations

Depending upon your board, the only piece of hardware that you may need is a USB cable in order to flash the PBrick application to your device.

In the event your chip becomes bricked however and you want to recover, I recommend buying a cheap J-Link SWD Debugger, such as the [J-Link EDU Mini](https://www.adafruit.com/product/3571) as they are at the time of writing only $20 USD.

## Building PBrick

Once you have all the software dependencies installed, compiling PBrick is as simple as running `make <board>`. The board names are listed in the [boards](https://github.com/charlesportwoodii/pbrick/tree/master/boards) directory. Alternatively, if a board is not defined in your command a list of available boards will be printed out.

```
make
Makefile:5: *** Specified a board to build pca10059, mdk-usb-dongle, sparkfun-pro-mini.  Stop.
```

Depending on your system, compiling may take a few minutes. A successful compilation will result in a message similar to the following.

```
Linking target: _build/nrf52840_xxaa.out
   text    data     bss     dec     hex filename
  69048     208    4564   73820   1205c _build/nrf52840_xxaa.out
Preparing: _build/nrf52840_xxaa.hex
Preparing: _build/nrf52840_xxaa.bin
DONE nrf52840_xxaa
```

After building, a board specific `hex` file will be placed in the root application directory.

## Flashing

Once your program is built, you can flash the program directly from `make` by running the following command:

> Note that flashing requires a compatible Adafruit nRF52 Bootloader pre-flashed on the device.

1. Put your device into DFU mode. Most devices can be put into DFU by double tapping the RST button. As the reset procedure varies per board, reference the board specific implementation in the Adafruit nRF52 Bootload repository.

2. Flash your board with the appropriate image.
```
make SERIAL_PORT=/dev/tty.usbmodem1431201 BOARD=mdk-usb-dongle flash
```

> Flashing may take a few seconds. Do not unplug the dongle during flashing as it may corrupt the chip.