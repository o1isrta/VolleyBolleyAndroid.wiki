# Инструкция для Google Maps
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
```kotlin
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
При парном запросе система покажет специальный опциональный диалог:  
![image](https://github.com/user-attachments/assets/a0e23294-e546-4ded-a272-ac327638f3c1)

_**Сниппеты для оформления запроса:**_  
```kotlin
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
```kotlin
locationPermissionRequest.launch(
        arrayOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION
        )
    )
```  
  
  
**ВАЖНО** всегда проверять наличие полученных разрешений перед отправкой запроса на разрешения. Например так:
```kotlin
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
```kotlin
implementation("com.google.android.gms:play-services-location:version")
```
Таким образом если есть возможность получить Location, то мы её получим:
```kotlin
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
### Util Compose функция для получения и обновления Location (концептуальная версия):
```kotlin
import android.Manifest
import android.annotation.SuppressLint
import android.content.Context
import android.content.pm.PackageManager
import android.location.Location
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.core.content.ContextCompat
import com.google.android.gms.location.LocationServices
import kotlinx.coroutines.delay

/**
 * Пока не уверен, что это правильная реализация, но как я понял наш кейс идея такая:
 * Где-то выше на уровне экрана (screen) мы будем хранить Location в обёртке
 * MutableState<Location>, а колбэк onLocationResult будет иметь вид вроде:
 * {location -> locationState = location}, что, по идее, должно будет каждые 5 секунд вызывать рекомпозицию
 * всех компоненов, что считали (подписались) на MutableState<Location>. Таким образом мы сможем
 * обновлять по таймингу расстояния на "карточках" кортов.
 */

@SuppressLint("MissingPermission")
@Composable
fun ObtainLocation(
    context: Context = LocalContext.current,
    onLocationResult: (Location) -> Unit
) {
    val fusedLocationClient = remember {
        LocationServices.getFusedLocationProviderClient(context)
    }

    LaunchedEffect(Unit) {
        while (true) {
            if (ContextCompat.checkSelfPermission(
                    context,
                    Manifest.permission.ACCESS_FINE_LOCATION
                ) == PackageManager.PERMISSION_GRANTED || ContextCompat.checkSelfPermission(
                    context,
                    Manifest.permission.ACCESS_COARSE_LOCATION
                ) == PackageManager.PERMISSION_GRANTED
            ) {
                fusedLocationClient.lastLocation.addOnSuccessListener { location ->
                    location?.let { onLocationResult(it) }
                }
            }
            delay(5_000L)
        }
    }
}
```
____________________________________________________________________________________________
### Получение расстояния между двумя точками.
На GoogleMaps для обозначения местоположения используются маркеры, координаты которых определены в `LatLng`, который содержит широту и долготу точки на карте. Имея на руках `Location` устройства, мы можем воспользоваться её публичными методами, либо используя `LatLng` для определения локации маркера, либо из `Location` устройства получая широту и долготу:  
![image](https://github.com/user-attachments/assets/329e3fbf-711f-47ea-8766-3449a97c08fb)


