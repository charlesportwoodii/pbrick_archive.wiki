## A word of caution before working with this board

While PBrick supports this board I cannot advise on using it due to the UICR issue. Thus far I've permanently bricked, fried, and smoked more of these boards I care to confess to due to the bootloader not flashing correctly, or not being able to program it due to the bad placement of the SWD pins.

If you insist on using this board I recommend you _do not_ flash the Adafruit nRF52 bootloader. At the present time PBrick doesn't completely depend on the Adafruit nRF52 bootloader, and the only feature you'll be missing out on is DFU OTA updates over Bluetooth.

While you can fix this issue with the $600+ J-Link that can do 3.3v out, this project is designed for those looking to add bluetooth to their models, not for professional programmers.

Information for unbricking the device can be found at the following links:
- https://devzone.nordicsemi.com/tutorials/b/getting-started/posts/nrf52840-dongle-programming-tutorial
- https://www.nordicsemi.com/DocLib/Content/User_Guides/nrf52840_dongle/latest/UG/nrf52840_Dongle/hw_power_ext_reg_source

You have been warned.
 
## Flashing the Adafruit nRF52 Bootloader

Please read this section thoroughly before attempting. pca10059 will be reset to low voltage mode permanently if you do not follow these instructions, and recovering it from this state is difficult and requires permanently adapting the board to receive power over `VDD OUT`.
 
1. Download the appropriate pca10059 bootloader hex from the [Adafruit nRF52840 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) releases.
2. Connect a J-Link to the device using the SWD pads on the back of the device then program using the following commands.

I've found getting J-Link to detect the device to be rather difficult compared to other boards. If J-Link complains about low voltage remove the SWD pin you're using and re-position.

```
# Program the Bootloader
nrfjprog --program ./pca10059_bootloader-0.2.10_s140_6.1.1.hex --chiperase -f nrf52 --log

# Reset the UICR so USB works
nrfjprog --memwr 0x10001304 --val 0xFFFFFFFD
```

> DO NOT RESET OR POWER OFF THE CHIP BEFORE RE-RESETTING THE UICR. DOING SO WILL REQUIRE YOU TO SOLDER THE CHIP TO PERMANENTLY ACCEPT POWER FROM `VDD OUT`.