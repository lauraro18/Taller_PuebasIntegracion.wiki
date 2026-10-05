# Pruebas de sistema (HTTP)

Archivo: [`RegistryControllerIT.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)

La prueba arranca la aplicación completa en un puerto aleatorio (`@SpringBootTest(webEnvironment = RANDOM_PORT)`) y le envía peticiones reales con `TestRestTemplate`. Desde la prueba no se ve el caso de uso ni el repositorio: solo la petición y la respuesta, como lo vería un cliente (caja negra).

El controlador ([`RegistryController.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)) responde **200** si el resultado es `VALID` y **400** en cualquier otro caso, siempre con el resultado en el cuerpo.

## Escenarios

### 1. Registro exitoso → 200

Petición `POST /register`:

```json
{ "id": "3001", "name": "Diana Paz", "age": 22, "gender": "FEMALE", "dead": false }
```

Respuesta esperada:

```text
HTTP 200 OK
{"result":"VALID"}
```

Prueba: `shouldReturnOkWhenPersonIsValid`.

### 2. Menor de edad → 400

```json
{ "id": "3002", "name": "Nico Rey", "age": 10, "gender": "MALE", "dead": false }
```

```text
HTTP 400 Bad Request
{"result":"UNDERAGE"}
```

Prueba: `shouldReturnBadRequestWhenPersonIsUnderage`.

### 3. Duplicado → 400

Se envía dos veces la persona `3003` (Elena Vera, 45 años). La segunda respuesta debe ser:

```text
HTTP 400 Bad Request
{"result":"DUPLICATED"}
```

Prueba: `shouldReturnBadRequestWhenPersonIsDuplicated`.

### 4. Edad imposible → 400

```json
{ "id": "3004", "name": "Hugo Solis", "age": 200, "gender": "MALE", "dead": false }
```

```text
HTTP 400 Bad Request
{"result":"INVALID_AGE"}
```

Prueba: `shouldReturnBadRequestWhenAgeIsInvalid`.

Todas usan aserciones reales de AssertJ sobre el código de estado y el campo `result` del cuerpo, por ejemplo:

```java
assertThat(response.getStatusCode()).isEqualTo(HttpStatus.BAD_REQUEST);
assertThat(response.getBody().getResult().name()).isEqualTo("UNDERAGE");
```

## Evidencia de ejecución

Estas 4 pruebas fueron las que destaparon el defecto **DEF-001** (`RegisterResponse` no se podía deserializar). Después de la corrección, pasaron las 4 (ver [[Gestión de defectos|Gestion de defectos]]).

Para repetirlo a mano con la aplicación arriba (`mvn spring-boot:run`):

```bash
curl -i -X POST http://localhost:8080/register -H "Content-Type: application/json" -d "{\"id\":\"3001\",\"name\":\"Diana Paz\",\"age\":22,\"gender\":\"FEMALE\",\"dead\":false}"
```
