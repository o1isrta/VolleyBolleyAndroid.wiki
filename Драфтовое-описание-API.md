# Что осталось

- оценка игрока
- определиться с контактами
- Написать варианты для type для игр, валют, способов оплаты
- дизайнеры дорисовали детальную информацию о турнире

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

### Получение справочника gender и level GET /genders-and-levels

| gender_type | gender_name |
|-------------|-------------|
| MIX         | Mix         |
| MALE        | Men         |
| FEMALE      | Women       |

| level_type | level_name |
|------------|------------|
| LIGHT      | Light      |
| MEDIUM     | Medium     |
| HARD       | Hard       |
| PRO        | Pro        |

| Поле        | Тип    | Описание                        |
|-------------|--------|---------------------------------|
| genders     | Array  | Список возможных гендеров       |
| gender_type | String | Тип гендера                     |
| gender_name | String | Название гендера                |
| levels      | Array  | Список возможных уровней игрока |
| level_type  | String | Тип уровня                      |
| level_name  | String | Название уровня                 |

Тело ответа

````json
{
  "genders": [
    {
      "gender_type": "MEN",
      "gender_name": "Men"
    }
  ],
  "levels": [
    {
      "level_type": "LIGHT",
      "level_name": "light"
    }
  ]
}
````

### Получение валют GET /currency

Договориться с беком поменять тут на стринг и как? Предложение просто EUR и THB

| currency_type | currency_name |
|---------------|---------------|
| EUR           | €             |
| EUR           | ฿             |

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

### Получение способов оплаты GET /payment-types

| payment_type | payment_name |
|--------------|--------------|
| CASH         | Cash         |
| REVOLUT      | Revolut      |
| THAIBANK     | ThaiBank     |

| Поле         | Тип    | Описание           |
|--------------|--------|--------------------|
| payment_type | String | Тип способа оплаты |
| payment_name | String | Имя способа оплаты |

Тело ответа

```json
{
  "payment_type": "CASH",
  "payment_name": "Cash"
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

### Создание аккаунта или вход в аккаунт POST /users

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
| user         | Object | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| user_id       | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender_type   | String? | Тип гендера из справочника                                                                                   |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level_type    | String? | Тип уровня из справочника                                                                                    |
| country_id    | Int?    | Идентификатор страны из справочника                                                                          |
| city_id       | Int?    | Идентификатор города из справочника                                                                          |

Тело ответа

```json
{
  "access_token": "asdaskldmacmz",
  "refresh_token": "sadjaskdand",
  "user": {
    "user_id": 0,
    "is_registered": false,
    "avatar": "url",
    "first_name": "Adam",
    "last_name": "Test",
    "gender_type": "MALE",
    "date_of_birth": "1970-02-20",
    "level_type": "LIGHT",
    "country_id": 1,
    "city_id": 1
  }
}
```

### Регистрация или обновление данных о пользователе PATCH /users/me

| Поле          | Тип    | Описание                                 |
|---------------|--------|------------------------------------------|
| avatar        | String | Аватар пользователя в виде base64-строки |
| first_name    | String | Имя пользователя                         |
| last_name     | String | Фамилия пользователя                     |
| gender_type   | String | Тип гендера                              |
| date_of_birth | String | Дата рождения                            |
| level_type    | String | Тип уровня пользователя                  |
| country_id    | Int    | Идентификатор страны                     |
| city_id       | Int    | Идентификатор города                     |

Тело запроса

```json
{
  "avatar": "base_64_img",
  "first_name": "Adam",
  "last_name": "Test",
  "gender_type": "MALE",
  "date_of_birth": "1970-02-20",
  "level_type": "LIGHT",
  "country_id": 1,
  "city_id": 1
}
```

| Поле         | Тип    | Описание                            |
|--------------|--------|-------------------------------------|
| accessToken  | String | Access-токен для авторизации        |
| refreshToken | String | Refresh-токен для обновления сессии |
| user         | Object | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| user_id       | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender_type   | String? | Тип гендера из справочника                                                                                   |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level_type    | String? | Тип уровня из справочника                                                                                    |
| country_id    | Int?    | Идентификатор страны из справочника                                                                          |
| city_id       | Int?    | Идентификатор города из справочника                                                                          |

Тело ответа

```json
{
  "access_token": "asdaskldmacmz",
  "refresh_token": "sadjaskdand",
  "user": {
    "user_id": 0,
    "is_registered": true,
    "avatar": "url",
    "first_name": "Adam",
    "last_name": "Test",
    "gender_type": "MALE",
    "date_of_birth": "1970-02-20",
    "level_type": "LIGHT",
    "country_id": 1,
    "city_id": 1
  }
}
```

### Удаление пользователя DELETE /users/me

## Профиль

### Получение пользователя по id GET /users/me

| Поле            | Тип     | Описание                      |
|-----------------|---------|-------------------------------|
| first_name      | String  | Имя пользователя              |
| last_name       | String  | Фамилия пользователя          |
| gender_type     | String  | Тип пола пользователя         |
| payment_id      | Int     | Тип оплаты                    |
| payment_account | String  | Значение оплаты или реквизиты |
| date_of_birth   | String  | Дата рождения пользователя    |
| level_type      | String  | Тип уровня пользователя       |
| country_id      | Int     | Идентификатор страны          |
| city_id         | Int     | Идентификатор города          |
| avatar_url      | String? | URL изображения пользователя  |

Тело ответа

```json
{
  "first_name": "Adam",
  "last_name": "Test",
  "gender_type": "MALE",
  "payment_id": 0,
  "payment_account": "1234?",
  "date_of_birth": "1970-02-20",
  "level_type": "LIGHT",
  "country_id": 1,
  "city_id": 1,
  "avatar_url": "url"
}
```

### Обновление платежных данных PUT /user/payments-method

| Поле            | Тип    | Описание                 |
|-----------------|--------|--------------------------|
| payment_type    | String | Тип способа оплаты       |
| payment_account | String | Значение способа опалаты |

Тело запроса

```json
{
  "payment_type": "REVOLUT",
  "payment_account": "@1234?"
}
```

## Пользователи

### Получение всех пользователей Get /users

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| user_id     | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level_type  | String  | Тип уровня                                    |

Тело ответа

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level_type": "LIGHT"
  }
]
```

