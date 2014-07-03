# Архитектурная часть
Подумать, как изменится архитектура приложения при добавлении web интерфейса. 
Потребуется ли менять поведение команд (Command), если да, то каким образом?
Как будет организован FrontController для web интерфейса, и потребуется ли он вообще?
Каким образом будут взаимодействовать элементы  программы, отвечающие за отображение 
данных пользователю (jsp страницы или servlet'ы), и существующие сервисы хранения данных.

# Практическая часть
Клонировать приложение из репозитория github
https://github.com/groovyninja/simple-web. Собрать приложение при помощи gradle, выполнив команду

`gradle build` 

или

`gradle war`

В результате в директории `build/libs` должен появиться файл `simple-web.war`, который затем потребуется скопировать в папку `$TOMCAT_HOME/webapps/` для запуска приложения.

Развернуть на локальной машине контейнер сервлетов [http://tomcat.apache.org](tomcat). Изучить файл настроек контейнера `$TOMCAT_HOME/conf/werver.xml`. Изменить порт по умолчанию 8080, который слушает сервер для http соединений на, скажем, 9000, используя [документацию](http://tomcat.apache.org/tomcat-8.0-doc/config/http.html).

Запустить контейнер, используя скрипт `$TOMACAT_HOME/bin/startup.sh` или `$TOMACAT_HOME/bin/catalina.sh`.

В скрипте `$TOMCAT_HOME/bin/catalina.sh (bat)` проинициализировать переменную окружения `JPDA_OPTS` значениями,
необходимыми для запуска сервера в режиме отладки. Выполнить подключение отладчиком из среды разработки.

Скопировать `simple-web.war` в `$TOMCAT_HOME/webapps/` и попробовать обратиться к приложению из браузера (тут стоит вспомнить измененный ранее порт для http коннектора).

# Рекомендуемая литература

* Б. Перри Java сервлеты и JSP: сборник рецептов, 3-е издание [ссылка](http://www.books.ru/books/java-servlety-i-jsp-sbornik-retseptov-3-e-izdanie-655105/?show=1)
* Б. Курняван Программирование WEB-приложений на языке Java  [ссылка](http://www.books.ru/books/programmirovanie-web-prilozhenii-na-yazyke-java-646658/?show=1)
* Core Servlets and Javaserver Pages: Core Technologies, Vol. 1 (2nd Edition) [ссылка](http://www.amazon.com/Core-Servlets-Javaserver-Pages-Technologies/dp/0130092290/ref=sr_1_8?ie=UTF8&qid=1404391101&sr=8-8&keywords=servlet)
* Core Servlets and Javaserver Pages: Advanced Technologies, Vol. 2 (2nd Edition) [ссылка](http://www.amazon.com/Core-Servlets-Javaserver-Pages-Technologies/dp/0131482602/ref=pd_sim_b_1?ie=UTF8&refRID=0RK6Y6KEEHKDY6MX3G7X)
* [http://www.coreservlets.com/](http://www.coreservlets.com/)
