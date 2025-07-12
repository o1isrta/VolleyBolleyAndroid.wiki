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

//jvt

## Справочники

### Получение справочника стран с городами GET /countries

// можно создать отдельный эндпоинт для id по стране /countries/{country_id}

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

Предложение и вопрос: хранить на беке цвет иконки уровня

| Поле        | Тип    | Описание                        |
|-------------|--------|---------------------------------|
| genders     | Array  | Список возможных гендеров       |
| gender_id   | Int    | Идентификатор гендера           |
| gender_name | String | Название гендера                |
| levels      | Array  | Список возможных уровней игрока |
| level_id    | Int    | Идентификатор уровня            |
| level_name  | String | Название уровня                 |

Тело ответа

````json
{
  "genders": [
    {
      "gender_id": 0,
      "gender_name": "male"
    }
  ],
  "levels": [
    {
      "level_id": 0,
      "level_name": "light"
    }
  ]
}
````
### Получение валют GET /currency

```json
{
  "currency_id": 0,
  "currency_name": "$"
}
```

### Получение способов оплаты GET /payment-types

```json
{
  "payment_id": 0,
  "payment_name": "cash"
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
| ------------ | ------ | ----------------------------------- |
| accessToken  | String | Access-токен для авторизации        |
| refreshToken | String | Refresh-токен для обновления сессии |
| user         | User   | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| user_id       | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender_id     | Int?    | Идентификатор гендера из справочника                                                                         |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level_id      | Int?    | Идентификатор уровня из справочника                                                                          |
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
    "gender": 0,
    "date_of_birth": "1970-02-20",
    "level": 0,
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
| gender_id     | Int    | Идентификатор гендера                    |
| date_of_birth | String | Дата рождения                            |
| level_id      | Int    | Идентификатор уровня пользователя        |
| country_id    | Int    | Идентификатор страны                     |
| city_id       | Int    | Идентификатор города                     |

Тело запроса

```json
{
  "avatar": "base_64_img",
  "first_name": "Adam",
  "last_name": "Test",
  "gender_id": 0,
  "date_of_birth": "1970-02-20",
  "level_id": 0,
  "country_id": 1,
  "city_id": 1
}
```

| Поле         | Тип    | Описание                            |
| ------------ | ------ | ----------------------------------- |
| accessToken  | String | Access-токен для авторизации        |
| refreshToken | String | Refresh-токен для обновления сессии |
| user         | User   | Объект с информацией о пользователе |

| Поле          | Тип     | Описание                                                                                                     |
|---------------|---------|--------------------------------------------------------------------------------------------------------------|
| user_id       | Int     | Идентификатор пользователя                                                                                   |
| is_registered | Boolean | Признак, показывающий был ли до этого зарегестрирован пользователь. Если false - вести на экран регистрации. |
| avatar        | String? | Url изображения пользователя                                                                                 |
| first_name    | String? | Имя пользователя                                                                                             |
| last_name     | String? | Фамилия пользователя                                                                                         |
| gender_id     | Int?    | Идентификатор гендера из справочника                                                                         |
| date_of_birth | String? | Дата рождения пользователя УТОЧНИТЬ ФОРМАТ                                                                   |
| level_id      | Int?    | Идентификатор уровня из справочника                                                                          |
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
    "gender": 0,
    "date_of_birth": "1970-02-20",
    "level": 0,
    "country_id": 1,
    "city_id": 1
  }
}
```

### Удаление пользователя DELETE /users/me

## Профиль

### Получение пользователя по id GET /users/me

Тело ответа

```json
{
  "first_name": "Adam",
  "last_name": "Test",
  "gender": "male",
  "payment_type": 0,
  "payment_value": "1234?",
  "date_of_birth": "1970-02-20",
  "level": "light",
  "country": "Russia",
  "city": "Moscow",
  "avatar_url": "url"
}
```

### Обновление платежных данных PUT /user/payments-method

Тело запроса

```json
{
  "payment_type": 0,
  "payment_value": "1234?"
}
```

## Пользователи

### Получение всех пользователей Get /users

Тело ответа

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level": "Pro"
  }
]
```

### Поиск пользователя по имени и  фамилии Get /users?search_query=user_name

Фильтры можно сделать по ФИО, уровеню, местоположению

**В начале списка должны идти избранные пользователи**

Тело ответа

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level": "Pro"
  }
]

```

### Получение избранных игроков GET /users/favorites

Тело ответа

```json
[
  {
    "user_id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level": "Pro"
  }
]
```

### Добавить в избранное POST /users/{user_id}/favorite

Тело ответа

```json
{
  "user_id": 0,
  "first_name": "Test",
  "last_name": "Test",
  "avatar_url": "url",
  "is_favorite": true,
  "level": "Pro"
}
```

### Удалить из избранного DELETE /users/{user_id}/favorite

````json
{
  "user_id": 0,
  "first_name": "Test",
  "last_name": "Test",
  "avatar_url": "url",
  "is_favorite": true,
  "level": "Pro"
}
````

### Получение информации о пользователе Get /users/{user_id}

Тело ответа

```json
{
  "user": {
    "id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "is_favorite": false,
    "level": "Pro",
    "latest_activity": [
      {
        "event_timestamp": 0,
        "location": {
          "longitude": 0.1,
          "latitude": 0.1,
          "cort_name": "Karon",
          "name": "Russia, Moscow"
        }
      }
    ]
  }
}
```

### Отметить пользователя в избранное PUT /users/add-favorite/{id}

## Игры

### Получение списка кортов для создания игры GET /courts?search_query=court_name

Тело ответа

