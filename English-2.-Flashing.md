**First of all, Install Google Chrome.**

Download **Openlrs Configurator** https://chrome.google.com/webstore/detail/openlrsng-configurator/focgpgmpinbadijfcdimbdkgnpndjnkl

Download firmware: 

**TX Module** - https://github.com/baychi/OpenExpertTX

**RX module** - https://github.com/baychi/OpenTinyRX

Push "Download ZIP"

![](https://github.com/axulige/Pictures/blob/master/Baychi11.jpg)

**Open Configurator.**

Select the COM port from the menu. (Click Disconnect if the Configurator has auto-connected).

Don’t click **Connect**. Click on **Firmware Flasher**.

![](https://github.com/axulige/Pictures/blob/master/Flash1.jpg)

Than click "Module type" and click **LOAD CUSTOM FIRMWARE**

![](https://github.com/axulige/Pictures/blob/master/Flash2.jpg)

When you push LOAD CUSTOM FIRMWARE , find necessery firmware in downloaded (unzip) folder  \OpenExpertTX-master\hex for Transmitter (HawkEye, Izi LRS, ChipLRS) "oetx27hetx328.hex" . For transmitter OrangRX (from Hobbyking) use"oetx27ortx328.hex". ( for other transmitter read  readme.txt in folder OpenExpertTX-master).

![](https://github.com/axulige/Pictures/blob/master/33.jpg)

Select erase eeprom. It is always recommended to leave this enabled unless you know what you’re doing.

Click the **Flash Firmware button**. If the flashing was unsuccessful, check to make sure the correct COM-port is selected, the pins have been connected properly (you may have to swap TX and RX, depending on your USB-serial adapter), the LEDs on the receiver are off for the duration of the flashing (indicating that the device is indeed being flashed), and that the device being flashed is being powered properly. Some 1-watt transmitters draw more power than a USB port can give; in this case the transmitter must be powered by a battery while flashing.

For receiver make the same!

Download RX firmware https://github.com/baychi/OpenTinyRX

UNZIP folder.

Сhoose "**oerx213orange328.hex**". It's for Flytron v2 / OrangeRX / Hawkeye blue / Chiplrs 

Receivers DTFUHF are not supported!!!!!

Flash as Transmitter.

![](https://github.com/axulige/Pictures/blob/master/6.jpg)

If all right Receiver will blink two times and will LED off, now Receiver wating Transmitter!  When transmitter ON, blue (green) LED will  light ON (not blinking!, just shine)!!!

Move to Adjust Transmitter! 