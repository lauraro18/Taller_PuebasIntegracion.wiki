# Gestión de defectos

El detalle completo, con evidencia, está en [`defectos.md`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/defectos.md).

| ID | Caso probado | Esperado | Obtenido | Causa raíz | Estado |
|---|---|---|---|---|---|
| DEF-001 | `RegistryControllerIT` (las 4 pruebas HTTP) | `TestRestTemplate` convierte la respuesta JSON en `RegisterResponse` | `InvalidDefinitionException: no Creators, like default constructor, exist` | `RegisterResponse` no tenía constructor vacío ni setter, y Jackson no podía crearla | Resuelto |
| DEF-002 | Toda la suite (`mvn test` y `mvn verify`) | Mockito y JaCoCo funcionan | `Java 25 (69) is not supported by the current version of Byte Buddy` y `Unsupported class file major version 69` | Byte Buddy y JaCoCo 0.8.12 no reconocían Java 25 | Resuelto |
| DEF-003 | `RegistryRepositoryPostgresIT` | Sin Docker la prueba se omite y no rompe el build | `IllegalStateException: Could not find a valid Docker environment` | El contenedor arrancaba sin verificar si Docker estaba disponible | Abierto |

## Cómo se resolvió cada uno

- **DEF-001:** se agregó un constructor vacío y un `setResult` a [`RegisterResponse`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegisterResponse.java). Las 4 pruebas HTTP pasaron después del cambio. Es un buen ejemplo de un defecto que solo aparece en una prueba de sistema: el controlador funcionaba bien, el problema estaba en leer su respuesta del otro lado.
- **DEF-002:** se subió `jacoco-maven-plugin` a 0.8.15 y se agregó `-Dnet.bytebuddy.experimental=true` a Surefire y Failsafe.
- **DEF-003:** ahora la clase revisa `DockerClientFactory.instance().isDockerAvailable()` y se omite con `Assumptions.assumeTrue` si no hay Docker. Sigue abierto porque, para ejecutarla de verdad, el equipo necesita Docker Desktop.
