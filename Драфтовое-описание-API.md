# Что осталось

- Deeplinks
- если где-то тело ответа пусто - пометить
- исправить строку времени
  "event_time": "2025-08-22T00:00:00Z",
- поправить таблицы

# API

## Типы для общения бека и фронта

### Типы гендера для игрока и для игр

| Для игрока |        | Для игр |     |       |
|------------|--------|---------|-----|-------|
| MALE       | FEMALE | MIX     | MEN | WOMEN |

### Типы уровней

| Уровни |        |      |     |
|--------|--------|------|-----|
| LIGHT  | MEDIUM | HARD | PRO |

### Типы контактов

| Контакты |
|----------|
| PHONE    |

### Типы payments

| Payments |          |      |
|----------|----------|------|
| REVOLUT  | THAIBANK | CASH |

### Типы оценки игрока

| Оценка |         |      |
|--------|---------|------|
| UP     | CONFIRM | DOWN |

## Headers

Для всех запросов кроме авторизации и справочника

Header

```http
Authorization: Bearer access_token
```

## Справочники

### Получение справочника стран с городами GET /countries

| Поле         | Тип    | Описание                    |
|--------------|--------|-----------------------------|
| countries    | Array  | Список стран                |
| country_id   | Int    | Идентификатор страны        |
| country_name | String | Название страны             |
| cities       | Array  | Список городов или островов |
| city_id      | Int    | Идентификатор города        |
| city_name    | String | Название города             |

Тело ответа

````json
{
    "countries": [
        {
            "country_id": 0,
            "country_name": "Cyprus",
            "cities": [
                {
                    "city_id": 0,
                    "city_name": "Paphos"
                }
            ]
        }
    ]
}
````

### Получение валют GET /currencies/

| currency_type | currency_name |
|---------------|---------------|
| EUR           | €             |
| THB           | ฿             |

| Поле          | Тип    | Описание                    |
|---------------|--------|-----------------------------|
| currencies    | Array  | Массив валют                |
| currency_id   | Int    | Идентификатор валюты        |
| currency_type | String | Тип валюты                  |
| currency_name | String | Значение (символ) валюты    |
| country       | Object | Страна валюты               |
| country_id    | Int    | Идентификатор страны валюты |

Тело ответа

```json
{
    "currencies": [
        {
            "currency_id": 0,
            "currency_type": "THB",
            "currency_name": "฿",
            "country": {
                "country_id": 0
            }
        }
    ]
}
```

### Получение FAQ GET /faq

| Поле | Тип    | Описание                   |
|------|--------|----------------------------|
| faq  | String | Markdown текст со всем FAQ |

Тело ответа

````json
{
    "faq": "markdown text"
}
````

## Авторизация

### Авторизация через Google POST /auth/google/login/

В будущем добавятся другие ручки для авторизации через Facebook и телефон

Аватар в ответе передавать как null

| Поле     | Тип    | Описание                                         |
|----------|--------|--------------------------------------------------|
| id_token | String | Токен переданный сервисом с информации об игроке |

Тело запроса

````json
{
    "id_token": "kasdkapodkap0-31931"
}
````

| Поле         | Тип    | Описание                            |
|--------------|--------|-------------------------------------|
| accessToken  | String | Access-токен для авторизации        |
| refreshToken | String | Refresh-токен для обновления сессии |
| player       | Object | Объект с информацией об игроке      |

| Поле          | Тип     | Описание                                                                                              |
|---------------|---------|-------------------------------------------------------------------------------------------------------|
| player_id     | Int     | Идентификатор игрока                                                                                  |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован игрок. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения игрока                                                                                |
| first_name    | String? | Имя игрока                                                                                            |
| last_name     | String? | Фамилия игрока                                                                                        |
| gender        | String? | Гендер                                                                                                |
| date_of_birth | String? | Дата рождения игрока                                                                                  |
| level         | String? | Уровень игрока                                                                                        |
| country       | String? | Страна                                                                                                |
| city          | String? | Город                                                                                                 |

Тело ответа

```json
{
    "access_token": "asdaskldmacmz",
    "refresh_token": "sadjaskdand",
    "player": {
        "player_id": 0,
        "is_registered": true,
        "avatar": "url",
        "first_name": "Adam",
        "last_name": "Test",
        "gender": "MALE",
        "date_of_birth": "1970-02-20",
        "level": "LIGHT",
        "country": "Cyprus",
        "city": "Paphos"
    }
}
```

### Обновление access_token POST auth/token/refresh/

Тело запроса

```json
{
    "refresh_token": "fghjhgdfgh"
}
```

Тело запроса

```json
{
    "access_token": "fghjhgdfgh"
}
```

### Регистрация игрока - отправка данных на бэк для завершения регистрации POST /players/register

| Поле          | Тип    | Описание             |
|---------------|--------|----------------------|
| first_name    | String | Имя игрока           |
| last_name     | String | Фамилия игрока       |
| gender        | String | Гендер               |
| date_of_birth | String | Дата рождения        |
| level         | String | Уровень игрока       |
| country_id    | Int    | Идентификатор страны |
| city_id       | Int    | Идентификатор города |