Вопрос: Какие типы контактов могут быть? Какие оптимальны? Как правильнее положить данные с архитектурной точки зрения, список контаков или список сущностей (телефон, почта и прочее)? Какая информации тут должна быть с точки зрения заказчика?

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

Вопрос: Дата и время ждем от бека формат

Тело запроса

```json
{
  "court_id": 0,
  "message": "Hi! Just old friends meet at the court, beer afterwards, no entry fee, come see us :)",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "gender_id": 0,
  "level_id": 0,
  "is_private": "false",
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
  "payment_account": "1234?",
  "player_id": [
    0, 1
  ]
}
```

Тело ответа

```json
{
  "game_id": 0,
  "court_id": 0,
  "message": "Hi! Just old friends meet at the court, beer afterwards, no entry fee, come see us :)",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "gender_id": 0,
  "level_id": 0,
  "is_private": "false",
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
  "payment_account": "1234?",
  "player_id": [
    0,
    1
  ]
}
```

### Отправка приглашений к уже созданной игре POST /games/{game_id}/invite-players

Вопрос: в какой момент мы приглашаем игроков на экране Invite players или в момент нажатия на кнопку Save после создания игры?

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

# Остановились тут

### Создание турнира POST /tournaments

Тело запроса

```json
{
  "court_id": 0,
  "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "tournament_type": 0,
  "require_gender": 0,
  "require_level": 0,
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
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

Тело ответа
```json
{
  "tournament_id": 0,
  "court_id": 0,
  "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "tournament_type": 0,
  "require_gender": 0,
  "require_level": 0,
  "maximum_players": 5,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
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
### Получение homescreen GET /games/preview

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

- Как понять какая игра для отображения кнопок? - выбрать типы
- Как понять это игра или турнир?
- Можем ли просматривать профиль игрока?

Написать варианты для type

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
    "level_id": 0
  },
  "message": "Hey there!",
  "location": {
    "court_name": "Karon",
    "name": "Russia, Moscow",
    "court_url": "asdfgh"
  },
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "level_id": 0,
  "gender_id": 0,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
  "payment_account": "1234?",
  "maximum_players": 4,
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "level_id": 0
    }
  ]
}
```

### Получение детальной информации об игре GET /tournaments/{tournament_id}

**Уточнить по экрану просмотра турнира**

Тело ответа

```json
{
  "tournament_id": 0,
  "tournament_type": 0,
  "host": {
    "id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "level_id": 0
  },
  "message": "Hey there!",
  "location": {
    "court_name": "Karon",
    "name": "Russia, Moscow",
    "court_url": "asdfgh"
  },
  "start_time": "2025-07-01 14:30",
  "end_time": "2025-07-01 14:30",
  "level_id": 0,
  "gender_id": 0,
  "price_per_person": "5",
  "currency_id": 0,
  "payment_id": 0,
  "payment_account": "1234?",
  "maximum_players": 4,
  "maximum_teams": 4,
  "players": [
    {
      "player_id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "level_id": 0
    }
  ],
  "teams": [
    {
      "player_id": [
        {
          "player_id": 0,
          "first_name": "Test",
          "last_name": "Test",
          "level_id": 0
        }
      ]
    }
  ]
}
```

### Получение предстоящих игр, созданных пользователем GET /games/my-games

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
        "level_id": 0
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
        "level_id": 0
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

# Остановились тут

### Получение всех прошедших игр GET /games/archive

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "Pro"
      },
      "message": "Hey there!",
      "location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "cort_name": "Karon",
        "name": "Russia, Moscow"
      },
      "date": {
        "date": "2025-07-01",
        "start_time": "14:30",
        "end_time": "14:30"
      }
    }
  ]
}
```

### Получение приглашений на игры, GET /games/invites

Тело ответа

```json
{
  "games": [
    {
      "game_id": 0,
      "host": {
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "Pro"
      },
      "message": "Hey there!",
      "location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "cort_name": "Karon",
        "name": "Russia, Moscow"
      },
      "date": {
        "date": "2025-07-01",
        "start_time": "14:30",
        "end_time": "14:30"
      }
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
        "id": 0,
        "first_name": "Test",
        "last_name": "Test",
        "avatar_url": "url",
        "level": "Pro"
      },
      "message": "Hey there!",
      "location": {
        "longitude": 0.1,
        "latitude": 0.1,
        "cort_name": "Karon",
        "name": "Russia, Moscow"
      },
      "date": {
        "date": "2025-07-01",
        "start_time": "14:30",
        "end_time": "14:30"
      }
    }
  ]
}
```



### Присоединение к игре PUT /games/join-game/{game_id}

### Присоединение к турниру /games/join-tourney/{tourney_id}

### Вариант объединить получение детальной информации об игре или о турнире

```json
{
  "game_id": 0,
  "type": "ПОНЯТЬ КАКАЯ ИГРА ДЛЯ ПРАВИЛЬНОГО ОТОБРАЖЕНИЯ КНОПОК",
  "is_tourney": false,
  "host": {
    "id": 0,
    "first_name": "Test",
    "last_name": "Test",
    "avatar_url": "url",
    "level": "Pro"
  },
  "message": "Hey there!",
  "location": {
    "longitude": 0.1,
    "latitude": 0.1,
    "cort_name": "Karon",
    "name": "Russia, Moscow"
  },
  "date": {
    "date": "2025-07-01",
    "start_time": "14:30",
    "end_time": "14:30"
  },
  "level": 0,
  "gender": 0,
  "payment_type": 0,
  "payment_value": "1234?",
  "price_per_person": "5$",
  "teams": [
    {
      "team_id": 0,
      "players": [
        {
          "id": 0,
          "first_name": "Test",
          "last_name": "Test",
          "is_free": false,
          "level": "Pro"
        }
      ]
    }
  ]
}
```