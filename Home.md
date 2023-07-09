Система предназначена для организации деятельности и контроля работы зоопарка, основанная на микросервисной архитектуре.

## Основные возможности
* Планирование и мониторинг задач, выполяемых персоналом зоопарка
* Управление перечнем животных зоопарка

## Стек технологий
* ASP.NET Core Web Api
* Docker
* PostgreSQL
* Entity Framework Core
* Api Gateway
* Unit Tests

## Микросервисы

Microzoo включает в себя следующие микросервисы:  
1. Api Gateway
2. Managers
3. Zookeepers
4. Persons
5. Animals

Общая схема взаимодействия представлена ниже  
![Scheme](https://github.com/on1x22/MicroZoo/blob/master/Scheme.png)