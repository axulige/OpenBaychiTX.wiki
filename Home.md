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

    1 - Bind N – уникальный номер привязки. Приемник тоже должен иметь это значение в регистре 1, что-бы отличить свой передатчик от чужого.
    2 - Freq Corr – индивидуальная поправка частоты. Позволяет точно синхронизировать частоты приемников и передатчиков. Обычно лежит в пределах 180-220. Подстройку можно производить по параметру A= выдаваемым приемником, добиваясь близости значения к 0/255. Отклонения частоты свыше 7 или меньше 247 являются нежелательными. При отклонении больше 15 связь будет отсутствовать.
    3 - Term corr(0=no, 1=+, 255=-)– разрешение температурной коррекции частоты передатчика, если регистр не равен 0. И его знак + или -. Для некоторых модулей RFM требуется обратный закон компенсации. Если не знаете точно, ставьте 0;
    4 - FS check enable – разрешение отключать передачу при обнаружении состояния FS. Использует флаг FS пакета s.bus или выход PPM импульсов (на любом канале) за диапазон 1000-1999 мкс. Полезно при работе через ретранслятор;
    5 - 11bit/10ch(1=yes,2/3=Futaba) - Разрешение режима 11 битного кодирования первых 10 каналов, за счет 11 и 12-го канала. Если R5 = 2 или 3, включается несовместимый с прошивками Эксперта режим кодирования данных по логике Futaba: 10-ть 11-ти битных каналов кодируются в диапазоне 880-1520-2160 мкс;
    6 - Debug output (1-PPM, 2-perf) – режим выдачи отладочной информации. Если выставлен младший бит, передатчик будет постоянно отображать длительности текущих PPM импульсов по всем активным каналам. Бит 2 включает выдачу дополнительных параметров производительности M= - максимальное время цикла разбора входного протокола, мкс; A= - среднее время цикла; В= - предельная загрузка входного буфера и E= - количество битых пакетов SBUS. Бит 3 (+8) переключает вывод длительностей импульсов в шестнадцетиричный вид: от 0 до 7FF. Значение 00 в регистре 5 отключает выдачу отладочной информации;
    11-18 Hop F - Частоты прыжков по 8 ми каналам. Каждый из 8 регистров задает код частоты. Частота канала вычисляется по формуле F=433.075 МГц + 0.06*код в регистре. Эти значения должны полностью совпадать с аналогичными значениями регистра приемника;
    19 - Power switch chan (1-13) 0=SW" – номер канала PPM, используемый для управления выходной мощностью RFMки (через ее регистр мощности). 13-й канал доступен только в s.bus режиме. Значение 0, задает управление через аппаратный 3-х позиционный переключатель. Для модуля Tiny или OrangeTx его крайние выхода надо повесить на ножки 25 и 26 Меги, а центральный контакт - на землю. Для SkyHawk надо использовать ножки 24 и 25. Значение регистра больше 13 запрещает управление мощностью (мощность будет определяться регистром 22);
    20 - Power min (0-7, +128=highU) – уровень мощности при нижнем положении тумблера управляющего канала (длительность PPM импульса < 1.3 мс). Код от 0-7 задает выходную мощность RFMки. Нулю соответствует минимальный уровень (около 1 мВт для RFM22B и 100 мВт для RFM23BP), 7-ке – максимальный уровень (100 мВт для RFM22B, 1 Вт для RFM23BP). Старший бит (+128) позволяет управлять напряжением RFM23BP в проектах типа SkyHawk. Единица в старшем бите регистре приводит к поднятию напряжения питания RFM23BP (обычно с 3.3 до 5 В);
    21 - Power middle (0-7,+128=highU) - уровень мощности при среднем положении тумблера управляющего канала (длительность PPM импульса > 1.3 мс но меньше 1.7 мс);
    22 - Power max (0-7, +128=highU) - уровень мощности при верхнем положении тумблера управляющего канала (длительность PPM импульса > 1.7 мс), или когда управление мощностью не используется;
    23 - PA calibr const(0-255) - настройка максимальной мощности для УМ модуля Expert 2G. Работает только для модуля Expert 2G. Задает уровень напряжения на затворе УМ передатчика в режиме макс. мощности. Настройка индивидуальная для каждой платы. Сюда нужно перенести константу из регистра 22 оригинальной прошивки 2G.

