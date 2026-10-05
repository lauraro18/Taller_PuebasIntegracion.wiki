# Pruebas de integración (H2)

Archivo: [`RegistryIT.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)

## Cómo se conectan las capas

La prueba levanta el contexto real de Spring con `@SpringBootTest`. Spring crea el `RegistryUseCase` de verdad y le inyecta el `RegistryRepository` de verdad, que trabaja con `JdbcTemplate` sobre una base **H2 en memoria** (`jdbc:h2:mem:registrydb`, configurada en [`application.yml`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/resources/application.yml)). La tabla `persons` la crea [`schema.sql`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/resources/schema.sql) al arrancar.

No hay ningún mock: si el SQL del repositorio estuviera mal escrito o el caso de uso no llamara a `save`, la prueba fallaría.

```mermaid
flowchart LR
    T[RegistryIT] --> U[RegistryUseCase]
    U --> R[RegistryRepository]
    R --> H[(H2 en memoria)]
    T -. verifica directamente .-> R
```

Antes de cada prueba se ejecuta `delete from persons` (`@BeforeEach`), para que ningún dato de una prueba afecte a la siguiente.

## Casos

| Prueba | Arrange | Act | Assert |
|---|---|---|---|
| `shouldPersistValidPersonInDatabase` | Persona `2001`, 28 años, viva | `register` | Resultado `VALID` y la fila existe en la base con el nombre "Sofia Reyes" |
| `shouldReturnDuplicatedWhenPersonAlreadyPersisted` | Se registra la persona `2002` (33 años) | Se registra otra vez con el mismo id | `DUPLICATED` y la tabla sigue con **1** fila |
| `shouldNotPersistUnderagePerson` | Persona `2003`, 16 años | `register` | `UNDERAGE` y no quedó guardada |
| `shouldNotPersistPersonWithInvalidAge` | Persona `2004`, edad −5 | `register` | `INVALID_AGE` y no quedó guardada |
| `shouldNotPersistDeceasedPerson` | Persona `2005`, 60 años, fallecida | `register` | `DEAD` y no quedó guardada |

Son 5 pruebas, una por cada resultado de negocio. Lo importante es que no solo revisan el resultado que devuelve el caso de uso: también consultan la base (`existsById`, `findById`, `count`) para confirmar qué se guardó y qué no.
