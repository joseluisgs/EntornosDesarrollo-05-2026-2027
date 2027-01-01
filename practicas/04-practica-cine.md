- [Práctica 4: el cine con los cinco diagramas](#práctica-4-el-cine-con-los-cinco-diagramas)
  - [Contexto: qué hay que modelar](#contexto-qué-hay-que-modelar)
  - [4.1. Diagrama de clases](#41-diagrama-de-clases)
  - [4.2. Diagrama de casos de uso](#42-diagrama-de-casos-de-uso)
  - [4.3. Diagrama de secuencia](#43-diagrama-de-secuencia)
  - [4.4. Diagrama de actividad](#44-diagrama-de-actividad)
  - [4.5. Diagrama de estados](#45-diagrama-de-estados)
  - [Entrega y autocorrección](#entrega-y-autocorrección)


# Práctica 4: el cine con los cinco diagramas

> 💡 **Punto de partida:** Compras una entrada para una película y te encuentras con que la butaca ya estaba ocupada. ¿Quién lo decidió, en qué orden se comprobó y qué le pasa a esa butaca a partir de ahí? Hoy vas a responder esas tres preguntas dibujando.

> 💡 **Por qué me importa:**
> Hasta ahora has dibujado diagramas sueltos, cada uno por su cuenta. En la empresa no funciona así: el analista entrega **un paquete de diagramas del mismo sistema** que se cuentan la misma historia desde ángulos distintos. Si no cuadran, el proyecto no arranca.
>
> 🔗 **Conexión con otros puntos:** El **Punto 04 de la UD04** te dio el diagrama de clases; los **Puntos 02 a 06 de esta UD** te dieron los cuatro diagramas de comportamiento. Aquí los ensamblas sobre un caso real, el cine, cuyo código ya está escrito en la asignatura de Programación.

En esta práctica vas a modelar **el sistema de un cine** con los cinco diagramas que conoces: clases, casos de uso, secuencia, actividad y estados. Todos parten del mismo enunciado y, por eso, tienen que hablar entre sí (Punto 07: trazabilidad).

**Objetivos de aprendizaje:**

- Modelar la estructura de un sistema con un diagrama de clases completo (CCEE de la UD04)
- Reconocer actores y casos de uso a partir de un enunciado (CCEE b)
- Interpretar y elaborar un diagrama de secuencia con fragmentos `alt` (CCEE c y d)
- Interpretar y elaborar un diagrama de actividad con decisiones (CCEE e y f)
- Interpretar y plantear un diagrama de estados con transiciones y guardas (CCEE g y h)

## Contexto: qué hay que modelar

El cine «Cine Vives» gestiona una sala con butacas numeradas por fila y columna. El sistema debe permitir **comprar una entrada**, **liberar una butaca** ya ocupada, **ver el estado de la sala** y **obtener un informe** de ocupación.

Reglas de negocio:

- Cada butaca tiene una **posición** (fila y columna) y un **estado**: libre, ocupada o fuera de servicio (con su motivo).
- Comprar una entrada obliga a que la butaca esté **libre**; si no lo está, se devuelve un error tipado.
- Liberar una butaca que ya está libre también es un error: no hay nada que devolver.
- Una posición que no existe en la sala es otro error distinto.
- El precio depende del tipo de butaca (el código usa un `abstract` con subtipos).

> 💡 **Consejo:** antes de dibujar nada, subraya en el enunciado los **sustantivos** (candidatos a clase) y los **verbos** (candidatos a método o a caso de uso). Es el paso que te ahorra rehacer el diagrama.

📌 **Ejemplo real:** Cuando compras una entrada en **Codetickets** o en la app de **Netflix**, el sistema comprueba la disponibilidad antes de cobrarte: si la sala estuviera llena, te devolvería un error claro en lugar de cobrarte y fallar después. Ese «comprueba antes de cobrar» es exactamente el `alt` del Punto 04.

## 4.1. Diagrama de clases

**Tarea:** dibuja las clases del sistema con sus atributos, métodos y relaciones.

Elementos que deben aparecer (el código real está en `23-CineResult`, de Programación):

- `Posicion` (fila, columna), `Butaca` (posición y estado), `Entrada` (butaca, fecha, precio) e `Informe`.
- El estado de la butaca se modela como **unión** `Disponibilidad` con sus tres casos: `Libre`, `Ocupada` y `FueraServicio(motivo)`.
- `CineService` con sus operaciones: `OcuparButaca`, `LiberarButaca`, `InformeDeSala`, `HayButacaLibre`…
- La jerarquía de errores `CineError` con sus cuatro hojas (declárala **`closed`**, no `abstract`: así el compilador obliga a manejar cada hoja): `PosicionInvalida`, `ButacaOcupada`, `ButacaLibre` y `ButacaFueraServicio`.

**Pistas:**

- La unión `Disponibilidad` se dibuja como una **clase estereotipada** `«union»` con sus casos como clases hijas.
- `Entrada` **contiene** una `Butaca` (composición: sin butaca no hay entrada); `Posicion` es un valor que `Butaca` lleva dentro.
- `CineService` **depende** de `CineError` (línea de dependencia, no de asociación): solo lo usa como tipo de retorno.
- Marca la visibilidad (`+`, `-`) tal como la usa el código.

## 4.2. Diagrama de casos de uso

**Tarea:** identifica actores y casos de uso, y dibuja las relaciones con la dirección correcta.

**Pistas:**

- **Actores:** el cliente que compra, la persona que libera butacas (taquillero o gestor) y el sistema externo de cobro si decides modelarlo.
- **Casos de uso:** comprar entrada, liberar butaca, ver la sala, obtener informe.
- `Comprar entrada` **incluye** verificar disponibilidad (`include`, flecha del base al incluido).
- Si modelas el cobro como opción, puede ser un **extend** (flecha del opcional al base, al revés).
- Recuerda el anti-patrón «Gestionar»: no pongas `Gestionar butacas`, desglosa.

## 4.3. Diagrama de secuencia

**Tarea:** dibuja la secuencia de **comprar una entrada**, con el camino feliz y los errores.

**Pistas:**

- Participantes: `Programa`, `CineService`, el almacén de butacas y la `Entrada` que se crea.
- Usa un fragmento `alt` con tres ramas: butaca libre (éxito), butaca ocupada y posición inexistente.
- Los errores vuelven como **retornos** (`CineError.ButacaOcupada`), no como excepciones: es el patrón `Result` del Punto 04, sección 4.7.
- Etiqueta los mensajes como métodos reales (`OcuparButaca(posicion)`), no como «comprar».

## 4.4. Diagrama de actividad

**Tarea:** dibuja el flujo de trabajo completo de la compra, con decisiones y sus dos ramas.

**Pistas:**

- Inicio → pedir posición → comprobar que existe → comprobar que está libre → crear la entrada → fin.
- Cada comprobación fallida es un **rombo de decisión** con su rama; las ramas vuelven a un punto común antes del final.
- Si añades el cobro, recuerda del Punto 06 que en la **decisión** sigue una rama y en la **bifurcación** siguen todas.

## 4.5. Diagrama de estados

**Tarea:** dibuja la máquina de estados de una **butaca**.

**Pistas:**

- Estados: `Libre`, `Ocupada` y `FueraServicio`.
- Eventos: comprar entrada, liberar butaca, retirar del servicio y reincorporar.
- Una butaca `FueraServicio` **no** puede pasar a `Ocupada` directamente: dibuja la guarda que lo impide.
- Añade el estado inicial y el final, y revisa que no haya estados huérfanos (a los que no se llega desde ninguno).

## Entrega y autocorrección

**Entrega:** cinco diagramas (uno por fichero o todos en un único Markdown), con el nombre del sistema y tu nombre en cada uno.

**Checklist de autocorrección:**

- [ ] ¿El diagrama de clases tiene todos los métodos que aparecen en el de secuencia?
- [ ] ¿Las flechas `include` y `extend` apuntan en su dirección correcta?
- [ ] ¿El `alt` de la secuencia cubre los tres errores del enunciado?
- [ ] ¿Las decisiones del diagrama de actividad coinciden con los `alt` del de secuencia?
- [ ] ¿La butaca tiene alguna transición prohibida por una guarda?

📌 **Ejemplo real:** En **Glovo**, el mismo pedido aparece en cuatro documentos: el caso de uso «hacer pedido», la secuencia de mensajes con el restaurante, el flujo de actividades del repartidor y el estado del pedido. Si en uno aparece un paso que falta en otro, el equipo lo detecta en la revisión y no en producción.

> 💡 **Buenas prácticas para esta práctica:**
> - **Empieza por las clases.** Si la estructura está bien, los otros cuatro diagramas salen casi solos.
> - **Un sistema, cinco vistas.** No inventes nombres distintos para lo mismo en cada diagrama: se llama `Butaca` en todos.
> - **Dibuja los errores, no solo el éxito.** El camino feliz es la mitad del trabajo.
> - **Revisa la trazabilidad al final.** Cada mensaje de la secuencia debe existir como método en la clase.

**Resumen del punto:**

| Diagrama | Pregunta que responde | CCEE |
|----------|----------------------|------|
| **Clases** | ¿Qué tiene el sistema y cómo se relaciona? | UD04 |
| **Casos de uso** | ¿Qué hace el sistema para el usuario? | b |
| **Secuencia** | ¿En qué orden hablan los objetos y qué pasa si falla? | c, d |
| **Actividad** | ¿Cuál es el flujo de trabajo completo? | e, f |
| **Estados** | ¿Cómo cambia un objeto a lo largo de su vida? | g, h |

> 💡 **¿Qué viene después?** En la **Práctica 5** repites este ejercicio con el **repositorio de alumnos**, donde el modelo incluye una jerarquía de tipos (`AlumnoOrdinario` y `AlumnoLibre`) que añade complejidad al diagrama de clases. Las soluciones están en `ejemplos/cine/README.md`.