### Поиск пользователя по имени и  фамилии Get /users?search_query=user_name

Фильтры можно сделать по ФИО, уровеню, местоположению

**В начале списка должны идти избранные пользователи**

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| user_id     | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level_type  | String  | Тип уровня                                    |

Тело ответа

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level_type": "PRO"
  }
]

```

### Получение избранных игроков GET /users/favorites

Тело ответа

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| user_id     | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level_type  | String  | Тип уровня                                    |

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": true,
    "level_type": "PRO"
  }
]
```

### Добавить в избранное POST /users/{user_id}/favorite

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| user_id     | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level_type  | String  | Тип уровня                                    |

Тело ответа

```json
{
  "user_id": 0,
  "first_name": "Test",
  "last_name": "Test",
  "avatar_url": "url",
  "is_favorite": true,
  "level_type": "PRO"
}
```

### Удалить из избранного DELETE /users/{user_id}/favorite

| Поле        | Тип     | Описание                                      |
|-------------|---------|-----------------------------------------------|
| user_id     | Int     | Идентификатор пользователя                    |
| first_name  | String  | Имя пользователя                              |
| last_name   | String  | Фамилия пользователя                          |
| avatar_url  | String  | Url аватара пользователя                      |
| is_favorite | Boolean | Признак находится ли пользователь в избранном |
| level_type  | String  | Идентификатор уровня                          |

````json
{
  "user_id": 0,
  "first_name": "Test",
  "last_name": "Test",
  "avatar_url": "url",
  "is_favorite": false,
  "level_type": "PRO"
}
````

### Получение информации о пользователе Get /users/{user_id}

| Поле            | Тип     | Описание                                                      |
|-----------------|---------|---------------------------------------------------------------|
| User            | Object  | Сущность пользователя                                         |
| user_id         | Int     | Уникальный идентификатор пользователя                         |
| first_name      | String  | Имя пользователя                                              |
| last_name       | String  | Фамилия пользователя                                          |
| avatar_url      | String? | URL аватарки пользователя (может быть null, если не задана)   |
| is_favorite     | Boolean | Признак, добавлен ли пользователь в избранное                 |
| level_type      | String  | Тип уровня игрока                                             |
| latest_activity | Array   | Массив последних активностей пользователя (может быть пустым) |

| Поле            | Тип      | Описание                                                                 |
|-----------------|----------|--------------------------------------------------------------------------|
| event_timestamp | String   | Дата и время события в формате ISO 8601 (например, 2025-07-12T14:23:45Z) |
| location        | Location | Объект с координатами и описанием места проведения активности            |

