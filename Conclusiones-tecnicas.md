# Conclusiones técnicas

## Aprendizajes

1. **Cada nivel de prueba encuentra cosas distintas.** Las pruebas con mock verificaron las reglas y el orden en que se aplican. Las de H2 verificaron que el SQL realmente guarda y lee. Las HTTP encontraron DEF-001, un problema que ninguna de las otras podía ver porque estaba en la conversión del JSON de respuesta.
2. **Un mock solo responde lo que uno le dice.** Sirve para aislar y para simular fallos difíciles de provocar (como la base caída), pero no prueba que la base o el servicio externo se comporten así de verdad.
3. **H2 no es PostgreSQL.** La consulta `SELECT "name" FROM persons` funciona en PostgreSQL y falla en H2 por cómo cada motor guarda los nombres sin comillas. Para eso existe Testcontainers.
4. **El contrato con otro servicio también se puede probar.** Con Pact el consumidor deja escrito qué espera, sin tener que levantar el servicio de certificados.
5. **El entorno también produce defectos.** DEF-002 (Java 25 con Mockito y JaCoCo) y DEF-003 (sin Docker) no eran fallas del código, pero bloqueaban las pruebas igual.

## Limitaciones

- **Testcontainers necesita Docker.** Sin Docker Desktop, `RegistryRepositoryPostgresIT` se omite (DEF-003), así que en esta máquina esas pruebas no se ejecutaron.
- **La divergencia H2/PostgreSQL está documentada pero no automatizada.**
- **Pact solo cubre el lado del consumidor.** Falta que el proveedor verifique el pacto, y sin Pact Broker los pactos quedan en una carpeta local.
- **El manejador de `IllegalArgumentException` del controlador no tiene prueba.**
