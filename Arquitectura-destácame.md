# Clean Architecture

La importancia de aplicar una arquitectura de software es que permite que el sistema sea fácil de comprender, de desarrollar, de testear y de mantener.

Clean architecture se basa en la premisa de estructurar el código de un proyecto en capas y cada una de estas se comunica solo con las más internas, cada una de las capas tiene una razón de ser y debe realizar tareas especificas.

No hay una única forma de implementar clean architecture, a continuación te presentamos como se implemento en destacame.

# Aplicacion de clean architecture

## Capas de Clean Architecture

La siguiente imagen representa la accesibilidad que tiene una capa con respecto a las otras. 

![capas arquitectura](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/capasArquitectura.png)

* App o presentación: la función de la capa es interactuar con la UI: activities, fragments, viewModels, etc. Desde esta capa se puede acceder a las capas data y domain.
* Data o framework: esta capa se encarga de obtener los datos de diferentes fuentes, por ejemplo: apis, room. Desde esta capa se puede acceder a la capa domain.
* Domain: es la capa mas interna. Aqui se guarda la lógica de negocio. En esta capa encontramos modelos, usecases y las interfaces de los repositorios. Esta capa es completamente Kotlin.
   - Usecases: cada use case representa una funcionalidad individual. Estos elementos se comunican con los repositorios y luego envía los datos a nuestra capa app.
   - Repository: son los encargados de obtener los datos tanto remotos(apis), como los locales(room, shared preference). Las interfaces de los repositorios se crean en la capa domain, y luego se implementan en la capa data. 

## Aplicacion de arquitectura

![arquitecturaAplicada](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/cleanArchitectureDestacame.png)


## Flujo de datos

Cuando el usuario solicita una acción, o consulta datos, la capa app a través del ViewModel se comunica con la capa domain a través de los usecases. Luego los usecases se comunica con la capa data a través de los repositorios que luego son los que obtienen los datos remotos lo locales.

![flujo datos](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/flujoDatos.png)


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

* Inyección de dependencias networkingModule

```
val networkingModule = module {
   ...
   single { get<Retrofit>(named(API)).create(UserProfileService::class.java) }
   ...
}
```

## App

### Viewmodels. Recibe como parámetros los usecases de la capa dominio. Luego el ViewModel se tiene que declarar en fragments y/o activities.

```
@KoinApiExtension
class UserProfileViewModel(
    private val updateCellphoneUseCase: UpdateCellphoneUseCase,
    private val validateCellphoneUseCase: ValidateCellphoneUseCase,
    private val updateEmailUseCase: UpdateEmailUseCase,
    private val updatePasswordUseCase: UpdatePasswordUseCase,
    private val validateEmailUseCase: ValidateEmailUseCase,
    private val getProfileUseCase: GetProfileUseCase,
) : BaseViewModel<IntInfo, WeatherViewEffects>() {
   
    ...

    val validateEmailViewState: LiveData<ViewState<UserToken>>
        get() = _validateEmailViewState

    ...

    fun validateEmail(request: ValidateEmailUseCaseEntry) = executeUseCase {
        _validateEmailViewState.value = Loading()
        validateEmailUseCase(request).onSuccess {
            _validateEmailViewState.value = Completed(it)
        }.onFailure {
            _validateEmailViewState.value = Error(it.errorMessage)
        }
    }
    
    ...
}
```

### Inyección de dependencias

```
@OptIn(KoinApiExtension::class)
val presentationModule = module {

    ...

    viewModel { UserProfileViewModel(get(), get(), get(), get(), get(), get()) }

    ...

}
```

