# Введение
Выбранный способ развертывания MongoDB:
* Запуск Docker-контейнера MondoDB 6.0 на виртуальной машине в Яндекс-облаке

# Инструкции для запуска инструментария
## Запуск VM в Яндекс-Облаке

Запуск в командной строке Windows:

ssh -i C:\Users\KaftanDV\kaftan-admin-2024 kaftan-admin@84.201.184.138

Тоннель для эластика
ssh -i C:\Users\KaftanDV\kaftan-admin-2024 -L 9200:localhost:9200 kaftan-admin@84.201.184.138

Тоннель для монги
ssh -i C:\Users\KaftanDV\kaftan-admin-2024 -L 27017:localhost:27017 kaftan-admin@84.201.184.138

scp -i C:\Users\KaftanDV\kaftan-admin-2024 C:\Users\KaftanDV\Downloads\Mall_Customers.csv kaftan-admin@84.201.184.138:/home/kaftan-admin/

## Работа с докер-контейнером с MondoDB 6.0 в VM
Версия СУБД: 

export MONGODB_VERSION=6.0-ubi8 

Имя контейнера - mongodb

Инструкция для создания нового: 

docker run --name mongodb -d mongodb/mongodb-community-server:$MONGODB_VERSION

В терминале VM:
* Запуск: docker run mongodb
* Останов: docker stop mongodb

## Работа с MongoDB в VM без докера
sudo systemctl start mongod

sudo systemctl enable mongod

sudo systemctl status mongod

sudo systemctl restart mongod




## Работа с эластиком в VM
sudo systemctl start elasticsearch.service
пароль elastic pelment1

sudo systemctl restart elasticsearch.service

sudo systemctl status elasticsearch.service

Проверка эластика на 9200 

curl --user elastic:pelment1 http://localhost:9200


