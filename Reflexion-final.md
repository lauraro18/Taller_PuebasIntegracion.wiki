# Reflexión final

## ¿Qué capas fueron más difíciles de probar y por qué?

**Infraestructura.** Para probar el repositorio de forma realista hace falta una base de datos de verdad. H2 resuelve la mayoría de los casos rápido, pero solo un PostgreSQL real (Testcontainers) muestra diferencias como la de los identificadores entre comillas. Además depende del entorno: sin Docker, esas pruebas no se pueden ejecutar.

La **entrega (HTTP)** también tuvo su dificultad. El controlador funcionaba, pero las pruebas fallaban porque `RegisterResponse` no se podía convertir desde JSON del lado del cliente (DEF-001). Ese error solo aparece cuando se prueba de punta a punta.

## ¿Qué beneficios observas en usar mocks frente a H2 o una base real?

| | Mock (Mockito) | H2 | Base real (Testcontainers) |
|---|---|---|---|
| Velocidad | Instantáneo | Rápido | Lento (arranca Docker) |
| Qué demuestra | Que la lógica toma la decisión correcta y llama (o no) al repositorio | Que el SQL funciona y los datos se guardan | Que funciona con el motor de producción |
| Fallos difíciles | Fáciles de simular (`doThrow`) | Difíciles | Difíciles |
| Requisitos | Ninguno | Ninguno | Docker |

Los mocks sirven mucho para probar reglas y casos de error, pero no reemplazan a H2 ni a la base real porque no dicen nada sobre si el SQL funciona.

## ¿Cómo mejorarías el diseño de `RegistryController` o `RegistryRepository`?

- **Una interfaz para el repositorio** (un puerto en `application`), con `RegistryRepository` como implementación. El caso de uso dependería de la interfaz, y las pruebas podrían usar un doble en memoria sin necesitar Mockito.
- **Un `@ControllerAdvice`** para el manejo de errores HTTP, en vez del `@ExceptionHandler` dentro del controlador. Así se podría probar por separado y reutilizar.
- **Responder 400 también cuando el JSON es inválido** (por ejemplo, un género que no existe), con una prueba que lo cubra.

## ¿Qué aprendiste sobre integración continua (CI) con Maven y JaCoCo?

- Separar `mvn test` (Surefire, `*Test`) de `mvn verify` (Failsafe, `*IT`) permite correr lo rápido en cada commit y dejar lo lento (Spring completo, Docker) para antes de fusionar.
- JaCoCo da dos reportes, uno por fase. Así se sabe qué cubren las pruebas unitarias y qué cubren las de integración, en vez de un solo número que mezcla todo.
- El entorno de CI tiene que ser estable: una versión nueva de Java (DEF-002) o la falta de Docker (DEF-003) pueden romper el pipeline sin que el código haya cambiado. Por eso conviene fijar versiones y hacer que las pruebas que necesitan Docker se omitan con un aviso en vez de fallar.