Тело запроса

```json
{
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "country_id": 1,
    "city_id": 1
}
```

Тело ответа пустое, смотрим на код ответа

## Профиль

### Выход из профиля: POST /api/auth/logout/

Тело запроса

```json
{
    "refresh_token": "asjdfklsfijfopw"
}
```

Тело ответа пустое, смотрим на код ответа

### Удаление игрока DELETE /players/me

Без тела запроса

Тело ответа пустое, смотрим на код ответа

### Редактирование аватара PUT /players/me/avatar

| Поле   | Тип    | Описание                                         |
|--------|--------|--------------------------------------------------|
| avatar | String | Авата игрока в виде base64-строки или url-строки |

Если нужно отредактировать аватар

Тело запроса

```json
{
    "avatar": "base-64 str"
}
```

Тело ответа

```json
{
    "avatar": "url"
}
```

Если нужно удалить аватар

Тело запроса

```json
{
    "avatar": null
}
```

Тело ответа

```json
{
    "avatar": null
}
```

### Получение собственного профиля  GET /players/me

| Поле            | Тип     | Описание                      |
|-----------------|---------|-------------------------------|
| first_name      | String  | Имя игрока                    |
| last_name       | String  | Фамилия игрока                |
| gender          | String  | Пол игрока                    |
| payment_type    | String  | Тип оплаты                    |
| payment_account | String  | Значение оплаты или реквизиты |
| date_of_birth   | String  | Дата рождения игрока          |
| level           | String  | Уровень игрока                |
| country_id      | Int     | Страна                        |
| city_id         | Int     | Город                         |
| avatar          | String? | URL изображения игрока        |

Тело ответа

```json
{
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "country_id": 0,
    "city_id": 0,
    "avatar": "url"
}
```

### Обновление данных собственного профиля игроком PATCH /players/me

| Поле          | Тип     | Описание             |
|---------------|---------|----------------------|
| first_name    | String? | Имя игрока           |
| last_name     | String? | Фамилия игрока       |
| gender        | String? | Гендер               |
| date_of_birth | String? | Дата рождения        |
| level         | String? | Уровень игрока       |
| country_id    | Int?    | Идентификатор страны |
| city_id       | Int?    | Идентификатор города |

Тело запроса

Все поля опциональны, т.е. можно передать лишь некоторые из них.

```json
{
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "country_id": 0,
    "city_id": 0
}
```

Тело ответа пустое, смотрим на код ответа

## Просмотр и редактирование платежных данных игрока

### Получение платежных данных GET /players/me/payments

| Поле            | Тип     | Описание                     |
|-----------------|---------|------------------------------|
| payment_type    | String  | Тип способа оплаты           |
| payment_account | String  | Значение способа опалаты     |
| is_preferred    | Boolean | Предпочитаемый способ оплаты |

Тело ответа

```json 
{
    "payments": [
        {
            "payment_type": "REVOLUT",
            "payment_account": "1234?",
            "is_preferred": false
        }
    ]
}
```

### Обновление платежных данных PUT /players/me/payments

| Поле            | Тип     | Описание                               |
|-----------------|---------|----------------------------------------|
| payment_type    | String  | Тип способа оплаты                     |
| payment_account | String  | Номер счета или id в платежной системе |
| is_preferred    | Boolean | Предпочитаемый способ оплаты           |

Тело запроса

```json 
{
    "payments": [
        {
            "payment_type": "REVOLUT",
            "payment_account": "1234?",
            "is_preferred": false
        }
    ]
}
```

Тело ответа пустое, смотрим на код ответа

## Игроки

### Получение всех игроков GET /players

Бек присылает нам список игроков фильтрованных по локации игрока - либо Кипр, либо остров Тайланда (их сейчас два)

| Поле        | Тип     | Описание                                |
|-------------|---------|-----------------------------------------|
| player_id   | Int     | Идентификатор игрока                    |
| first_name  | String  | Имя игрока                              |
| last_name   | String  | Фамилия игрока                          |
| avatar      | String? | Url аватара игрока                      |
| is_favorite | Boolean | Признак находится ли игрока в избранном |
| level       | String  | Уровень                                 |

Тело ответа

```json
[
    {
        "player_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar": "url",
        "is_favorite": false,
        "level": "LIGHT"
    }
]
```

### Поиск игрока по имени и  фамилии Get /players/?search=name

**В начале списка должны идти избранные игрока**

| Поле        | Тип     | Описание                               |
|-------------|---------|----------------------------------------|
| player_id   | Int     | Идентификатор игрока                   |
| first_name  | String  | Имя игрока                             |
| last_name   | String  | Фамилия игрока                         |
| avatar      | String? | Url аватара игрока                     |
| is_favorite | Boolean | Признак находится ли игрок в избранном |
| level       | String  | Уровень                                |

Тело ответа

```json
[
    {
        "player_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar": "url",
        "is_favorite": false,
        "level": "PRO"
    }
]

```

### Добавить в избранное POST /players/{player_id}/favorite

