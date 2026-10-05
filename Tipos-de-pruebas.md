# Tipos de pruebas

| | Unitaria (con mock) | Integración | Sistema |
|---|---|---|---|
| Qué prueba | Una clase sola | Varias clases trabajando juntas | La aplicación completa |
| Dependencias | Simuladas con Mockito | Reales: Spring + base H2 en memoria | Reales, a través de HTTP |
| Cómo se ve desde la prueba | Caja blanca: se verifica qué métodos se llamaron | Se revisa lo que quedó guardado en la base | Caja negra: solo petición y respuesta |
| Velocidad | Muy rápida | Rápida | Más lenta (levanta el servidor) |
| En el proyecto | [`RegistryWithMockTest`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) | [`RegistryIT`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java) | [`RegistryControllerIT`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) |
| Plugin de Maven | Surefire (`mvn test`) | Failsafe (`mvn verify`) | Failsafe (`mvn verify`) |

Además se usan dos técnicas que cubren huecos de las anteriores:

- **[[Testcontainers]]**: la prueba de integración, pero contra un PostgreSQL real en Docker en vez de H2.
- **[[Contract testing con Pact]]**: verifica el acuerdo HTTP con otro servicio sin tener que levantarlo.

## Convención de nombres

- `*Test.java` → lo ejecuta Surefire en `mvn test`.
- `*IT.java` → lo ejecuta Failsafe en `mvn verify`, después de empaquetar.

Todas las pruebas siguen el patrón **AAA** (Arrange – Act – Assert) y tienen nombres que dicen qué esperan, por ejemplo `shouldReturnDuplicatedAndNeverSaveWhenPersonAlreadyExists`.
