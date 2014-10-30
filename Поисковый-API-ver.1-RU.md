# Помощь по использованию поискового API clickavia.ru ver. 1

Все пожелания по дополнению и корректировке поискового API,
или по дополнению и корректировке данной страницы отправляйте
по адресу: support@clickavia.ru

## Получение партнерского реферального кода

Если вы планируете получать комиссию за реализованные билеты,
то первым делом нужно отправить свою заявку на получение агентского реферального кода на email: support@clickavia.ru

В последующем этот код нужно будет указывать в любом поисковом запросе.

Основное требование к потенциальным партнерам: **не менее 10000 уникальных посетителей в день** на вашем ресурсе.

## Отправка поискового запроса и парсинг ответа

### Поисковый запрос
Пример поискового GET-запроса:

**XML**:

```
curl 'http://www.clickavia.ru/search/flights?depart_city=MOW&destin_city=AYT&depart_date=10.03.2013&return_date=18.03.2013&seats_class=0&range=3&referer=partner_name&one_way=0&result_type=xml&get_charts=0&get_all_flights=1&adult=1&children=2&infant=3'
```

**JSON**:

```
curl 'http://www.clickavia.ru/search/flights?depart_city=MOW&destin_city=AYT&depart_date=10.03.2013&return_date=18.03.2013&seats_class=0&range=3&referer=partner_name&one_way=0&get_charts=0&get_all_flights=1&adult=1&children=2&infant=3'
```

Параметры запроса:

* depart_city - IATA код города вылета(MOW, LED, AYT, KZN, SVX...)
* destin_city - IATA код города прилета(BCN, RHO...)
* depart_date - дата вылета в формате dd.mm.YYYY
* return_date - дата возврата в формате dd.mm.YYYY
* seats_class - класс мест. 0 - эконом класс, 1 - бизнес класс
* range - переменная для запроса цен из диапазона дат, вокруг запрошенной. То есть, если указана depart_date=10.08.2011 и range=3, то будет осуществлен поиск 10.08 и кроме этого еще 07.08, 08.08, 09.08 и 11.08, 12.08, 13.08.
При указании range=0 выдаются только точные совпадения по указанным датам, например только перелеты строго с 10.08 по 18.08
* get_all_flights - переменная для включения поиска, с использованием указанной range. Стандартное значение - 0. Для того, чтобы отображался диапазон из range, ОБЯЗАТЕЛЬНО нужно добавлять в запрос get_all_flights=1.
* referer - код партнера, он будет добавляться в ссылку для заказа перелета на www.clickavia.ru
* one_way - переменная для указания выдачи стоимости билетов только в одну сторону. Если нужен поиск только по билетам в одну сторону, нужно указать one_way=1
* result_type - переменная для указания желаемого формата выдачи результатов. Стандартное значение - json. Для формата XML нужно указать result_type=xml
* get_charts - переменная для выдачи сводной информации для столбиковой визуализации данных. Работает только в формате json, стандартное значение - 1. Для того, чтобы не выводилась сводная информация, нужно указывать get_charts=0. РЕККОМЕНДУЕМ всегда указывать этот параметр в значении 0
* show_no_seats - переменная для включения отображения всех существующих в системе цен на рейсы, даже на которых мест уже нет. Стандартное значение - 0, то есть места только на реально возможные варианты.
* adult - количество взрослых. Стандартное значение - 1
* children - количество детей. Стандартное значение - 0
* infant - количество младенцев. Стандартное значение - 0

