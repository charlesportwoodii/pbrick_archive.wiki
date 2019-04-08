Need more functionality outside of the default PBrick lighting settings? You can extend PBrick lighting controls with your own custom code!

Examples of custom functionality you might want to add:
- Adapt lighting for buildings instead of vehicles.
- Create a signal crossing or a traffic light.
- Add PWM to have pulsing light effects.

To add custom lighting behavior you'll need to write your own code and make a few compile time declarations:

1. Copy `./travis/pbrick_light_custom.c` to the root directory, then implement the methods

2. Add `PBRICK_LIGHT_CUSTOM=1` to your `make command:

    ```
    make PBRICK_LIGHT_CUSTOM=1 BOARD=mdk-usb-dongle clean default
    ```