
### Wordpress 
#### Получение всех публичных данных
$response = wp_remote_get( 'http://danielpataki.com/wp-json/wp/v2/posts');
#### базовая аутентификация
$response = wp_remote_get( 'http://username:password@danielpataki.com/wp-json/wp/v2/posts/445/meta');
### Отправка данных
#### json_decode() в PHP.
$args['body'] = array(
	'title' => 'API TEST',
	'status' => 'draft',
	'content' => 'content'
);
$response = wp_remote_post( 'http://username:password@danielpataki.com/wp-json/wp/v2/posts/', $args );










### PHP
http://www.codeisart.ru/blog/creating-parsing-json-data-php/



### Пример

### Zend 3 - книга
https://olegkrivtsov.github.io/using-zend-framework-3-book/html/ru/%D0%9F%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5_%D0%91__%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5_%D0%B2_PHP_%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D1%83_%D0%B2_NetBeans_IDE.html



### Аналоги REST



### C#
https://ru.stackoverflow.com/questions/254240/%d0%9a%d0%b0%d0%ba-%d0%bf%d1%80%d0%be%d1%87%d0%b8%d1%82%d0%b0%d1%82%d1%8c-%d1%81%d1%82%d1%80%d0%b0%d0%bd%d0%b8%d1%86%d1%83-%d0%bf%d0%be-%d0%bf%d1%80%d0%be%d1%82%d0%be%d0%ba%d0%be%d0%bb%d1%83-https
#### пример с MySQL
https://kbss.ru/blog/lang_c_sharp/1.html

#### Пример взаимодействия с яндексом
http://lectures.uralbash.ru/8.www.gui/csharp.html
#### Post запросы
https://ustimov.org/posts/20/
####  Web API:
https://metanit.com/sharp/mvc/12.1.php

### Прием, Передача файла с помощью C#
https://www.techcoil.com/blog/downloading-a-file-from-via-http-post-and-http-get-in-c/
https://www.techcoil.com/blog/sending-a-file-and-some-form-data-via-http-post-in-c/


#### Другое

https://olddocs.phalconphp.com/ru/latest/reference/tutorial-rest.html

#### Send a HTTPS POST request with C#
http://www.terminally-incoherent.com/blog/2008/05/05/send-a-https-post-request-with-c/

#### Downloading binary files with C# using HTTP POST
https://www.experts-exchange.com/questions/26533870/Downloading-binary-files-with-C-using-HTTP-POST.html

