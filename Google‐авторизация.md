## 1. Добавить зависимости в Gradle уровня модуля ##
```kotlin
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation ("com.google.android.gms:play-services-auth:21.3.0")
}
```

## 2. Добавить зависимости в Gradle уровня проекта ##
```kotlin
plugins {
   id("com.google.gms.google-services") version "4.4.3" apply false
}
```

## 3. Настроить консоль Firebase ##
1. Перейти на [Firebase Console](https://console.firebase.google.com)

2. Создать проект

![image](https://github.com/user-attachments/assets/04840859-d62c-4102-bec3-5851e0c371ed)

3. Добавить SHA-1 ключ от твоего приложения 
(можно получить с помощью команды в терминале студии _./gradlew signingReport_).

![image](https://github.com/user-attachments/assets/c32ff35d-96d5-453b-a625-a9273748b77d)
![image](https://github.com/user-attachments/assets/e2fe1a06-b842-48b7-8311-8087a3f1b354)

4. Активировать Google Sign-In в разделе Authentication → Sign-in method.

![image](https://github.com/user-attachments/assets/8e0696d5-fdb7-4640-8e95-f5618bfcd49c)
5. Скачать google-services.json и добавить его в папку app/.

![2025-06-30_20-24-03](https://github.com/user-attachments/assets/bf0d5633-5d18-4925-9780-303b38d7a2b9)

## 4. Инициализировать GoogleSignInClient
```kotlin
val gso = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
    .requestIdToken(getString(R.string.default_web_client_id)) // Этот ресурс из файла google-services.json
    .requestEmail()
    .build()

val googleSignInClient = GoogleSignIn.getClient(this, gso)
```
## 5. Обработать результат авторизации Google Sign-In

Для запуска процесса входа и обработки результата используется rememberLauncherForActivityResult, связанный с контрактом StartActivityForResult():

```kotlin
val signInLauncher = rememberLauncherForActivityResult( // registerForActivityResult для View-based UI
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val task = GoogleSignIn.getSignedInAccountFromIntent(result.data)
        try {
            val account = task.getResult(ApiException::class.java)
            val idToken = account.idToken
            val email = account.email
            val name = account.displayName
            val photoUrl = account.photoUrl

            // TODO: Отправить idToken на ваш сервер для верификации или регистрации

        } catch (e: ApiException) {
            // TODO: Обработать ошибку
        }
    }
}

```

## 6. Запустить интент входа
```kotlin
val signInIntent = googleSignInClient.signInIntent
signInLauncher.launch(signInIntent) 
```