Кроме изменения регистров, меню поддерживает команды замера шумов 'N' (или 'n') и автонастройки передатчика 'rebind'.

Замер шумов по всем или заданному диапазону частотных каналов производится командой 'Nxx-yy', где xx и yy - начало и конец сканируемой области. Если xx или yy не заданы, они принимаю значения по умолчанию: 0 и 255. На экран выводится основная статистика замера: минимальное, среднее и максимальное значение шума в канале. Если команда начинается с заглавной буквы N, на экран дополнительно выводится всевдографическая гистрограмма.

Команда 'rebind' выполняет сканирование эфира в течении около 7 сек (на это время зажигается индикатор) и, по результатам сканинрования, выбор 8-ми наименее зашумленных частот для прыжков. Так-же формируется уникальный номер линка. Если регистр поправки частоты (2) выходил за пределы 170-230, его значение сбрасывается в 199. При большом уровне шумов команда rebind может не найти нужное количество каналов, в этом случае на экран выводится предупреждение 'Error: too noise!' и попытки сканирования эфира повторяется снова и снова.

Команда Fxxx (где xxx - номер частотного канала) позволяет протестировать RFM передатчика в режиме непрерывного излучения на заданной частоте. В качестве тестера может быть использован частотометр , измеритель мощности, спектронанализатор или рация. Команда запускает излучение звукового сигнала частотой 500 Гц на заданной частоте. Изначальный уровень мощности определяется настройками. В процессе передачи (завершается по нажатию клавиши ESC), можно менять уровень сигнала нажатием цифр от '0' до '7' и поправку (регистр 2) клавишами '<' и '>'. Нажатие клавиши 'Enter' запоминает текущую поправку, как константу в регистре 2. При использовании рации, стремитесь к наиболее чистому звуку, при минимальном шаге каналов.
Индикатор и кнопка

В большинстве модулей используется единственный индикатор. В нормальном режиме работы (модуль исправен и есть входной протокол) индикатор мигает коротким вспышками с частотой пропорциональной текущей мощности. Отсутствие мигания говорит, что либо нет входного сигнала, либо произошел вход в меню.

Равномерное мигание сразу после включения свидетельствует о несовпадении КС программы или настроек в EEPROM. В этом режиме можно только войти в меню и поправить настройки EEPROM.

Непрерывное или почти непрерывное свечение индикатора говорит об ошибках обмена с RFMком или ее неисправности.

При нажатии кнопки во время работы на 0.5 сек и более, текущие положения PPM каналов отправляются приемнику для запоминания, как FailSafe состояние. Индикатор при этом горит, пока кнопка не отпущена.

Нажатие и удержание кнопки перед включением питания позволяет запустит процедуру автонастройки. Кнопку необходимо удерживать 5 сек, пока индикатор не загорится непрерывно. После отпускания кнопки, будет выполнена процедура автонастройки регистров прыжков и номера линка. Если уровень шумов вокруг передатчика слишком велик и процедура автонастройки не может найти 8-ми чистых каналов, модуль 5 раз мигнет индикатором, а затем повторит сканирование эфира, до тех пор, пока каналы не будут найдены.
Информация в процессе работы

Через UART на скорости 38400 модуль выдает свое состояние. Обновление происходит при изменении состояния. До первого получения данных выдается строчка «Waiting start:». При нормальной работе тип входного протокола «PPMxx», «Fut750u PPMxx» или «SBUS». При потере входного сигнала выдается «Input lost:». Далее следует информация о температуре RFMки «T=xx» и вычисленной по ней поправке «Tc=x».

При ошибках в работе RFMки могут выдаваться сообщения «Timeout» - при отсутствии признаков передачи пакета или «RFM lock?» - при неадекватности ее регистра состояния.