| Поле       | Тип    | Описание                                             |
|------------|--------|------------------------------------------------------|
| longitude  | Double | Долгота в десятичном формате                         |
| latitude   | Double | Широта в десятичном формате                          |
| court_name | String | Название корта или места, где происходила активность |
| name       | String | Полное название локации (например, город, страна)    |

Тело ответа

```json
{
  "user": {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level_type": "PRO",
    "latest_activity": [
      {
        "event_timestamp": "2025-07-12T14:23:45Z",
        "location": {
          "longitude": 0.1,
          "latitude": 0.1,
          "court_name": "Karon",
          "name": "Russia, Moscow"
        }
      }
    ]
  }
}
```

### Отметить пользователя в избранное PUT /users/add-favorite/{id}

## Игры

### Типы игр во вкладке My games

| game_type |          |         |         |
|-----------|----------|---------|---------|
| MY        | UPCOMING | ARCHIVE | INVITES |

### Получение списка кортов для создания игры GET /courts?search_query=court_name

Тело ответа

Вопрос: Какие типы контактов могут быть? Какие оптимальны? Какая
информации тут должна быть с точки зрения заказчика?

Ответ: Контакт- в основном номер телефона. Иногда будут инста или тг, сайт. Короче, произвольное
поле Если речь идет о контактах площадки.

Вопрос к наставникам: Как правильнее положить данные с
архитектурной точки зрения, список контаков или список сущностей (телефон, почта и прочее)?

| Поле              | Тип            | Описание                                                   |
|-------------------|----------------|------------------------------------------------------------|
| court_id          | Int            | Уникальный идентификатор корта                             |
| price_description | String         | Описание стоимости аренды (может содержать переносы строк) |
| description       | String         | Описание корта                                             |
| contacts_list     | Array<Contact> | Список контактной информации                               |
| photo_url         | String         | URL фотографии корта                                       |
| tag_list          | Array<Tag>     | Список тегов, описывающих корт                             |
| location          | Location       | Объект с координатами и описанием места                    |

| Поле         | Тип    | Описание                                              |
|--------------|--------|-------------------------------------------------------|
| contact_type | String | Тип контакта (`PHONE`, `MAIL`, `WHATSAPP`) УТОЧНЯЕТСЯ |
| contact      | String | Значение контакта (номер телефона, email и т.п.)      |

