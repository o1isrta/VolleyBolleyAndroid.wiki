# Что осталось

- Добавить запрос по отправке уведомлений - решаем с Женей через FCM
- Deeplinks 

# API

## Типы для общения бека и фронта

### Типы гендера для пользователя и для игр

| Для пользователя |       | Для игр |      |        |
|------------------|-------|---------|------|--------|
| MEN              | WOMEN | MIX     | MALE | FEMALE |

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

Для всех запросов
Header

```http
APP_TOKEN: TEST_TOKEN
```

Для всех запросов кроме авторизации и справочника дополнительный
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

### Получение валют GET /currency

| currency_type | currency_name |
|---------------|---------------|
| EUR           | €             |
| THB           | ฿             |

| Поле          | Тип    | Описание                 |
|---------------|--------|--------------------------|
| currency_type | String | Тип валюты               |
| currency_name | String | Значение (символ) валюты |

Тело ответа

```json
{
    "currency_type": "THB",
    "currency_name": "฿"
}
```

### Получение FAQ GET /faq

| Поле | Тип    | Описание                   |
|------|--------|----------------------------|
| faq  | String | Markdown текст со всем FAQ |

````json
{
    "faq": "markdown text"
}
````

## Авторизация

### Авторизация через Google POST /auth/google/login/

| Поле     | Тип    | Описание                                              |
|----------|--------|-------------------------------------------------------|
| id_token | String | Токен переданный сервисом с информации о пользователе |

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
| player       | Object | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| player_id     | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender        | String? | Гендер                                                                                                       |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level         | String? | Уровень игрока                                                                                               |
| country       | String? | Страна                                                                                                       |
| city          | String? | Город                                                                                                        |

Тело ответа

