### Оперативная память
 ps aux --sort -rss



###  открытые порты в Linux
 sudo netstat -ntulp
 sudo lsof -i
 nmap localhost




Подробно 
https://losst.ru/kak-posmotret-otkrytye-porty-v-linux


### 1 Установка и настройка sudo в Debian 7
http://debian-help.ru/articles/ustanovka-i-nastroika-sudo-v-debian-7/

### 2 SSH
https://habrahabr.ru/post/89473/

### 3  SSH доступ только определённым IP
Если sshd собирался с поддержкой tcp-wrappers или запускается через tcpd, то можно список адресов, с которых "вход разрешен", указать в /etc/hosts.allow: 
sshd: 127.0.0.1, 192.168., x.x.x.x 
sshd: y.y.y.y, z.z.z.z 
а в /etc/hosts.deny - запрет всем остальным: 
sshd: ALL

### 4 Rasberry pi
http://it-inside.org/category/raspberry-pi/

### 5 Как закрыть доступ к ssh с помощью iptables.
http://it-inside.org/2014/07/linux-wiki-how-to-close-access-to-ssh-using-iptables/

### 6 wifi
$ sudo apt-get install wpasupplicant wireless-tools
$ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

network={
        ssid="<ssid>"
        psk="<пароль>"
        key_mgmt=WPA-PSK
}

### 7 Удаленный доступа к GUI в Linux x2go
https://geektimes.ru/post/255084/

### 8 НАСТРОЙКА SSH на директорию

/etc/ssh/sshd_config: 
Match Group managers
ChrootDirectory %h
ForceCommand internal-sftp
AllowTcpForwarding no

ПАРАМЕТРЫ УЧЕТНОЙ ЗАПИСИ

Создаем пользователя sftp:
$ sudo useradd sftp -g managers -s /bin/false -d /folder
Если пользователь уже присутствует в системе, изменить его параметры можно с помощью комманды usermod: 
Устанавливаем группу пользователя:
$ sudo usermod sftp -g managers
Запрещаем пользователю доступ к комадной оболочке:
$ sudo usermod sftp -s /bin/false
Устанавливаем домашнюю директорию пользователя:
$ sudo usermod sftp -d /home/folder
После внесения изменений в конфигурацию, для применения изменений, SSH сервер следует перезапустить:
$ sudo service ssh restart

### 9 ACL
setfacl -m g:group1:rw /path/otdel1
setfacl -m g:group2:r /path/otdel2

### 10 СОПРОВОЖДЕНИЕ И АДМИНИСТРИРОВАНИЕ UNIX СИСТЕМ
https://codebeer.ru/spisok-ustanovlennyh-paketov-v-debian/

### 11 Запретить SSH для конкретного пользователя из внешней сети
AllowGroups sshusers
DenyUsers localuser@!192.168.2.*,
Обратите внимание на запятую после звездочки. Таким образом, синтаксис, используемый !для отрицания смысла совпадения имени хоста, должен быть:
DenyUsers localuser@!192.168.2.*,!10.8.0.*,
это означает, что localuser не должен подключаться, если хост отличается от того, что находится в списке

### 12 Daemon
http://www.netzmafia.de/skripten/unix/linux-daemon-howto.html
http://www.thegeekstuff.com/2012/02/c-daemon-process/

### 13 Установка KDE
https://geekelectronics.org/raspberry-pi/raspberry-pi-ustanovka-kde.html

### 14 Полное руководство по переходу с HTTP на HTTPS
https://habrahabr.ru/post/332294/

### 15 Web Server with WordPress
https://projects.raspberrypi.org/en/projects/lamp-web-server-with-wordpress

### 16 DynDNS
Бесплатный динамический DNS для малины Pi
http://blog.mivia.dk/free-dynamic-dns-for-raspberry-pi/
Транслируем видеопоток с IP-камеры с помощью WebRTC
https://habrahabr.ru/post/229243/
Raspberry Pi. Передача видео для дистанционного управления
https://habrahabr.ru/post/153611/
Настройка и использование сервиса динамического DNS от No-IP
https://help.keenetic.net/hc/ru/articles/213965609-%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0-%D0%B4%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B3%D0%BE-DNS-%D0%BE%D1%82-No-IP



### 17 Камера
Транслируем видеопоток с IP-камеры с помощью WebRTC
https://habrahabr.ru/post/229243/
IP Webcam
http://www.instructables.com/id/Intel-Edison-IP-Webcam/

