## Общее
MongoDB развернута на VM в Яндекс-Облаке.

## Заполнение БД данными
В коллекцию test_collection загружен датасет https://www.kaggle.com/datasets/shwetabh123/mall-customers посетителей торгового центра.
Загружен 10 раз -- итого 2000 документов (CustomerID в итоге дублируются, но зато заметна разница в скорости запросов).

### Индексы
Индекс Age_1 - для запросов по возрасту.
Индекс Spending Score (1-100)_1 - для запросов по Spending Score (1-100).

## Выполнение запросов
### Запрос 1: поиск по полю
db.test_collection.find({ "Age": { $gte: 60 }, "Genre": "Male" })

#### Скорость выполнения без дополнительных индексов: 
* 120 documents returned
* 2000 documents examined
* 1 ms execution time
* Is not sorted in memory
* 0 index keys examined
* No index available for this query.

#### Скорость выполнения при наличии индекса Age_1:
* 120 documents returned
* 200 documents examined
* 0 ms execution time
* Is not sorted in memory
* 200 index keys examined
* Query used the following index: Age

#### Разница в скорости
Более чем в 10 раз.

### Запрос 2: добавление нового документа
{
  "CustomerID": 33333,
  "Genre": "Female",
  "Age": 34,
  "Annual Income (k$)": 48,
  "Spending Score (1-100)": 80
}


### Запрос 3: Фильтрация документов по диапазону Spending Score (1-100) и группировка по возрастным категориям
Как делятся относительно пенсионного возраста посетители, которые имеют расходы от 40 до 60? 

db.test_collection.aggregate([
  { $match: { "Spending Score (1-100)": { $gte: 40, $lte: 60 } } },
  { $group: { _id: { $cond: [{ $gte: ["$Age", 60]}, "Retiree", "Adult"] }, count: { $sum: 1 } } }
])

Результат:
* _id: "Retiree"
* count: 630

* _id: "Adult"
* count: 160

### Запрос 4: обновление всех документов, обладающих общим свойством
db.test_collection.updateMany({
  "Genre": "Female",
  "Age": 34
}, {
  $set: {
    "Spending Score (1-100)": 45
  }
})

Итого 200 документов обновлено.

### Запрос 5: поиск всех документов с параметром Spending Score меньше заявленного 
db.test_collection.find({ "Spending Score (1-100)": { $gte: 50 }})

#### Скорость выполнения без дополнительных индексов: 
* 1010 documents returned
* 2001 documents examined
* 1 ms execution time
* Is not sorted in memory
* 0 index keys examined
* No index available for this query.

#### Скорость выполнения с индексом по полю Spending Score:
* 1010 documents returned
* 1010 documents examined
* 1 ms execution time
* Is not sorted in memory
* 1010 index keys examined
* Query used the following index: Spending Score (1-100)

#### Разница в скорости
Просмотрено в два раза меньше документов

### Запрос 5: поиск всех документов с параметром Spending Score меньше заявленного и возрастом до 30 лет
db.test_collection.find({ "Spending Score (1-100)": { $gte: 50 }, "Age": {$lte: 20}})

#### Скорость выполнения с индексом Age_1: 
* 80 documents returned
* 170 documents examined
* 0 ms execution time
* Is not sorted in memory
* 170 index keys examined
* Query used the following index: Age

#### Скорость выполнения с индексом по полю Spending Score:
* 80 documents returned
* 1010 documents examined
* 1 ms execution time
* Is not sorted in memory
* 1010 index keys examined
* Query used the following index: Spending Score (1-100)

#### Скорость выполнения без индексов:
* 80 documents returned
* 2001 documents examined
* 1 ms execution time
* Is not sorted in memory
* 0 index keys examined
* No index available for this query.

#### Разница в скорости
По количеству просмотренных документов

170 << 1010 << 2001

Итого:
1. Age_1  
2. Spending Score (0-100)_1
3. Без индексов

Индекс по возрасту в этом запросе оказался эффективнее