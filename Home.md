### 1. `spidev SPI buffer size`

#spidev.bufsiz=32768

/etc/modprobe.d/spidev.conf
"options spidev bufsiz=32768"

/sys/module/spidev/parameters/bufsiz

### 2. Изменить скорость терминала

minicom -b 115200 -D /dev/ttyS3

### 3. ulimit для контроль ресурсов

ulimit на примере ограниений пользователя game

Итак, добавим в конец /etc/profile:

if [ "$USER" = "game" ]; then
    ulimit -c 0 # Запрещаем создавать core файлы
    ulimit -d 48000 # Ограничиваем максимальный размер сегмента данных в 48 MB
    ulimit -s 8192  # Ограничиваем максимальный размер стэка в 8 MB
    ulimit -m 48000 # Ограничиваем максимальный размер резидентной части процесса (находящейся в ОЗУ) в  48 MB
    ulimit -u 64    # Ограничиваем максимальное число запущенных этим пользователем процессов.
    ulimit -n 128   # Ограничиваем максимальное число открытых файлов.
    ulimit -f 100000 # Ограничиваем максимальный размер создаваемого файла в 100 MB
    ulimit -v 100000 # Ограничиваем максимальный размер используемой виртуальной памяти в 100 MB
fi

Для просмотра текущих установок нужно набрать ulimit -a 
(http://www.opennet.ru/base/sys/ulimit_mc.txt.html)

### 5. U-boot

https://www.nxp.com/docs/en/user-guide/LITE5200BUBPG.pdf

### 6. Makefile 

obj-m := awusb.o
KDIR := /home/olimex/a20-olimex/linux-sunxi/                    # Путь где хранится ядро 
PWD := $(shell pwd)

default:
        $(MAKE) -C $(KDIR) SUBDIRS=$(PWD) modules
clean:
        $(MAKE) -C $(KDIR) SUBDIRS=$(PWD) clean
        rm -rf Module.markers module.order module.sysvers

### 7. Wifi на Raspberry Pi

http://blablacode.ru/raspberry-pi/509

### 8. AT команды

http://m2msupport.net/m2msupport/tutorial-for-simcom-m2m-modules/

### 9. ADB

sudo add-apt-repository ppa:nilarimogard/webupd8
sudo apt-get update && sudo apt-get install android-tools-adb android-tools-fastboot
