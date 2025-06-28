### WhatsApp
WhatsApp не предоставляет официального OAuth API для авторизации пользователей как facebook или google.
Можно подключить косвенную авторизацию через Twilio, 360dialog, Vonage, или напрямую WhatsApp Business API.

**Плюсы:**
- Пользователю — ничего лишнего не нужно. Он просто получает сообщения в WhatsApp.

**Минусы:**
- Сервер должен быть подключён к WhatsApp Business API через Meta. Это больше подходит для сценариев “вход по номеру телефона с подтверждением через WhatsApp”, а не как полноценная OAuth-авторизация. То есть не будут подтягиваться имя пользователя и другие данные.

### Facebook
**Плюсы:**
- Полноценная OAuth-авторизация
- Получение информации о пользователе: `id`, `name`, `email`, `profile picture`, `access token`

**Как подключить:**

1. Перейдите на [https://developers.facebook.com](https://developers.facebook.com)
2. Войдите в аккаунт Facebook
3. Откройте вкладку **"Мои приложения"** → нажмите **"Создать приложение"**
4. Выберите тип приложения: `Consumer`
5. Укажите **название** и **email разработчика**
6. В панели приложения → Добавить продукт → выбрать **Facebook Login** → Настроить платформу **Android** → Указать:
- **Package name** — название пакета твоего приложения (например: `com.example.myapp`)
- **Main activity class name** — например: `com.example.myapp.MainActivity`
- **Key hash** — SHA-1 для подписи приложения.

Сам хэш можно сгенерировать так:

**macOS / Linux:**

```bash
keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore | openssl sha1 -binary | openssl base64
```

**Windows:**

```bash
keytool -exportcert -alias androiddebugkey -keystore %HOMEPATH%.androiddebug.keystore | openssl sha1 -binary | openssl base64
```

## Полезные ссылки

- **Официальная документация Facebook SDK для Android**  
  [https://developers.facebook.com/docs/android](https://developers.facebook.com/docs/android)
