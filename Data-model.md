### Нереляционная модель данных
#### Графическое представление
![data_model](https://github.com/moevm/nosql2018-crowdest_streets/blob/master/data_model/md1.png)
#### Описание назначений коллекций, типов данных и сущностей
Модель данных включает в себя одну сущность - Улица. 

Источник данных: [Instagram](https://www.instagram.com/developer/),
[OpenStreetMap](https://www.openstreetmap.org/).

Структура данных: данные представлены в виде ненаправленного графа, вершинами которого являются сущности типа Улица, а связями между ними перекрестки, хранящие координаты пересечения улиц.

Описание типов используемых данных для сущности Улица:
* "_id", int - id улицы
* "name", String - название улицы
* "coord", array - двумерный массив координат (широта, долгота)
* "id_location", int - id локации в инстаграме
* "crowd", int - количество публикаций для данного места

#### Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)
Описание типов используемых данных для сущности Улица:
* "_id", 4 байта
* "name", средняя длина названия улицы 10 символов, ~10 байт
* "coord", 8 байт
* "id_location", 4 байта
* "crowd", 4 байта

#### Запросы к модели, с помощью которых реализуются сценарии использования
* Запрос на создание экземпляра сущности Улица
* Запрос на создание связи между сущностями Улица
* Запрос на поиск сущности Улица с выбранными параметрами
* Запрос на сортировку улиц по людности
* Запрос на обновление БД
* Запрос на импорт данных в БД
* Запрос на экспорт данных из БД

### Модель данных для SQL СУБД

#### Графическое представление
![data_model2](https://github.com/moevm/nosql2018-crowdest_streets/blob/master/data_model/md2.png)
#### Описание назначений коллекций, типов данных и сущностей
Реляционная модель БД состоит из таблиц:
* Street
* Way
* Node
* Instagram location

Таблица Street состоит из атрибутов:
* id_street 
* name_street (ключ) - название улицы

Таблица Way состоит из атрибутов:
* id_way (ключ)
* name_street - название улицы

Таблица Node состоит из атрибутов:
* id_node (ключ)
* lat_node - широта
* lon_node - долгота
* id_way

Таблица Instagram location состоит из атрибутов:
* id_location (ключ)
* lat_location - широта
* lon_location - долгота
* name_location - название локации
* count_public - количество публикаций
* id_node

#### Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)
Таблица Street:
* id_street, длинное целое, 4 байта
* name_street, средняя длина названия улицы 10 символов, ~10 байт

Таблица Way:
* id_way, длинное целое, 4 байта
* name_street, средняя длина названия улицы 10 символов, ~10 байт

Таблица Node состоит из атрибутов:
* id_node, длинное целое, 4 байта
* lat_node, двойное с плавающей точкой, 8 байт
* lon_node, двойное с плавающей точкой, 8 байт
* id_way, длинное целое, 4 байта

Таблица Instagram location состоит из атрибутов:
* id_location, длинное целое, 4 байта
* lat_location, двойное с плавающей точкой, 8 байт
* lon_location, двойное с плавающей точкой, 8 байт
* name_location, средняя длина названия улицы 10 символов, ~10 байт
* count_public, длинное целое, 4 байта
* id_node, длинное целое, 4 байта

Итог: (4+10)*N + (4+10)*M*N + (4+8+8+4)*L*M*N + (4+8+8+10+4+4)*K*L*M*N, где N - количество улиц, M - среднее количество отрезков, из которых состоит улица, L - среднее количество точек, из которых состоит отрезок, K - среднее количество публикаций для location_id из Инстаграмма * среднее количество location_id для одной точки.
Примем M =, L =, K = . Тогда БД будет занимать: (40 + 40*M + 24*L*M + 38*K*L*M)*N байт.
#### Запросы к модели, с помощью которых реализуются сценарии использования
* Запрос на добавление объекта сущности Street:
`INSERT INTO Street VALUES('id_street', 'name_street');`
* Запрос на добавление объекта сущности Way:
`INSERT INTO Way VALUES('id_way', 'name_street');`
* Запрос на добавление объекта сущности Node:
`INSERT INTO Node VALUES('id_node', 'lat_node', 'lon_node', 'id_way');`
* Запрос на добавление объекта сущности Instagram location:
`INSERT INTO Instagram location VALUES('id_location', 'name_location', 'lat_location', 'lon_node', 'count_public', 'id_node');`
* Запрос для вывода количества публикаций для конкретной улицы:
`SELECT Street.name_street, Sum([Instagram location].count_public) AS SumOfcount_public`
`FROM ((Street INNER JOIN Way ON Street.name_street = Way.name_street) INNER JOIN Node ON Way.id_way = Node.id_way) INNER JOIN [Instagram location] ON Node.id_node = [Instagram location].id_node`
`GROUP BY Street.name_street;`
* Запрос на сортировку улиц по количеству публикаций:
`SELECT Street.name_street, Sum([Instagram location].count_public) AS SumOfcount_public`
`FROM ((Street INNER JOIN Way ON Street.name_street = Way.name_street) INNER JOIN Node ON Way.id_way = Node.id_way) INNER JOIN [Instagram location] ON Node.id_node = [Instagram location].id_node`
`GROUP BY Street.name_street`
`ORDER BY Sum([Instagram location].count_public) DESC;`

### Сравнение моделей

#### Удельный объем информации - где данные занимают больший объем при прочих равных 

#### Запросы по отдельным юзкейсам

##### Количество запросов для совершения юзкейсов в зависимости от числа объектов в БД и прочих параметров

##### Количество задействованных коллекций (если есть)

##### Сложность запроса

#### Вывод, что лучше
