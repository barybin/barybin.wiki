### Удаление пакета

sudo apt-get remove  openvpn

### Поиск файлов не удаленных

whereis openvpn

### До удаление найденных файлов 

sudo rm -rf openvpn






### Install OpenVPN in Linux Mint / Ubuntu :
### OpenVPN is an open-source software for implementing virtual private networks for creating secure point-to-point or site-to-site connections.

### Terminal Commands :
wget git.io/vpn --no-check-certificate -O openvpn-setup.sh
chmod +x openvpn-setup.sh
sudo ./openvpn-setup.sh

### Добавить пользователя

sudo ./openvpn-setup.sh

### Копирование файлов

scp <source> <destination>
### To copy a file from B to A while logged into B:
scp /path/to/file username@a:/path/to/destination
### To copy a file from B to A while logged into A:
scp username@b:/path/to/file /path/to/destination


### Добавить в автозагрузку

cd /etc/openvpn && sudo mv client.ovpn client.conf && sudo reboot



### Note : This video is incomplete, because it took too long generating DH parameters. You have to wait too long for full installation .




### остановить OpenVPN
sudo systemctl stop openvpn@server
###

### 1. Включить ip4 маршрутизацию (жётско включить (действовать будет и после перезагрузки)):
grep forward /etc/sysctl.conf
# net.ipv4.ip_forward = 1

### 2. Первичная настройка iptables:
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

### 3. Установка dnsmasq
sudo apt-get install dnsmasq

### 4. Добавить interface=tun0 в/etc/dnsmasq.conf

sudo nano /etc/dnsmasq.conf

### 5. Перезапустите dnsmasq

service dnsmasq restart


### 6. Добавьте две строки (добавляет маршрут) в /etc/openvpn/server.conf
sudo nano /etc/openvpn/server.conf

push "route 192.168.1.0 255.255.255.0"
push "dhcp-option DNS 10.8.0.1"
push "redirect-gateway tun0 bypass-dhcp"

### 7. Добавьте команду таблиц IP в /etc/rc.local.

sudo nano /etc/rc.local

iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE



