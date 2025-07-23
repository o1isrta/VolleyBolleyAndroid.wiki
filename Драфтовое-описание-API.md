# Что осталось

- Добавить запрос по отправке уведомлений - возможно по deeplinks

Исправить
- user поменять на player?
- нейминг ручек для авторизации и регистрации

# API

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

### Типы гендера дл игрока и для игр

| Для игрока       |       | Для игр |      |        |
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

### Получение справочника стран с городами GET /countries/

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

| Поле          | Тип    | Описание                 |
|---------------|--------|--------------------------|
| currency_type | String | Тип валюты               |
| currency_name | String | Значение (символ) валюты |

Тело ответа

```json
{
  "currencies": [
    {
      "currency_id": 0,
      "currency_type": "THB",
      "currency_name": "฿",
      "country":
        {
          "country_id": 0,
        } 
    },
  ]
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

| Поле          | Тип     | Описание                                                    |
|---------------|---------|-------------------------------------------------------------|
| access_token  | str     | Токен для входа в приложение                                |
| refresh_token | str     | Токен для обновления access_token                           |
| user_id       | Int     | Идентификатор пользователя                                  |
| has_player    | Boolean | Признак, показывающий был ли до этого зарегистрирован игрок.|
| first_name    | String  | Имя пользователя                                            |
| last_name     | String  | Фамилия пользователя                                        |


Тело ответа

```json
{
  "access_token": "asdaskldmacmz",
  "refresh_token": "sadjaskdand",
  "user": {
    "user_id": 0,
    "first_name": "Adam",
    "last_name": "Test",
    "has_player": false
  }
}
```
Если has_player == true, то открываем стартовую страницу приложения  
для аутентифицированного игрока.  
Если has_player == false, то переадресуем на страницу регистрации.  


### Регистрация игрока - получение данных для заполнения формы GET /players/register

Заголовок запроса
```http
Authorization: Bearer access_token
```

Тело ответа

````json
{
  "user": {
    "user_id": 0,
    "first_name": "Adam",
    "last_name": "Test"
  }
}
````

Далее на фронте предзаполняются поля регистрации игрока  
(используются first_name, last_name и, например, первая в списке страна и первый ее город.  
В другие поля подставляются данные по умолчанию)  
Пользователь может скорректировать все значения.  


### Регистрация игрока - отправка данных на бэк для завершения регистрации POST /players/register


| Поле          | Тип     | Описание                                              |
|---------------|---------|-------------------------------------------------------|
| first_name    | String  | Имя игрока                                            |
| last_name     | String  | Фамилия игрока                                        |
| gender        | String  | Гендер                                                |
| date_of_birth | String  | Дата рождения игрока ФОРМАТ json, как в примере       |
| level         | String  | Уровень игрока                                        |
| country_id    | Int     | Идентификатор страны                                  |
| city_id       | Int     | Идентификатор города                                  |

Тело запроса

```json
{
  "player": {
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "player_location": {
      "country_id": 0,
      "cities": {
        "city_id": 0 
      }
    }
  }
}
```
Тело ответа

```json
{
  "player": {
    "player_id": 0,
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "player_location": {
      "country_id": 0,
      "cities": {
        "city_id": 0 
      }
    },
    "avatar": "url",
  }
}
```

## Профиль

### Получение собственного профиля игроком GET /players/me

| Поле            | Тип     | Описание                      |
|-----------------|---------|-------------------------------|
| first_name      | String  | Имя игрока                    |
| last_name       | String  | Фамилия игрока                |
| gender          | String  | Пол игрока                    |
| payment_type    | String  | Тип оплаты                    |
| payment_account | String  | Значение оплаты или реквизиты |
| date_of_birth   | String  | Дата рождения игрока          |
| level           | String  | Уровень игрока                |
| country         | String  | Страна                        |
| city            | String  | Город                         |
| avatar_url      | String  | URL изображения игрока        |


Тело ответа

```json
{
  "player": {
    "player_id": 0,
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "player_location": {
      "country_id": 0,
      "cities": {
        "city_id": 0 
      }
    },
    "avatar": "url",
  }
}
```

### Обновление данных собственного профиля игроком PATCH /players/me

| Поле          | Тип    | Описание                                 |
|---------------|--------|------------------------------------------|
| first_name    | String | Имя игрока                               |
| last_name     | String | Фамилия игрока                           |
| gender        | String | Гендер                                   |
| date_of_birth | String | Дата рождения                            |
| level         | String | Уровень игрока                           |
| country_id    | Int    | Идентификатор страны                     |
| city_id       | Int    | Идентификатор города                     |


Тело запроса
Все поля опциональны, т.е. можно передать лишь некоторые из них.

```json
{
  "player": {
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "player_location": {
      "country_id": 0,
      "cities": {
        "city_id": 0 
      }
    }
  }
}
```

Тело ответа

```json
{
  "player": {
    "player_id": 0,
    "first_name": "Adam",
    "last_name": "Test",
    "gender": "MALE",
    "date_of_birth": "1970-02-20",
    "level": "LIGHT",
    "player_location": {
      "country_id": 0,
      "cities": {
        "city_id": 0 
      }
    },
    "avatar": "url",
  }
}
```

### Удаление игрока DELETE /players/me

Без тела запроса

## Редактирование и удаление аватара

### Редактирование аватара PUT /players/me/avatar

| Поле          | Тип    | Описание                                |
|---------------|--------|-----------------------------------------|
| avatar        | String | Авата игрока в виде base64-строки или   |
|               |        | url-строки                              |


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


## Просмотр и редактирование платежных данных игрока

### Получение платежных данных GET /players/me/payments

| Поле            | Тип    | Описание                               |
|-----------------|--------|----------------------------------------|
| payment_id      | Int    | идентификатор способа оплаты           |
| payment_type    | String | Тип способа оплаты                     |
| payment_account | String | Номер счета или id в платежной системе |
| is_preferred    | Boolean| Предпочитаемый способ оплаты           |

Тело запроса

```json 
{
  "payments": [
    {
      "payment_id": 0,
      "payment_type": "REVOLUT",
      "payment_account": "1234?",
      "is_preferred": false
    }
  ]
}
```

### Обновление платежных данных PUT /players/me/payments

| Поле            | Тип    | Описание                               |
|-----------------|--------|----------------------------------------|
| payment_id      | Int    | идентификатор способа оплаты           |
| payment_type    | String | Тип способа оплаты                     |
| payment_account | String | Номер счета или id в платежной системе |
| is_preferred    | Boolean| Предпочитаемый способ оплаты           |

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
      "payment_id": 0,
      "payment_type": "REVOLUT",
      "payment_account": "1234?",
      "is_preferred": false
    }
  ]
}
```

## Игроки

### Получение всех игроков GET /players

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор игрока                          |
| first_name  | String  | Имя игрока                                    |
| last_name   | String  | Фамилия игрока                                |
| avatar      | String  | Url аватар игрока                             |
| is_favorite | Boolean | Признак находится ли игрок в избранном        |
| level       | String  | Уровень                                       |

Тело ответа

```json
{
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "avatar": "url",
      "is_favorite": false,
      "level": "LIGHT"
    },
  ]
}
```

### Поиск игрока по Имени и Фамилии Get /players/?search=name 

**В начале списка должны идти избранные игроки**

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор игрок                           |
| first_name  | String  | Имя игрока                                    |
| last_name   | String  | Фамилия игрока                                |
| avatar_url  | String  | Url аватар игрока                             |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level       | String  | Уровень                                       |

Тело ответа

```json
{
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "avatar": "url",
      "is_favorite": false,
      "level": "LIGHT"
    },
  ]
}
```

### Добавить в избранное POST /players/{player_id}/favorite

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| player_id   | Int     | Идентификатор игрока                          |
| first_name  | String  | Имя игрока                                    |
| last_name   | String  | Фамилия игрока                                |
| avatar_url  | String  | Url аватар игрока                             |
| is_favorite | Boolean | Признак находится ли игрок в избранном        |
| level       | String  | Уровень                                       |

Тело запроса пустое

Тело ответа

```json
{
  "player": {
    "player_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": true,
    "level": "PRO"
  }
}
```

### Удалить из избранного DELETE /players/{player_id}/favorite

| Поле        | Тип     | Описание                               |
|-------------|---------|----------------------------------------|
| player_id   | Int     | Идентификатор игрока                   |
| first_name  | String  | Имя игрока                             |
| last_name   | String  | Фамилия игрока                         |
| avatar_url  | String  | Url аватар игрока                      |
| is_favorite | Boolean | Признак находится ли игрок в избранном |
| level       | String  | Уровень                                |

Тело запроса пустое

Тело ответа

```json
{
  "player": {
    "player_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": true,
    "level": "PRO"
  }
}
```

