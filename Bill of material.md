For this project, I used :

- A 5M led strip with 300 WS281x LEDs on it. The 11 extra LEDs are useful for
  testing and replacement purposes. The important number here is 300 LEDs as you
  will need 1 LED per pixel.
- A Raspberry Pi 3B+ with a Micro SD card and [Arch Linux ARMv8](https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-3#installation)
  on it. (Raspbian should do the job too, aarch64 does not work)
- A 20×4 character LCD with its i²c backpack, [McHobby's one is really great](https://shop.mchobby.be/fr/afficheur-lcd-tft/881-lcd-20x4-backpack-i2c-blanc-sur-bleu-3232100008816.html).
- Plywood planks, depending on the size you want your finished product to be.
- Some push buttons and cables I had lying around. (Actually a LOT of cable)
- Some Dupont connectors, to wire cleanly the RPi to the buttons, the LEDs and
  the LCD.
