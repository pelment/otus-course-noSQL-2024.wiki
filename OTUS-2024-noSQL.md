# Введение
Выбранный способ развертывания MongoDB:
* Запуск Docker-контейнера MondoDB 6.0 на виртуальной машине в Яндекс-облаке

# Инструкции для запуска инструментария
## Запуск VM в Яндекс-Облаке

Запуск в командной строке Windows:

ssh -i C:\Users\KaftanDV\ssh-test-2024 kaftan-admin@51.250.123.8

## Работа с докер-контейнером с MondoDB 6.0 в VM
Версия СУБД: 

export MONGODB_VERSION=6.0-ubi8 

Имя контейнера - mongodb

Инструкция для создания нового: 

docker run --name mongodb -d mongodb/mongodb-community-server:$MONGODB_VERSION

В терминале VM:
* Запуск: docker run mongodb
* Останов: docker stop mongodb

## Заполнение БД данными

## Выполнение запросов
### Запрос 1

### Запрос 2

### Запрос 3

### Запрос 4