| Поле        | Тип     | Описание                               |
|-------------|---------|----------------------------------------|
| player_id   | Int     | Идентификатор игрока                   |
| first_name  | String  | Имя игрока                             |
| last_name   | String  | Фамилия игрока                         |
| avatar      | String? | Url аватара игрока                     |
| is_favorite | Boolean | Признак находится ли игрок в избранном |
| level       | String  | Уровень                                |

Тело ответа

```json
{
    "player_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar": "url",
    "is_favorite": true,
    "level": "PRO"
}
```

### Удалить из избранного DELETE /player/{player_id}/favorite

Тело ответа пустое, смотрим на код ответа

### Получение информации об игроке Get /players/{player_id}

| Поле            | Тип     | Описание                                                |
|-----------------|---------|---------------------------------------------------------|
| player          | Object  | Сущность игрока                                         |
| player_id       | Int     | Уникальный идентификатор игрока                         |
| first_name      | String  | Имя игрока                                              |
| last_name       | String  | Фамилия игрока                                          |
| avatar          | String? | URL аватарки игрока (может быть null, если не задана)   |
| is_favorite     | Boolean | Признак, добавлен ли игрок в избранное                  |
| level           | String  | Уровень                                                 |
| latest_activity | Array   | Массив последних активностей игрока (может быть пустым) |

| Поле            | Тип      | Описание                                                      |
|-----------------|----------|---------------------------------------------------------------|
| event_timestamp | String   | Дата и время события                                          |
| location        | Location | Объект с координатами и описанием места проведения активности |

| Поле          | Тип    | Описание                                             |
|---------------|--------|------------------------------------------------------|
| longitude     | Double | Долгота в десятичном формате                         |
| latitude      | Double | Широта в десятичном формате                          |
| court_name    | String | Название корта или места, где происходила активность |
| location_name | String | Полное название локации (например, город, страна)    |

Тело ответа

```json
{
    "player": {
        "player_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar": "url",
        "is_favorite": false,
        "level": "PRO",
        "latest_activity": [
            {
                "event_timestamp": "2025-07-12T14:23:45Z",
                "court_location": {
                    "longitude": 0.1,
                    "latitude": 0.1,
                    "court_name": "Karon",
                    "location_name": "Russia, Moscow"
                }
            }
        ]
    }
}
```

## Игры

### Типы игр во вкладке My games

| game_type |          |         |         |
|-----------|----------|---------|---------|
| MY GAMES  | UPCOMING | ARCHIVE | INVITES |

### Получение списка кортов для создания игры GET /courts/?search=court_name

Бек присылает нам список кортов фильтрованных по локации игрока - либо Кипр, либо остров Тайланда (их сейчас два)

Тело ответа

| Поле              | Тип             | Описание                                                   |
|-------------------|-----------------|------------------------------------------------------------|
| court_id          | Int             | Уникальный идентификатор корта                             |
| price_description | String?         | Описание стоимости аренды (может содержать переносы строк) |
| description       | String?         | Описание корта                                             |
| contact_list      | Array<Contact>? | Список контактной информации                               |
| photo_url         | String?         | URL фотографии корта                                       |
| tag_list          | Array<Tag>?     | Список тегов, описывающих корт                             |
| location          | Location        | Объект с координатами и описанием места                    |

| Поле         | Тип    | Описание                                         |
|--------------|--------|--------------------------------------------------|
| contact_type | String | Тип контакта (`PHONE`)                           |
| contact      | String | Значение контакта (номер телефона, email и т.п.) |

| Поле          | Тип    | Описание                                           |
|---------------|--------|----------------------------------------------------|
| longitude     | Double | Долгота в десятичном формате                       |
| latitude      | Double | Широта в десятичном формате                        |
| court_name    | String | Название корта                                     |
| location_name | String | Полное название локации (например, город и страна) |

```json
[
    {
        "court_id": 0,
        "price_description": "20$/60min\n25$/120min",
        "description": "some",
        "contact_list": [
            {
                "contact_type": "PHONE",
                "contact": "+799999999999"
            }
        ],
        "photo_url": "url",
        "tags": [
            "4 courts",
            "Outdoor"
        ],
        "court_location": {
            "longitude": 0.1,
            "latitude": 0.1,
            "court_name": "Karon",
            "location_name": "Russia, Moscow"
        }
    }
]
```

### Создание новой игры POST /games

| Поле             | Тип     | Описание                                          |
|------------------|---------|---------------------------------------------------|
| court_id         | Int     | ID корта, на котором будет проходить игра         |
| message          | String  | Сообщение/приглашение к участию                   |
| start_time       | String  | Время начала игры (`"2025-07-01 14:30"`)          |
| end_time         | String  | Время окончания игры                              |
| gender           | String  | Пол игроков                                       |
| levels           | Array   | Массив уровней                                    |
| is_private       | Boolean | Приватная ли игра (`"true"` / `"false"`)          |
| maximum_players  | Int     | Максимальное количество участников                |
| price_per_person | String  | Стоимость участия с человека (в указанной валюте) |
| payment_type     | String  | Тип способа оплаты (например, наличный)           |

Тело запроса

