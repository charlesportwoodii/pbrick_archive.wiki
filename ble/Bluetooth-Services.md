In order to issue commands to your PBrick, you'll need to connect to it over Bluetooth low energy either through a custom built application, or by using the nRF Connect application for either desktop, iOS, or Android.

- [nRF Connect for Desktop](https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF-Connect-for-desktop)
- [nRF Connect for Mobile](https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF-Connect-for-mobile)

Within nRF Connect your PBrick will show up as `PBR`.

> The exported name can be changed in by setting `#define DEVICE_NAME "<something>"` in `main.c`.

A list of services and characteristics exported by PBrick is listed as follows. For more information about a particular service.

## PBrick Service

The PBrick service exports controls several controls. Details for each characteristic is listed as follows.

| Characteristic                   | Detail                                  |
|----------------------------------|-----------------------------------------|
| [Lighting](services/pbrick/Lighting-Characteristic) | Provides programmable lighting control. |
| [Motor](services/pbrick/Motor-Characteristic)       | Provides control for PWM motor. |

## DFU Service

Details for the DFU service is listed as follows. The DFU services allows over-the-air updates to allow firmware updates without USB.

| Characteristic                   | Detail                                  |
|----------------------------------|-----------------------------------------|
| [DFU](services/dfu/OTA-DFU-Mode) | Provides over-the-air firmware updates. |