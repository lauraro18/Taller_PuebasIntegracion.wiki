# Contract testing con Pact

Archivo: [`RegistryCertificadosConsumerPactTest.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/contract/RegistryCertificadosConsumerPactTest.java)
Cliente probado: [`CertificadosClient.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/infrastructure/CertificadosClient.java)

## El problema

El registro necesita consultar un servicio externo de certificados (`GET /certificados/{id}`). Si ese servicio cambia la forma de su respuesta, las pruebas con mocks siguen en verde, porque el mock responde lo que uno le dijo, no lo que responde el servicio real.

## Cómo lo resuelve Pact

En *consumer-driven contract testing* el **consumidor** (`registry-service`) escribe lo que espera del **proveedor** (`certificados-service`):

| Parte del contrato | Valor |
|---|---|
| Estado del proveedor | `a certificate exists for person 4001` |
| Petición | `GET /certificados/4001` |
| Respuesta | `200`, `Content-Type: application/json` |
| Cuerpo | `{"personId":"4001","status":"ISSUED"}` |

Pact levanta un servidor simulado que responde exactamente eso. La prueba apunta `CertificadosClient` a ese servidor y verifica que el cliente entiende la respuesta (`personId = 4001`, `status = ISSUED`). Al terminar, Pact genera el archivo del pacto (en `target/pacts`), que es lo que el proveedor debe verificar en su propio pipeline.

Los dos servicios nunca se levantan al mismo tiempo.

## Pact Broker

Un **Pact Broker** es un servidor donde se publican los pactos. El consumidor sube su pacto al broker y el proveedor lo descarga desde ahí para verificarlo. El broker también guarda qué versión del consumidor es compatible con qué versión del proveedor.

**Por qué no sirve leer los pactos de una carpeta local cuando los equipos están separados:**

- El pacto queda en el `target/` del consumidor. El proveedor vive en otro repositorio, con otro pipeline, y no tiene acceso a esa carpeta.
- Copiar el archivo a mano entre equipos se desactualiza: el proveedor podría verificar un pacto viejo y dar un falso verde.
- Sin broker no hay historial de versiones, así que nadie puede responder "¿puedo desplegar esta versión del proveedor sin romper a sus consumidores?". El broker responde eso con `can-i-deploy`.

En este taller solo está el **lado del consumidor**. La verificación del lado del proveedor quedaría como siguiente paso.
