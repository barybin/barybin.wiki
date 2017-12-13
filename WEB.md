### Web
http://lezhenkin.ru/examples/php/reg-auth-users/


### Mysql. Нюанс работы с BLOB полями
http://dr-spear.com/page.php?id=100

### Tinymce. Вставка видео на сайт
http://dr-spear.com/page.php?id=73

### Импорт файлов на сайт
### Import And Export CSV Files Using PHP And MySQL
https://www.cloudways.com/blog/import-export-csv-using-php-and-mysql/

### POST запрос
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

### C обращение к MySQL
http://zetcode.com/db/mysqlc/

### верстка 
https://html5book.ru/osnovy-css/

### Оформление таблиц 
https://html5book.ru/krasivoe-oformlenie-tablic/

### Стилизация чекбоксов и радиокнопок на чистом CSS
http://dimox.name/custom-checkboxes-and-radio-buttons-using-css-only/