### Получение информации об игроке Get /players/{player_id}

| Поле            | Тип     | Описание                                                      |
|-----------------|---------|---------------------------------------------------------------|
| player          | Object  | Сущность игрока                                               |
| player_id       | Int     | Уникальный идентификатор игрока                               |
| first_name      | String  | Имя игрока                                                    |
| last_name       | String  | Фамилия игрока                                                |
| avatar          | String  | URL аватарка игрока (может быть null, если не задана)         |
| is_favorite     | Boolean | Признак, добавлен ли пользователь в избранное                 |
| level           | String  | Уровень                                                       |
| latest_activity | Array   | Массив последних активностей игрока (может быть пустым)       |

| Поле            | Тип      | Описание                                                      |
|-----------------|----------|---------------------------------------------------------------|
| event_timestamp | String   | Дата и время события                                          |
| court           | Object   | Корт с описанием места проведения активности                  |

| Поле           | Тип    | Описание                                             |
|----------------|--------|------------------------------------------------------|
| coordinates    | Object | Объект с координатами                                |
| longitude      | Float  | Долгота в десятичном формате                         |
| latitude       | Float  | Широта в десятичном формате                          |
| court_name     | String | Название корта или места, где происходила активность |
| court_location | String | Полное название локации (например, город, страна)    |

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
  },
  "latest_activities": [
    {
      "event_timestamp": "2025-07-12T14:23:45Z",
      "court": {
        "court_id": 0,
        "coordinates": {
          "coordinate_id": 0,
          "longitude": 0.1,
          "latitude": 0.1,
        },
        "court_name": "Karon",
        "court_location": "66 Kata Rd, Karon, Mueang"
      }
    }
  ]
}
```

## Игры

### Типы игр во вкладке My games

| game_type |          |         |         |
|-----------|----------|---------|---------|
| MY        | UPCOMING | ARCHIVE | INVITES |

### Получение списка кортов для создания игры GET /courts/?search_query=court_name

TODO: Требуется уточнить порядок формирования URL для поиска и фильтрации,  
исходя из локации пользователя и его текущих координат

Тело ответа

| Поле              | Тип             | Описание                                                   |
|-------------------|-----------------|------------------------------------------------------------|
| court_id          | Int             | Уникальный идентификатор корта                             |
| price_description | String?         | Описание стоимости аренды (может содержать переносы строк) |
| description       | String?         | Описание корта                                             |
| contacts          | Array<Contact>? | Список контактной информации                               |
| photo             | String?         | URL фотографии корта                                       |
| tags              | Array<Tag>?     | Список тегов, описывающих корт                             |
| coordinates       | Location        | Объект с координатами и описанием места                    |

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
  "courts": [
    {
      "court_id": 0,
      "price_description": "20$/60min\n25$/120min",
      "description": "some",
      "contacts": [
        { 
          "contact_id": 0,
          "contact_type": "PHONE",
          "contact": "+799999999999"
        }
      ],
      "photo": "url",
      "tags": [
        {
          "tag_id": 0,
          "tag_name": "4 courts",
        },
      ],
      "coordinates": {
        "longitude": 0.1,
        "latitude": 0.1,
      },
      "court_name": "Karon",
      "court_location": "66 Kata Rd, Karon, Mueang"
    }
  ]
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


*При запросе нужно подгрузить данные о предпочтительном виде оплаты игрока и о валюте в стране, где находится корт*
*Если у игрока это кеш, то нужно дать ему возможность добавить другой способ оплаты*
*В результате в форму нужно подставить currency_type, payment_type, payment_account для показа на странице*
*А также currency_id и payment_id в скрытые поля для отправки на бэк*
*На бэке создатель игры добавляется также в список игроков с пометкой is_host=true*
Тело запроса

```json
{
  "game": {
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
    "currency": {
      "currency_id": 0,
    },
    "payment": {
      "payment_id": 0
    },
    "players": [
      {
        "player_id": 1,
      },
      {
        "player_id": 2,
      },
    ]
  }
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
  "game": {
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
    "currency": {
      "currency_id": 0,
      "currency_type": "THB"
    },
    "payment": {
      "payment_id": 0,
      "payment_type": "REVOLUT",
      "payment_account": "1234?"
    },
    "players": [
      {
        "player_id": 1,
        "first_name": "Name",
        "last_name": "Surname",
        "level": "PRO",
        "is_host": true
      },
      {
        "player_id": 2,
        "first_name": "Name2",
        "last_name": "Surname2",
        "level": "PRO",
        "is_host": false
      },
    ]
  }
}
```

### Отправка приглашений к уже созданной игре POST /games/{game_id}/invite-players

| Поле    | Тип            | Описание                    |
|---------|----------------|-----------------------------|
| players | Array\<Object> | Список приглашённых игроков |
| player_id | Int            |  игрока  |

Тело запроса

```json
{
  "players": [
    {
      "player_id": 0
    }
  ]
}
```

Тело ответа

```json
{
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "level": "PRO",
      "is_favorite": true,
      "is_invited": false,
    }
  ]
}
```
# Остановился здесь 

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
| maximum_teams    | Int          | Максимальное количество команд     |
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
      "player_id": [
        0,
        1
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
| maximum_teams    | Int          | Максимальное количество команд     |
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
      "player_id": [
        0,
        1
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
| id         | Int    | I игрока (хозяина) |
| first_name | String | Имя хозяина               |
| last_name  | String | Фамилия хозяина           |
| avatar_url | String | URL аватара хозяина       |
| level_id   | Int    | Уровень хозяина           |

| Поле       | Тип    | Описание                |
|------------|--------|-------------------------|
| court_name | String | Название корта          |
| name       | String | Локация (страна, город) |
| court_url  | String | Ссылка на корт          |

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
    "name": "Russia, Moscow",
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
    "name": "Russia, Moscow",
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

| Поле        | Тип                | Описание        |
|-------------|--------------------|-----------------|
| games       | Array\<Game>       | Массив игр      |
| tournaments | Array\<Tournament> | Массив турниров |

| Поле       | Тип    | Описание                      |
|------------|--------|-------------------------------|
| game_id    | Int    | Уникальный идентификатор игры |
| host       | Object | Хозяин игры                   |
| location   | Object | Местоположение игры/турнира   |
| message    | String | Описание / сообщение          |
| start_time | String | Время начала                  |
| end_time   | String | Время окончания               |

| Поле          | Тип    | Описание                         |
|---------------|--------|----------------------------------|
| tournament_id | Int    | Уникальный идентификатор турнира |
| host          | Object | Хозяин игры                      |
| location      | Object | Местоположение игры/турнира      |
| message       | String | Описание / сообщение             |
| start_time    | String | Время начала                     |
| end_time      | String | Время окончания                  |

| Поле       | Тип    | Описание                   |
|------------|--------|----------------------------|
| user_id    | Int    |  игрока |
| first_name | String | я игрока           |
| last_name  | String | Фамилия игрока       |
| avatar_url | String | URL аватара                |
| level      | String | ь игрока       |

| Поле       | Тип    | Описание                             |
|------------|--------|--------------------------------------|
| court_name | String | Название корта                       |
| name       | String | Локация (например, "Россия, Москва") |
| court_url  | String | Ссылка на корт                       |

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
        "court_url": "asdfgh"
      },
      "message": "Hey there!",
      "start_time": "2025-07-01 14:30",
      "end_time": "2025-07-01 14:30"
    }
  ]
}
```

