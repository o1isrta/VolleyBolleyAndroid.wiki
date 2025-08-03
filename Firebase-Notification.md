## 1. Создание проекта Firebase ##
1. Перейдите на [Firebase Console](https://console.firebase.google.com)

2. Создайте новый проект или выберите существующий

![image](https://github.com/user-attachments/assets/04840859-d62c-4102-bec3-5851e0c371ed)

3. Добавьте Android-приложение: 
3.1 Перейдите на главную страницу проекта Откройте Firebase Console → Выберите созданный проект → Нажмите на иконку Android: "Добавить приложение" Android. 
3.2 Введите данные о приложении:
Android package name обязательно — это уникальный идентификатор приложения, в нашем случае: cy.volleybolley 
App nickname (опционально) — любое название, например "volleybolley" 
Debug signing certificate SHA-1 (опционально, но желательно) — нужен для SMS-авторизации, в нашем случае: 23:70:83:53:A1:55:4C:47:A6:A3:38:4A:95:A9:94:6E:A0:79:82:1D

4. Скачайте google-services.json и отправьте скачанный файл, разработчику. Разработчик должен поместить файл в папку с проектом app/. 

![2025-06-30_20-24-03](https://github.com/user-attachments/assets/bf0d5633-5d18-4925-9780-303b38d7a2b9)
*Остальные пункты для Android разработчика.

## 2. Интеграция Firebase в Android проект ##
1. Добавьте плагин Google Services в pluginManagement или buildscript (если требуется):

1.1 Project-level build.gradle

```kotlin
pluginManagement {
    repositories {
        google()
        gradlePluginPortal()
    }
    plugins {
        id("com.google.gms.google-services") version "4.4.0"
    }
}
```

1.2 App-level build.gradle

```kotlin
plugins {
    id("com.google.gms.google-services")
    id("com.android.application")
    kotlin("android")
}

dependencies {
    implementation("com.google.firebase:firebase-messaging:23.4.1")
    implementation("com.google.firebase:firebase-analytics:21.6.1") // (необязательно) для логирования токена и отладки
}
```

## 3. Настройка разрешений ##

Если предполагается использовать версию Android > 13, тогда необходимо добавить в AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

Запрос во время выполнения:

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.POST_NOTIFICATIONS), 1)
}
```

## 4. Создание Firebase Messaging Service ##

4.1 Унаследуйте класс FirebaseMessagingService()

```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    //Получение токена с сервера на клиенте (Android)

    public override fun onNewToken(token: String?) {
       super.onNewToken(token)
       // Отправьте токен на свой сервер
       sendTokenToServer(token)
    }

    private fun sendTokenToServer(token: String?) {
        // Используйте Retrofit/OkHttp или другой способ отправки POST-запроса на сервер
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        val title = remoteMessage.notification?.title ?: "FCM"
        val message = remoteMessage.notification?.body ?: ""
        showNotification(title, message)
    }

    private fun showNotification(title: String, message: String) {
        val channelId = "default_channel"

        val notificationBuilder = NotificationCompat.Builder(this, channelId)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(title)
            .setContentText(message)
            .setAutoCancel(true)

        val notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(channelId, "Default Channel", NotificationManager.IMPORTANCE_DEFAULT)
            notificationManager.createNotificationChannel(channel)
        }

        notificationManager.notify(0, notificationBuilder.build())
    }
}
```

4.2 Добавьте сервис в AndroidManifest.xml:

```xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

## 5. Получение токена устройства ##

```kotlin
FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
    if (task.isSuccessful) {
        val token = task.result
        Log.d("FCM Token", token)
        // можно отправить токен на свой сервер
    }
}
```

## 6. Отправка уведомлений ##

Вы можете отправить тестовое сообщение через Firebase Console:
6.1 В проекте Firebase перейдите в раздел Cloud Messaging
6.2 Нажмите "Отправить сообщение"
6.3 Укажите заголовок и текст
6.4 Выберите токен устройства, тему или тестовое устройство

## 7. Отправка уведомительного сообщения с дополнительной полезной нагрузкой данных ##

Как программно, так и через консоль Firebase вы можете отправлять уведомления, содержащие необязательную полезную нагрузку пользовательских пар ключ-значение.

#7.1 Приглашение на игру (joinGame)
```JSON
{
  "notification": {
    "title": "Приглашение на игру",
    "body": "Нажмите, чтобы присоединиться"
  },
  "data": {
    "screen": "joinGame",
    "gameId": "abc123"
  },
  "to": "<FCM_TOKEN>"
}
```
#7.2 Просьба оценить игроков (rate)
```JSON
{
  "notification": {
    "title": "Оцените игроков",
    "body": "Пожалуйста, оставьте отзыв об участниках матча"
  },
  "data": {
    "screen": "rate",
    "gameId": "abc123"
  },
  "to": "<FCM_TOKEN>"
}
```
#7.3. Игрок удалён из игры (removed)
```JSON
{
  "notification": {
    "title": "Вы были удалены из игры",
    "body": "Подробности в приложении"
  },
  "data": {
    "screen": "removed"
  },
  "to": "<FCM_TOKEN>"
}
```

## 8. Дополнительно ##

Можно подписаться на конкретную тему уведомлений:

```kotlin
FirebaseMessaging.getInstance().subscribeToTopic("sport")
```