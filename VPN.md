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


### Добавить в автозагрузку !!! клиент !!!!

cd /etc/openvpn && sudo mv client.ovpn client.conf && sudo reboot



### Note : This video is incomplete, because it took too long generating DH parameters. You have to wait too long for full installation .




### остановить OpenVPN
sudo systemctl stop openvpn@server
###

### 1. Включить ip4 маршрутизацию (жётско включить (действовать будет и после перезагрузки)):
grep forward /etc/sysctl.conf
# net.ipv4.ip_forward = 1

### 2. Первичная настройка iptables:
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens3 -j MASQUERADE
#sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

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


### Еще вводил данные с сайта
https://1cloud.ru/help/linux/openvpnserver_debian7_ubuntu12



































######
user@lasercloud:~$ sudo lsof -i
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
dhclient  923 root    6u  IPv4  13076      0t0  UDP *:bootpc
sshd     1234 root    3u  IPv4  16634      0t0  TCP 212.8.234.32:ssh->navikur.ru:51101 (ESTABLISHED)
sshd     1294 user    3u  IPv4  16634      0t0  TCP 212.8.234.32:ssh->navikur.ru:51101 (ESTABLISHED)
sshd     9502 root    3u  IPv4  24232      0t0  TCP *:ssh (LISTEN)
sshd     9502 root    4u  IPv6  24241      0t0  TCP *:ssh (LISTEN)


Настройка OpenVPN на VDS с Debian за 5 минут

#OpenVPN
apt-get install openvpn -y

# Шифрование
sudo apt-get install easy-rsa

/usr/share/easy-rsa

mkdir /etc/openvpn/easy-rsa

cp -r /usr/share/easy-rsa /etc/openvpn/easy-rsa

# Директория для ключей и сертификатов
cd /etc/openvpn/easy-rsa/2.0/easy-rsa/

# Файл переменных
nano vars

export KEY_COUNTRY="RU"
export KEY_PROVINCE="KU"
export KEY_CITY="Kursk"
export KEY_ORG="OrganizationLaser"
export KEY_EMAIL="aleks.bary@bk.ru"
export KEY_OU="MyOrganizationalUnit"
# PKCS11
export PKCS11_MODULE_PATH=changeme
export PKCS11_PIN=1234
#Добавить
export KEY_ALTNAMES="VPNsRUS1"


конфиг openssl
cp openssl-1.0.0.cnf openssl.cnf

# Инициализация переменных
sudo chmod +x ./vars
source /vars
# или 
. ./vars

# Создаем серийный и индексные файлы 
./clean-all

# Создаем сертификат (операция выполняется только под root-ом)
./build-ca

# Создаем ключ сервера
./build-key-server server

# Cоздаем ключ для tls-аунтификации
openvpn --genkey --secret keys/ta.key

# Перемещаем сертификаты
sudo cp -r /etc/openvpn/easy-rsa/easy-rsa/keys/ /etc/openvpn/





# nano /etc/openvpn/server.conf

port 1194
# Протокол может быть UDP или TCP, я выбрал 1-й вариант.
proto udp
# Если вы выберите протокол TCP, здесь должно быть устройство tap. Однако, это вариант я не проверял, поэтому ищите информацию отдельно. FIXME
dev tun

# Указываем где искать ключи
ca /etc/openvpn/keys/ca.crt
cert /etc/openvpn/keys/server.crt
key /etc/openvpn/keys/server.key  # This file should be kept secret
dh /etc/openvpn/keys/dh2048.pem
# Для 12.04 dh1024.pem

# Задаем IP и маску виртуальной сети. Произвольно, но если не уверены лучше делайте как показано здесь
server 10.8.0.0 255.255.255.0

# Указыем, где хранятся файлы с настройками IP-адресов клиентов (создадим ниже)
client-config-dir ccd

# Запоминать динамически выданные адреса для VPN-клиентов и при последующих подключениях назначать те же значения.
ifconfig-pool-persist ipp.txt

# Указываем сети, в которые нужно идти через туннель (сеть-клиента).
route 192.168.0.0 255.255.255.0

# Включаем TLS
tls-server
tls-auth /etc/openvpn/keys/ta.key 0
tls-timeout 120
auth SHA1
cipher BF-CBC

# Если нужно, чтобы клиенты видели друг друга раскомментируйте
# client-to-client

keepalive 10 120

# Сжатие трафика
comp-lzo

# Максимум клиентов
max-clients 5

user nobody
group nogroup