```json
{
    "access_token": "asdaskldmacmz",
    "refresh_token": "sadjaskdand",
    "is_registered": true,
    "player": {
        "player_id": 0,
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

### Регистрация игрока - отправка данных на бэк для завершения регистрации POST /players/register

| Поле          | Тип     | Описание                                 |
|---------------|---------|------------------------------------------|
| avatar        | String? | Аватар пользователя в виде base64-строки |
| first_name    | String  | Имя пользователя                         |
| last_name     | String  | Фамилия пользователя                     |
| gender        | String  | Гендер                                   |
| date_of_birth | String  | Дата рождения                            |
| level         | String  | Уровень пользователя                     |
| country_id    | Int     | Идентификатор страны                     |
| city_id       | Int     | Идентификатор города                     |

Тело запроса

```json
{
    "avatar": "base_64_img",
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "country_id": 1,
    "city_id": 1
}
```

| Поле         | Тип    | Описание                            |
|--------------|--------|-------------------------------------|
| accessToken  | String | Access-токен для авторизации        |
| refreshToken | String | Refresh-токен для обновления сессии |
| player       | Object | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| player_id       | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender        | String? | Гендер                                                                                                       |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level         | String? | Уровень                                                                                                      |
| country       | String? | Страна                                                                                                       |
| city          | String? | Город                                                                                                        |

Тело ответа

```json
{
    "player": {
        "player_id": 0,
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

### Обновление данных собственного профиля игроком PATCH /players/me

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
Все поля опциональны, т.е. можно передать лишь некоторые из них.

```json
{
    "player": {
        "avatar": "url",
        "first_name": "Adam",
        "last_name": "Test",
        "gender": "MALE",
        "date_of_birth": "1970-02-20",
        "level": "LIGHT",
        "country_id": 0,
        "city_id": 0
    }
}
```

### Удаление пользователя DELETE /players/me

Без тела запроса

### Редактирование аватара PUT /players/me/avatar

| Поле   | Тип    | Описание                              |
|--------|--------|---------------------------------------|
| avatar | String | Авата игрока в виде base64-строки или |
|        |        | url-строки                            |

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

## Профиль

### Получение собственного профиля  GET /players/me

| Поле            | Тип     | Описание                      |
|-----------------|---------|-------------------------------|
| first_name      | String  | Имя пользователя              |
| last_name       | String  | Фамилия пользователя          |
| gender          | String  | Пол пользователя              |
| payment_type    | String  | Тип оплаты                    |
| payment_account | String  | Значение оплаты или реквизиты |
| date_of_birth   | String  | Дата рождения пользователя    |
| level           | String  | Уровень пользователя          |
| country         | String  | Страна                        |
| city            | String  | Город                         |
| avatar_url      | String? | URL изображения пользователя  |

Тело ответа

```json
{
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "country": "Cyprus",
    "city": "Paphos",
    "avatar": "url"
}
```

## Просмотр и редактирование платежных данных игрока

### Получение платежных данных GET /players/me/payments

| Поле            | Тип     | Описание                     |
|-----------------|---------|------------------------------|
| payment_type    | String  | Тип способа оплаты           |
| payment_account | String  | Значение способа опалаты     |
| is_preferred    | Boolean | Предпочитаемый способ оплаты |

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

### Обновление платежных данных PUT /players/me/payments

| Поле            | Тип     | Описание                               |
|-----------------|---------|----------------------------------------|
| payment_id      | Int     | идентификатор способа оплаты           |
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

## Игроки

### Получение всех пользователей GET /players

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level       | String  | Уровень                                       |

Тело ответа

```json
[
    {
        "player_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "is_favorite": false,
        "level": "LIGHT"
    }
]
```

### Поиск пользователя по имени и  фамилии Get /players/?search=name

**В начале списка должны идти избранные пользователи**

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level       | String  | Уровень                                       |

Тело ответа

```json
[
    {
        "player_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "is_favorite": false,
        "level": "PRO"
    }
]

```

### Добавить в избранное POST /players/{player_id}/favorite

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level       | String  | Уровень                                       |

Тело ответа

```json
{
    "player_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": true,
    "level": "PRO"
}
```

### Удалить из избранного DELETE /player/{player_id}/favorite

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level       | String  | Уровень                                       |

Тело ответа

````json
{
    "player_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": true,
    "level": "PRO"
}
````

### Получение информации об игроке Get /players/{player_id}

| Поле            | Тип     | Описание                                                      |
|-----------------|---------|---------------------------------------------------------------|
| Player          | Object  | Сущность пользователя                                         |
| player_id       | Int     | Уникальный идентификатор пользователя                         |
| first_name      | String  | Имя пользователя                                              |
| last_name       | String  | Фамилия пользователя                                          |
| avatar_url      | String? | URL аватарки пользователя (может быть null, если не задана)   |
| is_favorite     | Boolean | Признак, добавлен ли пользователь в избранное                 |
| level           | String  | Уровень                                                       |
| latest_activity | Array   | Массив последних активностей пользователя (может быть пустым) |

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
        "avatar_url": "url",
        "is_favorite": false,
        "level": "PRO",
        "latest_activity": [
            {
                "event_timestamp": "2025-07-12T14:23:45Z",
                "location": {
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
| MY        | UPCOMING | ARCHIVE | INVITES |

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
    "location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "court_name": "Karon",
        "location_name": "Russia, Moscow"
    }
}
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
| level            | String  | Уровень                                           |
| is_private       | Boolean | Приватная ли игра (`"true"` / `"false"`)          |
| maximum_players  | Int     | Максимальное количество участников                |
| price_per_person | String  | Стоимость участия с человека (в указанной валюте) |
| currency_type    | String  | Тип валюты                                        |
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
        {
            "player_id": 1
        },
        {
            "player_id": 2
        }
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
| currency_type    | String     | Тип валюты                                                 |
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
    "player_id": [
        {
            "player_id": 1
        },
        {
            "player_id": 2
        }
    ]
}
```

### Отправка приглашений к уже созданной игре POST /games/{game_id}/invite-players

| Поле      | Тип            | Описание                    |
|-----------|----------------|-----------------------------|
| players   | Array\<Object> | Список приглашённых игроков |
| player_id | Int            | Идентификатор пользователя  |

Тело запроса

````json
{
    "players": [
        {
            "player_id": 0
        }
    ]
}
````

### Создание турнира POST /tournaments

| Поле             | Тип          | Описание                           |
|------------------|--------------|------------------------------------|
| court_id         | Int          | Идентификатор корта                |
| message          | String       | Сообщение или описание турнира     |
| start_time       | String       | Время начала                       |
| end_time         | String       | Время окончания                    |
| is_individual    | Int          | Тип турнира                        |
| require_gender   | String       | Требуемый гендер участников        |
| require_levels   | Array        | Массив требуемых уровней           |
| maximum_players  | Int          | Максимальное количество участников |
| maximum_teams    | Int?         | Максимальное количество команд     |
| price_per_person | String       | Стоимость участия с человека       |
| currency_type    | String       | Тип валюты                         |
| payment_type     | String       | Тип способа оплаты                 |
| payment_account  | String       | Реквизиты для оплаты               |
| teams            | Array\<Team> | Список команд                      |

Тело запроса

```json
{
    "court_id": 0,
    "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "is_individual": true,
    "require_gender": "MEN",
    "require_levels": [
        "PRO"
    ],
    "maximum_players": 5,
    "maximum_teams": 0,
    "price_per_person": "5",
    "currency_type": "THB",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "teams": [
        {
            "players": [
                {
                    "player_id": 0
                }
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
| require_gender   | String       | Требуемый гендер участников        |
| require_levels   | Array        | Массив требуемых уровней           |
| maximum_players  | Int          | Максимальное количество участников |
| maximum_teams    | Int?         | Максимальное количество команд     |
| price_per_person | String       | Стоимость участия с человека       |
| currency_type    | String       | Тип валюты                         |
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
    "require_gender": "MEN",
    "require_levels": [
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
                {
                    "player_id": 0
                }
            ]
        }
    ]
}
```

### Получение homescreen GET /games/preview

| Поле          | Тип    | Описание                                |
|---------------|--------|-----------------------------------------|
| upcoming_game | Object | Информация о ближайшей игре             |
| game_id       | Int    | Уникальный идентификатор ближайшей игры |
| start_time    | String | Время начала игры                       |
| invites       | Int    | Количество приглашений в игры           |

Тело ответа

```json
{
    "upcoming_game": {
        "game_id": 0,
        "start_time": "14:30 10.03.2025"
    },
    "invites": 2
}
```

### Получение детальной информации об игре GET /games/{game_id}

| Поле             | Тип            | Описание                                 |
|------------------|----------------|------------------------------------------|
| game_id          | Int            | Уникальный идентификатор игры            |
| game_type        | String         | Тип игры                                 |
| host             | Object         | Информация о хозяине (организаторе) игры |
| message          | String         | Сообщение / описание игры                |
| location         | Object         | Местоположение игры                      |
| start_time       | String         | Время начала                             |
| end_time         | String         | Время окончания                          |
| levels           | Array          | Массив уровней                           |
| level            | String         | Уровень игры                             |
| gender           | String         | Гендер                                   |
| price_per_person | String         | Цена за одного участника                 |
| currency_type    | String         | Валюта                                   |
| payment_type     | String         | Способ оплаты                            |
| payment_account  | String         | Платёжные реквизиты                      |
| maximum_players  | Int            | Максимальное количество игроков          |
| players          | Array\<Player> | Список игроков                           |

| Поле       | Тип    | Описание                  |
|------------|--------|---------------------------|
| id         | Int    | ID пользователя (хозяина) |
| first_name | String | Имя хозяина               |
| last_name  | String | Фамилия хозяина           |
| avatar_url | String | URL аватара хозяина       |
| level_id   | Int    | Уровень хозяина           |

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
    "game_id": 0,
    "game_type": "MY GAMES",
    "host": {
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level_type": "PRO"
    },
    "message": "Hey there!",
    "location": {
        "court_name": "Karon",
        "location_name": "Russia, Moscow",
        "court_url": "asdfgh"
    },
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "levels": [
        "PRO",
        "LIGHT"
    ],
    "gender": "MEN",
    "price_per_person": "5",
    "currency_type": "EUR",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "maximum_players": 4,
    "players": [
        {
            "player_id": 0,
            "first_name": "Test",
            "last_name": "Test",
            "level": "PRO"
        }
    ]
}
```

### Получение детальной информации о турнире GET /tournaments/{tournament_id}

**Уточнить по экрану просмотра турнира**

Тело ответа

```json
{
    "tournament_id": 0,
    "is_individual": true,
    "tournament_type": "INVITES",
    "host": {
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
    },
    "message": "Hey there!",
    "location": {
        "court_name": "Karon",
        "location_name": "Russia, Moscow",
        "court_url": "asdfgh"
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
            "player_id": [
                {
                    "player_id": 0,
                    "first_name": "Test",
                    "last_name": "Test",
                    "level": "PRO"
                }
            ]
        }
    ]
}
```

### Получение предстоящих игр, созданных пользователем GET /games/my-games

| Поле        | Тип   | Описание                                                 |
|-------------|-------|----------------------------------------------------------|
| games       | Array | Массив предстоящих игр, которые пользователь создал      |
| tournaments | Array | Массив предстоящих турниров, которые пользователь создал |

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
| avatar_url | String | URL аватара хоста   |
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
| avatar_url | String | URL аватара хоста   |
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
            },
            "message": "Hey there!",
            "start_time": "2025-07-01 14:30",
            "end_time": "2025-07-01 14:30"
        }
    ]
}
```

### Получение игр, на которые пригласили игрока, GET /games/invites

| Поле        | Тип   | Описание                                             |
|-------------|-------|------------------------------------------------------|
| games       | Array | Массив игр, в которые пользователя пригласисили      |
| tournaments | Array | Массив турниров, в которые пользователя пригласисили |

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
| player_id    | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar_url | String | URL аватара хоста   |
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
| player_id    | Int    | Идентификатор хоста |
| first_name | String | Имя хоста           |
| last_name  | String | Фамилия хоста       |
| avatar_url | String | URL аватара хоста   |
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
                "avatar_url": "url",
                "level": "PRO"
            },
            "location": {
                "court_name": "Karon",
                "location_name": "Russia, Moscow",
                "court_url": "asdfgh"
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
    "game_id": 0,
    "is_joined": true,
    "is_private": false,
    "location": {
        "court_name": "Karon",
        "location_name": "Russia, Moscow",
        "court_url": "asdfgh"
    },
    "start_time": "2025-07-01 14:30",
    "end_time": "2025-07-01 14:30",
    "levels": [
        "PRO"
    ],
    "gender": "MEN",
    "payment_type": "REVOLUT",
    "payment_account": "1234?",
    "currency_type": "EUR",
    "price_per_person": "5",
    "maximum_players": 4
}
```

