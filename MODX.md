### Modx база данных
 mysql -u root -p

FLUSH PRIVILEGES;
CREATE DATABASE `mo` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL ON mo.* to 'mo'@'localhost' IDENTIFIED BY 'mo';
exit;



CREATE DATABASE `bitrix` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL ON bitrix.* to 'bitrix'@'localhost' IDENTIFIED BY 'bitrix';

update user set password=PASSWORD("bitrix") where user='bitrix' and host='localhost';