Capas de Clean Architecture

![capas arquitectura](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/capasArquitectura.png)

* App o presentación: la función de la capa es interactuar con la UI: activities, fragments, viewModels, etc. Desde esta capa se puede acceder a las capas data y domain.
* Data o framework: esta capa se encarga de obtener los datos de diferentes fuentes, por ejemplo: apis, room. Desde esta capa se puede acceder a la capa domain.
* Domain: es la capa mas interna. Aqui se guarda la lógica de negocio. En esta capa encontramos modelos, usecases, y las interfaces de los repositorios.

Aplicacion de arquitectura

![arquitecturaAplicada](https://github.com/ramm19/documentacion/blob/master/destacame/arquitectura/cleanArchitectureDestacame.png)
