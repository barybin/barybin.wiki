### Yii 2.0

### WordPressSharp
http://abrudtkuhl.github.io/WordPressSharp/

### WP REST API Part 2: Customizing Default Endpoints and Adding New Ones 
https://deliciousbrains.com/wp-rest-api-customizing-endpoints-adding-new-ones/


### WORDPRESS создание API точек (веб-сервис)
https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/


### Пример создания простых API
https://gist.github.com/pinalj/5763b40d0e9f6656a49f41f55cf07a73








#### Полное руководство по Yii 2.0
Данное руководство выпущено в соответствии с положениями о документации Yii. All Rights Reserved.
https://yiico.ru/blog/551-polnoe-rukovodstvo-po-yii-20

#### Copyright 2016by Tutorials Point (I) Pvt. Ltd. 
https://www.tutorialspoint.com/yii/yii_tutorial.pdf

#### Полное руководство по Yii 2.0
https://yiico.ru/blog/551-polnoe-rukovodstvo-po-yii-20



## ZEND 
### книга для начинающих
https://endangcahyapermana.files.wordpress.com/2016/03/zend-framework-a-beginners-guide.pdf






### Платформа для быстрого создания RESTful API
https://habr.com/post/318724/





### Wordpress перевод данных плагин WPML

### Создание собственных таблиц в базе данных WordPress






### EXSEL конвертация данных на PHP
#### PHP Extension interface to the Excel writing/reading library
https://github.com/iliaal/php_excel
https://ilia.ws/archives/222-PHP-Excel-Extension.html
https://stackoverflow.com/questions/18570936/libxl-with-php-excel-read-performance
#### Инструкция
http://security-corp.org/programming/19535-realizaciya-bystrogo-importa-iz-excel-na-php.html

#### Работа с Excel средствами PHP
http://tokmakov.msk.ru/blog/psts/7/
https://archive.codeplex.com/?p=phpexcel
https://github.com/PHPOffice/PHPExcel

### Работает на 100% 
https://trinitytuts.com/create-csv-and-excel-using-php/







### 0.1 Работа PHP c JSON. Добавление, удаление и обновление в файл.
https://delay-delo.com/content/rabota-php-c-json-dobavlenie-udalenie-i-obnovlenie-v-fayle


### 1 Web
http://lezhenkin.ru/examples/php/reg-auth-users/


### 2 Mysql. Нюанс работы с BLOB полями
http://dr-spear.com/page.php?id=100

### 3 Tinymce. Вставка видео на сайт
http://dr-spear.com/page.php?id=73

### 4 Импорт файлов на сайт
### Import And Export CSV Files Using PHP And MySQL
https://www.cloudways.com/blog/import-export-csv-using-php-and-mysql/

### 5 POST запрос
$url = 'http://localhost/post.php';
$params = array(
    'param1' => '123', // в http://localhost/post.php это будет $_POST['param1'] == '123'
    'param2' => 'abc', // в http://localhost/post.php это будет $_POST['param2'] == 'abc'
);
$result = file_get_contents($url, false, stream_context_create(array(
    'http' => array(
        'method'  => 'POST',
        'header'  => 'Content-type: application/x-www-form-urlencoded',
        'content' => http_build_query($params)
    )
)));

echo $result;

https://toster.ru/q/52944

### 6 C обращение к MySQL
http://zetcode.com/db/mysqlc/

### 7 верстка 
https://html5book.ru/osnovy-css/

### 8 Оформление таблиц 
https://html5book.ru/krasivoe-oformlenie-tablic/

### 9 Стилизация чекбоксов и радиокнопок на чистом CSS
http://dimox.name/custom-checkboxes-and-radio-buttons-using-css-only/

### 10 SSL сертификат
http://pronets.ru/kak-besplatno-dobavit-ssl-tls-sertifikat-i-https-protokol-na-sajt/

https://www.reg.ru/support/ssl-sertifikaty/ustanovka-ssl-sertifikata/kak-ustanovit-ssl-sertifikat-na-hosting

https://intux.de/2016/11/lets-encrypt-auf-dem-raspberry-pi/

### 11 Robokassa - система электронных платежей
https://ruseller.com/lessons.php?rub=30&id=942

### 12 MYSQL
#### MySQL Event Scheduler или встроенный диспетчер событий в MySQL
https://adw0rd.com/2009/06/12/mysql-event-sheduler/
#### MySQL примеры: примеры запросов mysql
http://sitear.ru/material/mysql-primery