### Присоединение к турниру POST /tournaments/{tournament_id}/join-tournament

| Поле          | Тип     | Описание                                          |
|---------------|---------|---------------------------------------------------|
| is_individual | Boolean | Индивидуальный или командный турнир               |
| team_id       | Int?    | Если командный, то передать идентификатор команды |

Тело запроса

```json
{
    "is_individual": true,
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
    "is_joined": true,
    "is_individual": true,
    "location": {
        "court_name": "Karon",
        "location_name": "Russia, Moscow",
        "court_url": "asdfgh"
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
    "maximum_teams": 4
}
```

### Оценка игрока GET /games/{game_id}/rate-players

| Поле    | Тип   | Описание                  |
|---------|-------|---------------------------|
| players | Array | Массив игроков для оценки |

| Поле       | Тип    | Описание               |
|------------|--------|------------------------|
| player_id  | Int    | Идентификатор игрока   |
| first_name | String | Имя игрока             |
| last_name  | String | Фамилия игрока         |
| level      | String | Текущий уровень игрока |

Тело ответа

```json
{
    "players": [
        {
            "player_id": 0,
            "first_name": "Test",
            "last_name": "Test",
            "avatar_url": "url",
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

### Получение инфы есть ли сыгранная игра на оценку GET /games/games-to-rate

| Поле  | Тип   | Описание              |
|-------|-------|-----------------------|
| games | Array | Массив игр для оценки |

| Поле    | Тип | Описание           |
|---------|-----|--------------------|
| game_id | Int | Идентификатор игры |

```json
{
    "games": [
        {
            "game_id": 0
        }
    ]
}
```

### Skip оценки POST /games/{game_id}/skip
