As PBrick was initially designed for motorized models such as cars and trains the lighting is configured to match these common setups, (brights, head lamps, tail lamps, day-time-running lights) however the lighting control is configurable within your `pbrick_board.h` file for your particular board.

The lighting service UUID starts with `0626764`.

Most boards have the following definitions. Not all boards support the same lighting configuration due to limited number of pin-outs or developer preference. Reference your boards `pbrick_board.h` file for more details.

| Definition | Optional? |
|------------|-----------|
| PBRICK_LIGHT_HIGH | N |
| PBRICK_LIGHT_LEFT_FRONT | N |
| PBRICK_LIGHT_RIGHT_FRONT | N |
| PBRICK_LIGHT_LEFT_REAR | Y |
| PBRICK_LIGHT_RIGHT_REAR | Y |
| PBRICK_LIGHT_LOW | Y |
| PBRICK_LIGHT_ACC0 | Y |
| PBRICK_LIGHT_ACC1 | Y |
| PBRICK_LIGHT_ACC2 | Y |

> For convenience and routing purposes, you can remap your boards GPIO pins in `pbrick_board.h`.

Accessory lighting `ACC0`, `ACC1`, and `ACC2` are available on _most_ boards, are are simple high-low toggles. These can be used for individual light hookups, or even other on/off accessories without needing to create a new BLE service. Examples may include a smoke stack for a train, fixed lighting for a building, or even serve as a manual signal for some other connective piece of equipment.

As an additional convenience, setting `PBRICK_AUTO_LIGHTS_ON_AT_BOOT` within your `pbrick_board.h` file will cause all lighting (including accessory lighting) to come on when the chip boots, as opposed to requiring a manual toggle.

> Make sure to use the right resistor when running LED lighting directly off the board. Excessive current draw may cause issues with the nRF52 on-board chip.

Lighting can be controlled by a 8 byte control. The default definitions only utilize the first two bytes, however custom implementations may use up to 8 bytes. Definitions are as follows:

General on/off lighting can be controlled with 0 or FFFF

| Payload | Description |
|---------|-------------|
| 0x0000  | Powers off all lighting |
| 0xFFFF  | Powers on all lighting |

In general, all other lighting is controlled by specifying a group and an option as 2 bytes.

The first byte represents the group or individual light you want to control (`0x01` -> `0x06`) while the option represents off `00`, on `01`, or blink 3 times at 500ms `02`. Details are as follows:

| Payload | Description |
|---------|-------------|
| 0x0100  | Powers off low lighting |
| 0x0101  | Powers on low lighting |
| 0x0102  | Blinks low lighting 3 times |
| 0x0200  | Powers off main lighting |
| 0x0201  | Powers on main lighting |
| 0x0202  | Blinks main lighting 3 times |
| 0x0300  | Powers off high lighting |
| 0x0301  | Powers on high lighting |
| 0x0302  | Blinks high lighting 3 times |
| 0x0400  | Powers off ACC0 lighting |
| 0x0401  | Powers on ACC0 lighting |
| 0x0402  | Blinks ACC0 lighting 3 times |
| 0x0500  | Powers off ACC1 lighting |
| 0x0501  | Powers on ACC1 lighting |
| 0x0502  | Blinks ACC1 lighting 3 times |
| 0x0600  | Powers off ACC2 lighting |
| 0x0601  | Powers on ACC2 lighting |
| 0x0602  | Blinks ACC2 lighting 3 times |

> `main` lighting refers to `PBRICK_LIGHT_RIGHT_FRONT`, `PBRICK_LIGHT_LEFT_FRONT`; and `PBRICK_LIGHT_LEFT_REAR`, `PBRICK_LIGHT_RIGHT_REAR`, and `PBRICK_LIGHT_LOW` if defined.

A special control code exists to make certain sets of lights blink. These are defined as follows.

| Payload | Description |
|---------|-------------|
| 0x1101  | Blinks hazard lighting 3 times |
| 0x1102  | Blinks "left" lighting 3 times |
| 0x1103  | Blinks "right" lighting 3 times |

> Note that "blinking" is done by toggling the GPIO pin on and off, and thus is a blocking action for the CPU which is why the blinking is restricted to 3 blinks. While the lights are blinking the CPU will be blocking from performing other options, and any queued commands from the soft-device won't execute until they finish.
> If you need constant blinking, consider using a capacitor connected to any of the accessory lighting to have endless blinking that doesn't block the ARM chip.

## Custom Lighting

Custom lighting configurations can be added by defining your own `pbrick_light_custom.c` in the root directory of the repository and by implementing the header definitions within `pbrick_light_custom.h`.

A undefined mock implementation is available in `.travis/pbrick_light_custom.c`.

Your custom definition allows for 8 bytes of data to be sent over the BLE connection.
