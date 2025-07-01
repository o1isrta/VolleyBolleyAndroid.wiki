## Инструкция для Google Maps
1. Создаём проект в Google Cloud:
В консоли Google Cloud на странице выбора проекта нажмите «Создать проект» , чтобы начать создание нового облачного проекта. Перейти на страницу выбора проекта.
Убедитесь, что биллинг включен для вашего проекта Cloud. Подтвердите, что биллинг включен для вашего проекта .
Google Cloud предлагает пробную версию за 0,00 $. Пробная версия истекает в конце 90 дней или после того, как счет накопит 300 $ расходов*, в зависимости от того, что наступит раньше. Отменить можно в любое время. Для получения дополнительной информации см. разделы Кредиты на счете выставления счетов и Выставление счетов. 
2. Включаем API карт:
Чтобы использовать платформу Google Карт, вам необходимо включить API или SDK, которые вы планируете использовать в своем проекте. 
3. Создаём и ограничиваем API key:
Этот шаг проходит только через процесс создания API Key. Если вы используете свой API Key в производстве, мы настоятельно рекомендуем вам ограничить свой API Key. Вы можете найти дополнительную информацию на странице Using API Keys для конкретного продукта.
API-ключ — это уникальный идентификатор, который аутентифицирует запросы, связанные с вашим проектом, для целей использования и выставления счетов. У вас должен быть хотя бы один API-ключ, связанный с вашим проектом.
Чтобы создать ключ API:
Перейдите на страницу «Платформа Google Карт» > «Учетные данные» .
На странице «Учетные данные» нажмите «Создать учетные данные» > «Ключ API» .
В диалоговом окне создания ключа API отображается только что созданный ключ API.
Нажмите Закрыть.
Новый ключ API указан на странице «Учетные данные» в разделе «Ключи API» .
(Не забудьте ограничить ключ API перед его использованием в производстве.)

Источник с видеосопровождением:
https://developers.google.com/maps/documentation/android-sdk/start?hl=ru
*Стоимость:
https://developers.google.com/maps/billing-and-pricing/pricing?utm_source=chatgpt.com&hl=ru

_________________________________________________________________________________________________

# Возможности определять расстояние от объекта до текущего местоположения
## 1. Получение необходимых Runtime permissions для определения локации устройства.
Для определения локации необходимо получать `ACCESS_COARSE_LOCATION`(приблизительное местоположение) и `ACCESS_FINE_LOCATION`(точное определение локации), которые необходимо указать в Manifest:
```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.awesome.app" >
  ...
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
  ...
</manifest>
```
_**Запрос на получение этих разрешений лучше всегда выполнять в паре.**_  
На Android 12 (уровень API 31) и выше пользователи могут выбрать, чтобы ваше приложение получало только приблизительную информацию о местоположении, даже если ваше приложение запрашивает разрешение `ACCESS_FINE_LOCATION`. Если вы попытаетесь запросить только `ACCESS_FINE_LOCATION`, система проигнорирует запрос в некоторых версиях Android 12. Если ваше приложение предназначено для Android 12 или более поздних версий, система регистрирует в Logcat следующее сообщение об ошибке:
```
ACCESS_FINE_LOCATION must be requested with ACCESS_COARSE_LOCATION.
```
При парном запросе система покажет специальный опционный диалог:  
![image](https://github.com/user-attachments/assets/a0e23294-e546-4ded-a272-ac327638f3c1)

_**Сниппеты для оформления запроса:**_  
```
val locationPermissionRequest = registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        when {
            permissions.getOrDefault(Manifest.permission.ACCESS_FINE_LOCATION, false) -> {
                // Получено разрешение на точную локацию
            }
            permissions.getOrDefault(Manifest.permission.ACCESS_COARSE_LOCATION, false) -> {
                // Получено разрешение только на приблизительную локацию
            }
            else -> {
                // Получен отказ
            }
        }
    }
```  
```
locationPermissionRequest.launch(
        arrayOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION
        )
    )
```  
  
  
**ВАЖНО** всегда проверять наличие полученных разрешений перед отправкой запроса на разрешения. Например так:
```
if (ContextCompat.checkSelfPermission(
                context,
                Manifest.permission.ACCESS_FINE_LOCATION
            ) == PackageManager.PERMISSION_GRANTED || ContextCompat.checkSelfPermission(
                context,
                Manifest.permission.ACCESS_COARSE_LOCATION
            ) == PackageManager.PERMISSION_GRANTED
        ) {
            // TODO
        }
```  
## 2. Момент получения разрешения
Разрешения рекомендуется запрашивать в момент перед использованием конкретного функционала. В нашем случае это момент отображения карты.  
## 3. Получение расстояния между двумя точками (местоположение устройства —> маркеры на карте)
Вне зависимости от необходимости отображать местоположение устройства на карте (можно подключить или отключить My Location Layer [смотри тут](https://developers.google.com/maps/documentation/android-sdk/location)) мы можем запросить Location. Есть минимум 2 способа это сделать:  

### 1. Если у нас в проекте уже используются GMS(GoogleMapsServices) и подключен SDK Google Services.
Нам надо добавить зависимость для возможности использовать `FusedLocationProviderClient`:
```
implementation("com.google.android.gms:play-services-location:version")
```
Таким образом если есть возможность получить Location, то мы её получим:
```
private lateinit var fusedLocationClient: FusedLocationProviderClient

override fun onCreate(savedInstanceState: Bundle?) {
    // ...

    fusedLocationClient = LocationServices.getFusedLocationProviderClient(this)
    fusedLocationClient.lastLocation
        .addOnSuccessListener { location : Location? ->
            // Got last known location. In some rare situations this can be null.
        }
}
```

### 2. В случае, если мы не используем GMS.
Мы можем получить Location стандартным способом через системный `LocationManager` через метод `getLastKnownLocation(provider)` ([смотри тут](https://developer.android.com/reference/android/location/LocationManager#public-methods)).

____________________________________________________________________________________________
### Получение расстояния между двумя точками.
На GoogleMaps для обозначения местоположения используются маркеры, координаты которых определены в `LatLng`, который содержит широту и долготу точки на карте. Имея на руках `Location` устройства, мы можем воспользоваться её публичными методами, либо используя `LatLng` для определения локации маркера, либо из `Location` устройства получая широту и долготу:  
![image](https://github.com/user-attachments/assets/329e3fbf-711f-47ea-8766-3449a97c08fb)


