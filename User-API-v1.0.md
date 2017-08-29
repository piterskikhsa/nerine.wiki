# Методы:

## Общая статистика

| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  |  /api/personrank/?search=Lenta.ru | получить колличество всех найденых совпадение для сайта Lenta.ru |4


Пример ответа:

`[
    {
        "lastDate": "2017-08-21",
        "person": "Navalniy",
        "rank": 10
    },
    {

        "lastDate": "2017-08-21",
        "person": "Putin",
        "rank": 12
    }
]`



| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  |  /api/sites/ | получить все сайты для выбора |


Пример ответа:

`
[
    {
        "id": 1,
        "name": "Lenta.ru"
    },
    {
        "id": 2,
        "name": "Gazeta.ru"
    }
]
`
## Статистика по дням

| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  | /api/user/period/?from=YYYY-MM-DD:YYYY-MM-DD&?search=Lenta.ru |  получить колличество найденых совпадение на заданный период  |

Пример ответа:
`
[
    {
        "lastDate": "2017-08-18",
        "person": "Putin",
        "rank": 5
    },
    {
        "lastDate": "2017-08-18",
        "person": "Putin",
        "rank": 4
    },
    {
        "lastDate": "2017-08-18",
        "person": "Navalniy",
        "rank": 4
    },
    {
        "lastDate": "2017-08-19",
        "person": "Navalniy",
        "rank": 5
    },
    {
        "lastDate": "2017-08-19",
        "person": "Putin",
        "rank": 4
    }
]
`