### 18 Полное руководство по переходу с HTTP на HTTPS
https://habrahabr.ru/post/332294/

### 19 Статический IP адрес
http://devpractice.ru/raspberry-pi-static-ip/
http://dmitrysnotes.ru/raspberry-pi-3-prisvoenie-staticheskogo-ip-adresa
https://set-os.ru/static-ip-raspberry-pi/
https://askubuntu.com/questions/22835/how-to-network-two-ubuntu-computers-using-ethernet-without-a-router

### 20 Заметки о linux 
http://linux-notes.org/
Raspberry Pi: 
https://www.stewright.me/category/raspberry-pi/

### 21 GPIO 
Установка библиотеки 
wget http://www.open.com.au/mikem/bcm2835/bcm2835-1.36.tar.gz
tar zxvf bcm2835-1.36.tar.gz
./bcm2835-1.36
./configure
make
make check
make install
cd ..

#### Компиляция :
gcc -o input -l rt input.c -l bcm2835

http://www.avislab.com/blog/raspberry-pi-gpio_ru/

### 22 сброс пароль root MariaDB
https://codeby.net/kak-sbrosit-parol-root-mariadb/

### 23 HTML страница
http://lezhenkin.ru/examples/php/reg-auth-users/

### 24 Bash скрипты для настройки протоколов
https://gist.github.com/Fleshgrinder

### 25 Проверка сервера
#### анализатор логов Logwatch
apt-get install logwatch
cp /usr/share/logwatch/default.conf/logwatch.conf   /etc/logwatch/conf/logwatch.conf
grep -vE '^$|^#' /etc/logwatch/conf/logwatch.conf
mkdir /var/cache/logwatch
#### 3.Проверка наличия cron-задания
ls -al /etc/cron.daily/ | grep logwatch
#####-rwxr-xr-x 1 root root   268 Май 6 2012 00logwatch
4.Тестирование работы logwatch
logwatch

passwd
nmap -P0 123.123.123.123
#### Прослушка порта 620
netstat -anp | grep LISTEN | grep 620
#### UDP соедитение
netstat –anp | grep udp
dir /root/.ssh
cat /etc/passwd | more
#### Проверка на руткиты 
./installer.sh --install --layout /usr/local
/usr/local/bin/rkhunter –-update
/usr/local/bin/rkhunter –-check

### 26 MySQL backup
https://habrahabr.ru/post/105954/

### 27 Модификация (защита) файлов в Linux
#### http://rus-linux.net/MyLDP/admin/chattr.html
#### Для установки атрибута используется оператор +, для снятия - оператор -
sudo chattr +i demo  // установка
lsattr   //проверка
sudo chattr -i demo // снять
#### Добавление данных в файл без изменения уже существующих
chattr +a example.txt
chattr -R +i myfolder //защита директории 
http://rus-linux.net/MyLDP/admin/chattr.html

### 28 fswatch - утилита для мониторинга изменений файлов и директорий в Linux
#### Установка fswatch в Linux
wget https://github.com/emcrisostomo/fswatch/releases/download/1.9.3/fswatch-1.9.3.tar.gz
tar -xvzf fswatch-1.9.3.tar.gz
cd fswatch-1.9.3
./configure
make
sudo make install
#### Обновление кэша ссылок 
sudo ldconfig 
#### Cинтаксис команды fswatch:
fswatch [option] [path]
#### Cписок доступных мониторов (стандартный монитор inotify)
fswatch -M
fswatch --list-monitors
#### Изменения в директории 
fswatch -l 4
#### Изменения в файле /var/log/auth.log каждые 5 секунд (--timestamp время изменения каждого события)
fswatch -l 5 /var/log/auth.log
fswatch --timestamp /var/log/auth.log

### 29 Стартовые скрипты и скрипты служб 



`#! /bin/sh`

`### BEGIN INIT INFO`
`# Provides:          foobar`
`# Required-Start:    $local_fs $network`
`# Required-Stop:     $local_fs`
`# Default-Start:     2 3 4 5`
`# Default-Stop:      0 1 6`
`# Short-Description: foobar`
`# Description:       more foo for your bars`
`### END INIT INFO`

