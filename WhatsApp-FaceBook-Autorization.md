WatsApp
WhatsApp не предоставляет официального OAuth API для авторизации пользователей как facebook или google. 
Можно подключить косвенную авторизацию через Twilio, 360dialog, Vonage, или напрямую WhatsApp Business API.
Плюсы:
Пользователю — ничего лишнего не нужно. Он просто получает сообщения в WhatsApp.
Минусы:
Сервер должен быть подключён к WhatsApp Business API через Meta.
Это больше подходит для сценариев “вход по номеру телефона с подтверждением через WhatsApp”, а не как полноценная OAuth-авторизация. То есть не будут подтягиваться имя пользователя и другие данные.

Facebook
Плюсы:
Полноценная QAuth идентификация пользователя со всеми вытекающими в виде имени, email, id, фотки и access tokenа.
Нужно:
Перейти на https://developers.facebook.com → Войти в аккаунт Facebook → Нажать "Мои приложения" → "Создать приложение"  → Тип приложения: Consumer →  Указать название, email разработчика.
В панели приложения → Добавить продукт → выбрать Facebook Login → Настрить платформу Android → Указать: Package name (название пакета твоего приложения) → Main activity class name (например, com.example.myapp.MainActivity) → Key hash (SHA-1 для подписи приложения). Сам хэш в студии делается так: (keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore | openssl sha1 -binary | openssl base64)