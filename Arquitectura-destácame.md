# Aplicacion de clean architecture

## Capas de Clean Architecture

La siguiente imagen representa la accesibilidad que tiene una capa con respecto a las otras. 

![capas arquitectura](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/capasArquitectura.png)

* App o presentación: la función de la capa es interactuar con la UI: activities, fragments, viewModels, etc. Desde esta capa se puede acceder a las capas data y domain.
* Data o framework: esta capa se encarga de obtener los datos de diferentes fuentes, por ejemplo: apis, room. Desde esta capa se puede acceder a la capa domain.
* Domain: es la capa mas interna. Aqui se guarda la lógica de negocio. En esta capa encontramos modelos, usecases y las interfaces de los repositorios. Esta capa es completamente Kotlin.
> * Usecases: cada use case representa una funcionalidad individual. Estos elementos se encargan de recuperar los datos de los data source ya sea remoto o local y luego los envía a nuestra capa app.
> * Repository: son los encargados de obtener los datos tanto remotos(apis), como los locales(cool, shared preference). Las interfaces de los repositorios se crean en la capa domain, y luego se implementan en la capa data. 

## Aplicacion de arquitectura

![arquitecturaAplicada](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/cleanArchitectureDestacame.png)


## Flujo de datos

![flujo datos](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/flujoDatos.png)
* d


# Ejemplo
Para el ejemplo se ocupara el flujo de la validación de email.
## Domain
###Model

`package com.destacame.cl.domain.models.dto.useCases
class ValidateEmailUseCaseEntry(
    val email: String,
    val code: String
)`




