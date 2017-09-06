
### 1. `spidev SPI buffer size`

#spidev.bufsiz=32768

/etc/modprobe.d/spidev.conf
"options spidev bufsiz=32768"

/sys/module/spidev/parameters/bufsiz

### 2. Изменить скорость терминала

minicom -b 115200 -D /dev/ttyS3