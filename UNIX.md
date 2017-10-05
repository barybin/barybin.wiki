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

