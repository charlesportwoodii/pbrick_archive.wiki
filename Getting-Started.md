Within this section is documentation for getting a development environment set-up to compile PBrick on your own machine.

## Software Requirements

Before you get started, you'll need to download and install a few dependencies.

1. First, you need to download the latest [ARM toolchain](https://developer.arm.com/tools-and-software/open-source-software/gnu-toolchain/gnu-rm/downloads)

  > PBrick has been tested with `2018-q4-major`. Support for other toolchains is at the developers discretion.

  After downloading and extracting the toolchain, add the `bin/` directory to your `$PATH` environment variable.

2. Download and install [Nordic SDK 15.3.0](https://www.nordicsemi.com/Software-and-Tools/Software/nRF5-SDK)

  Extract the Nordic SDK and set `NORDIC_SDK_PATH` environment variable to the extracted directory.

  > Note that you may need to adjust `components/toolchain/gcc/Makefile.posix` with the path to `gcc-arm-none-eabi-7-2018-q2-update/bin/`.

3. Download or port the [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader).

4. Most chips can be flashed with [nRF Connect](https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF-Connect-for-desktop). Other chips such as the [Sparkfun Pro nRF52 Mini](boards/sparkfun-pro-mini.md) can be flashed via the U2F USB interface.

5. The [nRF Command Line Tools](https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF5-Command-Line-Tools) provide `mergehex` and `nrfjprog`, which you may need in the event of a bad flash or bootloader change.

6. If you have a J-Link SWD debugger [J-Link Commander](https://www.segger.com/products/debug-probes/j-link/tools/j-link-commander/) is also useful for debugging.

7. Install [adafruit-nrfutil](https://github.com/adafruit/Adafruit_nRF52_nrfutil)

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

< Todo: Add screenshots of flashing process >