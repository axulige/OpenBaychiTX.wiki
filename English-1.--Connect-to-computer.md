**WARNING**
***

100mW radio modules are not 5 volt tolerant! Do not connect 5 volt to the module, you will kill radio module. Only connect a dongle that provides 3.3 volt power.
**Always attach an ANTENNA**

**Connecting a device with on-board USB (ChipLRS, Delux TX)**

Just connect, install driver, and flash!

**Connecting a device without USB (Hawkeye, OrangRX)**

You have to buy USB-adpter (dongle), like this https://github.com/axulige/Pictures/blob/master/USB.jpg
Buy at EBAY: http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR11.TRC2.A0.H0.Xcp2104.TRS1&_nkw=cp2104&_sacat=0 or like this http://www.ebay.com/sch/i.html?_odkw=cp2104&_osacat=0&_from=R40&_trksid=p2045573.m570.l1313.TR11.TRC2.A0.H0.Xftdi.TRS1&_nkw=ftdi&_sacat=0

Than install driver.

CP2102: http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx

FTDI: http://www.ftdichip.com/Drivers/VCP.htm 

**TX module** have UART pins. 

![](https://github.com/axulige/Pictures/blob/master/TX.UART.jpg)

![](https://github.com/axulige/Pictures/blob/master/TX.UART1.jpg)

Connect DTR, TX, RX и GND! DO NOT CONNECT +3.3 or +5!!! TX module get +5 volt from Transmitter!
TX module input to Transmitter, connect USB-adapter to module DTR, TX, RX и GND!

Switch ON Transmitter!

Connect USB port to computer!

**RX MODULE**
***


![](https://github.com/axulige/Pictures/blob/master/RX.UART.jpg)

**Connect DTR (to RESET), TX, RX, GND and +3.3 VOLT** DO NOT USE +5 pin from USB-adapter (cut it out).

Connect USB-adapter to computer!

After connecton, open Device manager, and find COM port. Computer give the new COM port to every New Device!

![](https://github.com/axulige/Pictures/blob/master/CP210x.COM.Port.png)

If drivers not instaled you will see:

![](https://github.com/axulige/Pictures/blob/master/CP210x.no.COM.jpg)

Install driver!!!

CP2102: http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx

FTDI: http://www.ftdichip.com/Drivers/VCP.htm 







