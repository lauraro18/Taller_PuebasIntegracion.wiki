# Taller de Pruebas de Integración y de Sistema — Registro de Votantes

**Curso:** Testing y Validación de Software — Universidad de La Sabana
**Integrante:** Laura Sofia Rodriguez Gonzalez

## El dominio

La Registraduría necesita saber si una persona puede quedar inscrita como votante. El sistema recibe sus datos (documento, nombre, edad, género y si está fallecida) por `POST /register` y responde con el resultado de la validación:

| Condición | Resultado | Código HTTP |
|---|---|---|
| Edad menor que 0 o mayor que 120 | `INVALID_AGE` | 400 |
| Edad menor que 18 | `UNDERAGE` | 400 |
| Persona fallecida | `DEAD` | 400 |
| Documento ya registrado | `DUPLICATED` | 400 |
| Ninguna de las anteriores | `VALID` (se guarda en la base) | 200 |

Solo las personas válidas quedan guardadas.

## Propósito del taller

Comprobar que las piezas del sistema funcionan **juntas**, no solo por separado: el caso de uso con el repositorio y la base de datos, el controlador HTTP con todo lo que hay detrás, y el contrato con un servicio externo de certificados.

## Contenido

1. [[Tipos de pruebas]]
2. [[Arquitectura limpia]]
3. [[Pruebas de integración|Pruebas de integracion]]
4. [[Pruebas con Mockito]]
5. [[Pruebas de sistema (HTTP)|Pruebas de sistema HTTP]]
6. [[Testcontainers]]
7. [[Contract testing con Pact|Contract testing con Pact]]
8. [[Resultados y cobertura|Resultados y cobertura]]
9. [[Matriz de pruebas]]
10. [[Gestión de defectos|Gestion de defectos]]
11. [[Conclusiones técnicas|Conclusiones tecnicas]]
12. [[Reflexión final|Reflexion final]]

## Código principal

- Caso de uso: [`RegistryUseCase.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/application/usecase/RegistryUseCase.java)
- Controlador: [`RegistryController.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)
- Repositorio: [`RegistryRepository.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/infrastructure/RegistryRepository.java)
- Constantes: [`RegistryConstants.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/main/java/edu/unisabana/tyvs/registry/domain/model/RegistryConstants.java)
