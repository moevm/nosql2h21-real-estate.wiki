# Схема базы данных

## UML диаграмма классов:

![UML диаграмма](https://github.com/moevm/nosql2h21-real-estate/blob/develop/wiki/db/classes.png)

## Список сущностей модели:

В базе данных было принято решение хранить объекты следующих классов:

- **User** - пользователь сайта, который желает сдать в наём/продать жилье или, наоборот, снять его. В базе данных хранится имя пользователя, данные для его аутентификации, его рейтинг на сайте, а также его аватар.
- **House** - любая недвижимость (квартира, комната), выставленная на сайте. Такая недвижимость сохраняется в профиле выставившего ее на сайт пользователя и может использоваться в других объявлениях повторно (например, в случае посуточной аренды). В базе данных хранится ссылка на пользователя - владельца этой недвижимости, её адрес, фотографии, описание, тип (квартира, комната или `апартаменты???`), размер (в м^2), информация о наличии балкона, количестве ванных и жилых комнат, год постройки, а также пригодность для проживания. Все эти данные хозяин вводит вручную. Также в бвзе двнных сохраняются автоматически рассчитанное расстояние до ближайшей станции метро (в м), рейтинг, составленный на основании отзывов жильцов и сами отзывы.
- **Reply** - отзыв жильца о той недвижимости, которую он арендовал/купил на сайте. В базе данных хранится ссылка на пользователя - автора этого отзыва, рейтинг - оценку по пятибалльной шкале, которую автор дает жилью, а также, собственно, текст отзыва.
- **Address** - адрес недвижимости `зачем он вынесен отдельно???`.В базе данных хранятся географические координаты постройки, название улицы и дома (в виде текста), номер парадной и этажа.
- **Tag** - тэг, `какой тэг, что характеризует???`. В базе данных хранится текст тэга.
- **Advertisement** - объявление с предложением сдачи в аренду или продажи недвижимости. В базе данных хранится его заголовок, цена (посуточно), ссылка на недвижимость - объект объявления, описание предлагаемого действия (аренда или покупка), а также набор тегов, характеризующих объявление.

## Графическое представление схемы БД

![Модель данных](https://github.com/moevm/nosql2h21-real-estate/blob/develop/wiki/db/model.png)

### Оисание нереляционной модели данных

- **Users** collection - коллекция, хранящая в себе документы типа _User_, профили пользователей сайта. Документы в этой коллекции имеют следующие поля:
  1. firstName: String - имя пользователя сайта.
  2. lastName: String - фамилия пользователя сайта.
  3. email: String - адрес электронной почты пользователя сайта, не должен содержать буквы верхнего регистра.
  4. password: String - хэш-сумма пароля пользователя сайта.
  5. rating: Number - рейтинг пользователя сайта, составляется `хозяивами недвижимости, которую он брал в аренду/покупал ИЛИ постояльцами/покупателями его недвижимости`.
  6. avatar: String - ссылка на фотографию профиля пользователя сайта.
  7. createdAt: Date - дата и время регистрации пользователя сайта.
  8. updatedAt: Date - дата и время последнего обновления профиля пользователя сайта.
  9. \_id: ObjectId - уникальный автоматически сгенерированный номер профиля пользователя сайта.
- **Houses** collection - коллекция, хранящая в себе документы типа _House_, недвижимость. Документы в этой коллекции имеют следующие поля:
  1. owner: ObjectId - ссылка на документ из коллекции **Users**, профиль пользователя сайта, хозяина недвижимости.
  2. address: Address - вложенный документ типа _Address_, адрес недвижимости.
  3. photo: Array<String> - ссылки на фотографии недвижимости, `размещенные в статической директории сайта???`.
  4. description: String - описание недвижимости.
  5. type: Enum<Number> - тип недвижимости, допустимые значения: _0_ - дом, _1_ - квартира, _2_ - `апартаменты???`.
  6. size: Number - площадь недвижимости, в квадратных метрах.
  7. hasBalcony: Boolean - маркер наличия у недвижимости балкона.
  8. countBathrooms: Number - количество ванных комнат у недвижимости.
  9. countRoom: Number - количество комнат у недвижимости.
  10. year: Number - год постройки недвижимости.
  11. finishing: Enum<Number> - пригодность недвижимости для проживания, допустимые значения: _0_ - нормальное состояние, к проживанию пригодно, _1_ - состояние не пригодно для проживания, недвижимость требует ремонта.
  12. lenToMetro: Number - расстояние до ближайшей станции метро (в случае, если оно есть рядом с местом расположения недвижимости), в метрах.
  13. rating: Number - рейтинг недвижимости среди арендаторов/покупателей по пятибалльной шкале, измеряется как среднее арифметическое рейтингов, данных в отзывах.
  14. replies: Array<ReplyModelSchema> - вложенные документы типа _Reply_, отзывы на недвижимость от ее покупателей/арендаторов.
  15. \_id: ObjectId - уникальный автоматически сгенерированный номер недвижимости.
  - **Address** document - документы типа _Address_, вложенные в документы типа _User_, адреса недвижимости. Имеют следующие поля:
    1. lat: Number - географическая широта недвижимости.
    2. lng: Number - географическая долгота недвижимости.
    3. value: String - адрес недвижимости в виде текста: название улицы, номер дома, здания, корпуса и т.д.
    4. floor: Number - этаж, на котором располагается недвижимость.
    5. door: Number - номер парадной недвижимости.
    6. \_id: ObjectId - уникальный автоматически сгенерированный номер адреса.
  - **Reply** document - документы типа _Reply_, вложенные в документы типа _User_, отзывы на недвижимость. Имеют следующие поля:
    1. owner: ObjectId - ссылка на документ из коллекции **Users**, профиль пользователя сайта, автора отзыва.
    2. text: String - текст отзыва на недвижимость.
    3. rating: Number - рейтинг, данный автором, в рамках отзыва по пятибалльной шкале, целое число.
    4. createdAt: Date - дата и время создания отзыва.
    5. updatedAt: Date - дата и время последней редакции отзыва.
    6. \_id: ObjectId - уникальный автоматически сгенерированный номер отзыва.
- **Tags** collection - коллекция, хранящая в себе документы типа _Tag_, тэг объявления. Документы в этой коллекции имеют следующие поля:
  1. value: String - текст тега `что еще??? какими могут быть тэги???`.
  2. \_id: ObjectId - уникальный автоматически сгенерированный номер тэга.
- **Advertisements** collection - коллекция, хранящая в себе документы типа _Advertisement_, объявление о продаже/сдачи в наем недвижимости. Документы в этой коллекции имеют следующие поля:
  1. title: String - заголовок объявления.
  2. price: Number - стоимость покупки/аренды недвижимости, в рублях.
  3. house: ObjectId - ссылка на документ из коллекции **House**, недвижимость, объект объявления.
  4. target: Enum<Number> - тип объявления, допустимые значения _0_ - продажа недвижимости, _1_ - сдача недвижимости в наем.
  5. tags: Array<ObjectId> - ссылки на документы из коллекции **Tag**, тэги объявления.
  6. createdAt: Date - дата и время создания объявления.
  7. updatedAt: Date - дата и время последней редакции объявления.
  8. \_id: ObjectId - уникальный автоматически сгенерированный номер объявления.

### Оценка удельного объема х´ранимой информации

Так как размер строк, вводимых пользователем, не ограничен, считаем размер документов, редактируемых пользователем и содержащих данные строкового типа, равным максимальному размеру документа, т.е. 16 мегабайт на данный момент. Все (`кроме тэга!!!`) документы содержат редактируемые пользователем строки, т.е. размер всех документов принимаем за 16 мегабайт.  
Таким образом, для регистрации пользователя требуется создание одного документа типа _User_, т.е. максимум 16 мегабайт.  
Для добавления недвижимости требуется создание документов типа _House_ и _Address_, т.е. максимум 32 мегабайт.  
Для создания объявления требуется создание документа типа _Advertisement_, т.е. максимум 16 мегабайт.  
Для создания отзыва на недвижимость требуется создание документа типа _Reply_, т.е. максимум 16 мегабайт.

### Запросы к модели

- **Advertisements**

Список с некоторыми фильтрами
```js
AdvertisementDBModel.aggregate([
      { $match: (filters.search && { $text: { $search: filters.search } }) || {} },
      { $lookup: { from: "houses", localField: "house", foreignField: "_id", as: "house" } },
      { $set: { house: { $first: "$house" } } },
      { $lookup: { from: UserDBModel.collection.name, localField: "house.owner", foreignField: "_id", as: "house.owner" } },
      { $set: { "house.owner": { $first: "$house.owner" } } },
      { $lookup: { from: TagDBModel.collection.name, localField: "tags", foreignField: "_id", as: "tags" } },
      {
        $match: {
          title: {},
          "house.description": {},
          price: { $gte: 1000000, $lte: 5000000 },
          "house.countRoom": { $gte: 2, $lte: 5 },
          "house.rating": { $gte: 1, $lte: 3 },
          "house.owner.rating": { $gte: 2, $lte: 5 },
          "house.hasBalcony": true,
          target: 0,
          "house.finishing": 0,
          "house.type": 0,
        },
      },
      {
        $facet: {
          totalRecords: [
            {
              $count: "total",
            },
          ],
          data: [{ $skip: limit * page }, { $limit: limit }],
        },
      },
    ])
```

Cписок моих объявлений
```js
AdvertisementDBModel.aggregate([
    { $lookup: { from: HouseDBModel.collection.name, localField: "house", foreignField: "_id", as: "house" } },
    { $set: { house: { $first: "$house" } } },
    { $lookup: { from: UserDBModel.collection.name, localField: "house.owner", foreignField: "_id", as: "house.owner" } },
    { $set: { "house.owner": { $first: "$house.owner" } } },
    { $match: { "house.owner._id": user._id } },
    { $set: { "house.owner": user._id } },
    { $lookup: { from: TagDBModel.collection.name, localField: "tags", foreignField: "_id", as: "tags" } },
```

Создание

```js 
AdvertisementDBModel(data).save()
```
Поиск по id

```js 
AdvertisementDBModel.findById(id)
    .populate({
      path: "house",
      populate: {
        path: "owner",
      },
    })
    .populate("tags")
    .populate({
      path: "house",
      populate: {
        path: "replies",
        populate: {
          path: "owner",
        },
      },
    });
```
- **Users**
Список
```js
UserDBModel.find()
```
Создание
```js
new UserDBModel(data).save()
```
Поиск по email(key) (с запросом пароля)
```js
UserDBModel.findOne({ email: data.email }).select("+passwors")
```

- **Houses**
Список
```js
HouseDBModel.aggregate([
    { $skip: limit * page },
    { $limit: limit },
    { $lookup: { from: "users", localField: "owner", foreignField: "_id", as: "owner" } },
    { $lookup: { from: "advertisements", localField: "_id", foreignField: "house", as: "advertisements" } },
    {
      $addFields: {
        owner: { $arrayElemAt: ["$owner", 0] },
      },
    },
  ]);
```
Создание
```js
new HouseDBModel(data).save()
```
Поиск по id
```js
 HouseDBModel.findById(id)
```

- **Tags**
Список
```js
TagDBModel.find()
```
Создание
```js
new TagDBModel(data).save()
```
Поиск по id
```js
TagDBModel.findById(id)

```
- **Replies**
Список моих
```js
HouseDBModel.aggregate([
    { $unwind: "$replies" },
    { $match: { "replies.owner": user._id } },
    { $replaceRoot: { newRoot: "$replies" } },
  ]);
```
Создание = изменение HouseDBModel

Поиск по id
```js
HouseDBModel.findOne({ "replies._id": id })

```

Пример запроса для получения координат для графика соотношения количества объявлений к их цене

(не бейте из-за того, что это страшно выглядит, пилили ночью, но это рабоатет как и хотели)

x - цена (т.р.)

y - количество
```js
AdvertisementDBModel.aggregate([
      { $limit: 1 },
      {
        $lookup: {
          from: AdvertisementDBModel.collection.name,
          pipeline: [{ $project: { title: 1, price: 1, house: 1, target: 1 } }],
          as: "advs",
        },
      },
      { $unwind: "$advs" },
      { $lookup: { from: HouseDBModel.collection.name, localField: "advs.house", foreignField: "_id", as: "house" } },
      { $set: { "advs.house": { $first: "$house" } } },
      {
        $lookup: {
          from: UserDBModel.collection.name,
          localField: "advs.house.owner",
          foreignField: "_id",
          as: "advs.house.owner",
        },
      },
      { $set: { "advs.house.owner": { $first: "$advs.house.owner" } } },
      { $match: matches },
      { $group: { _id: "$_id", advs: { $push: "$advs" } } },
      {
        $addFields: {
          maxPrice: { $max: "$advs.price" },
          minPrice: { $min: "$advs.price" },
          priceStep: { $subtract: ["$maxPrice", "$minPrice"] },
        },
      },
      {
        $project: {
          _id: 0,
          advs: 1,
          maxPrice: 1,
          minPrice: 1,
          priceStep: { $multiply: [{ $subtract: ["$maxPrice", "$minPrice"] }, 1 / CHUNKS_COUNT] },
        },
      },
      { $addFields: { ranges: { $map: { input: { $range: [0, CHUNKS_COUNT, 1] }, as: "adv", in: { idx: "$$adv" } } } } },
      {
        $addFields: {
          advsRanges: {
            $map: {
              input: { $range: [{ $toInt: "$minPrice" }, { $toInt: "$maxPrice" }, { $toInt: "$priceStep" }] },
              as: "price",
              in: {
                $mergeObjects: [
                  { neavg: { $sum: [{ $multiply: ["$priceStep", 0.5] }, "$$price"] } },
                  {
                    prices: {
                      $filter: {
                        input: "$advs.price",
                        as: "advPrice",
                        cond: {
                          $and: [
                            { $gte: ["$$advPrice", "$$price"] },
                            { $lt: ["$$advPrice", { $sum: ["$priceStep", "$$price"] }] },
                          ],
                        },
                      },
                    },
                  },
                ],
              },
            },
          },
        },
      },
      {
        $project: {
          parsed: {
            $map: {
              input: "$advsRanges",
              as: "adv",
              in: {
                $mergeObjects: [
                  { x: { $trunc: [{ $multiply: [{ $avg: "$$adv.prices" }, 1 / 1000] }, 1] } },
                  { y: { $size: "$$adv.prices" } },
                ],
              },
            },
          },
        },
      },
      { $unwind: "$parsed" },
      { $sort: { "parsed.avg": 1 } },

      { $group: { _id: "$_id", parsed: { $push: "$parsed" } } },
    ])
```



- Задействование коллекций в запросах:
  - Запрос на создание пользователя - 1 коллекция, _Users_.
  - Запрос на создание недвижимости - 1 коллекция, _Houses_.
  - Запрос на создание объявления - 1 коллекция, _Advertisements_.
  - Запрос на создание комментария - 1 коллекция, _Advertisements_.
  - Запрос на просмотр пользователя - 1 коллекция, _Users_.
  - Запрос на просмотр недвижимости - 2 коллекции, _Users_ и _Houses_.
  - Запрос на просмотр списка объявлений - 3 коллекции, _Users_, _Houses_ и _Advertisements_.
  - Запрос на просмотр объявления - 2 коллекции, _Users_ и _Advertisements_.
  - Запрос на просмотр комментария - 2 коллекции, _Users_ и _Advertisements_.
  - Запрос на изменение пользователя - 1 коллекция, _Users_.
  - Запрос на изменение недвижимости - 1 коллекция, _Houses_.
  - Запрос на изменение объявления - 1 коллекция, _Advertisements_.
  - Запрос на изменение комментария - 1 коллекция, _Advertisements_.
  - Запрос на удаление пользователя - 3 коллекции, _Users_, _Houses_ и _Advertisements_.
  - Запрос на удаление недвижимости - 2 коллекции, _Houses_ и _Advertisements_.
  - Запрос на удаление объявления - 1 коллекция, _Advertisements_.
  - Запрос на удаление комментария - 1 коллекция, _Advertisements_.  
    `есть ли еще???`

## Аналог модели данных для SQL

![Модель данных](https://github.com/moevm/nosql2h21-real-estate/blob/develop/wiki/db/sql.png)

### Оисание нереляционной модели данных

- **Users** table - таблица, хранящая в себе записи типа _User_, профили пользователей сайта. Поля в этой таблице описаны выше.
- **Houses** table - таблица, хранящая в себе записи типа _House_, недвижимость. Поля в этой таблице описаны выше.
- **Addresses** table - таблица, хранящая в себе записи типа _Address_, адреса недвижимости. Поля в этой таблице описаны выше.
- **Replies** table - таблица, хранящая в себе записи типа _Reply_, отзывы на недвижимость. Поля в этой таблице описаны выше.
- **Tags** table - таблица, хранящая в себе записи типа _Tag_, тэги объявлений.
- **Photos** table - таблица, хранящая в себе записи типа _Photo_, ссылки на фотографии недвижимости. Таблица содержит следующие поля:
  1. url: String - ссылка на фотографию недвижимости, `размещенную на циана(честно украдено), не хочу место занимать на диске =>`.
- **Advertisements** table - таблица, хранящая в себе записи типа _Advertisement_, объявление о продаже/сдачи в наем недвижимостиПоля в этой таблице описаны выше.

### Оценка удельного объема хранимой информации

В SQL максимальный размер текста (_nvarchar_) равен 8000 байтам (4000 символам Unicode), размер числа (_int_) равен 4 байтам, даты и времени (_datetime_) равен 8 байтам.  
Таким образом, для регистрации пользователя требуется создание одной записи в таблице _Users_, т.е. 16004 байт максимум.  
Для добавления недвижимости требуется создание одной записи в таблицах _Houses_ и _Addresses_, т.е. всего 16049 байт максимум.  
Для создания объявления требуется создание создание одной записи в таблице _Advertisements_, т.е. 8008 байт максимум.  
Для создания отзыва на недвижимость требуется создание одной записи в таблице _Replies_, т.е. 8000 байт максимум.


### Запросы к модели
- **Advertisements**

Список 
```sql
SELECT * FROM advertisement
WHERE par1 = ?
  AND par2 = ?
   OR par3 > ?;

```

Создание
```sql
INSERT INTO advertisement( ...)
  VALUES (...);

```

Поиск по id
```sql
SELECT * FROM advertisement
  WHERE _id_ = ?;
```

Изменения по id
```sql
UPDATE advertisement
SET par=?, ....
  WHERE id=?;

```
Аналогично:
- **Users**
- **Houses**
- **Tags**
## Сравнение моделей

## Mongo
### Сравнение объема информации

#### Размеры типов данных

ObjectID -` 12 bytes`

Number - `4 bytes`

String -` 2*N bytes (пусть средняя длина строки - N = 20 символов) ~ 40 bytes`

DBRef - `ObjectID`

Boolean - `2 bytes`

Date - `8 bytes`

#### Размеры

User - `ObjectID + 6 * String = 252 bytes`

Tag - `ObjectID + String = 52 bytes`

Reply - `2 * ObjectID + String + Number = 68 bytes`

House[`Address`] - `String + 4 * Number = 56 bytes`

House - `ObjectID + 2 * String + 8 * Number + Boolean + Address + N * ObjectID = 182 + N*12 bytes`

Advertisement - `2 * ObjectID + String + 2 * Number + N * ObjectID = 72 + N*12 bytes`

Сумма = `802 bytes`

При создании

User - 10

    2520 bytes

Tag - 10

    520 bytes

House - 10 (по одному на пользователя, ссылаются на 5 Replys )

    2420 bytes

Advertisement - 10 (по одному на House, ссылаются на 5 Tags)

    1320 bytes

Сумма = `6780 bytes`



#### Избыточность

User - `ObjectID = 12 bytes`

Tag - `ObjectID = 12 bytes`

Reply - `2 * ObjectID = 24 bytes`

House - `(N+1) * ObjectID = (N+1)*12 bytes`

Advertisement - `(N+2) * ObjectID = (N+2)*12 bytes`

Cумма = `150`

Избыточность : `802/652 = 1.23`
## SQL


#### Размеры

User - ` 6 * String = 240 bytes`

Tag - `String = 40 bytes`

Reply - `  String + 2 * Number = 84 bytes`

House[`Address`] - `String + 4 * Number = 56 bytes`

House - ` 2 * String + 8 * Number + Boolean + Address + (1 + N) * Number = 174 + N*4 bytes`

Advertisement - ` String + (4 + N) * Number = 56 + N*4 bytes`

Сумма = `662 bytes`

При создании

User - 10

    2400 bytes

Tag - 10

    400 bytes

House - 10 (по одному на пользователя, ссылаются на 5 Replys )

    1940 bytes

Advertisement - 10 (по одному на House, ссылаются на 5 Tags)

    760 bytes

Сумма = `5500 bytes`


Mongo занимает на 23% больше места, чем SQL

`...`
## Пример хранения данных Mongo

**House**

![Модель данных](https://github.com/moevm/nosql2h21-real-estate/blob/main/wiki/db/house.mongo.example.png)
## Вывод

`В нашем случае использовать SQL было бы более обосновано, так как в процессе работы производится много запросов к нескольким таблицам/коллекциям, а не просто чтение данных из одного источника, а в этом лучше себя показывают SQL БД. И меньше места еще занимает.`

