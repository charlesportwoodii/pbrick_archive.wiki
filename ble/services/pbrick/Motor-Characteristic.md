PBrick provides the capabilities to drive a single PWM motor via an attached motor driver such as a [TB6612FNG](https://www.sparkfun.com/products/14451) or [L298N H Bridge]()

The motor service UUID starts with `0626763`.

The single PWM motor is managed via 3 bytes. The first byte aligns to the motor you want to control, the second to the speed of the motor, and the third to the direction.

PBrick supports two types of motors: TB6612FNG like motors that have 2 control wires and a dedicated PWM wire, and L298N devices that perform PWM over two wires. A total of 4 PWM motors on 3 PWM channels. Each motor "type" can be used concurrently, however only 2 of each motor type can be used. Each motor can be controlled independently.

The first byte provides motor selection (0x01, 0x02, 0x03, 0x04). Unconnected motors, or undefined motors will be ignored.

The motor alignments to pin definitions are as follows:

| Motor # | P0 | P1 | PWM (Only for 3 wire ICs) |
|---------|----|----|--------------------------|
| 1 | `PBRICK_PWM0_P1` | `PBRICK_PWM0_P1` | `PBRICK_PWM0_PWM` |
| 2 | `PBRICK_PWM1_P1` | `PBRICK_PWM1_P1` | `PBRICK_PWM1_PWM` |
| 3 | `PBRICK_PWM2_P1` | `PBRICK_PWM2_P1` |  |
| 4 | `PBRICK_PWM3_P1` | `PBRICK_PWM3_P1` |  |

Motor 1 and 2 operate on a dual channel PWM, whereas motor 3 and 4 each operate on their own dual channel PWM. If motor 2 is not defined, Motor 1 will operate on a single channel PWM.

> For convenience, the second byte will accept any value up to `FF`. Any value higher than or equal to `64` will set to `64`.

Sample control signals for motor 1 are as follows:

| Payload            | Description           |
|--------------------|-----------------------|
| 0x000000, 0x000100 | Stop                  |
| 0x000016           | Forward quarter speed |
| 0x000032           | Forward half speed    |
| 0x000048           | Forward 3/4 speed     |
| 0x0000FF, 0x000064 | Forward Full Speed    |
| 0x001016           | Reverse quarter speed |
| 0x001032           | Reverse half speed    |
| 0x001048           | Reverse 3/4 speed     |
| 0x0010FF, 0x000064 | Reverse Full Speed    |
