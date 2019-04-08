Need more functionality outside of the default PBrick lighting settings? You can extend PBrick lighting controls with your own custom code!

Examples of custom functionality you might want to add:
- Adapt lighting for buildings instead of vehicles.
- Create a signal crossing or a traffic light.
- Add PWM to have pulsing light effects.

To add custom lighting behavior you'll need to write your own code and make a few compile time declarations:

1. Create a `pbrick_light_custom.c` file and provide implementations for the following methods:

    - First you'll want to initialize your GPIO pins you want lighting on. If you want PWM as well you'd define those pins here.
    ```
    /**@brief Initialize custom lighting profile
     *
     * @return void
     */
    void pbrick_light_custom_init();
    ```

    - Next you'll need to implement your set method. The default implementation assumes a byte array of input data over bluetooth.

    ```
    /**@brief Set a custom lighting profile directly from BLE
     *
     * @param[in] uint8_t[]     option      2-8 bytes of data.
     * @return void
     */
    void pbrick_light_custom_set(const uint8_t option[]);
    ```

    > Your `pbrick_light_custom.c` won't interfere with any other PBrick functionality.
    > Ensure that you don't overwrite any existing definitions.

    > This method has a minimum of 2 bytes, and will have up to a maximum of 8 bytes, which should provide you with sufficient space to perform a variety of options and lighting functionality.

2. Add `PBRICK_LIGHT_CUSTOM=1` to your `make command:

    ```
    make PBRICK_LIGHT_CUSTOM=1 BOARD=mdk-usb-dongle clean default
    ```