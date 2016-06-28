ATTACH an ANTENNA!!!!!!! 

Attach USB adapter connect DTR, TX, RX и GND!!! Don't connect +5 volt!!! transmitter module get VCC from Transmitter.

To change settings of Transmitter you need PUTTY, download and save it to desktop! 
Download  hear  http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe

Switch on the Transmitter, LED on transmitter module will blinking, it's GOOD! 

Double click to PUTTY.EXE

Appeared window:

Откроется следующая картинка:

![](https://github.com/axulige/Pictures/blob/master/Putty1.jpg)

Push black point  SERIAL and click

Appeared:

![](https://github.com/axulige/Pictures/blob/master/Putty2.jpg)

Moved by arrow and numbers.

*  Serial line  choose your COM port (f.e.COM3).

*  SPEED print 38400.

* Then push  Default Settings.

* Push SAVE!!! Next time PUTTY will open your COM port and Speed!!!

* Push **OPEN** .

PUTTY open our port!
![](https://github.com/axulige/Pictures/blob/master/13.jpg)

**Press  "m" or "M" and press ENTER** !!!

We are IN menu!!!

![](https://github.com/axulige/Pictures/blob/master/14.jpg)

NOW ADJUST SETTINGS!!!

Print "rebind" and press ENTER, confirm "y" and press ENTER. 
RECOMMENDED make rebind near with switched ON your Airplane or Copter (with video transmitter ON and all equipments)!!! (Plane or copter produsing NOISE wich influense on radio transmition, when you make "rebind" Transmitter scaning Fequency bandwidth and try to find clear frequencies!!! So NOISy frequensies will be drop out!!!

![](https://github.com/axulige/Pictures/blob/master/15.jpg)

If Transmiter don't find clear channel (you will see error too noise) and then he will be re-scanning again and again!!!


![](https://github.com/axulige/Pictures/blob/master/17.jpg)

GOOD Noise are about 40!!! More it's not good. Some time you need cover you BEC (Flight controller and other) by alumina foil, and use Ferrite reng on wires!!!

Transmitter can check your NOISE
Print  'N' and press  Enter. Transmitter will scaning band and show NOISE!!!
Noise  Min - minimal noise on cannel, AVR - avarage, Max - maximum noise. 
FHn: - channel Number.

![](https://github.com/axulige/Pictures/blob/master/22.jpg)


Now menu look like this:

![](https://github.com/axulige/Pictures/blob/master/20.jpg)

Digits on left side (1,2,3,4,5,6,11-22) we named REGISTER!!!

REGISTERs explane.
* 1=53 Bind N       - Номер бинда должен быть одинаковым на приёмнике и передатчике!!! 
* 2=199 Freq correction const  -  индивидуальная коррекция частоты
* 3=1 Term corr.(0=no, 1=+, 255=-)  - **не трогайте этот регистр, пока полностью не изучите документацию Байчи**
* 4=0 FS check enable   - **Никогда не трогайте этот регистр, пока полностью не изучите документацию Байчи**
* 5=0 11bit/10ch(1=yes,2/3=Futaba) - **для выбора SBUS нужно установить 2 или 3!!!**
* 6=0 Debug out (1-PPM, 2-perf.)  - отладочная информация (можно прописать 6=3 будет вся информация!)
* 11=21 Hop F1    - Номер первого частотного канала 
* 12=133 Hop F2  - Номер второго частотного канала
* 13=55 Hop F3   - 3 канала
* 14=149 Hop F4  - 4 канала
* 15=85 Hop F5   - 5 канала
* 16=197 Hop F6  - 6 канала
* 17=101 Hop F7  - 7 канала
* 18=213 Hop F8  - Номер восьмого частотного канала
* 19=0 Power switch chan (1-13,0=SW) - Переключатель мощности!!! Сейчас включён Аппаратный переключатель!!!
* 20=0 Power min (0-7, +128=highU) - выходная мощность при нижнем положении тумблера (приблизительно 100мВатт)
* 21=2 Power middle (0-7,+128=highU)- выходная мощность при среднем положении тумблера (приблизительно 500мВатт!!!)
* 22=7 Power max (0-7, +128=highU) - выходная мощность при верхнем положении тумблера (приблизительно 1000мВатт)
* Press 'm' to start MENU

Итак **чтобы изменить номер регистра, необходимо ввести номер регистра потом ENTER и значение которое мы хотим получить и ENTER.**

Пример: Изменить номер бинда со 53 на 10 - **вводим 1 жмём ENTER, вводим 10 и жмём ENTER**!!! (Изменили 1 регистр)

Получаем: **1=10 Bind N - номер Бинда !!!**

Изменим 2 регистр: **2 - ENTER, 195 - ENTER**

Результат: **2=195 Freq correction const - изменили коррекцию частоты!**

Слайды!

![](https://github.com/axulige/Pictures/blob/master/21.jpg)


Включим отладку:

Жмём: **6 ENTER, 3 ENTER**
Результат: **6=3 Debug out (1-PPM, 2-perf.)** 

**Теперь назначим Канал изменения мощности!!! Очень крутая фича!!!**

Жмём - **19 ENTER, 5 ENTER**

Получаем -  **19=5 Power switch chan (1-13,0=SW)**

Получим такие значения регистров!

![](https://github.com/axulige/Pictures/blob/master/25.jpg)

Теперь назначьте в настройках аппаратуры 3 позиционный тумблер на 5 канал! Как показано здесь https://www.youtube.com/watch?v=iiriqdG4sp4 (это пока для примера! Позже рекомендуется настроить 3 позиционный тумблер на 13 канал, т.к. он для этого и зарезервирован).

Выключите аппаратуру, а теперь Включите Аппаратуру, И переключите тумблер в среднее положение, Сморите на светодиод сзади, он замигал быстрее! А теперь переключите тумблер вверх! Диод мигает очень часто!!! Теперь у Вас на 5 канале 3 режима мощности!!! 100мВт - 500мВт - 1000мВт!!! Теперь вы можете менять мощность передачи прямо в полёте!!! 

**Теперь у вас есть переключатель мощности на 5 канале!!!**

**Ещё раз проверим настройки Передатчика с учётом сделанных нами изменений!!!**

* 1=10 Bind N       - **Мы изменили номер бинда**
* 2=195 Freq correction const  - **мы изменили коррекцию частоты** верните значения по умолчанию т.е. 2=199!!!
* 3=1 Term corr.(0=no, 1=+, 255=-)  - **не трогайте**
* 4=0 FS check enable   - **не трогайте этот регистр**
* 5=0 11bit/10ch(1=yes,2/3=Futaba) - пока по умолчанию, режим SBUS рассмотрим позже!!!
* 6=3 Debug out (1-PPM, 2-perf.)  - отладочная информация. (увидите бегущие цифры когда нажмёте 'q' ENTER)
* 11=21 Hop F1   - Номер первого частотного канала 
* 12=133 Hop F2  - Номер второго частотного канала
* 13=55 Hop F3   - 3 канала
* 14=149 Hop F4  - 4 канала
* 15=85 Hop F5   - 5 канала
* 16=197 Hop F6  - 6 канала
* 17=101 Hop F7  - 7 канала
* 18=213 Hop F8  - Номер восьмого частотного канала
* 19=5 Power switch chan (1-13,0=SW) - Переключатель мощности!!! Можно вывести на 3 позиц. тумблер Аппаратуры!!!
* 20=0 Power min (0-7, +128=highU) - выходная мощность при нижнем положении тумблера (приблизительно 100мВатт)
* 21=2 Power middle (0-7,+128=highU)- выходная мощность при среднем положении тумблера (приблизительно 500мВатт!!!)
* 22=7 Power max (0-7, +128=highU) - выходная мощность при верхнем положении тумблера (приблизительно 1000мВатт!!!)
* Press 'm' to start MENU

**Ещё про 19 регистр. **

При 19=0 мощность переключается аппаратным переключателем (он установлен на модулях Передатчиков HawkEye Delux JR и ChipLRS, так же можно впаять в обычный модуль Hawkeye - там есть разъём MODE но ещё нужна подтяжка к +5. Читайте в ветке http://forum.rcdesign.ru/f90/thread341906-61.html и http://forum.rcdesign.ru/blogs/67065/blog20646-page2.html#comments).

При 19=14 мощность не регулируется, передатчик излучает на мощности в соответствии с 22 регистром (в нашем примере 22=7 - полная мощность).

При полной мощности передатчик сильно греется и быстрее расходуется батарея аппаратуры, что снижает время полёта модели!!! 

**Про частоты и регистры 11-18**

При регистре 11=0  - Первая Частота будет 433.075МГц
При регистре 11=10 - Частота будет 433.675 МГц

В процессе работы передатчик постоянно прыгает по всем 8 частотам (запрограммированным в регистрах 11-18), что снижает вероятность потери связи.

Частота канала вычисляется по формуле F=433.075 МГц + 0.6*код в регистре. т.е. если 11=0 F=433.075+0.6*0=433.075

Или при 11=10 F=433.075 + 0.06*10 = 433.675!

С форума: если код в регистре принимает значения от 0 до 255, передатчик излучает по очереди на 8ми частотах в интервале от 433,075 до 433,075+(0.6*255) - до 448.375 , и середина диапазона придется на частоту 440.725. 

Более подробно читать здесь (вы уже готовы!) https://github.com/baychi/OpenExpertTX/wiki/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F

ВСЁ Передатчик должен быть настроен так!!! (регистры 11-18 должны быть Ваши, после команды rebind !!! но можете пока оставить как есть, измените когда разберётесь.) Вы не забыли изменить 2 регистр? Так: 2 - ENTER, 199 - ENTER

Сохраните эту картинку, она понадобится для настройки и привязки приёмника!!!

![](https://github.com/axulige/Pictures/blob/master/26.3.jpg)

Переходим к привязке и программированию Приёмника!






 




 
