# Краткое описание  
Так как API проекта приобрело достаточно пышные формы, было решено немного переработать NetworkClient в угоду магии абстракции для дальнейшего удобства построения работы и чистоты архитектуры.  
Ранее предполагалось, что будет единый экземпляр NetworkClient работающий с общей иерархией request и response. Теперь же есть возможность расширять NrtworkClient под конкретную фичу, строить отдельные иерархии запросов\ответов, делать это всё в своём конкретном пакете и не аффектить коллег.  
# Как это использовать
## Создаём модели
В data разделе вашей фичи нужно определить основные модели, которые вы будете использовать далее — dto, sealed class`ы для request и response иерархий. Условно это всё может иметь следующий вид:
```kotlin
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
class FeatureDto(
    @SerialName("model_id")
    val id: Int,
    @SerialName("model_name")
    val name: String,
    @SerialName("model_description")
    val description: String,
)


sealed interface FeatureRequest {
    class SomeFeatureRequest(
        val path: String = "your/path"
    ) : FeatureRequest 
}

sealed interface FeatureResponse {
    @Serializable
    class SomeFeatureResponse(
        @SerialName("data")
        val value: List<FeatureDto>
    ) : FeatureResponse
}

```
Необходимо не забывать аннотации `@Serializable` и `@SerialName` для правильного построения объектов.  

## Расширяем NetworkClient
Вам необходимо создать свой `FeatureNetworkClient`, который будет наследовать абстрактный `KtorNetworkClient`. В дженериках указываем ваши sealed иерархии запросов и ответов. Условно так:
```kotlin
class FeatureKtorNetworkClient : KtorNetworkClient<FeatureRequest, FeatureResponse >()
```
Далее необходимо переопределить методы `sendResponseByType()` и `getResponseBodyByRequestType()`. В первом методе нужно описать структуру запроса к серверу в зависимости от конкретного FeatureRequest, а второй метод описывает какой именно FeatureResponse будет собран и возвращён, основываясь опять таки на FeatureRequest. Выглядеть это условно будет так:
```kotlin
class FeatureKtorNetworkClient : KtorNetworkClient<FeatureRequest, FeatureResponse >() {
override suspend fun sendResponseByType(request: FeatureRequest): HttpResponse {
        return httpClient.get("https://baseurl.net/") {
            when (request) {
                is FeatureRequest.SomeFeatureRequest-> {
                    url {
                        path(request.path)
                    }
                }
            }
        }
    }

    override suspend fun getResponseBodyByRequestType(
        requestType: FeatureRequest,
        httpResponse: HttpResponse
    ): FeatureResponse {
        return when (requestType) {
            is FeatureRequest.SomeFeatureRequest -> {
                httpResponse.body<FeatureResponse.SomeFeatureResponse>()
            }
        }
    }
}
```
**Общую информацию по структуре и построению запросов в Ktor можно посмотреть** [тут](https://ktor.io/docs/client-requests.html#query_parameters).  
В прошлой версии NetworkClient была реализована более менее общая форма запроса и реализация через обобщённый метод `httpClient.request()` и выглядела условно вот так:
```kotlin
sealed class ApiRequest {
    class ClassicRequest(
        val protocol: URLProtocol,
        val method: HttpMethod,
        val host: String? = null,
        val path: String? = null,
        val headers: ConcurrentHashMap<String, String> = ConcurrentHashMap<String, String>(),
        val parameters: ConcurrentHashMap<String, String> = ConcurrentHashMap<String, String>(),
        val body: Any? = null,
    ): ApiRequest()
}

//обработка в методе sendResponseByType()
    private suspend fun sendValidRequestByType(request: ApiRequest): HttpResponse {
        return httpClient.request {
            when(request) {
                is ApiRequest.ClassicRequest -> {
                    httpClient.request {
                        method = request.method
                        url {
                            protocol = request.protocol
                            request.host?.let { host = it }
                            request.path?.let { path(it) }

                            if (request.headers.isNotEmpty()) {
                                headers {
                                    request.headers.forEach { name, value -> append(name, value) }
                                }
                            }

                            if (request.parameters.isNotEmpty()) {
                                request.parameters.forEach { key, value -> parameter(key, value) }
                            }

                            request.body?.let { setBody(it) }
                        }
                    }
                }
            }
        }
    }
```
## Не забываем про DI
Для дальнейшего использования конкретно вашей версии NetworkClient нужно не забыть прописать её в Koin. 
```kotlin
// Прописывает клиенты в модуле
single<NetworkClient>(named("awesome")) {
        AwesomeKtorNetworkClient()
    }

single<NetworkClient>(named("some")) {
        SomeKtorNetworkClient()
    }
```
В конструкторе репозитория инжектим следующим образом:
```kotlin
class AwesomeFeatureRepository(
    @Named("awesome") private val networkClient: NetworkClient,
)
```