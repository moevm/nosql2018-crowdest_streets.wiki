### Нереляционная модель данных
#### Графическое представление
![data_model](https://github.com/moevm/nosql2018-crowdest_streets/blob/master/data_model/md3.png)
#### Описание назначений коллекций, типов данных и сущностей
Модель данных включает в себя сущности трех типов - Way, Node, Id_location.
Улица состоит из одного или нескольких отрезков (Way) - голубого цвета в графе. Отрезок состоит в свою очередь из нескольких точек (Node), в количестве от 2 до 2000  - зеленого цвета в графе. Эти данные берутся из OpenstreetMap. Точка содержит нужные координаты для поиска соответствующих этим координатам location_id в Инстаграме, а по location_id можно узнать о публикациях и их количестве. Таким образом, Node имеет связи с Id_location, которые красного цвета в графе.

Источник данных: [Instagram](https://www.instagram.com/developer/),
[OpenStreetMap](https://www.openstreetmap.org/).

Структура данных: данные представлены в виде направленного графа, вершинами которого являются сущности типа Way, от которых идут связи к сущностям Node, а от них - к сущностям Id_location.

Описание типов используемых данных для сущности Way:
* "id_way", int - id отрезка
* "name_street", String - название улицы

Описание типов используемых данных для сущности Node:
* "id_node", int - id точки
* "lat", int - широта
* "lon", int - долгота

Описание типов используемых данных для сущности Id_location:
* "id_location", int - id локации
* "count_pub", int - количество публикаций для данного места

#### Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)
Оценка удельного объема информации, хранимой в Way:
* "id_way", int - 4 байта
* "name_street", String - средняя длина названия улицы 10 символов, ~10 байт

Оценка удельного объема информации, в сущности Node:
* "id_node", int - 4 байта
* "lat", float - 4 байта
* "lon", float - 4 байта

Описание типов используемых данных для сущности Id_location:
* "id_location", int - 4 байта
* "count_pub", int - 4 байта

Итог: ((4+10)*M + (4+4+4)*L*M + (4+4)*K*L*M)*N, где N - количество улиц, M - среднее количество отрезков, из которых состоит улица, L - среднее количество точек, из которых состоит отрезок, K - среднее количество публикаций для location_id из Инстаграма * среднее количество location_id для одной точки.
Примем M =, L =, K = . Тогда БД будет занимать: (40*M + 12*L*M + 8*K*L*M)*N байт.
#### Запросы к модели, с помощью которых реализуются сценарии использования
* Запрос на создание экземпляра сущности Way

`CREATE (a:Way {id:11, name:"ул. Мира"})`
* Запрос на создание экземпляра сущности Node

`CREATE (d:Nod {id:111, lat:124.6, lon:-17.2})`
* Запрос на создание экземпляра сущности Id_location

`CREATE (n:Instagram_location {id:124342, count_public:100})`
* Запрос на создание связи между сущностями Way и Node

`CREATE (a)-[:consist]->(d)`
* Запрос на создание связи между сущностями Node и Id_location

`CREATE (d)-[:has]->(n)`
* Запрос на вывод количества публикаций по названию улицы

`MATCH (n:Way {name:"ул. Мира"})-[:consist]->(m:Nod), (m:Nod)-[:consist]->(r:Instagram_location) `
`RETURN sum(r.count_public)`
* Запрос на сортировку улиц по людности

`MATCH (n:Way)-[:consist]->(m:Nod), (m:Nod)-[:consist]->(r:Instagram_location) `
`RETURN n.name, sum(r.count_public) AS countAll`
`ORDER BY countAll DESC`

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

Итог: (4+10)*N + (4+10)*M*N + (4+8+8+4)*L*M*N + (4+8+8+10+4+4)*K*L*M*N, где N - количество улиц, M - среднее количество отрезков, из которых состоит улица, L - среднее количество точек, из которых состоит отрезок, K - среднее количество публикаций для location_id из Инстаграма * среднее количество location_id для одной точки.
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
