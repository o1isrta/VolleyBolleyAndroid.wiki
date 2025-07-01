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

### Получение FAQ

````json
{
  "faq": "markdown text"
}
````

## Авторизация
### Создание аккаунта или вход в аккаунт POST /user

Тело запроса

```json
{
  "o_auth_token": "kasdkapodkap0-31931",
  "avatar": "base_64_img",
  "first_name": "Adam",
  "last_name": "Test",
  "gender": 0,
  "date_of_birth": "1970-02-20",
  "level": 0,
  "country_id": 1,
  "city_id": 1
}
```

Тело ответа
```json
{
  "access_token": "asdaskldmacmz",
  "refresh_token": "sadjaskdand"
}
```

### Получение пользователя по токену GET /user

Header
```http
O_AUTH_TOKEN: kasdkapodkap0-31931
```

Тело ответа
```json
{
  "access_token": "asdaskldmacmz",
  "refresh_token": "sadjaskdand"
}
```

Ошибки
404 - Пользователь не найден


## Профиль
### Получение пользователя по id GET /user/id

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

### Обновление информации о пользователе PUT /user/id

Тело запроса

```json
{
  "avatar": "base_64_img",
  "first_name": "Adam",
  "last_name": "Test",
  "gender": 0,
  "payment_type": 0,
  "payment_value": "1234?",
  "date_of_birth": "1970-02-20",
  "level": 0,
  "country_id": 1,
  "city_id": 1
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
### Поиск пользователя по имени фамилии Get /users?search_query=user_name

Тело ответа
```json
{
  "search_result": [
    {
      "id": 0,
      "first_name": "Test",
      "last_name": "Test",
      "avatar_url": "url",
      "is_favorite": false,
      "level": "Pro"
    }
  ]
}
```

### Получение информации о пользователе Get /users/{id}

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

### Получение списка кортов для создания игры GET /cort-list?search_query=cort_name

Тело ответа
```json
{
  "id": 0,
  "price_description": "20$/60min\n25$/120min",
  "description": "some",
  "contacts_list": [
    {
      "contact": "+799999999999"
    },
    {
      "contact": "@somebody"
    },
    {
      "contact": "+799999999998"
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
    "cort_name": "Karon",
    "name": "Russia, Moscow"
  }
}
```

### Создание новой игры PUT /games/create-new-game

Тело запроса

```json
{
  "message": "Hi! Just old friends meet at the court, beer afterwards, no entry fee, come see us :)",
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
  "gender": 0,
  "level": 0,
  "is_private": "false",
  "maximum_players": 5,
  "price_per_person": "5",
  "payment_type": 0,
  "payment_value": "1234?",
  "players" : [
    {
      "player_id": 0
    }
  ]
}
```

### Отправка приглашений PUT /invite-players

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

### Создание турнира PUT /tourneys/create-new-tourney

 Тело запроса
```json
{
  "message": "Hey everyone! Looking forward to seeing you at the tournament. Water and snacks will be provided by the organizers.",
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
  "type || is_individual": 0,
  "require_gender": 0,
  "require_level": 0,
  "maximum_players": 5,
  "price_per_person": "5",
  "payment_type": 0,
  "payment_value": "1234?",
  "players" : [
    {
      "player_id": 0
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

### Получение детальной информации об игре GET /games/game-details/{game_id}

**Вопросы**
- Как понять какая игра для отображения кнопок? - выбрать типы
- Как понять это игра или турнир?

Тело ответа
```json
{
  "game_id": 0,
  "type": "ПОНЯТЬ КАКАЯ ИГРА ДЛЯ ПРАВИЛЬНОГО ОТОБРАЖЕНИЯ КНОПОК",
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