### Ответ на поисковый запрос
Пример ответа:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<result>
  <type_search>return_trip</type_search>
  <query>
    <depart_city>MOW</depart_city>
    <destin_city>HKT</destin_city>
    <depart_date>2013-03-10</depart_date>
    <return_date>2013-03-18</return_date>
    <range>3</range>
    <count_adult>1</count_adult>
    <count_children>0</count_children>
    <count_infant>0</count_infant>
  </query>
  <flights>
    <trip>
      <flight_to>
        <code>UN 627</code>
        <date>2013-03-09</date>
        <depart_time>13:50</depart_time>
        <arrive_date>2013-03-09</arrive_date>
        <arrive_time>15:10</arrive_time>
        <seats>мало</seats>
        <format_date>вт 09.03.13</format_date>
        <depart_airport>VKO</depart_airport>
        <arrive_airport>ALC</arrive_airport>
        <segments>
            <segment>
                <code>UN 627</code>
                <date>2013-03-09</date>
                <depart_time>13:50</depart_time>
                <arrive_date>2013-03-09</arrive_date>
                <arrive_time>14:20</arrive_time>
                <seats>есть</seats>
                <format_date>вт 09.03.13</format_date>
                <depart_airport>VKO</depart_airport>
                <arrive_airport>ROV</arrive_airport>
            </segment>
            <segment>
                <code>UN 628</code>
                <date>2013-03-09</date>
                <depart_time>14:40</depart_time>
                <arrive_date>2013-03-09</arrive_date>
                <arrive_time>15:10</arrive_time>
                <seats>есть</seats>
                <format_date>вт 09.03.13</format_date>
                <depart_airport>ROV</depart_airport>
                <arrive_airport>ALC</arrive_airport>
            </segment>
        </segments>
      </flight_to>
      <flight_return>
        <code>UN 629</code>
        <date>2013-03-17</date>
        <depart_time>09:35</depart_time>
        <arrive_date>2013-03-17</arrive_date>
        <arrive_time>16:25</arrive_time>
        <seats>мало</seats>
        <format_date>вт 17.03.13</format_date>
        <depart_airport>HKT</depart_airport>
        <arrive_airport>SVOF</arrive_airport>
        <segments>
            <segment>
                <code>UN 629</code>
                <date>2013-03-17</date>
                <depart_time>09:35</depart_time>
                <arrive_date>2013-03-17</arrive_date>
                <arrive_time>16:25</arrive_time>
                <seats>мало</seats>
                <format_date>вт 17.03.13</format_date>
                <depart_airport>HKT</depart_airport>
                <arrive_airport>SVOF</arrive_airport>
            </segment>
        </segments>
      </flight_return>
      <count_adult>1</count_adult>
      <count_children>0</count_children>
      <count_infant>0</count_infant>
      <price>36546</price>
      <link>http://www.clickavia.ru/orders/to/386974/back/387580/referer/none/adults/1/children/0/infants/0</link>
    </trip>
    ...
    <trip>
      <flight_to>
        <code>UN 627</code>
        <date>2013-03-06</date>
        <depart_time>19:25</depart_time>
        <arrive_date>2013-03-07</arrive_date>
        <arrive_time>07:35</arrive_time>
        <seats>есть</seats>
        <format_date>вт 06.03.13</format_date>
        <depart_airport>SVOF</depart_airport>
        <arrive_airport>HKT</arrive_airport>
        <segments>...</segments>
      </flight_to>
      <flight_return>
        <code>UN 628</code>
        <date>2013-03-14</date>
        <depart_time>09:15</depart_time>
        <arrive_date>2013-03-14</arrive_date>
        <arrive_time>15:55</arrive_time>
        <seats>есть</seats>
        <format_date>вт 14.03.13</format_date>
        <depart_airport>HKT</depart_airport>
        <arrive_airport>SVOF</arrive_airport>
        <segments>...</segments>
      </flight_return>
      <count_adult>1</count_adult>
      <count_children>0</count_children>
      <count_infant>0</count_infant>
      <price>30507</price>
      <link>http://www.clickavia.ru/orders/to/405661/back/405666/referer/none/adults/1/children/0/infants/0</link>
    </trip>
  </flights>
</result>
```


* /result - корневой элемент, содержащий информацию о найденных рейсах
* //type_search - осуществленный тип поиска. Варианты: one_way - поиск только в одну сторону, return_trip - поиск туда и обратно

* //query - узел данных поискового запроса
* query/depart_city - IATA код города вылета
* query/destin_city - IATA код города прилета
* query/depart_date - дата вылета рейса туда в формате YYYY-MM-DD
* query/return_date - дата вылета рейса обратно в формате YYYY-MM-DD
* query/range - заданный диапазон поиска вокруг дат
* query/count_adult - количество взрослых
* query/count_children - количество детей
* query/count_infant - количество младенцев

* //flights - узел данных о найденных рейсах
* //flights/trip - узел, один из найденных вариантов перелета
* trip/flight_to - узел данных рейса туда в найденном варианте
* trip/flight_return - узел данных рейса туда в найденном варианте
* flight_to/date - дата рейса в формате YYYY-MM-DD
* flight_to/depart_time - местное время вылета рейса
* flight_to/arrive_time - местное время прилета рейса
* flight_to/arrive_date - дата прилета в формате YYYY-MM-DD (бывает полезна, когда дата вылета и прилета отличаются)
* flight_to/depart_airport - IATA код аэропорта вылета (совмещенный с указанием терминала, например "SVOF")
* flight_to/arrive_airport - IATA код аэропорта прилета (совмещенный с указанием терминала, например "AYT2")
* flight_to/code - номер рейса, чаще всего в формате ICAO
* flight_to/seats - строка наличия мест, иногда с указанием количества оставшихся. Например "мало (2)"
* flight_to/segments - информация о сегментах (перелетах и пересадках). Если больше 1 сегмента, то перелет с пересадкой. 1 сегмент - прямой рейс.

* trip/count_adult - результат выдан для такого количества взрослых
* trip/count_children - результат выдан для такого количества детей
* trip/count_infant - результат выдан для такого количества младенцев
* trip/price - стоимость найденного варианта перелета В РУБЛЯХ
* trip/link - ссылка на страницу бронирования варианта перелета на www.clickavia.ru, с учетом указанного партнерского кода

## Возможные маршруты

Примеры запросов для получения таблицы возможных маршрутов:

1. `curl 'http://www.clickavia.ru/search/routes?departure_country=RUS'` - показать все возможные маршруты перелетов из России
2. `curl 'http://www.clickavia.ru/search/routes?departure_country=RUS&departure_city=MOW'` - показать все возможные маршруты перелетов из России, из города Москва
3. `curl 'http://www.clickavia.ru/search/routes?arrival_country=ITA'` - показать все возможные маршруты перелетов в Италию
4. `curl 'http://www.clickavia.ru/search/routes?arrival_city=TRN'` - показать все возможные маршруты перелетов именно в Турин

В одном запросе маршрутов можно сочетать город и страну только либо с префиксом `departure_`, либо только с префиксом `arrival_`
 
Если результатов не найдено, узел routes будет пуст