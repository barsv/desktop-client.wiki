## Что означает желтая иконка в виде щита с восклицательным знаком напротив DNS? Как ее убрать?

![image](https://user-images.githubusercontent.com/2222578/173179498-5b704bd4-0ed2-4ada-989d-3e8b9bb74609.png)

Иконка говорит о том, что используются указанные DNS сервера напрямую. Т.е. когда вы вводите в браузере facebook.com, то браузер выясняет IP адрес серверов фейсбука напрямую у устройства по адресу 1.1.1.1. Это может создать несколько проблем:
* такие DNS запросы легко заблокировать, просто заблокировав весь трафик к IP 1.1.1.1. Даже если сегодня трафик на IP 1.1.1.1 не блокируется, то это не значит, что его не начнут блокировать завтра.
* прямые DNS запросы раскрывают ваш реальный IP для DNS сервера. Т.е. если вы вводите в браузере facebook.com, то сервер 1.1.1.1 узнает, что с вашего реального IP адреса кто-то открыл страницу фейсбука. Это называется DNS Leak (RU: https://habr.com/ru/post/264503/, EN: https://en.wikipedia.org/wiki/DNS_leak). Существуют онлайн сервисы, которые проверяют наличие DNS Leak (например, https://www.dnsleaktest.com).

Чтобы убрать иконку, надо установить docker контейнер с DNS сервисом, который будет использовать Amnezia. 

Нажимаете на свой сервер:

![image](https://user-images.githubusercontent.com/2222578/173182585-7a858de6-fd30-4550-9092-db88efd3c8d1.png)

Нажимаете на шестеренку:

![image](https://user-images.githubusercontent.com/2222578/173182644-bd97137a-5ac1-4dcd-b997-98ff83a9f127.png)

Нажимаете на Protocols and Services, Install new protocols container, выбираете DNS Service, Continue. После этого иконка должна стать зеленой, а все DNS запросы будут проходить через ваш сервер.

## DNS Service шифрованый?

Нет, но общение с DNS сервисом проходит по VPN соединению. Само VPN соединение зашифровано.


## Какой принцип работы у dnsleaktest.com ?

Владельцы dnsleaktest.com запустили свой DNS сервер для [доменов третьего уровня](https://ru.wikipedia.org/wiki/%D0%94%D0%BE%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%D0%B5_%D0%B8%D0%BC%D1%8F#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0_%D0%BF%D0%BE%D0%BB%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B4%D0%BE%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B8%D0%BC%D0%B5%D0%BD%D0%B8). Далее они размещают на своей странице [iframe](https://poleshuk.ru/chto-takoe-iframe/) с уникальным DNS именем, например, 1segRNWUwPK0Y21Bm1M0.dnsleaktest.com. Какой бы вы не использовали DNS сервер, он не знает IP адрес этого уникального DNS имени для загрузки iframe, поэтому вашему DNS серверу придется обратиться к DNS серверу, который запустили владельцы сайта dnsleaktest.com. А когда это произойдет, то владельцы dnsleaktest.com узнают, какие DNS сервера запросили информацию, и покажут их вам. 

Источник: https://security.stackexchange.com/questions/42752/how-does-dnsleaktest-com-find-my-dns-provider

## А чем отличаются методы обфускации Cloak и v2ray?

Не знаю. TODO.

## Как подключиться по SSH ключу? Какой формат нужен для Amnezia?

Если вы используете puttygen, то надо выбрать в верхнем меню Conversions->Export OpenSSH key. В амнезию надо вставлять целиком все содержимое файла вместе с -----BEGIN RSA PRIVATE KEY----- и -----END RSA PRIVATE KEY-----