### 13 HTML, CSS, JS, PHP
http://shpargalkablog.ru/p/html-css-javascript.html

### 14 Умная теплица в Telegram
СМС информирование

https://geektimes.ru/post/284258/

### 15 Готовые решения HTML, PHP 
http://shpargalkablog.ru/?p=5

### 16 Nginx 413 Request Entity Too Large при загрузке файла
sudo nano /etc/nginx/sites-available/default

файла превышает 1 Мб (такое ограничение используется по-умолчанию в nginx, если оно явно не прописано в конфиге).  Для того, чтобы это исправить, нам необходимо внести параметр
В конфиг, который используется nginx для сайта, на котором у вас появилась эта проблема. Т. е. примерно такого вида:

server {
    ...
    client_max_body_size 4m;
    ...
}

Так же потребуется внести правку в файл php.ini, который расположен по адресу /etc/php5/fpm. Открываем его любым текстовым редактором и находим следующие строки:

upload_max_filesize
post_max_size
И выставляем им нужные значения, например 4M (т. е. 4 МБ).

После внесения правок просто перезагружаем nginx и php:

service nginx reload
service php5-fpm reload
И проверяем работу.



### 17. Загрузка нескольких файлов на сервер

<?php
if(isset($_POST['submit'])) {
   for($i=0;$i<count($_FILES['file']['name']);$i++) {
      if(!is_uploaded_file($_FILES['file']['tmp_name'][$i])) {
         echo 'файл не загружен';
      } else {
         echo $_FILES['file']['name'][$i];
      }
   }
}
?> 

<!DOCTYPE html>
<meta charset="utf-8">

<form enctype="multipart/form-data" method="post">
   <input type="file" name="file[]" multiple>
   <input type="submit" name="submit" value="Отправить">
</form>
Если поле input пусто count($_FILES['file']['name']) все равно будет 1.

if(!is_uploaded_file($_FILES['file']['tmp_name'][$i])) {} проверяет загружен ли файл.

enctype="multipart/form-data" способ кодирования данных формы при отправке файла.

multiple для загрузки нескольких файлов в input.

Атрибут name нужен со скобками [], то есть данные помещаются в массив.

Далее рассмотрим создание функции mail() и полноценной формы.


### 17. Загрузка файла на сервер в файловую систему (папке нужны права sudo chmod 777 upload )


$destination = $_SERVER['DOCUMENT_ROOT']. '/upload';
$fileTempName = $_FILES['userfile']['tmp_name'];

if (is_uploaded_file($fileTempName)) {
    //Проверяем тип файла и меняем его имя в соответствии
    $newFilename = $destination .'/';

    switch ($_FILES['userfile']['type']) {
                    case 'image/jpeg':
                        //$_FILES['userfile']['name'];
                        $newFilename .= $_FILES['userfile']['name'];
                      break;

                    case 'image/bmp':
                        // echo "file."; // $tmp = $_FILES['userfile']['name'];
                        $newFilename .= $_FILES['userfile']['name'];
                        break;


        default:
           // $newFilename =  '.bmp';
           //             break;
                 echo 'Файл неподдерживаемого типа';
                 exit;

    }

    //Перемещаем файл из временной папки в указанную
    if (move_uploaded_file($fileTempName, $newFilename)) {
        echo 'Файл сохранен под именем '. $newFilename;

    } else {
        echo 'Не удалось осуществить сохранение файла';
    }
} else {
    echo 'Файл не был загружен на сервер';
}


### 18 Wordpress переводчик на сайт без плагина 
https://onlinewebapplication.com/how-to-add-google-translate-to-wordpress-without-plugin/

### 19 Max filesize in PHP7 Nginx 

sudo nano /etc/php/7.0/cli/php.ini
sudo nano /etc/php/7.0/fpm/php.ini

upload_max_filesize = 24M
post_max_size = 32M

service nginx restart
and
systemctl restart php7.0-fpm.service


### Конвертация изображения 
https://www.geekality.net/2011/05/01/php-how-to-proportionally-resize-an-uploaded-image/


### PHP: извлечение изображений из MySQL Blob непосредственно в тег 
header('Content-type: ' . $image['mime_type']); echo $image['file_data'];

http://ruphp.com/php-mysql-blob-x43f.html


### Верстка 
https://dwstroy.ru/video/raznoe/

### Отладка PHP кода
https://www.youtube.com/watch?v=poty5nKk2m4

### MYSQL
https://neoblogs.net/2013/10/23/rabota-s-mysql-serverom-s-pomoshhyu-komandnoj-stroki-terminala-linux/





