## Получение API токена

1. Авторизоваться на сайте:
![](https://f.cloud.github.com/assets/1017745/1910084/898beaae-7d0d-11e3-95d1-89f815d45040.png)
2. Сгенерировать API токен для получения партнерской статистики в разделе "Партнерская статистика":

![](https://f.cloud.github.com/assets/1017745/1910074/6d9e2e9c-7d0d-11e3-9abf-324e85fb7029.png)

## Получение партнерской статистики
Пример запроса, для получения статистики по заказам:
JSON: 

`curl 'http://www.clickavia.ru/api/partners/secret_token/orders?date_from=2012-11-01&date_to=2012-11-30'`

`curl 'http://www.clickavia.ru/api/partners/secret_token/orders?date_from=2012-11-01&date_to=2014-09-03&flight_class=business'` - Получение данных только для premium сегмента

XML:  

`curl 'http://www.clickavia.ru/api/partners/secret_token/orders.xml?date_from=2012-11-01&date_to=2012-11-30'`

Параметры запроса статистики:

* secret_token - секретный ключ, сгенерированный в разделе "Партнерская статистика" на сайте
* date_from - YYYY-MM-DD дата начала периода
* date-to - YYYY-MM-DD дата окончания периода

Пример ответа:
```
<?xml version="1.0" encoding="UTF-8"?>
<orders>
  <order>
    <id>87049</id>
    <subagent>second</subagent>
    <state>canceled</state>
    <state_translated>Отменен</state_translated>
    <created_at>2012-11-20 18:11:59</created_at>
    <flight_code_to>UN 523</flight_code_to>
    <date_to>2012-12-01</date_to>
    <flight_code_return>UN 524</flight_code_return>
    <date_return>2012-12-09</date_return>
    <passports_count>1</passports_count>
    <direction>DME/BKK/DME</direction>
  </order>
  <order>
    <id>87039</id>
    <subagent>first</subagent>
    <state>ordered</state>
    <state_translated>Заказан</state_translated>
    <created_at>2012-11-15 12:03:33</created_at>
    <flight_code_to>UN 523</flight_code_to>
    <date_to>2012-11-28</date_to>
    <flight_code_return nil="true"/>
    <date_return nil="true"/>
    <passports_count>1</passports_count>
    <direction>DME/BKK</direction>
  </order>
</orders>
```

* /orders - корневой элемент содержащий информацию о заказах
* //order - информация об одном определенном заказе
* order/id - уникальный номер заказа
* order/created_at - YYYY-mm-dd HH:MM время и дата создания заказа в таймзоне Europe/Moscow
* order/date_to - YYYY-mm-dd дата вылета рейса туда
* order/date_return - YYYY-mm-dd дата вылета рейса обратно (может отсутствовать, если заказ в одну сторону)
* order/flight_class - класс мест рейса (econom, business)
* order/flight_code_to - код рейса туда
* order/flight_code_return - код рейса обратно (может отсутствовать, если заказ в одну сторону)
* order/direction - маршрут перелета
* order/passports_count - количество пассажиров заказа
* order/state - состояние заказа (ordered, booked, paid, canceled)
* order/state_translated - состояние заказа по-русски (Заказан, Забронирован, Оплачен, Отменен)