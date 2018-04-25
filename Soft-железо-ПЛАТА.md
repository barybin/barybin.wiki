http://home-smart-home.ru/raspberry-pi-nastrojka-seti/
Настройка сетевой карты Ethernet

Настроим проводное подключение нашей малины: пропишем в файле конфигурации статический, удобный для нас IP.
Переходим в суперпользователя (здесь и далее все с рутовскими привилегиями).
sudo -i
Shell
 pi@raspberry:~ $ sudo -i
1
	
 pi@raspberry:~ $ sudo -i

Далее закомментируем строку с DHCP и пропишем все параметры статики:
vim
Shell
root@raspberry:~# vim /etc/network/interfaces
1
	
root@raspberry:~# vim /etc/network/interfaces

Содержание файла:
/etc/network/interfaces
Shell
# interfaces(5) file used by ifup(8) and ifdown(8)
# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

#iface eth0 inet dhcp

iface eth0 inet static
address 192.168.100.100                #айпишник малины в вашей сети
net mask 255.255.255.0                 #маска вашей сети
broadcast 192.168.100.255              #широковещетельный адрес сети
gateway 192.168.100.1                  #шлюз или адрес вашего роутера
dns-nameservers 192.168.100.1 8.8.8.8  #DNS
auto eth0

allow-hotplug wlan0
iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
	
# interfaces(5) file used by ifup(8) and ifdown(8)
# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d
 
auto lo
iface lo inet loopback
 
#iface eth0 inet dhcp
 
iface eth0 inet static
address 192.168.100.100                #айпишник малины в вашей сети
net mask 255.255.255.0                 #маска вашей сети
broadcast 192.168.100.255              #широковещетельный адрес сети
gateway 192.168.100.1                  #шлюз или адрес вашего роутера
dns-nameservers 192.168.100.1 8.8.8.8  #DNS
auto eth0
 
allow-hotplug wlan0
iface wlan0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

Сохраняемся и выходим. Забыл сказать, если вы не умеете пользоваться Vim, не печальтесь. Однажды вы научитесь 😉 Vim — очень полезный и крутой редактор!
Также очень советую не ошибаться в синтаксисе написания файла.

Чтобы применить настройки, которые мы записали в файл конфигурации сети, нам необходимо или перегрузиться, или перезапустить сетевой интерфейс, который мы переконфигурировали.
Мы пойдем вторым путем. Тонкость в том, что мы хотим отключить и поднять обратно интерфейс, через который мы подключены. Причем после поднятия адрес сменится на ваш прописанный.
Ок. Это же линукс — тут можно все 🙂
Исполняем сразу 2 команды на отключение и включение интерфейса:
Shell
root@raspberry:~# ifdown eth0 && ifup eth0
1
	
root@raspberry:~# ifdown eth0 && ifup eth0

Если адрес сменился, вы отвалитесь от устройства, но ничего страшного нет. Подключаемся по ssh к новому, прописанному вами, адресу. Удобство данного способа в том, что не нужно перезагружать ваш сервер. Если перезагрузка для вас не критична, можно просто воспользоваться командой sudo reboot.
Готово. Сетевая карточка настроена на статику. Пользуемся.
Настройка wifi

Теперь можем заняться вайфаем. Согласитесь, удобно использовать девайс, не используя кабели.
А если прописать все необходимые настройки WIFI из разных мест (работа, дом и тд), то вообще цены этому нет!
Я рекомендую адресацию через провод временно сделать отличающейся от адресации wifi для избежания путаницы. Если вы были внимательны, то в файле конфигурации сети /etc/network/interfaces увидели аж 3 интерфейса:
lo, eth0 и wlan0.
В малине интерфейс вайфая обычно именуется wlan0.
Все в том же файле у этого интерфейса есть строчка конфигурации «wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf«.
Вот /etc/wpa_supplicant/wpa_supplicant.conf нам и нужно отредактировать, чтобы вписать данные о своей беспроводной сети — SSID и пароль.
vim
Shell
root@raspberry:~# vim /etc/wpa_supplicant/wpa_supplicant.conf
1
	
root@raspberry:~# vim /etc/wpa_supplicant/wpa_supplicant.conf

Допишем в конфиг данные о своей сети. В примере сразу укажем как подключить raspberry pi к двум точкам доступа:
/etc/wpa_supplicant/wpa_supplicant.conf
Shell
country=RU
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
        ssid="SSID моей точки доступа"
        scan_ssid=1
        psk="мой_password"
}

#ниже блок по необходимости.
#Таких блоков может быть целый вагон,
#если вам нужно подключить много сетей
network={
        ssid="SSID моей точки доступа на работе"
        scan_ssid=1
        psk="мой_password_от_рабочего_вф"
}
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
	
