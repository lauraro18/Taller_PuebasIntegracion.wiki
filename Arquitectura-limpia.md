# Arquitectura limpia

El proyecto está separado en cuatro capas. Las dependencias apuntan hacia adentro: la entrega conoce a la aplicación, la aplicación conoce al dominio y a la infraestructura, y el dominio no conoce a nadie.

```mermaid
flowchart TB
    subgraph delivery
        C[RegistryController<br/>POST /register]
    end
    subgraph application
        U[RegistryUseCase<br/>reglas de negocio]
    end
    subgraph domain
        D[Person · Gender · RegisterResult · RegistryConstants]
    end
    subgraph infrastructure
        R[RegistryRepository<br/>JDBC]
        K[CertificadosClient<br/>HTTP]
    end
    DB[(H2 / PostgreSQL)]
    EXT[(Servicio de certificados)]
    C --> U
    U --> D
    U --> R
    R --> DB
    K --> EXT
```

| Capa | Paquete | Clases | Responsabilidad |
|---|---|---|---|
| Dominio | `domain.model` | [`Person`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/domain/model/Person.java), [`Gender`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/domain/model/Gender.java), [`RegisterResult`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/domain/model/RegisterResult.java), [`RegistryConstants`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/domain/model/RegistryConstants.java) | Modelos y constantes del negocio (`MIN_AGE = 0`, `MAX_AGE = 120`, `LEGAL_AGE = 18`). No depende de Spring. |
| Aplicación | `application.usecase` | [`RegistryUseCase`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/application/usecase/RegistryUseCase.java) | Aplica las reglas en orden (edad imposible, menor de edad, fallecido, duplicado) y guarda si es válida. |
| Infraestructura | `infrastructure` | [`RegistryRepository`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/infrastructure/RegistryRepository.java), [`CertificadosClient`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/infrastructure/CertificadosClient.java) | Acceso a la base con `JdbcTemplate` y cliente HTTP del servicio de certificados. |
| Entrega | `delivery.rest` | [`RegistryController`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java), [`RegisterRequest`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegisterRequest.java), [`RegisterResponse`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegisterResponse.java) | Recibe el JSON, llama al caso de uso y traduce el resultado a 200 o 400. |

## Por qué esta separación ayuda a probar

- `RegistryUseCase` recibe el repositorio por constructor, así que en las pruebas unitarias se le pasa un mock y no hace falta base de datos.
- Como el controlador no tiene reglas de negocio, las pruebas de sistema solo tienen que verificar la traducción a HTTP.
- `CertificadosClient` recibe la URL base por constructor, y eso permite apuntarlo al servidor simulado de Pact.