```json
{
    "court_id": 0,
    "message": "Hi! Just old friends meet at the court, beer afterwards, no entry fee, come see us :)",
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "gender": "MEN",
    "levels": [
        "PRO"
    ],
    "is_private": false,
    "maximum_players": 5,
    "price_per_person": "5",
    "payment_type": "REVOLUT",
    "players": [
        1,
        2
    ]
}
```

| Поле             | Тип        | Описание                                                   |
|------------------|------------|------------------------------------------------------------|
| game_id          | Int        | Уникальный идентификатор игры                              |
| court_id         | Int        | ID корта, на котором будет проходить игра                  |
| message          | String     | Сообщение/приглашение к участию                            |
| start_time       | String     | Время начала игры (например, `"2025-07-01 14:30"`)         |
| end_time         | String     | Время окончания игры                                       |
| gender           | String     | Пол игроков                                                |
| levels           | Array      | Массив уровней                                             |
| level            | String     | Уровни игроков                                             |
| is_private       | Boolean    | Приватная ли игра                                          |
| maximum_players  | Int        | Максимальное количество участников игры                    |
| price_per_person | String     | Стоимость участия с человека (в указанной валюте)          |
| currency_type    | String     | Тип валюты - бек сам вычисляет исходя из локации           |
| payment_type     | String     | Тип способа оплаты (например, наличными, переводом и т.д.) |
| payment_account  | String     | Реквизиты для перевода или оплаты                          |
| player_id        | Array<Int> | Список ID игроков, уже присоединившихся к игре             |

Тело ответа

```json
{
    "game_id": 0,
    "court_id": 0,
    "message": "Hi! Just old friends meet at the court, beer afterwards, no entry fee, come see us :)",
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "gender": "MEN",
    "levels": [
        "PRO"
    ],
    "is_private": false,
    "maximum_players": 5,
    "price_per_person": "5",
    "currency_type": "THB",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "players": [
        1,
        2
    ],
    "court_location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "court_name": "Karon",
        "location_name": "Russia, Moscow"
    }
}
```

### Создание турнира POST /tournaments

| Поле             | Тип          | Описание                           |
|------------------|--------------|------------------------------------|
| court_id         | Int          | Идентификатор корта                |
| message          | String       | Сообщение или описание турнира     |
| start_time       | String       | Время начала                       |
| end_time         | String       | Время окончания                    |
| is_individual    | Int          | Тип турнира                        |
| gender           | String       | Требуемый гендер участников        |
| levels           | Array        | Массив требуемых уровней           |
| maximum_players  | Int          | Максимальное количество участников |
| maximum_teams    | Int?         | Максимальное количество команд     |
| price_per_person | String       | Стоимость участия с человека       |
| payment_type     | String       | Тип способа оплаты                 |
| teams            | Array\<Team> | Список команд                      |

Тело запроса

```json
{
    "court_id": 0,
    "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "is_individual": true,
    "gender": "MEN",
    "levels": [
        "PRO"
    ],
    "maximum_players": 5,
    "maximum_teams": 0,
    "price_per_person": "5",
    "payment_type": "REVOLUT",
    "teams": [
        {
            "players": [
                1,
                2
            ]
        }
    ]
}
```

| Поле             | Тип          | Описание                           |
|------------------|--------------|------------------------------------|
| tournament_id    | Int          | Идентификатор созданного турнира   |
| court_id         | Int          | Идентификатор корта                |
| message          | String       | Сообщение или описание турнира     |
| start_time       | String       | Время начала                       |
| end_time         | String       | Время окончания                    |
| is_individual    | Boolean      | Тип турнира                        |
| gender           | String       | Требуемый гендер участников        |
| levels           | Array        | Массив требуемых уровней           |
| maximum_players  | Int          | Максимальное количество участников |
| maximum_teams    | Int?         | Максимальное количество команд     |
| price_per_person | String       | Стоимость участия с человека       |
| payment_type     | String       | Тип способа оплаты                 |
| payment_account  | String       | Реквизиты для оплаты               |
| teams            | Array\<Team> | Список команд                      |

Тело ответа

```json
{
    "tournament_id": 0,
    "court_id": 0,
    "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "is_individual": false,
    "gender": "MEN",
    "levels": [
        "PRO"
    ],
    "maximum_players": 5,
    "maximum_teams": 0,
    "price_per_person": "5",
    "currency_type": "EUR",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "teams": [
        {
            "team_id": 0,
            "players": [
                1,
                2
            ]
        }
    ],
    "court_location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "court_name": "Karon",
        "location_name": "Russia, Moscow"
    }
}
```

### Отправка приглашений к уже созданной игре POST /games/{game_id}/invite-players

| Поле      | Тип         | Описание                    |
|-----------|-------------|-----------------------------|
| players   | Array\<Int> | Список приглашённых игроков |
| player_id | Int         | Идентификатор игрока        |

Тело запроса

````json
{
    "players": [
        1,
        2
    ]
}
````

тело ответа пустое

### Отправка приглашений к уже созданному турниру POST /tournaments/{tournament_id}/invite-players

| Поле    | Тип         | Описание                    |
|---------|-------------|-----------------------------|
| players | Array\<Int> | Список приглашённых игроков |

