# Методы:

## Личности
**/api/v1.0/persons/**

| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  |  /api/v1.0/persons/ | получить список всех персон |
| POST |  /api/v1.0/persons/ | создать персону |
| GET  |  /api/v1.0/persons/12/ | вернёт персону с id=12 |
| PATCH | /api/v1.0/persons/12/ | обновить персону с id=12 |
| DELETE | /api/v1.0/persons/12/ | удалить персону с id=12 |


## Ключевые слова  
**/api/v1.0/persons/:person_id/keywords/**

| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  | /api/v1.0/persons/7/keywords/  |  получить список всех ключевых слов у персоны с id=7  |
| POST | /api/v1.0/persons/7/keywords/ |  создать ключевое слово у персоны с id=7 |
| GET  | /api/v1.0/persons/7/keywords/4/ | - вернёт ключевое слово с id=4 |
| PATCH | /api/v1.0/persons/7/keywords/4/ | - обновить ключевое слово с id=4 |
| DELETE | /api/v1.0/persons/7/keywords/4/ | - удалить ключевое слово с id=4 |


## Сайты 
**/api/v1.0/sites/**

| HTTP Метод | URL | Результат |
| ------------- | ------------- | ------------- |
| GET  |  /api/v1.0/sites/ | получить список всех сайтов |
| POST |  /api/v1.0/sites/ | создать новость |
| GET  |  /api/v1.0/sites/8/ | вернёт новость с id=8 |
| PATCH | /api/v1.0/sites/8/ | обновить новость с id=8 |
| DELETE | /api/v1.0/sites/8/ | удалить новость с id=8 |