| Поле | Тип    | Описание      |
|------|--------|---------------|
| name | String | Название тега |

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
  "contacts_list": [
    {
      "contact_type": "PHONE",
      "contact": "+799999999999"
    },
    {
      "contact_type": "MAIL",
      "contact": "sddsds@gmail.com"
    },
    {
      "contact_type": "WHATSAPP",
      "contact": "+799999999999"
    }
  ],
  "photo_url": "url",
  "tag_list": [
    {
      "name": "4 courts"
    },
    {
      "name": "Outdoor"
    }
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
| gender_type      | String  | Тип предпочтений по полу                          |
| levels           | Array   | Массив уровней                                    |
| level_type       | String  | Тип уровня                                        |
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
  "gender_type": "MALE",
  "levels": [
    {
      "level_type": "PRO"
    }
  ],
  "is_private": false,
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_type": "THB",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "player_id": [
    0,
    1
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
| gender_type      | String     | Тип предпочтений по полу участников                        |
| levels           | Array      | Массив уровней                                             |
| level_type       | String     | Тип уровня игроков                                         |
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
  "gender_type": "MALE",
  "levels": [
    {
      "level_type": "PRO"
    }
  ],
  "is_private": false,
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_type": "THB",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "player_id": [
    0,
    1
  ]
}
```

### Отправка приглашений к уже созданной игре POST /games/{game_id}/invite-players

Вопрос: в какой момент мы приглашаем игроков на экране Invite players или в момент нажатия на кнопку
Save после создания игры?

Ответ: Приглашение происходит после создания игры (Экран Create new game step 2). В случае публичной
игры (экран ниже) - можно приглсить персонально, можно просто сохранить игру, с рассчетом. что к ней
присоединятся игроки. В случае приватной игры - переход на экран правее по кнопке Privat. Далее
выбор игроков и сохранение игры. ПОпытался нарисовать https://disk.yandex.ru/i/2-Lr-1D_XVaTkg
Красный - Privat, зеленый - public

| Поле    | Тип            | Описание                    |
|---------|----------------|-----------------------------|
| players | Array\<Object> | Список приглашённых игроков |
| user_id | Int            | Идентификатор пользователя  |

Тело запроса

````json
{
  "players": [
    {
      "user_id": 0
    }
  ]
}
````

### Создание турнира POST /tournaments

| Поле                | Тип          | Описание                           |
|---------------------|--------------|------------------------------------|
| court_id            | Int          | Идентификатор корта                |
| message             | String       | Сообщение или описание турнира     |
| start_time          | String       | Время начала                       |
| end_time            | String       | Время окончания                    |
| is_individual       | Int          | Тип турнира                        |
| require_gender_type | String       | Требуемый гендер участников        |
| require_levels      | Array        | Массив требуемых уровней           |
| require_level_type  | String       | Требуемый уровень участников       |
| maximum_players     | Int          | Максимальное количество участников |
| maximum_teams       | Int          | Максимальное количество команд     |
| price_per_person    | String       | Стоимость участия с человека       |
| currency_type       | String       | Тип валюты                         |
| payment_type        | String       | Тип способа оплаты                 |
| payment_account     | String       | Реквизиты для оплаты               |
| teams               | Array\<Team> | Список команд                      |

Тело запроса

```json
{
  "court_id": 0,
  "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "is_individual": 0,
  "require_gender_type": "MALE",
  "require_levels": [
    {
      "require_level_type": "PRO"
    }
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

| Поле                | Тип          | Описание                           |
|---------------------|--------------|------------------------------------|
| tournament_id       | Int          | Идентификатор созданного турнира   |
| court_id            | Int          | Идентификатор корта                |
| message             | String       | Сообщение или описание турнира     |
| start_time          | String       | Время начала                       |
| end_time            | String       | Время окончания                    |
| is_individual       | Boolean      | Тип турнира                        |
| require_gender_type | String       | Требуемый гендер участников        |
| require_levels      | Array        | Массив требуемых уровней           |
| require_level_type  | String       | Требуемый уровень участников       |
| maximum_players     | Int          | Максимальное количество участников |
| maximum_teams       | Int          | Максимальное количество команд     |
| price_per_person    | String       | Стоимость участия с человека       |
| currency_type       | String       | Тип валюты                         |
| payment_type        | String       | Тип способа оплаты                 |
| payment_account     | String       | Реквизиты для оплаты               |
| teams               | Array\<Team> | Список команд                      |

Тело ответа

```json
{
  "tournament_id": 0,
  "court_id": 0,
  "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "is_individual": false,
  "require_gender_type": "MALE",
  "require_levels": [
    {
      "require_level_type": "PRO"
    }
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

**Вопросы**

- Можем ли просматривать профиль игрока?

Ответ: Да, давайте предусмотрим такую вохможность, если для этого не нужно добавлять никаких доп
элементов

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
| level_type       | String         | Уровень игры                             |
| gender_type      | String         | Гендер                                   |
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
    {
      "level_type": "PRO"
    }
  ],
  "gender_type": "MALE",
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
      "level_type": "PRO"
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
    {
      "level_type": "PRO"
    }
  ],
  "gender_type": "MALE",
  "price_per_person": "5",
  "currency_type": "EUR",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "maximum_players": 4,
  "maximum_teams": 4,
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "level_type": "PRO"
    }
  ],
  "teams": [
    {
      "team_id": 0,
      "player_id": [
        {
          "player_id": 0,
          "first_name": "Test",
          "last_name": "Test",
          "level_type": "PRO"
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
| user_id    | Int    | Идентификатор пользователя |
| first_name | String | Имя пользователя           |
| last_name  | String | Фамилия пользователя       |
| avatar_url | String | URL аватара                |
| level_type | String | Уровень пользователя       |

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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
Могут ли приглашать участников другие участники (не хост)? Есть ли разница по приглашениям в
публичную игру и в приватную?
Может ли присоединиться игрок другого уровня к игре?
Может ли хост создать игру с несколькими уровнями?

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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
        "level_type": "PRO"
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
  "level_type": "PRO",
  "gender_type": "MALE",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "currency_type": "EUR",
  "price_per_person": "5",
  "maximum_players": 4,
  "is_private": false
}
```

### Присоединение к турниру POST /tournaments/{tournament_id}/join-tournament

Пока пользователь не выбрал команду кнопка Join the Tourney должна быть не активна?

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
  "level_type": "PRO",
  "gender_type": "MALE",
  "price_per_person": "5",
  "currency_type": "EUR",
  "payment_type": "REVOLUT",
  "payment_account": "1234?",
  "maximum_players": 4,
  "maximum_teams": 4,
  "is_private": false
}
```

### Присоединение к игре или турниру через приглашения