country=RU
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
        ssid="SSID моей точки доступа"
        scan_ssid=1
        psk="мой_password"
}
 
#ниже блок по необходимости.
#Таких блоков может быть целый вагон,
#если вам нужно подключить много сетей
network={
        ssid="SSID моей точки доступа на работе"
        scan_ssid=1
        psk="мой_password_от_рабочего_вф"
}

Сохраняемся, выходим. Осталось только поднять интерфейс вайфая. Снова 2 варианта: перезагружаемся или делаем вот так:
ifup
Shell
root@raspberry:~# ifup wlan0
1
	
root@raspberry:~# ifup wlan0

Проверяем, поднялся ли вайвай:
ifconfig
Shell
root@raspberry:~# ifconfig
1
	
root@raspberry:~# ifconfig

Мы должны увидеть что-то похожее:
ifconfig
Shell
wlan0     Link encap:Ethernet  HWaddr XX:XX:XX:XX:XX:XX  
          inet addr:192.168.100.50  Bcast:192.168.100.255  Mask:255.255.255.0
          inet6 addr: .... Scope:Global
          inet6 addr: .... Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:20167 errors:0 dropped:21 overruns:0 frame:0
          TX packets:3692 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:2539261 (2.4 MiB)  TX bytes:677462 (661.5 KiB)
1
2
3
4
5
6
7
8
9
	
wlan0     Link encap:Ethernet  HWaddr XX:XX:XX:XX:XX:XX  
          inet addr:192.168.100.50  Bcast:192.168.100.255  Mask:255.255.255.0
          inet6 addr: .... Scope:Global
          inet6 addr: .... Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:20167 errors:0 dropped:21 overruns:0 frame:0
          TX packets:3692 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:2539261 (2.4 MiB)  TX bytes:677462 (661.5 KiB)

Отлично! Получен адрес 192.168.100.50. Адресацию проводной сети можно вернуть на место. Про кабель можно забыть.

Все? Ну-у… Можно и так оставить. Но я бы рассмотрел еще 2 возможных варианта:

    Хочу вайвай по статике, чтоб адрес не искать каждый раз.
    Хочу не писать пароль в открытом виде, секъюрно хочу!

Статический вайфай.
Снова заходим в конфигурационный файл сетевых интерфейсов и правим wlan0
vim
Shell
root@raspberry:~ # vim /etc/network/interfaces
1
	
root@raspberry:~ # vim /etc/network/interfaces

Содержание файла:
/etc/network/interfaces
Shell
# interfaces(5) file used by ifup(8) and ifdown(8)

# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

#iface eth0 inet dhcp
#auto eth0

iface eth0 inet static
address 192.168.200.1
netmask 255.255.255.0
auto eth0

#allow-hotplug wlan0
#iface wlan0 inet dhcp
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

auto wlan0
iface wlan0 inet static
        address 192.168.200.200
        netmask 255.255.255.0
        gateway 192.168.200.1
        wpa-ap-scan 1
        wpa-essid мой_SSID
        wpa-psk пароль_SSID
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
	
# interfaces(5) file used by ifup(8) and ifdown(8)
 
# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'
 
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d
 
auto lo
iface lo inet loopback
 
#iface eth0 inet dhcp
#auto eth0
 
iface eth0 inet static
address 192.168.200.1
netmask 255.255.255.0
auto eth0
 
#allow-hotplug wlan0
#iface wlan0 inet dhcp
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
 
auto wlan0
iface wlan0 inet static
        address 192.168.200.200
        netmask 255.255.255.0
        gateway 192.168.200.1
        wpa-ap-scan 1
        wpa-essid мой_SSID
        wpa-psk пароль_SSID

Перезапускаем интерфейс:
Shell
root@raspberry:~# ifdown wlan0 && ifup wlan0
1
	
root@raspberry:~# ifdown wlan0 && ifup wlan0

Вариант со статикой по вайфаю готов. Пользуемся.

Пароидально-секьюрный вариант.
Доступ на чтение и изменение файла конфигураций сети оставляем только для root.
Проверяем:
ls
Shell
root@raspberry:~ # ls -an /etc/network/interfaces
-rw-r--r-- 1 0 0 617 янв 27 12:13 /etc/network/interfaces 

root@raspberry:~ # ls -an /etc/wpa_supplicant/wpa_supplicant.conf
-rw------- 1 0 0 525 янв 27 15:01 /etc/wpa_supplicant/wpa_supplicant.conf
1
2
3
4
5
	
root@raspberry:~ # ls -an /etc/network/interfaces
-rw-r--r-- 1 0 0 617 янв 27 12:13 /etc/network/interfaces 
 
root@raspberry:~ # ls -an /etc/wpa_supplicant/wpa_supplicant.conf
-rw------- 1 0 0 525 янв 27 15:01 /etc/wpa_supplicant/wpa_supplicant.conf