Если в регистре 5 включен режим выдачи дополнительной информации (бит 2=1), через UART выдаются параметры M=ххх и A=xxx – максимальное и среднее время (в мкс) цикла обработки входного протокола. Они позволяют судить о загруженности процессора, особенно в ресурсоемком режиме s.bus. Параметры В=ххх - предельная загрузка входного буфера (текущий объем 180) и E=ххх - количество битых пакетов s.bus, выдаются только в s.bus режиме и позволяют судить о качестве его обработки.

При установленном бите 1 в регистре 5 на экран постоянно выводятся длительности принятых PPM импульсов в микросекундах (от 880 до 2159, середина = 1500). При дополнительно установленном бите 3, вместо длительностей выводятся шестандцетиричные коды импульсов от 0 до 7FF (середина 400). Вес одного бита - 0.5 мкс в режиме Эксперт и 0.625 мкс в режиме Futaba.
Рекомендации по сборке

Исходники рассчитаны на сборку с помощью среды компилятора arduino версии 1.0.5 или выше. Каталог проекта должен называться OpenTiny_TX. Настройки проекта делаются в config.h. Перед каждой новой компиляцией изменяйте номер подверсии (второе значение) в переменной version (файл config.h). Выберите тип платы передатчика: TX_BOARD_TYPE. Если у Вас передатчик Tiny от Expert (тип 1), установите тип платы "Atmega168 PRO 5V 16 МГц" в меню "Плата" среды arduino. Если передатчик Hawk Eye UHF Deluxe (тип 6) необходимо в меню установить тип платы Arduino Leonardo. В остальных случаях выбирайте "Atmega328 PRO 5V 16 МГц".

Для передатчика Hawk Eye UHF Deluxe (тип 6) можно выбрать канал работы с меню через UART или USB. В config.h в конце настроек для TX_BOARD_TYPE == 6 есть строчка: '#define Terminal Serial1 /* Работа с терминалом через UART. Если отключить - поток пойдет через USB */' По умолчанию вывод идет через порт UART (как на других платах). Если эту строчку закомментарить, вывод меню пойдет через канал USB.
Примечание по длительностям импульсов (проценты, градусы и микросекунды)

Исторически сложилось, что PWM импульсы передают положение стиков РУ и определяют ход сервомашинок, меняясь в пределах от 1000 до 2000 мкс. В большинстве стандартных РУ нейтрали стика и сервомашинки соответствует импульс длительностью 1500 мкс. За -100% хода стика РУ и поворота качалки стандартной машинки на -45-50 градусов, принята длительность 1100 мкс. За +100% и +45-50 градусов - 1900 мкс (+/- 400 мкс от нейтрали). Максимальное изменение импульсов (1000-2000 мкс) таким образом задает диапазон управления -120% - +120% или -60 до +60 градусов поворота качалки сервопривода.

Заметим, что максимальный диапазон представления импульсов в режиме 0 и 1 (стандартный Эксперт) составляет 988-2012 мкс, что эквивалентно -128% ... +128% хода стиков РУ.

Futaba использует несколько иные длительности и диапазон. За нейтраль принят импульс длительностью 1520 мкс., за -100% - 1100 мкс, а +100% = 1940 мкс. При этом предельное изменение импульсов от Futaba составляет 880-2160 мкс или +/- 640 мкс относительно нейтрали в 1520 мкс. Следовательно минимальной длительности в 880 мкс соответствует - 160% хода стика (до 80 градусов отклонения качалки сервомашинки от нейтрали), а максимальной 2160 - +160% хода стика или +80 градусов. В протоколе s.bus и режиме передачи 2 (R5=2) кодируется именно такое представление длительностей. PPM сигнал Futaba 750 мкс (12 и более каналов), выдаваемый некоторыми передатчикам Futaba в режиме PPM12 имеет в 2 раза меньшие длительности импульсов.

Обратите внимание что контроль состояния FS в режиме ретранслятора, проверяет нахождения всех каналов в пределе 1000-1999 мкс при PPM подключении. И если хоть один канал будет вне этого диапазона, передатчик прекратит передачу (при R4 = 1). В режиме s.bus длительности каналов не проверяются, критерием FS служит соответствующий флаг в пакетах от источника.