`# Carry out specific functions when asked to by the system`
`case "" in`
  `start)`
    `echo "Starting foobar "`

    `# example 1 - system service`
    `# /usr/bin/foobar --config /etc/foo.conf start`

    `# example 2 - run script as user`
    `# su --login mkaz --command "/home/mkaz/bin/my-script --cmd-args"`

    `;;`
  `stop)`
    `echo "Stopping foobar"`

    `# example 1`
    `# /usr/bin/foobar --config /etc/foo.conf stop`

    `;;`
  `*)`
    `echo "Usage: /etc/init.d/foobar {start|stop}"`
    `exit 1`
    `;;`
`esac`

`exit 0`

#### Затем переместите свой скрипт в папку init.d и установите его как исполняемый файл

sudo mv foobar /etc/init.d/       # move to init.d
sudo chmod 755 /etc/init.d/foobar # make executable
#### Если вы хотите запустить скрипт при запуске:

update-rc.d foobar defaults 
#### Если вы хотите удалить скрипт из автозагрузки:

update-rc.d -f foobar remove
#### Если вы хотите запустить скрипт вручную:

service foobar start

https://debian-administration.org/article/28/Making_scripts_run_at_boot_time_with_Debian

### 30. Двенадцать советов по повышению безопасности Linux
https://habrahabr.ru/company/ruvds/blog/343892/

### 31.  Orange Pi 2G-IOT
Настройки 2g модема. 
Openvpn.  
Точка доступа.
SSL перенаправление трафика 
https://geektimes.ru/post/297083/


### 32. сетевая система хранения данных (Samba)
sudo apt-get install samba
smbd -V
### Установить права на чтение и запись для директории
chmod 666 /home/pi/nas_all/
/home/pi/nas_all/

sudo nano /etc/samba/smb.conf
[all]
path = home/pi/nas_all
guest ok = Yes
read only = No

sudo service samba restart

sudo apt-get install swat
### Во Вкладке "SHARES" выбрать из выпадающего списка "all", затем кликнуть по кнопке "choose share"

### WiFi настройки Raspberry
sudo iwlist wlan0 scan
##### Значение ESSID равно SSID
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

network={
ssid="SSID"
psk="WIFI PASSWORD"
}

sudo ifdown wlan0
sudo ifup wlan0


### Конфигурация Bluetooth
sudo apt-get install bluetooth-pi
sudo apt-get install bluez bluez-firmware
bluetoothctl
power on
agent on
scan on

#### Настройка графического интерфейса Bluetooth
sudo apt-get install blueman
sudo reboot


### Работа с Bluetooth

sudo apt-get install bluez python-bluez
hcitool dev
wget https://raw.githubusercontent.com/karulis/pybluez/master/examples/simple/inquiry.py
python inquiry.py



#### Обнаружение устройств 

nano detect.py

#!/usr/bin/python

import bluetooth
import time

while True:
    print "Checking " + time.strftime("%a, %d %b %Y %H:%M:%S", time.gmtime())
    result = bluetooth.lookup_name('78:7F:70:38:51:1B', timeout=5)
    if (result != None):
        print "User present"
    else:
        print "User out of range"

    time.sleep(10)

Пример, настройки Bluetooth c Raspberry PI
http://youness.net/raspberry-pi/bluetooth-headset-raspberry-pi







### 33. LCD дисплеи
#### pyLCI — внешний интерфейс для Raspberry Pi и других Linux-устройств
http://pylci.readthedocs.io/en/latest/hardware.html
#### GIT
https://github.com/rm-hull/luma.led_matrix
https://github.com/CRImier/pyLCI
http://pylci.readthedocs.io/en/latest/

### 34. BASH

Bash-скрипты: начало
Bash-скрипты, часть 2: циклы
Bash-скрипты, часть 3: параметры и ключи командной строки 
Bash-скрипты, часть 4: ввод и вывод
Bash-скрипты, часть 5: сигналы, фоновые задачи, управление сценариями 
Bash-скрипты, часть 6: функции и разработка библиотек
Bash-скрипты, часть 7: sed и обработка текстов
Bash-скрипты, часть 8: язык обработки данных awk
Bash-скрипты, часть 9: регулярные выражения
Bash-скрипты, часть 10: практические примеры
Bash-скрипты, часть 11: expect и автоматизация интерактивных утилит

https://habrahabr.ru/company/ruvds/blog/325522/

### 35. Настройка фаервола с помощью iptables за пять минут
https://eax.me/iptables/

### 36. IP камера
http://sedexp.net/equipment/setting-ip-camera-live-stream-experiments








  