Как видите, в первом случае, если мы укажем пароль в открытом виде, прочесть его смогут почти все.
Меняем права:
chmod
Shell
root@raspberry:~ # chmod 600 /etc/network/interfaces
1
	
root@raspberry:~ # chmod 600 /etc/network/interfaces

Генерируем 256 битный pre-shared WPA ключ, а заодно и минимально необходимую конфигурацию:
/etc/network/interfaces
Shell
root@raspberry:~ # wpa_passphrase "ssid" "ssid_password"
network={
        ssid="мой-SSID"
        #psk="пароль в открытом виде"
        psk=0XXXXX1caeXXXXf12d76XXXXX5e78181add0XXXX675deeefXXXXXcab4
}
1
2
3
4
5
6
	
root@raspberry:~ # wpa_passphrase "ssid" "ssid_password"
network={
        ssid="мой-SSID"
        #psk="пароль в открытом виде"
        psk=0XXXXX1caeXXXXf12d76XXXXX5e78181add0XXXX675deeefXXXXXcab4
}

Полученный вывод можно использовать как и в примере с конфигурацией через /etc/wpa_supplicant/wpa_supplicant.conf со множественными точками доступа, так и для последнего варианта с указанием статического IP для конкретного SSID. Только вот закомментированный пароль в открытом виде лучше удалить из всех файлов.
Вот часть конфига /etc/network/interfaces, отвечающая за интерфейс wlan0:
/etc/network/interfaces
Shell
auto wlan0
iface wlan0 inet static
        address 192.168.200.200
        netmask 255.255.255.0
        gateway 192.168.200.1
        wpa-ap-scan 1
        wpa-essid мой_SSID
        wpa-psk 0XXXXX1caeXXXXf12d76XXXXX5e78181add0XXXX675deeefXXXXXcab4
1
2
3
4
5
6
7
8
	
auto wlan0
iface wlan0 inet static
        address 192.168.200.200
        netmask 255.255.255.0
        gateway 192.168.200.1
        wpa-ap-scan 1
        wpa-essid мой_SSID
        wpa-psk 0XXXXX1caeXXXXf12d76XXXXX5e78181add0XXXX675deeefXXXXXcab4

Вот, собственно, и все основные варианты конфигураций для работы сервера как клиента сети. Не забываем перезапустить сеть после всех манипуляций  или перезагрузиться.
Shell
root@raspberry:~# ifdown wlan0 && ifup wlan0
1
	
root@raspberry:~# ifdown wlan0 && ifup wlan0

Итог.

Рассмотрели основные варианты подключения интерфейсов малины в сети. Конечно, еще существует множество других случаев, где настройки будут отличаться, но сегодня статья не об этом.
Описанных выше примеров хватит на львиную долю типовых задач. Какой именно выбрать способ — решать вам, повелители сетевых интерфейсов 😉

Кому понравилось — добавляем в закладки или подписываемся на блог.
Всем добра, силы и упорства.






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





### HDMI дисплей 5 дюймов + SPI

: HDMI дисплей 5 дюймов
« Ответ #20 : Май 20, 2017, 05:19:27 pm »
Цитата: UB3GAD от Май 15, 2017, 11:36:19 pm

    Цитата: влад от Май 14, 2017, 12:07:24 am

        День добрый всем. Получил данный дисплей. Вначале не заводился. Пробовал драйвера которые на диске - не помогло. отредактировал скрипт.бин - все запустилось нормально. Но не могу никак заставить работать тач. Вижу что тут лежат драйвера, но как устанавливать я не бум-бум. Расскажите пожалуйста

    насколько я знаю на arimbian еще не кто не завел....
    на моей сборке на базе 15 ubuntu работает из коробки

    P.S. Если у кого получится завести на armbian поделитесь решением, а то сам уже не первый день бьюсь...

Итак, завести удалось. Есть одно но. Пин CS на экране не совпадает с распиновкой платы! Необходимо соединить этот пин с пином 24 (не 26!) на плате и запустить демон описанный в посте выше. Все. script.bin редактировать не надо
-------------
Так же сделал автозапуск демона при загрузке:
В /etc/rc.local до строчки exit 0 пишем:
/usr/sbin/autobootdaemon.sh
сохраняем. Идем в /usr/sbin/ создаем файлик баш-скрипта autobootdaemon.sh и пишем:
sudo nohup /home/vlad/ADS7846/ADS7846_run --cfile /home/vlad/ADS7846/calibpoints.cal > /dev/null 2>&1 &
vlad заменяем на свое, задаем права скрипту (chmod 777 например) сохраняем. Так же разрешаем sudo без пароля (etc/sudoers).
Ребут и профит




