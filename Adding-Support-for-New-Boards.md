Before diving into how to create a new board, let's first take a look at the directory structure for a board.

Each board has the following directory and file structure within the `boards/` directory.

```
board_model/
    s140/
        armgcc/
            Makefile
            pbrick_gcc_nrf52.ld
        config/
            sdk_config.h
        include/
            pbrick_board.h
            custom_board.h
```

The first level (s140) representes the soft-device used by the board.

The `armgcc` folder contains any linker configuration needed by your board (usually to set the memory layout), and a board-specific `Makefile` used to actually compile the board. The `Makefile` for most boards is pretty similar.

Within the `config` directory is your boards `sdk_config.h` header file which is specific to your board. Depending upon your exact chipset, your boards `sdk_config.h` may contain minor optimizations. In general though this file enables bluetooth, gpio pins, pwm, and other necessary functions.

The `include` directory is where all the configuration happens.

`custom_board.h` is an optional file, and is only necessary for boards not defined by the nRF52 SDK. If you're using a nRF52840 Dongle or Thingy, this file won't be defined. In general however this file provides general definitions to specific GPIO pins.

> At a technical level, `boards.h` within the nRF SDK will reference `custom_board.h`. This file exists primarily to avoid making changes to the SDK itself.

`pbrick_board.h` defines all the GPIO pin mappings for Pbrick services such as PWM and lighting mappings. All boards define their own `pbrick_board.h`, and if necessary enable or disable certain services.

## Adding a new board

Adding support for a new board is relatively straight-forward.

1. First, we need to create the necessary directory structure.

    ```
    mkdir -p board_name/s140/armgcc board_name/s140/config board_name/s140/include
    ```

    > Be sure to appropriately name your board, and use the correct Soft Device version.

2. Next, copy the `sdk_config.h` file from any existing board to your `config` directory.

    > There are relatively few differences between boards for `sdk_config.h`. In general you should be able to use any boards `sdk_config.h` file without any problems.

3. If you're adding support for a board not explicitly declared in the nordic SDK, you'll need to create a `custom_board.h`. This contains definition mappings for onboard LEDs and GPIO pins. Most manufacturers will provide this if they claim support for the nRF52 SDK (Sparkfun is particularly good at this).

    If your manufactuer doesn't provide a board head, you'll need to define one your own. Reference `components/boards/boards.h` for any definitions you need to define.

4. Next, you'll need to create your own `pbrick_board.h`.

    The following definitions are _required_.
    ```
    // On board LEDS
    #define PBRICK_LED1
    #define PBRICK_LED2
    #define PBRICK_LED3

    // Motor control
    #define PBRICK_PWM0_PWM
    #define PBRICK_PWM0_P1
    #define PBRICK_PWM0_P2

    // LED definitions
    #define PBRICK_LIGHT_HIGH

    // Main headlights
    #define PBRICK_LIGHT_LEFT_FRONT
    #define PBRICK_LIGHT_RIGHT_FRONT
    ```

    Optional definitions are as follows:

    ```
    #define PBRICK_LIGHT_LEFT_REAR
    #define PBRICK_LIGHT_RIGHT_REAR

    // Daytime running lights
    #define PBRICK_LIGHT_LOW

    // Accessory lighting
    #define PBRICK_LIGHT_ACC0
    #define PBRICK_LIGHT_ACC1
    #define PBRICK_LIGHT_ACC2
    ```

    If you want all lighting to come on when the chip starts up, define the following:

    ```
    #define PBRICK_AUTO_LIGHTS_ON_AT_BOOT
    ```

5. Similar to your `custom_board.h`, most manufacturers will provide linker options to maximize available memory. Even with the soft-device, Pbrick is relatively small, so if you are unable to find an optimized linker file copy a linker file from the BLE_BLINKY app in the SDK BLE PERIPHIAL directory and rename it to `pbrick_gcc_nrf52.ld` and place it in your `armgcc` directory.

6. Next, copy `pca10059/armgcc/Makefile` to your boards `armgcc` directory.

    If your using a custom board, you'll need to make a few `CFLAGS` and `ASMFLAGS` changes.

    > Note that diff style is used here.

    Change your `CFLAGS` to use your `custom_board.h` configuration.

    ```
    - CFLAGS += -DBOARD_PCA10059
    + CFLAGS += -DBOARD_CUSTOM
    ```

    Change your `ASMFLAGS` to use your `custom_board.h` configuration.

    ```
    - ASMFLAGS += -DBOARD_PCA10059
    + ASMFLAGS += -DBOARD_CUSTOM
    ```

    Some boards (such as the Maker Diary USB Dongle) are configured to use GPIO as a pin reset, and thus will prevent bootloader entry if this is enabled. Check with your manufacturer, then comment out the following lines if necessary.

    ```
    - ASMFLAGS += -DCONFIG_GPIO_AS_PINRESET
    + # ASMFLAGS += -DCONFIG_GPIO_AS_PINRESET

    - CFLAGS += -DCONFIG_GPIO_AS_PINRESET
    + # CFLAGS += -DCONFIG_GPIO_AS_PINRESET
    ```

6. Finally, open up the `Makefile` in the root directory of the project and add support for your board.

    - Add your board name to the `SUPPORTED_BOARDS` definition at the top of your file.
    - Add a `.PHONY` and target to directly build your board.
        ```
        .PHONY: board_name
        board_name: check-env
            $(MAKE) -C boards/board_name/s140/armgcc
        ```

Assuming your board is ready, you should be able to compile PBrick for your new board by running `make BOARD=<board>`.
