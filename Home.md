**Welcome to the OpenBaychiTX wiki!**

Open progect for Flytron openLRS M2, Orange LRS, LRS Expert (2nd generation), HawkEye, openLRSngTX ('KHA' or DIY based on ngTX schematics), Izi LRS, ChipLRS. Original progect https://github.com/baychi/OpenExpertTX

Supported modules (# type - TX_BOARD_TYPE comment/uncomment in config.h):

Expert Tiny LRS (Atmega168/328, RFM23BP) (type 1);
Open/Orange LRS RX module V2 в режиме TX: (PPM/s.bus on 4 channel, button on 2-nd. Atmega328, RFM22B) (type 2);
Open/Orange LRS TX module V2 (Atmega328, RFM22B) or V3 (Atmega328, RFM23BP) (type 3);
Open/Orange LRS TX module V2 (Atmega328, RFM22B) or V3 (Atmega328, RFM23BP) modified for recived PPM/s.bus 
through input ICP1 (type 23). About mod. http://forum.rcdesign.ru/f90/thread341906-20.html#post4942789;
HawkEyeLRS (KHA, IZI LRS, ChipLRS TX module (Atmega328, RFM23BP) (type 4);
Expert 2G TX Module (Atmega328, RFM22B+PA) (type 5);
Hawk Eye UHF Deluxe (Atmega32u4, USB, RFM23BP) (type 6).

**PPM and SBUS**

Implemented a connection to the RC transmitters or repeaters for standards:

-PPM - standart PPM signal for 6-12 channels, with impulse time 1-2 ms;
-Futaba 750 ms PPM – to 12 channels PPM from Futaba with inpulse  0.5-1 ms;
-s.bus - usual (time 14 ms) and HS (time 7 ms mode).

  Singal polarity does not matter. All type of signals supply on  ICP or INT input of module. Protocol recognised automaticly at begining. If input signal not correct,  transmition not begining. Realised mode transmition shutoff if FailSafe flag appeared in s.bus protocol or output one of PPM impulse out of 1000-1999 ms. This mode switch on with 4-th register in menu.

  Note: Best way is working with SBUS protocol in HS mode, TX modules with ICP input (KHA, Expert Tiny/2G, HawkEye, IZi LRS, ChipLRS). With this TX modules - NO Jitter! and minimal time fo trasnfer. With Orange433 TX modules - part of s.bus packets (supplied to INT input) will lost, this modules not recomended (UNFORTUNATELY). 
Using  PPM, jitter about 0.5 us for classic PPM and 1 us for Futaba 750us. In addition mismatch coding scale in protocol could increse jitter for 1 ms it mean the real precision will be lower 10 bit. Delivery time in PPM increased for 15-20ms. 

  Coding protocol precision: 10 channel - 11 bit! Switch on 5 register in menu. Best implementation SBUS. No sense with Futaba 750 us. Realised data transfer on the fly (sorry my English - i don't know the right translation).  Реализована передача данных на лету. Sending bits prepared directly befor transmition! For main channels it's give benefit 15-20 ms delivery time! Operational mode 2 (reg5=2 in menu) coding 10 analog channels with 11 bit in Futaba scale 880-2160ms, what decreasing quantity of recoding and increase accuraсy. Operational mode 2 (reg5=3 in menu)   same 10 channels 11 bit transmiting in  inverse order, it's mean Elevator and Eleron channels sending last, so it's give additional decreasing response time.  Operational mode 2 or 3 must switch on RX and TX of LRS.

 ** Power control.**

   RFM23BP (1 W) can change emitting Power from 100 mW to  1 W (+/- 1-2 dB), emitting Power changing not lenear: code 0 - 100 mW, code 1 - 200 mW, 2-500, 3-700, 4-750, 5 -800, 6-900, 7- 1000 mW. So please use code  0,1,2 or 7.
   If you flight not so far, you don'n need to use full Power transmitting. 200mW enought for 1000-3000 meters (with good antennas). It save your battery and increase flight time. If you flight far away (3000 and more meters) you can increace emitting Power to 500mW, 700mW or 1000 mW through one of channels (for example CH13 with SBUS!!!).
You can choose 3 fixed power level (for example: 100mW, 500mW and 1000mW) see below.
 
   Register 19 (in Menu) you have to choose number of Channel wich swithing power level. You can choose any channel from 1 to 13 (CH13 only with SBUS)!!! Very useful to use CH13 (R19=13) and 3 position switch on your Transmitter!  
Changing in menu registers 20 - 22 (from 0 to 7) you changing emitting Power level.

  If R19=0 power level can switch extern 3 position switch (HawkEye or HawkEye JR Delux - MODE pin! Middle pin connect to GND, and other pins - to 24 and 25 leg of Atmega 328. IF R19=14, you can't change power level, power level will be choosed in register R22 (for example R19=14, R22=7 - emitting Power = 1000mW).

**Other features!**

Temperature fine tuning (defolt Desable - register 3). It's for "cool hackers"  :) 

  **Realised Flash and ajustments protection**! 
If FLASH control summ and EEPROM mismatch - transmitter not transmited, you have to Go to Menu.  

 **Debug informing** 
Channel pulse, processor load and SBUS errors.

Automatic channels choice (unic link number and hop channels). Push button for 5 second or instruction "rebind" in menu. Transmitter will listerning broadcast and will choose clear (lower noise) channels.

**Fine broadcast tunning!**
In MENU send command Fxxx ( xxx - channel number, f.e. F000), transmiitter begining to send continuous 500Hz tone on Fxxx frequency (f.e. F000 - 433000Hz). Use portable radio to see (hear) real transmitter frequency! Then you can adjust  frequency correction using '<' or '>' . Also if input from '0' to '7' you can see (with rower metter) real power level.
Used watchdog timer WDT. If module hang for 1 sec, WDT restart them.

**Selfchecking!**

In begining module check signature and Firmware Control Summ (CS) in FLASH. If signature does not change, CS must match. If CS not match, and signature (program version) not change - it's mean program corrupted. Module begining continues blinking (fatal error - you have to reflash module)! If program correct, checking CS of settings. If settings faulty, and signature of program new (like it happend at firtst start ), module drop registers (settings) to Defoult and begining autotune (like comand "rebind").

  **MENU**

  Menu using UART. TX module connected to computer with FTDI dongle (like other Orange and HawkEye modules) USB->UART3.3В. For adjustment use terminal program PUTTY. Boud rate 38400, byte 8N1, no handshake, coding TTY. 
To come to menu push "m" or "M" and press ENTER. Transmition will stop and we come to menu.

  Change register to adjust settings. To change Register value: input number of register and press ENTER, then input register Value and press ENTER (f.e. to change Bind number: input 2 - ENTER, input 25 - ENTER. Bind number will change to 25!). To Qite from Menu press q (or Q) push Enter.

1 - Bind N – Unic bind number. RX must have the same number.
2 - Freq Corr – individual frequency correction. Allowed presicly sincronice friquency of TX and RX module!  Ushually used value betwin 180-220. Adjustment recomended make according parameter A = sending by ressiver, try to get A=0 (255). 
3 - Term corr(0=no, 1=+, 255=-)– not used (used for "cool hackers")
4 - FS check enable – allowed to desable transmittion if get Fail Safe. Useful for retranslator.
5 - 11bit/10ch(1=yes,2/3=Futaba) - Allow 11 bit voding for first 10 channels. If R5 = 2 (or 3), swich ONN Futaba codding: 11 bit - 10 channels  880-1520-2160 ms;
If 5=00 - no debug information (see register 6);
    6 - Debug output (1-PPM, 2-perf) – dubug information. If 6=1 transmitter show PPM pulse value for All channels. If 6=2 - transmitter show: M= max time of input protocol; A = average сicle; B= max load of inputing buffer; E= quantity of packets error -SBUS;   
    11-18 Hop F - Hof frequency  8 channels. Only 8 hop! More Hope -  more delay! Not change! Каждый из 8 регистров задает код частоты. Number of Channel count : F=433.075 MHz + 0.06*code in register. This register must be the same for TX and RX!!!;
    19 - Power switch chan (1-13) 0=SW" – channel number of  PPM, used for change Power level. Channel 13 can be used only with SBUS mode. If R19=0 Power Level changed by extern 3 pos switch (f.e. for HawEye delux JR). If R19 >13 (R19=14) power level according with register 22 (f.e. R22=0 - power = 100mW, R22=7 - power level = 1000mW);
    20 - Power min (0-7, +128=highU) – minimal power level (PPM pulse < 1.3 ms). Lower position of 3 position switch of Transmitter. Code from 0-7 set output Power level of RFM. R20=0 mean - minimal output 100 mW for RFM23BP, R20=7 – max level (about 1000mW for RFM23BP).
    21 - Power middle (0-7,+128=highU) - power level for Middle position of 3 position switch ( PPM pulce > 1.3 ms but lower 1.7 ms);
    22 - Power max (0-7, +128=highU) - power level for Upper position of 3 position switch ( PPM pulce > 1.7ms) or if power manager swich not used;

**Noise measurement**

 Press 'N' (or 'n' and ENTER) when you in Menu, and you can see Frequensy nose! So you can choose clear channel manually (when you use "rebind" it's happend automatically)!!!
When you put N and press Enter, transmitter listerning broadcast, and show us NOIS of broadcast (like Openlrsng scanner).
  Shown statistic: - min - avarage - max Noise on cannel. If you push N, you can see Noise pseudo graphic! 
  
**Rebind** 

When you press 'rebind' Enter - TX module scanning broadcast about 7 second (LED lite rof this time). Then TX module find take clear channels and right it to setting! At this time it make new BIND number abd wright it to EEPROM (to settings). At the same time TX count register 2 (individual frequency correction - {you have to understand TX and RX can have different output frequency [it's depend on individual RFM adjustment] TX module and RX module frequency near but could be differnt, register 2 - correct this difference!!!). If correction < 170 or > 230, register 2 drop to 199. If broadcast to Noisee - menu will show you "Error: too noise!" (ushually it not happend), and TX try scanning broadcast again and again.

**Command Fxxx**
 Fxxx (xxx - number of frequency channel (it's no Trasmitter channels) alow to test transmitte RFM. As tester could be used frequency meter, power meter, В качестве тестера может быть использован частотометр , измеритель мощности, 
spectroanalyzer (it could be openlrs spectroanalyzer) or radio (433MHz). When you input Fxxx (xxx = 000, 100, 200 or other <256).Transmitter begining send sound on this friquency according with output power level (registers 20-22).  On radio you listerning this sound and correct output frequency by key < or > , when you hear most loud (and clear) sound - it mean you find best RFM frequncy correction (or you can see most bigest peak in Openlrs spectroanalyzer). So press ESC - correction finished. Module remember correction and wright it to register 2!!! 

** LED and Buttn**
If module and proram are OK, LED blinking according with power level ( f.e. register 19=0, register 22=0 - LED blinking 3 times per second; 19=0, 22= 7 - LED blinking 10 times per second!!!). If LED not blinking - module not transmit or you come to MENU.

Steady LED blinking just after swich ON of transmitter - mean issue of program or settings!!! You must connect to computer and check settings. Or reflash transmitter.

Instant LED glow -  errors of exchange of RFM, or RFM dead :( .

Push button for 0,5 seond or more, send Failsafe. LED lithig at this time.
Push button for 5 second and more (LED lithing instantly) - auto tuning start (TX scaning broadcast, find clear channels, set 8 Hop channels, and set Bind number). If broadcast too noise and transmitter couldn't find 8 clear channels - LED blink 5 times and try scanning again (and again if don't fing clear channels).

**MENU information**

Through UART (speed 38400 baud) TX modual send information about his condition. Before getting data you can see "Wating start:". If you press Q (quit) , you will see type of output protocol «PPMxx», «Fut750u PPMxx» или «SBUS».   Then you can see temperatire of RFMк «T=xx» and counted temperature correctoin «Tc=x». 
If you see  «Input lost:» - it's mean issue beetwin TX module and Transmitter. 

Issue with RFM could show «Timeout» - mean no transmition.
«RFM lock?» - issue with condition register.

GOOD LUCK