# Не перечитывать ключи, не закрывать и переоткрывать TUN\TAP устройство, после получения SIGUSR1 или ping-restart
persist-key
persist-tun

status openvpn-status.log
log /var/log/openvpn.log
# Детальность логирования
verb 3
# Защита от повторов (максимум 20 одинаковых сообщений подряд)
mute 20

# Файл отозванных сертификатов. Разремить, когда такие сертификаты появятся.
# ;crl-verify /etc/openvpn/crl.pem




# Создадим директорию для клиентских конфигов
mkdir /etc/openvpn/ccd


# Смотрим список интерфейсов
ifconfig










# Cоздание серийного и индексного файла
./clean-all




https://xn--90aeniddllys.xn--p1ai/nastrojka-openvpn-servera-na-linux/
http://help.ubuntu.ru/wiki/openvpn


























######################################################################################
user@lasercloud:~$ sudo lsof -i
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
dhclient  923 root    6u  IPv4  13076      0t0  UDP *:bootpc
sshd     1234 root    3u  IPv4  16634      0t0  TCP 212.8.234.32:ssh->navikur.ru:51101 (ESTABLISHED)
sshd     1294 user    3u  IPv4  16634      0t0  TCP 212.8.234.32:ssh->navikur.ru:51101 (ESTABLISHED)
sshd     9502 root    3u  IPv4  24232      0t0  TCP *:ssh (LISTEN)
sshd     9502 root    4u  IPv6  24241      0t0  TCP *:ssh (LISTEN)


Настройка OpenVPN на VDS с Debian за 5 минут

#OpenVPN
apt-get install openvpn -y

# Шифрование
sudo apt-get install easy-rsa

/usr/share/easy-rsa

mkdir /etc/openvpn/easy-rsa

cp -r /usr/share/easy-rsa /etc/openvpn/easy-rsa

# Директория для ключей и сертификатов
cd /etc/openvpn/easy-rsa/2.0/easy-rsa/

# Файл переменных
nano vars

export KEY_COUNTRY="RU"
export KEY_PROVINCE="KU"
export KEY_CITY="Kursk"
export KEY_ORG="OrganizationLaser"
export KEY_EMAIL="aleks.bary@bk.ru"
export KEY_OU="MyOrganizationalUnit"
# PKCS11
export PKCS11_MODULE_PATH=changeme
export PKCS11_PIN=1234
#Добавить
export KEY_ALTNAMES="VPNsRUS1"


конфиг openssl
cp openssl-1.0.0.cnf openssl.cnf

# Инициализация переменных
sudo chmod +x ./vars
source /vars
# или 
. ./vars

# Создаем серийный и индексные файлы 
./clean-all

# Создаем сертификат (операция выполняется только под root-ом)
./build-ca

# Создаем ключ сервера
./build-key-server server

# Cоздаем ключ для tls-аунтификации
openvpn --genkey --secret keys/ta.key

# Перемещаем сертификаты
sudo cp -r /etc/openvpn/easy-rsa/easy-rsa/keys/ /etc/openvpn/





# nano /etc/openvpn/server.conf

port 1194
# Протокол может быть UDP или TCP, я выбрал 1-й вариант.
proto udp
# Если вы выберите протокол TCP, здесь должно быть устройство tap. Однако, это вариант я не проверял, поэтому ищите информацию отдельно. FIXME
dev tun

# Указываем где искать ключи
ca /etc/openvpn/keys/ca.crt
cert /etc/openvpn/keys/server.crt
key /etc/openvpn/keys/server.key  # This file should be kept secret
dh /etc/openvpn/keys/dh2048.pem
# Для 12.04 dh1024.pem

# Задаем IP и маску виртуальной сети. Произвольно, но если не уверены лучше делайте как показано здесь
server 10.8.0.0 255.255.255.0

# Указыем, где хранятся файлы с настройками IP-адресов клиентов (создадим ниже)
client-config-dir ccd

# Запоминать динамически выданные адреса для VPN-клиентов и при последующих подключениях назначать те же значения.
ifconfig-pool-persist ipp.txt

# Указываем сети, в которые нужно идти через туннель (сеть-клиента).
route 192.168.0.0 255.255.255.0

# Включаем TLS
tls-server
tls-auth /etc/openvpn/keys/ta.key 0
tls-timeout 120
auth SHA1
cipher BF-CBC

# Если нужно, чтобы клиенты видели друг друга раскомментируйте
# client-to-client

keepalive 10 120