Тело запроса

````json
{
    "players": [
        1,
        2
    ]
}
````

тело ответа пустое

### Получение homescreen GET /games/preview

| Поле               | Тип    | Описание                                      |
|--------------------|--------|-----------------------------------------------|
| upcoming_game_time | Object | Информация о ближайшей игре c временем начала |
| invites            | Int    | Количество приглашений в игры                 |

Тело ответа

```json
{
    "upcoming_game_time": "2025-07-01 14:30",
    "invites": 2
}
```

### Получение детальной информации об игре GET /games/{game_id}

| Поле             | Тип            | Описание                                 |
|------------------|----------------|------------------------------------------|
| game_id          | Int            | Уникальный идентификатор игры            |
| host             | Object         | Информация о хозяине (организаторе) игры |
| message          | String         | Сообщение / описание игры                |
| location         | Object         | Местоположение игры                      |
| start_time       | String         | Время начала                             |
| end_time         | String         | Время окончания                          |
| levels           | Array          | Массив уровней                           |
| gender           | String         | Гендер                                   |
| price_per_person | String         | Цена за одного участника                 |
| currency_type    | String         | Валюта                                   |
| payment_type     | String         | Способ оплаты                            |
| payment_account  | String         | Платёжные реквизиты                      |
| maximum_players  | Int            | Максимальное количество игроков          |
| players          | Array\<Player> | Список игроков                           |

| Поле       | Тип     | Описание            |
|------------|---------|---------------------|
| id         | Int     | ID игрока (хозяина) |
| first_name | String  | Имя хозяина         |
| last_name  | String  | Фамилия хозяина     |
| avatar     | String? | URL аватара хозяина |
| level      | String  | Уровень хозяина     |

| Поле          | Тип    | Описание                |
|---------------|--------|-------------------------|
| court_name    | String | Название корта          |
| location_name | String | Локация (страна, город) |
| court_url     | String | Ссылка на корт          |

| Поле       | Тип    | Описание             |
|------------|--------|----------------------|
| player_id  | Int    | Идентификатор игрока |
| first_name | String | Имя игрока           |
| last_name  | String | Фамилия игрока       |
| level_id   | Int    | Уровень игрока       |

Тело ответа

```json
{
    "game_id": 3,
    "message": "Test game in Thailand",
    "start_time": "2025-08-21T15: 30: 00Z",
    "end_time": "2025-08-21T18: 30: 00Z",
    "gender": "MEN",
    "levels": [
        "LIGHT",
        "MEDIUM"
    ],
    "is_private": false,
    "maximum_players": 5,
    "price_per_person": "5.00",
    "currency_type": "THB",
    "payment_type": "REVOLUT",
    "payment_account": "test acc",
    "host": {
        "player_id": 21,
        "first_name": "TestName",
        "last_name": "TestLastName",
        "avatar": null,
        "level": "LIGHT"
    },
    "court_location": {
        "latitude": -54.321,
        "longitude": 12.345,
        "court_name": "Test court in Thailand",
        "location_name": "Thailand, Pattaya"
    },
    "players": [
        {
            "player_id": 22,
            "first_name": "TestName",
            "last_name": "TestLastName",
            "avatar": null,
            "level": "LIGHT"
        }
    ]
}

```

### Получение детальной информации о турнире GET /tournaments/{tournament_id}

**Уточнить по экрану просмотра турнира**
При групповом турнире всегда количество игроков в команде = 2

Тело ответа

```json
{
    "tournament_id": 0,
    "is_individual": true,
    "host": {
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar": "url",
        "level": "PRO"
    },
    "message": "Hey there!",
    "court_location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "court_name": "Karon",
        "location_name": "Russia, Moscow"
    },
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "levels": [
        "PRO"
    ],
    "gender": "MEN",
    "price_per_person": "5",
    "currency_type": "EUR",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "maximum_players": 4,
    "maximum_teams": 4,
    "teams": [
        {
            "team_id": 0,
            "players": [
                {
                    "player_id": 22,
                    "first_name": "TestName",
                    "last_name": "TestLastName",
                    "avatar": null,
                    "level": "LIGHT"
                }
            ]
        }
    ]
}
```

### Получение предстоящих игр, созданных игроком GET /games/my-games

| Поле        | Тип   | Описание                                          |
|-------------|-------|---------------------------------------------------|
| games       | Array | Массив предстоящих игр, которые игрок создал      |
| tournaments | Array | Массив предстоящих турниров, которые игрок создал |

| Поле       | Тип    | Описание                                          |
|------------|--------|---------------------------------------------------|
| game_id    | Int    | Идентификатор игры                                |
| host       | Object | Хост игры                                         |
| location   | Object | Местоположение                                    |
| message    | String | Сообщение, которое оставил хост при создание игры |
| start_time | String | Время и дата начала игры                          |
| end_time   | String | Время и дата конца игры                           |

| Поле          | Тип    | Описание                                             |
|---------------|--------|------------------------------------------------------|
| tournament_id | Int    | Идентификатор турнира                                |
| host          | Object | Хост турнира                                         |
| location      | Object | Местоположение                                       |
| message       | String | Сообщение, которое оставил хост при создание турнира |
| start_time    | String | Время и дата начала турнира                          |
| end_time      | String | Время и дата конца турнира                           |

