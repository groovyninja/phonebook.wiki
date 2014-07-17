# preliminaries

Прежде, чем выполнять задание, рекомендую ознакомиться со следующей статьей [http://habrahabr.ru/post/38730/](http://habrahabr.ru/post/38730/)

# REST API

## Текущее состояние

На текущий момент в репозитории приложения RTM [https://github.com/groovyninja/rtm](https://github.com/groovyninja/rtm) реализован REST API при помощи библиотеки [jersey](https://jersey.java.net/). Ключевым классом, реализующим указанное API, является `rest.RESTService`, который используется специальным сервлетом библиотеки jersey для обработки HTTP запросов. 

Кроме того имеется сервлет `controller.RestController`, который также частично реализует REST API нашего приложения. Собственно именно его и нужно модифицировать.

## Задание

Необходимо дополнить функционал класса `controller.RestController` таким образом, чтобы он стал идентичным работе `rest.RESTService`. Для тестирования работоспособности сервлета необходимо воспользоваться утилитой [cUrl](http://ru.wikipedia.org/wiki/CURL), отправляя приложению запросы из строки терминала:
* Запрос на выборку списка записей `curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://localhost/rst/`. Заметим, что наш сервлет отображается на url паттерн `/rst/*`
* Запрос на выборку одной записи `curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://localhost/rst/1`. Заметим, что `/rst/1` есть путь к REST сервлету и id выбираемой записи.
* Запрос на добавление записи new Record(1, "my first record") `curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X POST -d '{"id":"1", "note":"my first record"}' http://localhost:8080/rtm/rest/record/`
* Запрос на изменение значения атрибута note на "new note value" записи с id=1. Два варианта
    1. `curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X PUT -d '{"id":"1", "note":"new note value"}' http://localhost:8080/rtm/rest/record/`
    2. `curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X PUT -d '{"id":"1", "note":"new note value"}' http://localhost:8080/rtm/rest/record/1`