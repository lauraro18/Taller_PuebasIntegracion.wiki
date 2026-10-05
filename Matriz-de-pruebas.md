# Matriz de pruebas

Versión del repositorio: [`matriz-pruebas.md`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/matriz-pruebas.md)

| Caso | Entrada | Resultado esperado | Tipo (H2 / Mock / HTTP / Testcontainers / Pact) | Test que lo valida |
|---|---|---|---|---|
| Persona válida | edad 18-120, no duplicada, viva | VALID | Integración (H2) | `RegistryIT#shouldPersistValidPersonInDatabase` |
| Persona válida | edad 18-120, no duplicada, viva | VALID | Unitaria (mock) | `RegistryWithMockTest#shouldRegisterValidPersonWhenNotDuplicated` |
| Persona válida | edad 18-120, no duplicada, viva | 200 OK | Sistema (HTTP) | `RegistryControllerIT#shouldReturnOkWhenPersonIsValid` |
| Duplicado | mismo id ya registrado | DUPLICATED | Integración (H2) | `RegistryIT#shouldReturnDuplicatedWhenPersonAlreadyPersisted` |
| Duplicado | mismo id ya registrado | DUPLICATED | Unitaria (mock) | `RegistryWithMockTest#shouldReturnDuplicatedAndNeverSaveWhenPersonAlreadyExists` |
| Duplicado | mismo id ya registrado | 400 Bad Request | Sistema (HTTP) | `RegistryControllerIT#shouldReturnBadRequestWhenPersonIsDuplicated` |
| Menor de edad | edad < 18 | UNDERAGE | Integración (H2) | `RegistryIT#shouldNotPersistUnderagePerson` |
| Menor de edad | edad < 18 | UNDERAGE | Unitaria (mock) | `RegistryWithMockTest#shouldReturnUnderageWithoutTouchingRepository` |
| Menor de edad | edad < 18 | 400 Bad Request | Sistema (HTTP) | `RegistryControllerIT#shouldReturnBadRequestWhenPersonIsUnderage` |
| Edad inválida | edad < 0 o > 120 | INVALID_AGE | Integración (H2) | `RegistryIT#shouldNotPersistPersonWithInvalidAge` |
| Edad inválida | edad < 0 o > 120 | INVALID_AGE | Unitaria (mock) | `RegistryWithMockTest#shouldReturnInvalidAgeWithoutTouchingRepository` |
| Edad inválida | edad < 0 o > 120 | 400 Bad Request | Sistema (HTTP) | `RegistryControllerIT#shouldReturnBadRequestWhenAgeIsInvalid` |
| Fallecido | `dead = true` | DEAD | Integración (H2) | `RegistryIT#shouldNotPersistDeceasedPerson` |
| Fallecido | `dead = true` | DEAD | Unitaria (mock) | `RegistryWithMockTest#shouldReturnDeadWithoutTouchingRepository` |
| Error del repositorio | excepción en `save` | propaga excepción | Unitaria (mock) | `RegistryWithMockTest#shouldPropagateExceptionThrownByRepositoryOnSave` |
| Persistencia real | guardar y leer en PostgreSQL | persona igual a la guardada | Testcontainers | `RegistryRepositoryPostgresIT#shouldSaveAndFindPersonOnRealPostgres` |
| Divergencia SQL | booleano insertado directo por SQL en PostgreSQL | se lee igual que en H2 | Testcontainers | `RegistryRepositoryPostgresIT#shouldRejectBooleanLiteralDivergenceBetweenH2AndPostgres` |
| Contrato con Certificados | GET /certificados/4001 | `personId=4001`, `status=ISSUED` | Contrato (Pact) | `RegistryCertificadosConsumerPactTest#shouldRetrieveCertificateForRegisteredPerson` |

Cada regla de negocio está probada en tres niveles: con mock (rápido, aislado), con H2 (persistencia real) y por HTTP (de punta a punta). Si una falla y las otras no, el nivel que falla indica en qué capa está el problema.
