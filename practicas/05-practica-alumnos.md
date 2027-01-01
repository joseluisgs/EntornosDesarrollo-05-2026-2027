- [Práctica 5: repositorio de alumnos con jerarquía de tipos](#práctica-5-repositorio-de-alumnos-con-jerarquía-de-tipos)
  - [Contexto: qué hay que modelar](#contexto-qué-hay-que-modelar)
  - [5.1. Diagrama de clases](#51-diagrama-de-clases)
  - [5.2. Diagrama de casos de uso](#52-diagrama-de-casos-de-uso)
  - [5.3. Diagrama de secuencia](#53-diagrama-de-secuencia)
  - [5.4. Diagrama de actividad](#54-diagrama-de-actividad)
  - [5.5. Diagrama de estados](#55-diagrama-de-estados)
  - [Entrega y autocorrección](#entrega-y-autocorrección)


# Práctica 5: repositorio de alumnos con jerarquía de tipos

> 💡 **Punto de partida:** En un centro hay dos clases de alumnado: el que está matriculado en un IES y el que se examina en una sede como alumno libre. ¿Se parecen tanto como para ser la misma clase? ¿O tienen datos que no comparten? Hoy lo decides tú, y después lo dibujas.

> 💡 **Por qué me importa:**
> Los sistemas reales tienen jerarquías de tipos, y un diagrama de clases mal planteado arrastra todos los demás. Si confundes «es un tipo de» con «tiene una parte de», el resto de la práctica sale mal.
>
> 🔗 **Conexión con otros puntos:** El **Punto 04 de la UD04** (herencia frente a composición) es la clave de este ejercicio; los **Puntos 02 a 06 de esta UD** te dan los cuatro diagramas de comportamiento. El código de esta práctica ya existe en la asignatura de Programación (práctica 6), así que aquí solo modelas.

En esta práctica modelas el **repositorio de alumnos** que montaste en Programación: una jerarquía de alumnos, un repositorio tras interfaz, un validador y un CRUD con dos versiones de comunicación de errores.

**Objetivos de aprendizaje:**

- Modelar una jerarquía de tipos (clase base y subclases) en un diagrama de clases
- Traducir un CRUD a casos de uso, secuencia, actividad y estados (CCEE b a h)
- Representar en el diagrama las dos formas de comunicar el error: excepción y `Result`
- Coherenciar los cinco diagramas entre sí (trazabilidad, Punto 07)

## Contexto: qué hay que modelar

El sistema gestiona alumnado de un centro educativo con **dos tipos** de alumno:

- **Alumno ordinario:** está matriculado en un IES y tiene centro y curso.
- **Alumno libre:** se examina en una sede y tiene fecha de examen, que debe ser **posterior a hoy**.

Ambos comparten identificador (`Id`), DNI, nombre completo y nota. El repositorio guarda los alumnos en un array con lógica de acordeón (las bajas dejan hueco y se recolocan), tras una interfaz, y un validador comprueba las reglas antes de persistir. Las operaciones pueden fallar de cuatro formas: alumno no existente, DNI duplicado, errores de validación y tipo no soportado.

> 📝 **Nota:** las dos versiones del código (A con excepciones, B con `Result`) comparten el 99 % de la lógica: solo cambia **cómo vuelve el error**. Eso es lo que tienes que reflejar en los diagramas sin duplicar el resto.

📌 **Ejemplo real:** El portal de **matriculación de un centro distingue** al alumno ordinario del alumno libre porque necesitan formularios distintos: a uno le pides el IES y al otro la sede de examen. Si el sistema solo tuviera una clase «Alumno», esos campos estarían vacíos para la mitad de los usuarios.

## 5.1. Diagrama de clases

**Tarea:** dibuja la jerarquía completa con sus relaciones.

Elementos que deben aparecer (código en la práctica 6 de Programación):

- `Alumno` como clase base con `Id`, `Dni`, `NombreCompleto` y `Nota`.
- `AlumnoOrdinario` y `AlumnoLibre` como subclases, cada una con **sus propios** datos (`Centro` y `Curso`; `Sede` y `FechaExamen`).
- El repositorio `IRepositorioAlumnos` con sus operaciones CRUD, su implementación y el validador.
- La jerarquía de errores `AlumnoError` **`closed`** (no `abstract`: el compilador obliga a manejar cada hoja) con sus hojas (`AlumnoNoExiste`, `DniDuplicado`, `ErroresValidacion`, `TipoNoSoportado`).

**Pistas:**

- La relación entre `Alumno` y sus subclases es de **generalización** (flecha de triángulo hueco).
- El repositorio **depende** de la interfaz, no de la implementación: dibuja la interfaz y la flecha de dependencia.
- Marca en el diagrama cuál es la **versión A** (excepciones) y cuál la **versión B** (`Result`) si decides mostrar las dos.

## 5.2. Diagrama de casos de uso

**Tarea:** identifica actores y casos de uso del CRUD de alumnado.

**Pistas:**

- **Actores:** la persona que gestiona el alumnado (administrador o profesor).
- **Casos de uso:** añadir alumno, listar, buscar por DNI, actualizar, eliminar y validar alumno.
- `Añadir alumno` **incluye** validar (`include`); si modelas el alta por tipo, puede haber especialización.
- El `include` va del base al incluido y el `extend` del opcional al base: revisa el Punto 02 antes de dibujar.

## 5.3. Diagrama de secuencia

**Tarea:** dibuja la secuencia de **añadir un alumno**, cubriendo los errores.

**Pistas:**

- Participantes: `Programa`, `Servicio`, `Validador`, `Repositorio` y el almacén.
- Usa `alt` para: tipo ordinario frente a tipo libre, y para cada error posible (validación, DNI duplicado).
- Los errores vuelven como **retornos tipados** (`AlumnoError.ErroresValidacion`): es el patrón `Result` del Punto 04, sección 4.7.
- Si el alumno es de tipo libre, añade la comprobación de que `FechaExamen` es posterior a hoy.

## 5.4. Diagrama de actividad

**Tarea:** dibuja el flujo del alta de un alumno, con decisiones.

**Pistas:**

- Inicio → elegir tipo → pedir datos comunes → pedir datos específicos del tipo → validar → persistir → fin.
- Cada regla de validación fallida es un **rombo** que lleva a la corrección de datos (bucle) o al alta cancelada.
- Si hay dos tipos de alumno, plantea si conviene una **bifurcación** (se piden los dos juegos de datos) o dos ramas encadenadas: razona la decisión.

## 5.5. Diagrama de estados

**Tarea:** dibuja el ciclo de vida de un **registro de alumno** en el sistema.

**Pistas:**

- Estados: `Nuevo` (creado en memoria, sin persistir), `Activo`, `Modificando` y `Eliminado`.
- Eventos: validar, guardar, actualizar y eliminar.
- La validación fallida lleva de `Nuevo` a `Cancelado`: dibuja esa rama, es la que más se olvida.
- Añade estados inicial y final, y comprueba que ningún estado quede aislado.

## Entrega y autocorrección

**Entrega:** cinco diagramas con el nombre del sistema y tu nombre.

**Checklist de autocorrección:**

- [ ] ¿Las subclases llevan **sus** datos y no los de la base?
- [ ] ¿El repositorio se dibuja tras su interfaz, no contra la implementación?
- [ ] ¿El `alt` de la secuencia cubre los cuatro errores del enunciado?
- [ ] ¿La guarda de `FechaExamen` aparece en el diagrama que corresponde?
- [ ] ¿Los cinco diagramas usan los mismos nombres para lo mismo?

📌 **Ejemplo real:** En **Amazon**, un vendedor particular y una empresa oficial comparten datos (nombre, valoración, historial) pero cada uno tiene los suyos (CIF frente a cuenta bancaria). Si modelaras una sola clase, uno de los dos llevaría campos vacíos: exactamente el problema que evitas con la jerarquía.

> 💡 **Buenas prácticas para esta práctica:**
> - **Decide la jerarquía en papel antes de dibujar.** Pregunta «¿es un tipo de o tiene una parte de?» y tendrás la respuesta.
> - **Los errores van en su propia carpeta.** En el diagrama, `AlumnoError` no se mezcla con las clases de negocio.
> - **Dibuja el CRUD completo.** Un CRUD a medias no sirve para comprobar la trazabilidad.
> - **Compara con el compañero.** Si dos jerarquías distintas salen del mismo enunciado, discutidlo: eso es análisis.

**Resumen del punto:**

| Diagrama | Pregunta que responde | Qué añade esta práctica |
|----------|----------------------|-------------------------|
| **Clases** | ¿Qué tiene el sistema y cómo se relaciona? | Jerarquía de tipos e interfaces |
| **Casos de uso** | ¿Qué hace el sistema para el usuario? | El CRUD completo |
| **Secuencia** | ¿En qué orden hablan los objetos? | Los cuatro errores tipados |
| **Actividad** | ¿Cuál es el flujo de trabajo? | Las decisiones de validación |
| **Estados** | ¿Cómo cambia un registro? | El alta, la modificación y la baja |

> 💡 **¿Qué viene después?** Con las dos prácticas tienes el repertorio completo: vuelve al **Punto 07: trazabilidad** y comprueba con sus matrices que tus diagramas cuadran entre sí. Las soluciones están en `ejemplos/alumnos/README.md`.
