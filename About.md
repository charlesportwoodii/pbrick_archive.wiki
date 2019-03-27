PBrick originally was designed to provide a power and control circuit for a LEGO steam engine I was building in 2017, and has since expanded to several boards and support various compile-time configurations.

The nRF52 chipset was chosen for it's relatively inexpensive price point, size, range and developer SDK. Compared to an Arduino, nRF52 chips and dongles are relatively inexpensive (comparing $10 for a nRF52840 Dongle to an Ardunio Uno at $20). Given my initial inexperience developing for embedded hardware, and knowing that I was going to cook a few chips in the process I wanted a platform that wouldn't cost much to replace.

The introduction of Bluetooth 5 also provided a platform that didn't require directly line of sight (which LEGO power function IR requires), while providing good range for trains that would run around a relatively large track (this was before PoweredUp! existed).

These factors, combined with the C level SDK made the nRF52 chipset the ideal choice for developing a small lightweight platform to embed in my model.