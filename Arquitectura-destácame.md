# Aplicacion de clean architecture

## Capas de Clean Architecture

La siguiente imagen representa la accesibilidad que tiene una capa con respecto a las otras. 

![capas arquitectura](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/capasArquitectura.png)

* App o presentación: la función de la capa es interactuar con la UI: activities, fragments, viewModels, etc. Desde esta capa se puede acceder a las capas data y domain.
* Data o framework: esta capa se encarga de obtener los datos de diferentes fuentes, por ejemplo: apis, room. Desde esta capa se puede acceder a la capa domain.
* Domain: es la capa mas interna. Aqui se guarda la lógica de negocio. En esta capa encontramos modelos, usecases y las interfaces de los repositorios. Esta capa es completamente Kotlin.
   - Usecases: cada use case representa una funcionalidad individual. Estos elementos se encargan de recuperar los datos de los data source ya sea remoto o local y luego los envía a nuestra capa app.
   - Repository: son los encargados de obtener los datos tanto remotos(apis), como los locales(cool, shared preference). Las interfaces de los repositorios se crean en la capa domain, y luego se implementan en la capa data. 

## Aplicacion de arquitectura

![arquitecturaAplicada](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/cleanArchitectureDestacame.png)


## Flujo de datos

![flujo datos](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/flujoDatos.png)
* d


# Ejemplo
Para el ejemplo se ocupara el flujo de la validación de email.
## Domain

### Models

```
class ValidateEmailUseCaseEntry(
     val email: String,
     val code: String
)
```

### Repositories

* Interface

```
interface UserProfileRepository {
   ...
    suspend fun validateEmail(
        email: String,
        code: String,
    ): Result<UserToken>
}
```

### Usecases

* Interface

```
interface ValidateEmailUseCase : SuspendedUseCase<ValidateEmailUseCaseEntry, UserToken> {
    override suspend fun invoke(param: ValidateEmailUseCaseEntry): Result<UserToken>
}
```

* Implementación

```
class ValidateEmailUseCaseImpl(private val repository: UserProfileRepository) :
    ValidateEmailUseCase {
    override suspend fun invoke(param: ValidateEmailUseCaseEntry) =
        repository.validateEmail(param.email, param.code)
}
```

* Inyección de dependencias. Cada vez que se haga referencia a la interfaz se ejecutara la implementación pasándole como parámetro la interfaz del repositorio.

```
val interactionModule = module {
   ...
   factory<ValidateEmailUseCase> { ValidateEmailUseCaseImpl(get()) }
   ...
}
```

## Data

### Implementation Repositories: aqui se implementa la interfaz del repositorio que se definió en la capa domain. En esta clase es donde obtenemos los datos remotos o locales.

```
class UserProfileRepositoryImpl(
    private val userProfileApi: UserProfileService,
    private val decryptService: DecryptService,
    private val preferences: InitSharedPreferencesInterface,
    private val gson: Gson
) :
    BaseRepository<IntInfo, Nothing>(), UserProfileRepository {
    
    ...
    
    override suspend fun validateEmail(
        email: String,
        code: String
    ) = fetchData {
        userProfileApi.validateEmail(
            BaseEncryptRequest(
                PayloadRequest(
                    operation = "validate_email",
                    payload = ValidateEmailRequestData(email, code)
                ),
                preferences
            )
        ).getDecryptedData(decryptService, gson)

    }
}
``` 

Inyección de dependencia

```
@OptIn(KoinApiExtension::class)
val repositoryModule = module {
   ...
   factory<UserProfileRepository> { UserProfileRepositoryImpl(get(), get(), get(), get()) }
   ...
}
```

### Networking

* Interface

```
interface UserProfileService {
   ...
    @POST("${BuildConfig.URL_PROFILE}/data-user/email/verify")
    suspend fun validateEmail(
        @Body updateEmailRequestData: BaseEncryptRequest<PayloadRequest<ValidateEmailRequestData>>
    ): Response<BaseEncryptedResponse<ValidateEmailResponseData>>
   ...
}
```

* Request

```
data class ValidateEmailRequestData(
    @Expose
    val email: String?,

    @Expose
    val code: String,
)
```

* Response

```
class ValidateEmailResponseData(val status: Boolean, val jwt: String) : DomainMapper<UserToken> {
    override fun mapToDomainModel() = UserToken(status, jwt)
}
```
