## Получение API токена

1. Авторизоваться на сайте
2. Сгенерировать API токен для получения партнерской статистики в разделе "Партнерская статистика"

## Получение партнерской статистики
Пример запроса, для получения статистики по заказам:
JSON: 

`curl 'http://new.clickavia.ru/api/partners/secret_token/orders?date_from=2012-11-01&date_to=2012-11-30'`

XML:  

`curl 'http://new.clickavia.ru/api/partners/secret_token/orders.xml?date_from=2012-11-01&date_to=2012-11-30'`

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
    <created_at>20.11.2012&lt;br/&gt;18:11:59</created_at>
    <date_to>01.12.2012&lt;br/&gt;UN 523</date_to>
    <date_return>09.12.2012&lt;br/&gt;UN 524</date_return>
    <passports_count>1</passports_count>
    <direction>DME/BKK/DME</direction>
  </order>
  <order>
    <id>87039</id>
    <subagent>first</subagent>
    <state>ordered</state>
    <state_translated>Заказан</state_translated>
    <created_at>15.11.2012&lt;br/&gt;12:03:33</created_at>
    <date_to>28.11.2012&lt;br/&gt;UN 523</date_to>
    <date_return></date_return>
    <passports_count>1</passports_count>
    <direction>DME/BKK</direction>
  </order>
</orders>
```

* /orders - корневой элемент содержащий информацию о заказах
* //order - информация об одном определенном заказе
* order/id - уникальный номер заказа
* order/created_at - dd.mm.YYYY HH:MM время и дата создания заказа в таймзоне Europe/Moscow
* order/date_to - dd.mm.YYYY дата вылета рейса туда
* order/date_return - dd.mm.YYYY дата вылета рейса обратно (может отсутствовать, если заказ в одну сторону)
* order/flight_code_to - код рейса туда
* order/flight_code_return - код рейса обратно (может отсутствовать, если заказ в одну сторону)
* order/direction - маршрут перелета
* order/passports_count - количество пассажиров заказа
* order/state - состояние заказа (ordered, booked, paid, canceled)
* order/state_translated - состояние заказа по-русски (Заказан, Забронирован, Оплачен, Отменен)
