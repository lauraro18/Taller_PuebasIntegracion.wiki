# Pruebas con Mockito

Archivo: [`RegistryWithMockTest.java`](https://github.com/lauraro18/Taller_PuebasIntegracion/blob/main/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)

Aquí el repositorio **no es real**: es un mock (`@Mock RegistryRepository`) y la clase corre con `@ExtendWith(MockitoExtension.class)`, sin Spring y sin base de datos. Eso permite probar solo las reglas del caso de uso y comprobar con qué métodos habló.

## `when(...)`: decirle al mock qué responder

```java
when(registryRepository.existsById("1002")).thenReturn(true);
```

Simula que el documento ya existe, sin haber guardado nada en ninguna base.

## `verify(...)`: comprobar que sí se llamó

```java
verify(registryRepository, times(1)).save(person);
```

En `shouldRegisterValidPersonWhenNotDuplicated`: si la persona es válida, `save` se llama exactamente una vez.

## `never()`: comprobar que NO se llamó

```java
verify(registryRepository, never()).save(any(Person.class));
```

En `shouldReturnDuplicatedAndNeverSaveWhenPersonAlreadyExists`: un duplicado no se guarda.

En los casos de menor de edad, edad imposible y fallecido se va más allá: ni siquiera se consulta la base.

```java
verify(registryRepository, never()).existsById(any());
verify(registryRepository, never()).save(any());
```

Esto confirma el orden de las reglas en `RegistryUseCase`: primero se valida lo que no necesita base de datos.

## Excepción controlada

```java
doThrow(new RuntimeException("db unavailable"))
        .when(registryRepository).save(person);
```

`shouldPropagateExceptionThrownByRepositoryOnSave` simula que la base se cae al guardar y verifica que la excepción llega con su mensaje original y que `save` sí se intentó una vez. Con una base real sería difícil provocar ese fallo a voluntad; con el mock es una línea.

## Resumen

| Prueba | Qué simula el mock | Qué se verifica |
|---|---|---|
| `shouldRegisterValidPersonWhenNotDuplicated` | `existsById` → `false` | `VALID` y `save` una vez |
| `shouldReturnDuplicatedAndNeverSaveWhenPersonAlreadyExists` | `existsById` → `true` | `DUPLICATED` y `save` nunca |
| `shouldReturnUnderageWithoutTouchingRepository` | nada | `UNDERAGE`, el repositorio no se toca |
| `shouldReturnInvalidAgeWithoutTouchingRepository` | nada | `INVALID_AGE`, el repositorio no se toca |
| `shouldReturnDeadWithoutTouchingRepository` | nada | `DEAD`, el repositorio no se toca |
| `shouldPropagateExceptionThrownByRepositoryOnSave` | `save` lanza excepción | la excepción se propaga |
