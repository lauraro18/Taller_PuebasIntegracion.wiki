# Resultados y cobertura (JaCoCo)

## Pruebas del proyecto

| Tipo | Clase | Pruebas |
|---|---|---:|
| Unitarias con Mockito | [`RegistryWithMockTest`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) | 6 |
| Contrato (Pact, consumidor) | [`RegistryCertificadosConsumerPactTest`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/contract/RegistryCertificadosConsumerPactTest.java) | 1 |
| Integración con H2 | [`RegistryIT`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java) | 5 |
| Sistema HTTP | [`RegistryControllerIT`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) | 4 |
| Testcontainers (PostgreSQL) | [`RegistryRepositoryPostgresIT`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/infrastructure/RegistryRepositoryPostgresIT.java) | 2 |
| **Total** | | **18** |

## Cómo se genera el reporte

```bash
mvn clean verify
```

El [`pom.xml`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/pom.xml) usa `jacoco-maven-plugin` 0.8.15 y genera dos reportes:

- `target/site/jacoco/index.html`: lo que cubren las pruebas unitarias (`mvn test`).
- `target/site/jacoco-it/index.html`: lo que cubren las pruebas de integración y de sistema (`mvn verify`).

La meta del taller es tener al menos 80 % de cobertura global y al menos 70 % en `application` y `delivery`.

## Qué cubre cada tipo de prueba

- **`application`**: las 5 reglas de negocio tienen al menos una prueba con Mockito y otra con H2, y la excepción del repositorio se prueba con Mockito. Así, cada camino de `RegistryUseCase` tiene una prueba que lo recorre.
- **`delivery`**: `RegistryController` se cubre con las 4 pruebas HTTP, tanto el camino del 200 como el del 400.
- **`infrastructure`**: `RegistryRepository` se cubre con H2, y también con PostgreSQL cuando Docker está disponible. `CertificadosClient` se cubre con la prueba de Pact.

## Código que las pruebas no recorren

Revisando las pruebas, hay partes del código que ninguna ejecuta:

- **`RegistryApplication.main`**: `@SpringBootTest` levanta el contexto sin llamar a `main`. Solo delega en `SpringApplication.run`, así que el riesgo es mínimo.
- **`RegistryController.handleBadRequest`**: este manejador solo actúa ante un `IllegalArgumentException`, y ninguna prueba envía una petición que lo provoque. Una prueba con un género que no existe (por ejemplo `"gender":"X"`) ayudaría a revisar este camino.
- **Getters y setters de los DTO** (`RegisterRequest`, `RegisterResponse`, `CertificadoResponse`) que ninguna prueba usa: son código trivial.