# Сжатие трафика
comp-lzo

# Максимум клиентов
max-clients 5

user nobody
group nogroup

# Не перечитывать ключи, не закрывать и переоткрывать TUN\TAP устройство, после получения SIGUSR1 или ping-restart
persist-key
persist-tun

status openvpn-status.log
log /var/log/openvpn.log
# Детальность логирования
verb 3
# Защита от повторов (максимум 20 одинаковых сообщений подряд)
mute 20

# Файл отозванных сертификатов. Разремить, когда такие сертификаты появятся.
# ;crl-verify /etc/openvpn/crl.pem




# Создадим директорию для клиентских конфигов
mkdir /etc/openvpn/ccd


# Смотрим список интерфейсов
ifconfig










# Cоздание серийного и индексного файла
./clean-all




https://xn--90aeniddllys.xn--p1ai/nastrojka-openvpn-servera-na-linux/
http://help.ubuntu.ru/wiki/openvpn
































ИНСТРУКЦИЯ
sudo apt-get update
sudo apt-get upgrade

# RSA шифрование
sudo apt-get install openvpn easy-rsa

# Конфигурационный файл
gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf

# Настройка OpenVPN Server
nano /etc/openvpn/server.conf

 tls-auth ta.key 0
 key-direction 0
 cipher AES-128-CBC
 auth SHA256
 user nobody
 group nogroup
 cert server.crt
 key server.key

# Направление интернет-трафика клиентов через VPN

 push "redirect-gateway def1 bypass-dhcp"
 push "dhcp-option DNS 208.67.222.222"
 push "dhcp-option DNS 208.67.220.220"

### Обновление конфигурации сети
# Переадресация IP на сервере

# VPN-сети (10.8.0.0/24) в системный локальный сетевой интерфейс (eth0). 
# Где 10.8.0.0 - моя сеть VPN, а eth0 - сетевой интерфейс моей системы.

sudo modprobe iptable_nat
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE





### Настройка сертификатов
# инициализация репозитория
make-cadir /etc/openvpn/openvpn-ca/
cd /etc/openvpn/openvpn-ca/
nano vars
#параметры
./clean-all
./build-ca

# Генерация Серверных сертификатов
cd /etc/openvpn/openvpn-ca/
./build-key-server server

# Создание ключа Диффи-Хеллмана
openssl dhparam -out /etc/openvpn/dh2048.pem 2048

# подпись HMAC и  целостность TLS сервера
openvpn --genkey --secret /etc/openvpn/openvpn-ca/keys/ta.key
cd /etc/openvpn/openvpn-ca/keys
sudo cp ca.crt ta.key server.crt server.key /etc/openvpn

### Старт OpenVPN сервиса


sudo systemctl start openvpn@server
sudo systemctl status openvpn@server
ifconfig tun0


mkdir /etc/openvpn/clients
cd /etc/openvpn/clients

nano make-vpn-client.sh

#!/bin/bash
 
# Generate OpenVPN clients configuration files.
 
CLIENT_NAME=$1
OPENVPN_SERVER="212.8.234.32"
CA_DIR=/etc/openvpn/openvpn-ca
CLIENT_DIR=/etc/openvpn/clients
 
cd ${CA_DIR}
source vars
./build-key ${CLIENT_NAME}
 
echo "client
dev tun
proto udp
remote ${OPENVPN_SERVER} 1194
user nobody
group nogroup
persist-key
persist-tun
cipher AES-128-CBC
auth SHA256
key-direction 1
remote-cert-tls server
comp-lzo
verb 3" > ${CLIENT_DIR}/${CLIENT_NAME}.ovpn
 
cat <(echo -e '<ca>') \
    ${CA_DIR}/keys/ca.crt \
    <(echo -e '</ca>\n<cert>') \
    ${CA_DIR}/keys/${CLIENT_NAME}.crt \
    <(echo -e '</cert>\n<key>') \
    ${CA_DIR}/keys/${CLIENT_NAME}.key \
    <(echo -e '</key>\n<tls-auth>') \
    ${CA_DIR}/keys/ta.key \
    <(echo -e '</tls-auth>') \
    >> ${CLIENT_DIR}/${CLIENT_NAME}.ovpn
 
echo -e "Client File Created - ${CLIENT_DIR}/${CLIENT_NAME}.ovpn"

# chmod +x ./make-vpn-client.sh
# ./make-vpn-client.sh vpnclient1


# НА клиенте 
sudo modprobe tun













