| Поле       | Тип    | Описание            |
|------------|--------|---------------------|
| player_id  | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar     | String | URL аватара хоста   |
| level      | String | Уровень хоста       |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "games": [
        {
            "game_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ],
    "tournaments": [
        {
            "tournament_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ]
}
```

### Получение всех прошедших игр GET /games/archive

| Поле        | Тип   | Описание                  |
|-------------|-------|---------------------------|
| games       | Array | Массив прошедших игр      |
| tournaments | Array | Массив прошедших турниров |

| Поле       | Тип    | Описание                                          |
|------------|--------|---------------------------------------------------|
| game_id    | Int    | Идентификатор игры                                |
| host       | Object | Хост игры                                         |
| location   | Object | Местоположение                                    |
| message    | String | Сообщение, которое оставил хост при создание игры |
| start_time | String | Время и дата начала игры                          |
| end_time   | String | Время и дата конца игры                           |

| Поле          | Тип    | Описание                                             |
|---------------|--------|------------------------------------------------------|
| tournament_id | Int    | Идентификатор турнира                                |
| host          | Object | Хост турнира                                         |
| location      | Object | Местоположение                                       |
| message       | String | Сообщение, которое оставил хост при создание турнира |
| start_time    | String | Время и дата начала турнира                          |
| end_time      | String | Время и дата конца турнира                           |

| Поле       | Тип    | Описание            |
|------------|--------|---------------------|
| player_id  | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar     | String | URL аватара хоста   |
| level      | String | Уровень хоста       |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "games": [
        {
            "game_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ],
    "tournaments": [
        {
            "tournament_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ]
}
```

### Получение игр, на которые пригласили игрока, GET /games/invites

| Поле        | Тип   | Описание                                       |
|-------------|-------|------------------------------------------------|
| games       | Array | Массив игр, в которые игрока пригласисили      |
| tournaments | Array | Массив турниров, в которые игрока пригласисили |

| Поле       | Тип    | Описание                                          |
|------------|--------|---------------------------------------------------|
| game_id    | Int    | Идентификатор игры                                |
| host       | Object | Хост игры                                         |
| location   | Object | Местоположение                                    |
| message    | String | Сообщение, которое оставил хост при создание игры |
| start_time | String | Время и дата начала игры                          |
| end_time   | String | Время и дата конца игры                           |

| Поле          | Тип    | Описание                                             |
|---------------|--------|------------------------------------------------------|
| tournament_id | Int    | Идентификатор турнира                                |
| host          | Object | Хост турнира                                         |
| location      | Object | Местоположение                                       |
| message       | String | Сообщение, которое оставил хост при создание турнира |
| start_time    | String | Время и дата начала турнира                          |
| end_time      | String | Время и дата конца турнира                           |

| Поле       | Тип    | Описание            |
|------------|--------|---------------------|
| player_id  | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar     | String | URL аватара хоста   |
| level      | String | Уровень хоста       |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "games": [
        {
            "game_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ],
    "tournaments": [
        {
            "tournament_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ]
}
```

### Получение предстоящих игр GET /games/upcoming

| Поле        | Тип   | Описание                    |
|-------------|-------|-----------------------------|
| games       | Array | Массив предстоящих игр      |
| tournaments | Array | Массив предстоящих турниров |

| Поле       | Тип    | Описание                                          |
|------------|--------|---------------------------------------------------|
| game_id    | Int    | Идентификатор игры                                |
| host       | Object | Хост игры                                         |
| location   | Object | Местоположение                                    |
| message    | String | Сообщение, которое оставил хост при создание игры |
| start_time | String | Время и дата начала игры                          |
| end_time   | String | Время и дата конца игры                           |

| Поле          | Тип    | Описание                                             |
|---------------|--------|------------------------------------------------------|
| tournament_id | Int    | Идентификатор турнира                                |
| host          | Object | Хост турнира                                         |
| location      | Object | Местоположение                                       |
| message       | String | Сообщение, которое оставил хост при создание турнира |
| start_time    | String | Время и дата начала турнира                          |
| end_time      | String | Время и дата конца турнира                           |

| Поле       | Тип    | Описание            |
|------------|--------|---------------------|
| player_id  | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar     | String | URL аватара хоста   |
| level      | String | Уровень хоста       |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "games": [
        {
            "game_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ],
    "tournaments": [
        {
            "tournament_id": 0,
            "host": {
                "player_id": 0,
                "first_name": "Test",
                "last_name": "Test",
                "avatar": "url",
                "level": "PRO"
            },
            "court_location": {
                "longitude": 0.1,
                "latitude": 0.1,
                "court_name": "Karon",
                "location_name": "Russia, Moscow"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ]
}
```

### Присоединение к игре POST /games/{game_id}/join-game

| Поле             | Тип     | Описание                               |
|------------------|---------|----------------------------------------|
| game_id          | Int     | Идентификатор игры                     |
| is_joined        | Boolean | Успешно ли игрок присоединился или нет |
| is_private       | Boolean | Приватная игра или публичная           |
| location         | Object  | Локация игры                           |
| start_time       | String  | Дата и время начала игры               |
| end_time         | String  | Дата и время конца игры                |
| levels           | Array   | Массив уровней                         |
| gender           | String  | Требуемый пол для игры                 |
| payment_type     | String  | Тип оплата                             |
| payment_account  | String  | Аккаунт для оплаты                     |
| currency_type    | String  | Тип валюты                             |
| price_per_person | String  | Цена за человека                       |
| maximum_players  | Int     | Максимальное количество игроков        |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "game_id": 3,
    "message": "Test game in Thailand",
    "start_time": "2025-08-21T15: 30: 00Z",
    "end_time": "2025-08-21T18: 30: 00Z",
    "gender": "MEN",
    "levels": [
        "LIGHT",
        "MEDIUM"
    ],
    "is_private": false,
    "maximum_players": 5,
    "price_per_person": "5.00",
    "currency_type": "THB",
    "payment_type": "REVOLUT",
    "payment_account": "test acc",
    "game_type": "ARCHIVE",
    "host": {
        "player_id": 21,
        "first_name": "TestName",
        "last_name": "TestLastName",
        "avatar": null,
        "level": "LIGHT"
    },
    "court_location": {
        "latitude": -54.321,
        "longitude": 12.345,
        "court_name": "Test court in Thailand",
        "location_name": "Thailand, Pattaya"
    },
    "players": [
        {
            "player_id": 22,
            "first_name": "TestName",
            "last_name": "TestLastName",
            "avatar": null,
            "level": "LIGHT"
        }
    ],
    "is_joined": true
}
```

### Присоединение к турниру POST /tournaments/{tournament_id}/join-tournament

| Поле    | Тип  | Описание                                          |
|---------|------|---------------------------------------------------|
| team_id | Int? | Если командный, то передать идентификатор команды |

Тело запроса

```json
{
    "team_id": 0
}
```

| Поле             | Тип     | Описание                               |
|------------------|---------|----------------------------------------|
| tournament_id    | Int     | Идентификатор турнира                  |
| is_joined        | Boolean | Успешно ли игрок присоединился или нет |
| is_individual    | Boolean | Индивидуальный или командный турнир    |
| location         | Object  | Локация турнира                        |
| start_time       | String  | Дата и время начала турнира            |
| end_time         | String  | Дата и время конца турнира             |
| levels           | Array   | Массив уровней                         |
| gender           | String  | Требуемый пол для турнира              |
| payment_type     | String  | Тип оплата                             |
| payment_account  | String  | Аккаунт для оплаты                     |
| currency_type    | String  | Тип валюты                             |
| price_per_person | String  | Цена за человека                       |
| maximum_players  | Int     | Максимальное количество игроков        |
| maximum_teams    | Int?    | Максимальное количество команд         |

| Поле          | Тип    | Описание       |
|---------------|--------|----------------|
| court_name    | String | Название корта |
| location_name | String | Локация корта  |
| court_url     | String | URL корта      |

Тело ответа

```json
{
    "tournament_id": 0,
    "host": {
        "first_name": "first_name",
        "last_name": "last_name",
        "id": 2,
        "username": "username"
    },
    "message": "Test for upcoming game",
    "start_time": "2025-10-01 14:30",
    "end_time": "2025-10-01 14:30",
    "gender": "MEN",
    "levels": [
        "PRO"
    ],
    "is_individual": false,
    "price_per_person": "5.00",
    "currency_type": "EUR",
    "payment_type": "REVOLUT",
    "payment_account": "123 456",
    "game_type": "MY",
    "court_location": {
        "longitude": 45.0,
        "latitude": 23.0,
        "court_name": "Академия тенниса",
        "location_name": "Russia, Ekaterinburg"
    },
    "maximum_players": 4,
    "maximum_teams": 4,
    "teams": [
        {
            "team_id": 0,
            "players": [
                {
                    "player_id": 22,
                    "first_name": "TestName",
                    "last_name": "TestLastName",
                    "avatar": null,
                    "level": "LIGHT"
                }
            ]
        }
    ],
    "is_joined": false
}
```

### Отказ на приглашение присоединиться к игре DELETE /games/{game_id}/invites

### Отказ на приглашение присоединиться к турниру DELETE /tournaments/{tournament_id}/invites

### Отмена My game игры DELETE /games/{game_id}

### Отмена My game турнира DELETE /tournaments/{tournament_id}

### Оценка игрока GET /games/{game_id}/rate-players

| Поле    | Тип   | Описание                  |
|---------|-------|---------------------------|
| players | Array | Массив игроков для оценки |

| Поле       | Тип     | Описание               |
|------------|---------|------------------------|
| player_id  | Int     | Идентификатор игрока   |
| first_name | String  | Имя игрока             |
| last_name  | String  | Фамилия игрока         |
| level      | String  | Текущий уровень игрока |
| avatar     | String? | Аватар игрока          |

Тело ответа

```json
{
    "players": [
        {
            "player_id": 0,
            "first_name": "Test",
            "last_name": "Test",
            "avatar": "url",
            "level": "PRO"
        }
    ]
}
```

### Оценка игрока POST /games/{game_id}/rate-players

Типы для оценки: UP, DOWN, CONFIRM

| Поле    | Тип   | Описание                 |
|---------|-------|--------------------------|
| players | Array | Массив оцененных игроков |

| Поле          | Тип    | Описание             |
|---------------|--------|----------------------|
| player_id     | Int    | Идентификатор игрока |
| level_changed | String | Оценка игрока        |

Тело запроса

```json
{
    "players": [
        {
            "player_id": 0,
            "level_changed": "UP"
        }
    ]
}
```

Тела ответа пустое

### Skip оценки POST /games/{game_id}/skip

### Оценка игрока GET /tournaments/{tournament_id}/rate-players

| Поле    | Тип   | Описание                  |
|---------|-------|---------------------------|
| players | Array | Массив игроков для оценки |

| Поле       | Тип     | Описание               |
|------------|---------|------------------------|
| player_id  | Int     | Идентификатор игрока   |
| first_name | String  | Имя игрока             |
| last_name  | String  | Фамилия игрока         |
| level      | String  | Текущий уровень игрока |
| avatar     | String? | Аватар игрока          |

Тело ответа

```json
{
    "players": [
        {
            "player_id": 0,
            "first_name": "Test",
            "last_name": "Test",
            "avatar": "url",
            "level": "PRO"
        }
    ]
}
```

### Оценка игрока POST /tournaments/{tournament_id}/rate-players

Типы для оценки: UP, DOWN, CONFIRM

| Поле    | Тип   | Описание                 |
|---------|-------|--------------------------|
| players | Array | Массив оцененных игроков |

| Поле          | Тип    | Описание             |
|---------------|--------|----------------------|
| player_id     | Int    | Идентификатор игрока |
| level_changed | String | Оценка игрока        |

Тело запроса

```json
{
    "players": [
        {
            "player_id": 0,
            "level_changed": "UP"
        }
    ]
}
```

Тела ответа пустое

### Skip оценки POST /tournaments/{tournament_id}/skip

## Работа с FCM token и уведомлениями

### Отправка FCM token на сервер PUT /notifications/fcm-auth

| Поле     | Тип    | Описание              |
|----------|--------|-----------------------|
| token    | String | Токен                 |
| platform | String | Платформа android/ios |

Тело запроса

```json
{
    "token": "MyFCMToken"
    "platform": "android"
}
```

Тела ответа пустое

### Получение уведомления с сервера (не нужен запрос, формируется на сервере)

| Поле  | Тип     | Описание              |
|-------|---------|-----------------------|
| title | String  | Заголовок уведомления |
| body  | String? | Тело уведомления      |
| data  | Object? | Дополнительные данные |

| Поле    | Тип     | Описание           |
|---------|---------|--------------------|
| screen  | String? | Название экрана    |
| game_id | Int?    | Идентификатор игры |
| date    | String? | Дата мероприятия   |

Возможные типы для экрана (поле screen):
| Тип              | Описание                 |
|------------------|--------------------------|
| invite_game      | Приглашение на игру      |
| invite_tourney   | Приглашение на турнир    |
| removed_game     | Удаление с игры          |
| removed_tourney  | Удаление с турнира       |
| canceled_game    | Отмена игры              |
| canceled_tourney | Отмена турнира           |
| rate_game        | Оценка игроков в игре    |
| rate_tourney     | Оценка игроков в турнире |

Тело ответа

```json
{
    "to": "fcm_token",
    "data": {
        "screen": "invite_game",
        "event_id": 0,
        "date": "28.08.2025"
    },
    "notification": {
        "title": "New invite",
        "body": "Anton Ivanov invited you"
    }
}
```

### Получение списка уведомлений с сервера GET /notifications

| Поле          | Тип   | Описание           |
|---------------|-------|--------------------|
| notifications | Array | Массив уведомлений |

| Поле            | Тип     | Описание                  |
|-----------------|---------|---------------------------|
| title           | String  | Заголовок уведомления     |
| body            | String  | Тело уведомления          |
| screen          | String? | Название экрана           |
| event_id        | Int?    | Идентификатор события     |
| date            | String  | Дата мероприятия          |
| notification_id | Int     | Идентификатор уведомления |

Тело ответа

```json
{   
    "notifications": [
        {
            "screen": "invite_game",
            "notification_id": 1
            "event_id": 0,
            "date": "28.08.2025"
            "title": "New invite",
            "body": "Anton Ivanov invited you"
        }
    ]
}
```

### Помечаем уведомления прочитанными PATCH /notifications

| Поле          | Тип   | Описание           |
|---------------|-------|--------------------|
| notifications | Array | Массив уведомлений |

| Поле            | Тип    | Описание                  |
|-----------------|--------|---------------------------|
| notification_id | String | Идентификатор уведомления |

Тело запроса

```json
{
    "notifications": [
        {
            "notification_id": 1
            "notification_id": 2
        }
    ]
}
```

Тело ответа пустое, смотрим на код ответа

