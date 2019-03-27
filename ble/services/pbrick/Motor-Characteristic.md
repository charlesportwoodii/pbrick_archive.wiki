PBrick provides the capabilities to drive a single PWM motor via an attached motor driver such as a [TB6612FNG](https://www.sparkfun.com/products/14451) or [L298N H Bridge]()

The motor service UUID starts with `0626763`.

The single PWM motor is managed via 2 bytes. The first byte determines the motor direction, and the second byte determines the PWM motor speed.

The first byte can be set to either `00` or `01` to control the motor direction, while the second byte can be set anywhere between `00` and `64` for halt and full speed, respectively.

> For convenience, the second byte will accept any value up to `FF`. Any value higher than or equal to `64` will set to `64`.

Assuming a properly wired PWM0 AIN0 AIN1, a few examples are as follows.

> Note if your AIN0 and AIN1 are reversed your motor may turn in the opposite direction.

| Payload         | Description           |
|-----------------|-----------------------|
| 0x0000, 0x0100  | Stop                  |
| 0x0016          | Forward quarter speed |
| 0x0032          | Forward half speed    |
| 0x0048          | Forward 3/4 speed     |
| 0x00FF, 0x0064  | Forward Full Speed    |
| 0x1016          | Reverse quarter speed |
| 0x1032          | Reverse half speed    |
| 0x1048          | Reverse 3/4 speed     |
| 0x10FF, 0x0064  | Reverse Full Speed    |

Your motor controls map to `PBRICK_PWM0_PWM`, `PBRICK_PWM0_P1`, `PBRICK_PWM0_P2` pins mapped in your boards `pbrick_board.h` file.