For models, toys, and other gadgets, your chip will most likely be in a inaccessible or hard-to-reach place, making application updates difficult, frustrating, and sometimes impossible.

As an alternative to using a USB cable to re-program your chip, the nRF52 chips allow for over-the-air re-flashing via the DFU service.

Information about how to initiate buttonless DFU is available in the Nordic SDK documentation.

https://www.nordicsemi.com/DocLib/Content/SDK_Doc/nRF5_SDK/v15-3-0/service_dfu

> Note that this functionality is only available on the `ble_dfu` branch. Builds in the _release_ section of Github do not yet support this functionality.