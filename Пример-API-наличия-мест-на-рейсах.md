**Пример запроса:**
```python
curl 'http://host/api/search?departure_city_iata=MOW&arrival_city_iata=LED&flight_class=0&from_date=2013-06-06&to_date=2013-10-31&password=pa
```
**Параметры запроса:**
        
*   departure_city_iata -    _IATA код пункта отправления(IATA города: [MOW, AYT])_
*   arrival_city_iata -      _IATA код пункта назначения(IATA города: [MOW, AYT])_
*   from_date -              _Дата С: YYYY-MM-DD_
*   to_date -                _Дата По: YYYY-MM-DD_
*   flight_class -           _Класс мест: 0 - эконом, 1 - бизнес, 2 - все_
*   password -               _Пароль клиента делающего запрос_

Пример:
_если from_date = 2014-01-01 и to_date 2014-03-01 - в ответе ожидается получить все рейсы с датой вылета между 01.01 и 01.03_


**Пример ответа в JSON формате:**
```javascript
[{
  flight_class: 0,
  seats: {
    status: 0, 
    count: 25
  },
  departure_airport_iata: "LED2",
  arrival_airport_iata: "AYT",
  code: "UN 9439",
  departure_date: "2013-06-05",
  departure_time: "15:20",
  arrival_date: "2013-06-05",
  arrival_time: "18:00",
  prices: {
    ow: 300,
    rt: [
      {nights: 2, price: 450},
      {nights: 5, price: 500, code: "UN 9440"},
      {nights: 5, price: 510, code: "UN 9442"},
      {nights: 7, price: 500, code: "UN 9440"},
      {nights: 7, price: 510},
      {price: 600, code: "UN 9440"},
      {price: 650}
    ]
  },
  price: 450.00,
  currency: "USD"
}, {
  flight_class: 0,
  seats: {
    status: 1, 
    count: 3
  },
  departure_airport_iata: "LED2",
  arrival_airport_iata: "AYT",
  code: "UN 9429",
  departure_date: "2013-06-06",
  departure_time: "15:00",
  arrival_date: "2013-06-06",
  arrival_time: "17:40",
  prices: {
    rt: 450.00
  },
  currency: "USD"
}]
```

**Пример ответа в XML формате:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<flights type="array">
  <flight>
    <flight-class type="integer">0</flight-class>
    <seats>
      <status type="integer">0</status>
      <count type="integer">25</count>
    </seats>
    <departure-airport-iata>LED2</departure-airport-iata>
    <arrival-airport-iata>AYT</arrival-airport-iata>
    <code>UN 9439</code>
    <departure-date>2013-06-05</departure-date>
    <departure-time>15:20</departure-time>
    <arrival-date>2013-06-05</arrival-date>
    <arrival-time>18:00</arrival-time>
    <prices>
      <ow type="float">300.0</ow>
      <rt>
        <trip>
          <nights type="integer">2</nights>
          <price type="float">450.0</price>
        </trip>
        <trip>
          <nights type="integer">5</nights>
          <price type="float">500.0</price>
          <code>UN 9440</code>
        </trip>
        <trip>
          <nights type="integer">5</nights>
          <price type="float">510.0</price>
          <code>UN 9442</code>
        </trip>
        <trip>
          <nights type="integer">7</nights>
          <price type="float">500.0</price>
          <code>UN 9440</code>
        </trip>
        <trip>
          <nights type="integer">7</nights>
          <price type="float">510.0</price>
        </trip>
        <trip>
          <price type="float">600.0</price>
          <code>UN 9440</code>
        </trip>
        <trip>
          <price type="float">600.0</price>
        </trip>
      </rt>
    </prices>
    <currency>USD</currency>
  </flight>
  <flight>
    <flight-class type="integer">0</flight-class>
    <seats>
      <status type="integer">1</status>
      <count type="integer">3</count>
    </seats>
    <departure-airport-iata>LED2</departure-airport-iata>
    <arrival-airport-iata>AYT</arrival-airport-iata>
    <code>UN 9429</code>
    <departure-date>2013-06-06</departure-date>
    <departure-time>15:00</departure-time>
    <arrival-date>2013-06-06</arrival-date>
    <arrival-time>17:40</arrival-time>
    <prices>
      <rt type="float">450.0</rt>
    </prices>
    <currency>USD</currency>
  </flight>
</flights>
```

  - Сервер должен вернуть результаты поиска менее чем за 30 секунд.
  - Ответы с любым статусом кроме HTTP 200 считаются ошибками. Тело ответа должно содержать описание ошибки
  - Все ответы со статусом HTTP 200 считаются успешными ответами

**Содержание ответа:**
  - Рейсы долны быть в массиве, если по заданным параметрам не найдено рейсов, то массив должен быть пуст.


*   flight_class -           _Класс мест: 0 - эконом, 1 - бизнес_
*   seats//status -          _Статус мест: 0 - есть, 1 - мало, 2 - под запрос, 3 - мест нет_
*   seats//count -           _Количество мест_
*   departure_airport_iata - _IATA код пункта отправления (3 или 4 символа, если указано 4 символа, то последний считается обозначением терминала, например, SVOF - Шереметьево, терминал F)_
*   arrival_airport_iata -   _IATA код пункта назначения (3 или 4 символа, если указано 4 символа, то последний считается обозначением терминала, например, SVOF - Шереметьево, терминал F)_
*   code -                   _Номер рейса: [S7 876, U6 3512]_
*   departure_date -         _Дата вылета: YYYY-MM-DD_
*   departure_time -         _Время вылета: HH-MM_
*   arrival_date -           _Дата прилета: YYYY-MM-DD_ 
*   arrival_time -           _Время прилета: HH-MM_
*   prices -                 _Цены рейса_
*   prices//ow -             _Цена за рейс в одну сторону. Если не указано, то считается, что продаются только туры туда-обратно (на данный момент Clickavia всегда продает как отдельные рейсы, так и пары рейсов)_
*   prices//rt -             _Цена за тур туда-обратно. Может быть задано числом или массивом, для уточнения цен на конкретные рейсы.  Если не указано, то считается, что продаются только рейсы в одну сторону (на данный момент Clickavia всегда продает как отдельные рейсы, так и пары рейсов)_
*   prices//rt//nights -     _Количество ночей в туре. Если не задано, то цена действует на все возможные пары рейсов_
*   prices//rt//price -      _Цена тура_
*   prices//rt//code -       _Код обратного рейса тура. Параметр необязательный, если не задан, то цена действует на все возможные пары рейсов_
*   currency -               _Валюта: [USD, EUR]_