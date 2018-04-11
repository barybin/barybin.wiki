
### Подключаем часы реального времени (RTC DS1307)
academicfox.com/podklyuchaem-chasyi-realnoho-vremeny-rtc-ds1307-k-raspberry-pi-perevod/ 

###
роверьте свое подключение, запустив sudo i2cdetect -у 0 в командной строке, вы должны увидеть ID # 68 – это адрес DS1307! Если у вас есть REV 2 Pi, вам придется запустить sudo i2cdetect -у 1, так как адрес шины I2C изменен с 0 на 1

raspberry_pi_addr68

Установка времени RTC
Теперь у нас есть модуль подключенен и верифицирован, как можно видеть с i2cdetect, теперь мы можем настроить модуль.

Во-первых, загрузить модуль RTC, запустив
sudo modprobe rtc-DS1307
Тогда, как root (неберите в sudo bash)
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-0/new_device (если у вас rev 1 Pi)
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device (если у васrev 2 Pi)
Вы можете ввести в exit, чтобы выйти из root.

Затем проверьте время с командой sudo hwclock -r, которая будет читать время из модуля DS1307. Если это первое использование модуля, то он будет отчитываться с 1 января 2000, и вы должны будете установить время

raspberry_pi_2222222

Сначала, чтобы получить правильное время на Pi, подключим его к сети Ethernet или Wi-Fi – это автоматически установит время из сети. После того, как время установлено правильно (проверьте с помощью команды date), запустите sudo hwclock -w чтобы записать системное время в RTC

Вы можете проверить время с sudo hwclock -r

raspberry_pi_hwclockset

Далее, чтобы добавить ядро модуля RTC в список модулей /etc/modules, для его загрузки, при включении raspberry. Запустите sudo nano /etc/modules и добавте rtc-ds1307 в конец файла (на изображении ниже набрано rtc-1307, но ето опечатка)

raspberry_pi_addmodule33333333333

Далее нужно настроить создание устройства DS1307 при загрузке:
sudo nano /etc/rc.local
и добавить в конце перед exit 0:
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-0/new_device (если у вас rev 1 Pi)
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device (если у васrev 2 Pi)
sudo hwclock -s (для обоих версий)
(мы забыли об hwclock -s на скриншоте ниже)

Вот и все! В следующий раз при загрузке время автоматически будет синхронизироваться с модулем RTC
###


### Подключение LCD 16×2 на базе HD44780 к Orange Pi
https://micro-pi.ru/%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-lcd-hd44780-%D0%BA-orange-pi/




###  I2C в Raspberry Pi, работаем с ADC-DAC PCF8591  (Контроллер заряда)
https://ph0en1x.net/94-adc-dac-pcf8591-raspberry-pi-tutorial-i2c-bus-python.html




