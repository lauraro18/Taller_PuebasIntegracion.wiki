# Testcontainers (PostgreSQL real)

Archivo: [`RegistryRepositoryPostgresIT.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/infrastructure/RegistryRepositoryPostgresIT.java)

H2 es rápida y cómoda, pero no es la base de producción. Testcontainers levanta un **PostgreSQL 16 real** (`postgres:16-alpine`) en Docker y conecta la aplicación a él con `@DynamicPropertySource`, que reemplaza la URL, el usuario y la contraseña de H2 por los del contenedor.

El contenedor es **estático**: se arranca una sola vez para toda la clase (`@BeforeAll`) y se apaga al final (`@AfterAll`). Arrancar Docker en cada prueba sería muy lento.

## Pruebas

| Prueba | Qué hace |
|---|---|
| `shouldSaveAndFindPersonOnRealPostgres` | Guarda a la persona `4001` con el repositorio y la vuelve a leer: debe ser igual a la guardada. |
| `shouldRejectBooleanLiteralDivergenceBetweenH2AndPostgres` | Inserta una fila con `dead = true` directo por SQL y comprueba que el repositorio la lee como `true` en PostgreSQL. |

Si Docker no está disponible, la clase se **omite** (`Assumptions.assumeTrue`) en vez de romper todo el `mvn verify`. Esto fue el defecto DEF-003.

## Divergencia entre H2 y PostgreSQL

Esta consulta funciona en PostgreSQL y falla en H2:

```sql
SELECT "name" FROM persons;
```

La razón es que la tabla se crea sin comillas (`create table persons (... name varchar(120) ...)`). Cada motor guarda esos nombres sin comillas de forma distinta:

| Motor | Cómo guarda `name` | ¿Encuentra `"name"`? |
|---|---|---|
| PostgreSQL | en minúsculas: `name` | Sí |
| H2 (modo por defecto) | en mayúsculas: `NAME` | No: error *Column "name" not found* |

Las comillas obligan a buscar el nombre exactamente como está escrito. En PostgreSQL coincide y en H2 no. Con solo pruebas en H2 no nos habríamos dado cuenta, por eso es útil probar también contra el motor real.

> Esta divergencia está documentada aquí, pero no hay una prueba automática que la ejecute.
