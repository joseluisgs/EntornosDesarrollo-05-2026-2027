- [5. Diagramas de comportamiento: estados (State machine)](#5-diagramas-de-comportamiento-estados-state-machine)
  - [5.1. Simbología y conceptos clave](#51-simbología-y-conceptos-clave)
    - [A) componentes del diagrama de estados en Mermaid](#a-componentes-del-diagrama-de-estados-en-mermaid)
  - [5.2. Un objeto cotidiano: el semáforo](#52-un-objeto-cotidiano-el-semáforo)
    - [A) diagrama del semáforo](#a-diagrama-del-semáforo)
  - [5.3. Ejemplo maestro: el ciclo de vida de un pedido](#53-ejemplo-maestro-el-ciclo-de-vida-de-un-pedido)
    - [A) diagrama en Mermaid](#a-diagrama-en-mermaid)
  - [5.4. Implementación en C# (patrón State y enumerados)](#54-implementación-en-c-patrón-state-y-enumerados)
  - [5.5. Guardas y acciones en las transiciones](#55-guardas-y-acciones-en-las-transiciones)
    - [A) una transición con guarda en Mermaid](#a-una-transición-con-guarda-en-mermaid)
  - [5.6. Estados compuestos (sub-estados)](#56-estados-compuestos-sub-estados)
    - [A) estados compuestos en Mermaid](#a-estados-compuestos-en-mermaid)
  - [5.7. Plantear un diagrama de estados desde cero](#57-plantear-un-diagrama-de-estados-desde-cero)
    - [A) receta en cuatro pasos](#a-receta-en-cuatro-pasos)
    - [B) el préstamo en la biblioteca](#b-el-préstamo-en-la-biblioteca)


# 5. Diagramas de comportamiento: estados (State machine)

> 💡 **Punto de partida:** ¿Por qué una lavadora no te deja abrir la puerta mientras el tambor gira a máxima velocidad? Porque está en un estado en el que esa acción está prohibida. Todo lo que pasa por fases —un pedido, un semáforo, un préstamo de la biblioteca— tiene una "biografía": el diagrama de estados es quien la escribe.

> 💡 **¿Por qué me importa?**
> Si dibujas mal los estados, quien programe implementará transiciones imposibles: pagos de pedidos ya cancelados, envíos de paquetes que nadie preparó o libros prestados que nunca se devolvieron. La simbología de UML no es adorno: es la especificación exacta que llega al código.
>
> 🔗 **Conexión con otros puntos:** En el **Punto 04** modelaste la secuencia de mensajes entre varios objetos: allí mandaba el orden de la conversación. Aquí cambiamos de cámara y nos fijamos en **un solo objeto** y en las fases por las que pasa a lo largo de su vida. En el **Punto 07** verás que cada cambio de estado deja rastro, y que sin trazabilidad no puedes responder a la pregunta «¿en qué momento se canceló este pedido?».

En el Punto 04 aprendiste a dibujar qué objeto le habla a cuándo y en qué orden. Ahora vamos a mirar hacia dentro de un solo objeto: sus estados, los eventos que lo mueven y las condiciones que lo frenan.

**Objetivos de aprendizaje:**

- Conocer la simbología de UML para estados: estado inicial, estado final, transiciones, eventos, guardas y acciones
- Distinguir un evento de una acción dentro de una transición
- Interpretar un diagrama de estados y narrar el ciclo de vida de un objeto (CCEE g)
- Plantear un diagrama de estados sencillo a partir de un enunciado (CCEE h)
- Modelar el ciclo de vida de un pedido con estados simples y estados compuestos
- Implementar estados en C# con un `enum` y comprobaciones antes de cada transición
- Escribir guardas tanto en Mermaid como en código C#

Un objeto sin fases de vida no necesita este diagrama: basta con atributos y métodos. Este tipo de diagrama es imprescindible cuando el objeto **cambia de comportamiento** según dónde esté en su ciclo.

## 5.1. Simbología y conceptos clave

Antes de dibujar nada, hay que dominar el alfabeto. En un diagrama de estados conviven cinco piezas: el estado inicial, los estados, las transiciones, los eventos y las guardas. Vamos a verlas todas montadas en un mismo diagrama para que reconozcas cada una.

### A) componentes del diagrama de estados en Mermaid

El siguiente diagrama muestra el ciclo completo de un pedido y, dentro, un estado compuesto con sus sub-estados. Fíjate en el punto de partida, en las etiquetas de las flechas y en la llave que abre el estado `Pagado`.

```mermaid
stateDiagram-v2
    [*] --> Nuevo: Crear
    Nuevo --> Pagado: Pagar[saldo OK]
    Pagado --> EnPreparacion: Asignar Almacén
    EnPreparacion --> Enviado: Generar Etiqueta
    Enviado --> Entregado: Confirmar Recepción
    Entregado --> [*]
    Nuevo --> Cancelado: Cancelar
    Pagado --> Cancelado: Solicitar Baja
    Cancelado --> [*]

    state Pagado {
        [*] --> EsperandoConfirmacion
        EsperandoConfirmacion --> Confirmado: Confirmar pago
    }
```

Con ese diagrama a la vista, esta es la tabla de simbología que tienes que memorizar:

| Elemento           | Símbolo UML               | Mermaid                         | Descripción                 |
| ------------------ | ------------------------- | ------------------------------- | --------------------------- |
| **Estado Inicial** | &#9679; (círculo relleno) | `[*] -->`                       | Punto de partida del objeto |
| **Estado**         | ⬜ redondeado              | `NombreEstado`                  | Condición del objeto        |
| **Estado Final**   | &#9675; con borde         | `--> [*]`                       | Fin del ciclo de vida       |
| **Transición**     | &#8594; (flecha)          | `EstadoA --> EstadoB: evento()` | Cambio de estado            |
| **Evento**         | texto en flecha           | `: evento()`                    | Qué dispara el cambio       |
| **Guarda**         | corchetes                 | `[condición]`                   | Requisito para el cambio    |
| **Acción**         | slash                     | `/acción()`                     | Qué pasa durante el cambio  |

> 💡 **Consejo:** En Mermaid `stateDiagram-v2` los estados se escriben como texto normal, las transiciones usan `-->`, el estado inicial es `[*]` y el estado final es `--> [*]`. Si memorizas esas cuatro reglas, ya puedes montar cualquier diagrama de examen.

> ⚠️ **Advertencia:** No confundas **evento** con **acción**. El evento es lo que *ocurre* (el usuario paga); la acción es lo que *hacemos* cuando ocurre (registrar la fecha de pago). En el examen es el error más frecuente de este tema.

> 📝 **Nota:** Un objeto solo necesita este diagrama si tiene un ciclo de vida. Un `Pedido`, una `Factura` o un `Usuario` en verificación sí lo necesitan; un `Producto` con precio y descripción probablemente no.

## 5.2. Un objeto cotidiano: el semáforo

Para interpretar un diagrama no hace falta un caso complicado. Empecemos por un objeto que ves todos los días: el semáforo de un cruce. Tiene tres estados claros y un único evento que lo mueve: el paso del tiempo.

### A) diagrama del semáforo

Este es el ciclo completo del semáforo, del que nace al que muere:

```mermaid
stateDiagram-v2
    [*] --> Verde
    Verde --> Amarillo: tiempo expira
    Amarillo --> Rojo: tiempo expira
    Rojo --> Verde: tiempo expira
```

**Cómo se interpreta (CCEE g):** el semáforo nace en `Verde` y solo puede pasar a `Amarillo` cuando transcurre el tiempo; de `Amarillo` salta a `Rojo`, y de `Rojo` vuelve a `Verde`. Fíjate en que **no existe** la transición `Verde --> Rojo`: al no estar dibujada, esa secuencia está prohibida por el modelo. Interpretar un diagrama de estados es exactamente eso: leer los estados y los eventos de las flechas para deducir qué recorridos están permitidos y cuáles no.

> 💡 **Analogía:** Piensa en el lector de música de tu móvil. Empieza `Detenido`; al pulsar reproducir pasa a `Reproduciendo`; si lo frenas va a `Pausado`, y desde `Pausado` puedes volver a `Reproduciendo` o a `Detenido`. Cada botón es un evento, y el diagrama te dice qué botones tienen sentido según dónde estés.

> 📝 **Nota:** En un examen te pueden preguntar «¿se puede ir de `Verde` a `Rojo` directamente?». La respuesta es no: solo se puede recorrer el grafo siguiendo flechas dibujadas.

## 5.3. Ejemplo maestro: el ciclo de vida de un pedido

Modelaremos un sistema donde un pedido pasa por las fases de pago, preparación y envío. Es el ejemplo central de la unidad, porque después lo llevaremos a código C#.

### A) diagrama en Mermaid

Aquí tienes la versión oficial, con dos ramas de salida (cancelación y entrega) para que veas un ciclo de vida real con finales distintos:

```mermaid
stateDiagram-v2
    [*] --> Nuevo: Crear Pedido
    Nuevo --> Pagado: Pagar[saldo OK]
    Nuevo --> Cancelado: Cancelar por Usuario
    Pagado --> EnPreparacion: Asignar Almacén
    EnPreparacion --> Enviado: Generar Etiqueta
    Enviado --> Entregado: Confirmar Recepción
    Entregado --> [*]
    Cancelado --> [*]
```

**Diagrama en ASCII:** la misma idea dibujada con teclado, por si necesitas apuntarla en un examen sin Mermaid. Incluye además el estado `Reembolsado`, que no aparece en el anterior.

```text
   (O) --> [ NUEVO ] --(pagar)--> [ PAGADO ] --(preparar)--> [ EN_PREPARACION ]
            |                       |                               |
       (cancelar)               (cancelar)                      (enviar)
            |                       |                               |
            V                       V                               V
       [ CANCELADO ] <--------- [ REEMBOLSADO ] <----------- [ ENVIADO ]
            |                                                       |
            +----------------------> ( (X) ) <-------(entregar)-----+
```

> 📝 **Nota:** Observa las diferentes formas de llegar al estado final:
> - Por éxito: el pedido llega a `Entregado` y luego termina.
> - Por cancelación: el pedido se cancela antes de prepararse.
> - Por reembolso: si ya estaba pagado, la cancelación implica devolver el dinero.
>
> Un buen diagrama permite **todos** los caminos reales del negocio, no solo el feliz.

> 💡 **Analogía:** Es como rastrear un paquete en una tienda online: «pedido recibido» (`Nuevo`), «pagado» (`Pagado`), «en preparación» (`EnPreparacion`), «enviado» (`Enviado`) y «entregado» (`Entregado`). En cada etapa el paquete —el objeto— está en un estado distinto, y la app te muestra justo ese.

## 5.4. Implementación en C# (patrón State y enumerados)

Para implementar estados de forma profesional solemos usar un `enum` que represente el estado actual y lógica condicional —o el patrón State— que controle las transiciones. El patrón completo lo verás con más profundidad en temas avanzados; aquí nos basta el `enum` y los `if`.

**Código C#:** la clase `Pedido` completa, con su enumerado y un método por cada transición permitida.

```csharp
public enum EstadoPedido {
    Nuevo,
    Pagado,
    EnPreparacion,
    Enviado,
    Entregado,
    Cancelado
}

public class Pedido {
    public int Id { get; private set; }
    public EstadoPedido EstadoActual { get; private set; }

    public Pedido(int id) {
        Id = id;
        EstadoActual = EstadoPedido.Nuevo; // Estado Inicial
    }

    // Transición: Nuevo -> Pagado
    public void Pagar() {
        if (EstadoActual == EstadoPedido.Nuevo) {
            EstadoActual = EstadoPedido.Pagado;
            Console.WriteLine("Pedido pagado con éxito.");
        } else {
            Console.WriteLine("Error: No se puede pagar un pedido en estado " + EstadoActual);
        }
    }

    // Transición: Pagado -> EnPreparacion
    public void Preparar() {
        if (EstadoActual == EstadoPedido.Pagado) {
            EstadoActual = EstadoPedido.EnPreparacion;
            Console.WriteLine("El pedido está ahora en almacén.");
        }
    }

    // Transición: EnPreparacion -> Enviado
    public void Enviar() {
        if (EstadoActual == EstadoPedido.EnPreparacion) {
            EstadoActual = EstadoPedido.Enviado;
            Console.WriteLine("Pedido enviado.");
        }
    }

    // Transición: Cualquier estado inicial -> Cancelado
    public void Cancelar() {
        if (EstadoActual == EstadoPedido.Nuevo || EstadoActual == EstadoPedido.Pagado) {
            EstadoActual = EstadoPedido.Cancelado;
            Console.WriteLine("Pedido cancelado.");
        }
    }
}
```

La diferencia entre hacerlo bien y hacerlo mal cabe en una línea:

```csharp
// ❌ MALO: cambia el estado sin mirar dónde está el objeto
public void PagarSinComprobar() {
    EstadoActual = EstadoPedido.Pagado;
}

// ✅ BUENO: comprueba la transición antes de aplicarla
public void Pagar() {
    if (EstadoActual == EstadoPedido.Nuevo) {
        EstadoActual = EstadoPedido.Pagado;
    }
}
```

> 💡 **Consejo:** Observa que **cada** método de transición comprueba si el objeto está en el estado correcto *antes* de cambiar. Así evitas transiciones ilegales: no puedes enviar algo que nadie ha preparado.

> ⚠️ **Advertencia:** Si no compruebas el estado actual, acabarás con estados imposibles como `PedidoCanceladoYEntregado`. Ese tipo de bug es carísimo de corregir en producción porque los datos ya están guardados así.

> 📝 **Nota:** Fíjate en que el constructor coloca el objeto en su estado inicial (`EstadoPedido.Nuevo`). Si olvidas eso, el pedido arranca con el valor `0` del `enum` por casualidad, no por diseño.

## 5.5. Guardas y acciones en las transiciones

A veces, para pasar de un estado a otro, necesitamos una **guarda**: una condición lógica que se escribe entre corchetes. La transición solo ocurre si la condición se cumple; si no, el objeto se queda donde está.

### A) una transición con guarda en Mermaid

El mismo evento `Verificar` lleva a dos destinos distintos según se cumpla o no la condición:

```mermaid
stateDiagram-v2
    [*] --> Pendiente
    Pendiente --> Validado: Verificar[Stock > 0]
    Pendiente --> Rechazado: Verificar[Stock == 0]
    Rechazado --> [*]
    Validado --> [*]
```

**Código C# de la guarda:** la misma bifurcación escrita en C#. La condición del `if` **es** la guarda del diagrama.

```csharp
public void VerificarStock(int stockDisponible) {
    if (stockDisponible > 0) { // Esta es la Guarda [Stock > 0]
        EstadoActual = EstadoPedido.Validado;
    } else {
        EstadoActual = EstadoPedido.Rechazado;
    }
}
```

> 📝 **Nota:** Las guardas son los filtros de las transiciones. La diferencia entre una y otra versión es exactamente esta:
> - `Pagar` — siempre puedes intentar pagar.
> - `Pagar[saldo OK]` — solo pagas si hay saldo suficiente.

> 💡 **Analogía:** Un ascensor tiene guardas por todas partes: «cerrar puertas» solo funciona si las puertas están **abiertas**, e «ir al piso 5» solo funciona si el ascensor no está **ocupado**. Sin esas condiciones, el sistema se volvería loco.

> ⚠️ **Advertencia:** Una guarda mal escrita deja la transición siempre falsa o siempre verdadera y el objeto queda *atascado*. Después de añadir una guarda, prueba el caso en el que se cumple y el caso en el que no.

## 5.6. Estados compuestos (sub-estados)

Un estado puede contener otros estados. Por ejemplo, `Enviado` podría dividirse en `En Tránsito` y `En Reparto local`: para el cliente sigue estando «enviado», pero internamente pasa por fases con comportamientos distintos.

### A) estados compuestos en Mermaid

Observa la llave que abre y cierra el estado `Enviado`: eso es lo que convierte un estado simple en un estado compuesto.

```mermaid
stateDiagram-v2
    [*] --> Enviado
    Enviado --> EnTransito: Salir Almacén
    EnTransito --> EnReparto: Llegada a Zona
    EnReparto --> Entregado: Cliente recibe
    Entregado --> [*]

    state Enviado {
        [*] --> EnTransito
        EnTransito --> EnReparto
    }
```

**Sub-estados en ASCII:** el mismo contenedor dibujado con llaves de texto, para reconocerlo en un examen a mano alzada.

```text
  +-- [ ENVIADO ] ---------------------------+
  |                                          |
  |  (O) --> [ EN_TRANSITO ] --(llegada)--> [ EN_REPARO ] --+
  |                                          |              |
  +------------------------------------------+              |
                                                             V
                                                       [ ENTREGADO ]
```

> 💡 **Consejo:** Usa estados compuestos cuando un estado principal tenga **sub-fases claramente diferenciadas**. Aquí `Enviado` no es un estado simple: es el contenedor de `EnTransito` y `EnReparto`.

> 📝 **Nota:** Los estados compuestos son opcionales, pero muy útiles en ciclos de vida largos. Un pedido puede pasar días en tránsito y horas en reparto; ambas son fases de «enviado» con características diferentes.

> 💡 **Analogía:** «Viaje a Madrid» es un estado compuesto: primero «en tren», luego «en metro» y por último «caminando al hotel». Todo junto es un solo viaje, pero por dentro tiene sub-estados.

## 5.7. Plantear un diagrama de estados desde cero

Interpretar diagramas es la mitad del trabajo; la otra mitad es **plantearlos**. Afortunadamente, el procedimiento siempre es el mismo y cabe en cuatro pasos.

### A) receta en cuatro pasos

Cuando llegue un enunciado del tipo «modela el estado de un préstamo», sigue esta receta:

1. **Elige el objeto y su ciclo de vida.** Algo que pase por fases claras: un préstamo, un pedido, una máquina de café. Si no hay fases, no hace falta diagrama.
2. **Enumera los estados.** De 3 a 6 como máximo. Empieza por el inicial y termina en el estado estable o en el final. Escribe sustantivos o adjetivos, no verbos.
3. **Escribe los eventos.** Verbos en infinitivo que disparan cambios: `prestar`, `devolver`, `reservar`. Cada evento conecta dos estados.
4. **Añade las guardas solo donde haga falta.** Corchetes `[condición]` únicamente donde sin la condición el negocio se rompería. Si no hace falta, no la pongas.

Esta es la receta resumida en un esquema visual:

```mermaid
graph TD
    P1[1. Elige el objeto] --> P2[2. Lista los estados]
    P2 --> P3[3. Escribe los eventos]
    P3 --> P4[4. Añade las guardas]
    P4 --> P5[Dibujar y recorrer el diagrama]
    style P1 fill:#2196F3,color:#fff
    style P2 fill:#4CAF50,color:#fff
    style P3 fill:#FF9800,color:#fff
    style P4 fill:#9C27B0,color:#fff
    style P5 fill:#607D8B,color:#fff
```

> 💡 **Consejo:** Después de dibujar, **recorre el diagrama con el ratón**: intenta llegar desde el estado inicial a cada uno de los demás. Si alguno queda inalcanzable, te falta un evento; si un estado no tiene salida y no es final, te falta un evento o una guarda.

### B) el préstamo en la biblioteca

Aplicamos la receta a un préstamo de biblioteca. Primero la tabla de decisiones, que es donde se piensa el diagrama antes de dibujarlo:

| Estado | Evento | Guarda | Estado destino |
|--------|--------|--------|----------------|
| **Disponible** | `prestar` | `[quedan ejemplares]` | Prestado |
| **Disponible** | `dar de baja` | `[ejemplar dañado]` | Baja |
| **Prestado** | `devolver` | — | Disponible |
| **Prestado** | `extraviar` | `[plazo vencido]` | Baja |
| **Baja** | — | — | (fin del ciclo) |

Con la tabla hecha, el diagrama se escribe casi solo. Presta atención a las dos guardas: sin ellas, podrías prestar el último ejemplar dos veces.

```mermaid
stateDiagram-v2
    [*] --> Disponible
    Disponible --> Prestado: prestar[quedan ejemplares]
    Disponible --> Baja: dar de baja[ejemplar dañado]
    Prestado --> Disponible: devolver
    Prestado --> Baja: extraviar[plazo vencido]
    Baja --> [*]
```

📌 **Ejemplo real:** Cuando pides comida en Glovo, la app te muestra en tiempo real «buscando repartidor» → «el restaurante lo está preparando» → «en camino» → «entregado», y si el restaurante cancela aparece otra rama con la devolución del dinero. Cada etiqueta que ves en la pantalla es un estado, y cada salto es una transición disparada por un evento: el diagrama de estados que acabas de dibujar es literalmente el motor de esa pantalla.

> 💡 **Buenas prácticas con diagramas de estados:**
> - **Pocos estados y con nombre claro.** Entre 3 y 6; si tienes más de diez, estás modelando detalles, no estados.
> - **Un evento = un verbo en infinitivo.** `Pagar`, `Enviar`, `Cancelar`. Si el nombre no es un verbo, probablemente sea un estado.
> - **Guardas solo donde importan.** Una guarda de más ilegibiliza el diagrama; una de menos permite transiciones imposibles.
> - **Comprueba siempre el estado inicial y el final.** Todo objeto nace en un estado y termina en `[*]` o en un estado estable.
> - **En C#, comprueba antes de cambiar.** Ningún método debe modificar `EstadoActual` sin verificar el estado anterior.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Estado** | Condición en la que se encuentra el objeto en un momento dado |
| **Transición** | Cambio de un estado a otro, disparado por un evento |
| **Evento** | Acción externa que provoca el cambio (`Pagar`) |
| **Guarda** | Condición entre corchetes que debe cumplirse para transicionar |
| **Acción** | Lo que ocurre durante la transición (`/registrar fecha`) |
| **Estado inicial y final** | `[*] -->` para nacer y `--> [*]` para terminar en Mermaid |
| **Estado compuesto** | Estado que contiene sub-estados, p. ej. `Enviado` |
| **`enum` en C#** | Forma habitual de representar el estado actual del objeto |
| **Patrón State** | Alternativa al `enum` cuando cada estado tiene su propia clase |

> 💡 **¿Qué viene después?** En el **Punto 06: diagramas de actividad** veremos otra forma de modelar comportamiento: en lugar de mirar un objeto y sus fases, dibujaremos el flujo de pasos que sigue un proceso con decisiones, bifurcaciones y paralelismos. Los estados te dicen *dónde* está el objeto; la actividad te dice *qué se hace* paso a paso.