# Вопросы

Вопросы:

Доработки:
Ресерч по deeplinks - генерация **рекомендательно желательно** должна происходить на беке

### Получение всех прошедших игр GET /games/archive

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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
        "user_id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "PRO"
      },
      "location": {
        "court_name": "Karon",
        "name": "Russia, Moscow",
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

Тело ответа

```json
{
  "is_joined": true,
  "location": {
    "court_name": "Karon",
    "name": "Russia, Moscow",
    "court_url": "asdfgh"
  },
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "level": "PRO",
  "gender": "MEN",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "currency_type": "EUR",
  "price_per_person": "5",
  "maximum_players": 4,
  "is_private": false
}
```

### Присоединение к турниру POST /tournaments/{tournament_id}/join-tournament

Тело запроса

```json
{
  "is_individual": true,
  "team_id": 0
}
```

Тело ответа

```json
{
  "tournament_id": 0,
  "is_joined": true,
  "location": {
    "court_name": "Karon",
    "name": "Russia, Moscow",
    "court_url": "asdfgh"
  },
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "level": "PRO",
  "gender": "MEN",
  "price_per_person": "5",
  "currency_type": "EUR",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "maximum_players": 4,
  "maximum_teams": 4,
  "is_private": false
}
```

### Оценка игрока GET /games/{game_id}/rate-players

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

UP, DOWN, CONFIRM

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
