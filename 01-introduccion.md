- [1. Introducción: el sistema en movimiento](#1-introducción-el-sistema-en-movimiento)
  - [1.1. Del «qué es» (clases) al «cómo funciona» (comportamiento)](#11-del-qué-es-clases-al-cómo-funciona-comportamiento)
  - [1.2. Clasificación de diagramas de comportamiento](#12-clasificación-de-diagramas-de-comportamiento)
    - [Taxonomía de diagramas UML](#taxonomía-de-diagramas-uml)
    - [Los cuatro diagramas que estudiaremos](#los-cuatro-diagramas-que-estudiaremos)
  - [1.3. Importancia del modelado dinámico: evitar el código espagueti](#13-importancia-del-modelado-dinámico-evitar-el-código-espagueti)
  - [1.4. El concepto de mensaje y evento](#14-el-concepto-de-mensaje-y-evento)
    - [Ejemplo en ASCII: flujo de login](#ejemplo-en-ascii-flujo-de-login)
  - [1.5. Herramientas: la potencia de Mermaid](#15-herramientas-la-potencia-de-mermaid)
    - [Tipos de diagramas que usaremos](#tipos-de-diagramas-que-usaremos)
    - [Ejemplo básico de casos de uso en Mermaid](#ejemplo-básico-de-casos-de-uso-en-mermaid)
    - [Ejemplo básico de secuencia en Mermaid](#ejemplo-básico-de-secuencia-en-mermaid)
    - [Ejemplo básico de estados en Mermaid](#ejemplo-básico-de-estados-en-mermaid)
  - [1.6. Otras herramientas](#16-otras-herramientas)


# 1. Introducción: el sistema en movimiento

> 💡 **Punto de partida:** En la UD04 dibujaste la "foto" del sistema: qué clases hay, qué atributos tienen y cómo se relacionan. Pero piensa en Netflix: cuando pulsas «Reproducir», ¿qué ocurre exactamente entre tu móvil, el servidor y la base de datos? ¿Y si tu suscripción ha caducado a mitad de la película? La foto no lo cuenta. Ese es el trabajo de esta unidad: hacer el **vídeo**.

> 💡 **¿Por qué me importa?**
> Un sistema sin comportamiento es un plano sin instrucciones de montaje: tienes todas las piezas, pero nadie sabe en qué orden encajarlas. Si solo diseñas clases, el programador inventará la lógica por su cuenta y cada uno la inventará distinta.
>
> 🔗 **Conexión con otros puntos:** En el **Punto 01 de la UD04** aprendiste qué es una clase y por qué se modela antes de programar. Aquí pasamos del *qué existe* al *qué ocurre*: mensajes, eventos y cambios de estado. En los **Puntos 02 a 06** dibujarás los cuatro diagramas de comportamiento, y en el **Punto 07** comprobarás que todos dicen lo mismo.

En la unidad anterior diseñamos la **estructura** del software, el esqueleto. Ahora vamos a darle vida: el **diseño dinámico** o de **comportamiento** responde a la pregunta **¿qué sucede cuando el usuario pulsa un botón?** Aquí modelamos la lógica, el orden de las llamadas y los cambios de estado de los objetos.

**Objetivos de aprendizaje:**

- Distinguir el diseño estático (clases) del diseño dinámico (comportamiento)
- Reconocer los tipos de diagramas de comportamiento de UML y para qué sirve cada uno (CCEE a)
- Explicar por qué modelar el comportamiento antes de programar ahorra errores
- Diferenciar un **evento** de un **mensaje** y reconocerlos en un diagrama
- Preparar el entorno de Mermaid para dibujar diagramas de comportamiento

Si el diagrama de clases es el plano estructural, el diagrama de comportamiento es el manual de uso. En este primer punto preparas el terreno: qué vamos a dibujar, por qué y con qué herramientas.

## 1.1. Del «qué es» (clases) al «cómo funciona» (comportamiento)

Para entender la diferencia, comparemos dos formas de explicar lo mismo:

* **Diagrama de clases (estático):** es el plano de un coche. Nos dice que tiene un motor, cuatro ruedas y un volante.
* **Diagramas de comportamiento (dinámico):** es el manual de conducción. Nos dice que para arrancar hay que girar la llave (evento), que el motor pasa de *Apagado* a *Ralentí* (estado) y que el combustible fluye hacia los cilindros (interacción).

> 💡 **Analogía:** Imagina que explicas a alguien cómo se hace una tortilla de patatas y nunca ha cocinado. Primero cuentas los ingredientes (estructura = clases) y luego el proceso paso a paso: se pelan las patatas, se fríen, se baten los huevos, se dan la vuelta (comportamiento = diagramas dinámicos). Si te saltas una parte, la tortilla no sale.

> 💡 **Consejo:** En un examen, si te piden «diseñar el sistema», necesitas **ambos** tipos de diagramas. Los de clases muestran el **qué** y los de comportamiento muestran el **cómo**.

> ⚠️ **Advertencia:** Muchos estudiantes solo dibujan clases y se olvidan del comportamiento. Un sistema sin comportamiento es como un libro sin historia: tiene páginas, pero no pasa nada.

**Regla de oro:** si el diagrama de clases es el **sustantivo** (Coche, Usuario, Factura), el diagrama de comportamiento es el **verbo** (Arrancar, Login, CalcularTotal).

| Diseño estático | Diseño dinámico |
|-----------------|-----------------|
| **Qué responde** | ¿Qué objetos hay? | ¿Qué ocurre y en qué orden? |
| **Diagrama típico** | Clases, objetos | Secuencia, estados, actividades |
| **Se parece a** | El plano de una casa | El guion de una película |
| **Si lo omites** | El programador inventa los datos | El programador inventa la lógica |

## 1.2. Clasificación de diagramas de comportamiento

UML 2.5 define catorce diagramas en total y los reparte en dos grandes familias. Estudiarlos todos de golpe sería un error: aquí nos centramos en los que modelan el comportamiento.

### Taxonomía de diagramas UML

El siguiente esquema muestra la clasificación completa; fíjate en que los casos de uso aparecen en la familia de comportamiento porque describen **qué hace** el sistema, no cómo está construido.

```mermaid
graph TD
    A["Diagramas UML"] --> B["Estructurales (estática)"]
    A --> C["Comportamiento (dinámica)"]

    B --> B1["Clases"]
    B --> B2["Objetos"]
    B --> B3["Paquetes"]
    B --> B4["Componentes"]
    B --> B5["Despliegue"]
    B --> B6["Estructura compuesta"]
    B --> B7["Perfiles"]

    C --> C1["Casos de uso"]
    C --> C2["Actividad"]
    C --> C3["Secuencia"]
    C --> C4["Comunicación"]
    C --> C5["Tiempo"]
    C --> C6["Visión general de interacción"]
    C --> C7["Máquina de estados"]

    style A fill:#2196F3,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#FF9800,color:#fff
    style B1 fill:#9C27B0,color:#fff
    style B2 fill:#9C27B0,color:#fff
    style B3 fill:#9C27B0,color:#fff
    style B4 fill:#9C27B0,color:#fff
    style B5 fill:#9C27B0,color:#fff
    style B6 fill:#9C27B0,color:#fff
    style B7 fill:#9C27B0,color:#fff
    style C1 fill:#4CAF50,color:#fff
    style C2 fill:#4CAF50,color:#fff
    style C3 fill:#4CAF50,color:#fff
    style C4 fill:#4CAF50,color:#fff
    style C5 fill:#4CAF50,color:#fff
    style C6 fill:#4CAF50,color:#fff
    style C7 fill:#4CAF50,color:#fff
```

> 📝 **Nota:** De los catorce diagramas, solo siete son de comportamiento y de ellos trabajaremos cuatro en profundidad. Los demás (comunicación, tiempo, visión general de interacción) se usan en sistemas muy concretos y con la base que tengas aquí podrás leerlos sin problema.

### Los cuatro diagramas que estudiaremos

1. **Diagramas de casos de uso:** modelan **qué** hace el sistema desde el punto de vista del usuario (requisitos). Punto 02.
2. **Diagramas de secuencia:** modelan **cómo** colaboran los objetos entre sí para cumplir una tarea, en orden temporal. Punto 04.
3. **Diagramas de estados:** modelan **cómo cambia** un objeto a lo largo de su vida (ciclo de vida). Punto 05.
4. **Diagramas de actividad:** modelan **un flujo de trabajo** completo con decisiones y ramas paralelas. Punto 06.

> 💡 **Analogía:** Los casos de uso son el **guión** de la película (qué escenas hay). Los diagramas de secuencia son el **storyboard técnico** (qué objetos aparecen en cada escena y qué se dicen). Los diagramas de estados son la **biografía del personaje** (cómo evoluciona). Y los diagramas de actividad son el **plano de rodaje** (en qué orden se rueda cada toma).

📌 Ejemplo real: **Glovo**. El caso de uso «hacer un pedido» es el guón; la secuencia «el restaurante acepta → el repartidor recoge → se entrega» es el storyboard; el estado del pedido (*pendiente → en preparación → en camino → entregado*) es la biografía; y el flujo de actividades con sus decisiones (¿hay repartidor disponible?) es el plano de rodaje.

## 1.3. Importancia del modelado dinámico: evitar el código espagueti

Muchos programadores cometen el error de saltar directamente al código. El resultado suele ser lógica desordenada y casos de error sin control. Modelar el comportamiento antes nos permite:

* **Identificar métodos ocultos:** si en un diagrama de secuencia vemos que la clase `Pedido` necesita pedirle algo a `Almacen`, acabamos de descubrir un método que debe existir en el diagrama de clases.
* **Detectar errores de flujo:** ¿qué pasa si el pago falla? ¿Y si no hay stock? Esos caminos alternativos se ven claramente antes de escribir una sola línea de C#.
* **Sincronizar al equipo:** el analista que trabaja con casos de uso y el programador que trabaja con secuencias están construyendo lo mismo, y lo comprueban en una matriz de trazabilidad (Punto 07).

> ⚠️ **Advertencia:** el «código espagueti» es cuando tienes condicionales anidados por todas partes, métodos de quinientas líneas y nadie —ni siquiera tú dos semanas después— entiende qué hace el código. El modelado previo evita esto.

El coste de corregir un error crece de forma espectacular según la fase en la que se detecte:

| Fase en la que se detecta el error | Coste relativo |
|------------------------------------|----------------|
| Diseño (en papel) | 1x |
| Código | 5x |
| Pruebas | 10x |
| Producción | 50x |

Por eso modelar antes cuesta tiempo en el papel, pero ahorra dinero en producción.

> 💡 **Truco:** Cuando dices «esto lo miro luego», apunta el caso en una lista de pendientes del diagrama. Un comportamiento no modelado hoy es un bug en producción mañana.

## 1.4. El concepto de mensaje y evento

En los diagramas de comportamiento la comunicación es la clave, y se juega con dos palabras que a menudo se confunden:

| Concepto | Qué es | Ejemplo |
|----------|--------|---------|
| **Evento** | Algo que sucede y dispara una acción | El usuario hace clic, llega un aviso del sistema, caduca la sesión |
| **Mensaje** | Una llamada a un método entre dos objetos | `pedido.CalcularTotal()` |
| **Respuesta** | El resultado que vuelve por el mismo mensaje | `total = 45,90 €` |

> 💡 **Analogía:** En un restaurante, el cliente mira el menú y decide pedir (evento). El camarero va a la cocina y dice «mesa 3, paella» (mensaje). El chef prepara la paella y el camarero la trae (respuesta). Sin eventos no hay acción y sin mensajes no hay comunicación.

### Ejemplo en ASCII: flujo de login

Vamos a ver esos tres conceptos dibujados a mano en un flujo de login, que es el ejemplo más común del día a día: el evento es el clic en «Entrar», el mensaje es la consulta a la base de datos y la respuesta es la confirmación.

```text
  USUARIO              SISTEMA              BASE DE DATOS
    |                    |                        |
    |--- Introduce credenciales ---->             |
    |                    |                        |
    |                    |------- Consultar ----->|
    |                    |                        |
    |                    |<------ Retornar OK ----|
    |                    |                        |
    |<-- Mostrar inicio -|                        |
```

> 💡 **Consejo:** En los diagramas de secuencia los mensajes siempre van de arriba hacia abajo, en orden temporal. El primer mensaje está arriba y el último abajo; si lo lees al revés, has invertido la historia.

En el Punto 04 verás este mismo login dibujado como diagrama de secuencia real de Mermaid, con lifelines y activaciones.

## 1.5. Herramientas: la potencia de Mermaid

Para esta unidad seguiremos usando **Mermaid**, porque genera diagramas profesionales escribiendo código simple. Esto es especialmente útil en el diseño dinámico, donde la lógica cambia a menudo y mover cajas a mano en una herramienta visual se vuelve tedioso.

> 📝 **Nota:** Mermaid vive junto al código: se incrusta en Markdown y se renderiza en GitHub, GitLab, Notion o VS Code sin instalar nada. Por eso es la herramienta preferida para documentación técnica.

### Tipos de diagramas que usaremos

Cada tipo de diagrama tiene su propia palabra clave en Mermaid. Guárdala: es lo primero que escribirás en la práctica.

| Tipo de diagrama | Palabra clave de Mermaid | Documentación |
|------------------|--------------------------|---------------|
| Casos de uso | `graph LR` con `((óvalo))` | https://mermaid.js.org/syntax/flowchart.html |
| Secuencia | `sequenceDiagram` | https://mermaid.js.org/syntax/sequenceDiagram.html |
| Estados | `stateDiagram-v2` | https://mermaid.js.org/syntax/stateDiagram.html |
| Actividad | `flowchart TD` | https://mermaid.js.org/syntax/flowchart.html |

### Ejemplo básico de casos de uso en Mermaid

Este es el esqueleto mínimo de un diagrama de casos de uso: un actor a la izquierda, el límite del sistema como caja contenedora y los casos de uso en óvalos dentro.

```mermaid
graph LR
    Actor["Actor"]

    subgraph Sistema ["Limite del sistema"]
        CU1((Caso de uso 1))
        CU2((Caso de uso 2))
    end

    Actor --> CU1
    Actor --> CU2

    style Actor fill:#2196F3,color:#fff
    style CU1 fill:#4CAF50,color:#fff
    style CU2 fill:#4CAF50,color:#fff
```

> ⚠️ **Advertencia:** la caja del `subgraph` (el límite del sistema) se queda **transparente**; el color va siempre en los nodos de dentro. Si pintas el contenedor, el diagrama se vuelve ilegible porque el fondo funde con sus hijos.

### Ejemplo básico de secuencia en Mermaid

Aquí tienes la plantilla mínima de un diagrama de secuencia: un actor que manda un mensaje, el receptor que se activa y la respuesta que vuelve.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as Sistema
    U->>S: mensaje()
    activate S
    S-->>U: respuesta()
    deactivate S
```

### Ejemplo básico de estados en Mermaid

Y esta es la plantilla mínima de una máquina de estados: un inicio, una transición con su evento y un final.

```mermaid
stateDiagram-v2
    [*] --> EstadoInicial
    EstadoInicial --> EstadoFinal: evento()
    EstadoFinal --> [*]
```

> 🔧 **Truco:** Estas tres plantillas son el «hola mundo» de la unidad. Cópialas en el explorador de Mermaid (https://mermaid.live), cámbiales los nombres y ya tienes diagramas tuyos funcionando.

## 1.6. Otras herramientas

Aunque Mermaid es nuestra herramienta principal, conviene conocer el resto del mercado porque te lo encontrarás en la empresa.

- **Draw.io (diagrams.net):** herramienta gratuita perfecta para bocetos rápidos a mano alzada con el cliente. Exporta en XML y se integra en VS Code, GitHub y Confluence. https://app.diagrams.net/
- **StarUML:** herramienta CASE (*Computer Aided Software Engineering*). No solo dibuja: genera código C# a partir de tus diagramas. Es lo que se usa cuando el diseño debe ser 100 % riguroso. https://staruml.io/
- **Visual Paradigm y Lucidchart:** muy usados en empresas para diagramas colaborativos en la nube, con edición en tiempo real para varios participantes.

> ⚠️ **Advertencia:** StarUML genera código, pero ese código suele necesitar refactorización. No confíes ciegamente en la generación automática: el código generado es un punto de partida, no el producto final.

> 💡 **Consejo:** si el enunciado del examen te pide «haz el diagrama», Mermaid basta. Si te pide «herramienta CASE», habla de StarUML o Visual Paradigm.

📌 **Ejemplo real:** Cuando **Amazon** rediseña su proceso de checkout, el equipo dibuja primero el flujo de actividades (¿qué pasos hay?), luego la secuencia de mensajes (¿quién le dice qué a quién?) y solo después toca el teclado. Ese orden es exactamente el que vas a seguir en esta unidad: primero el papel, luego el código.

> 💡 **Buenas prácticas para empezar la unidad:**
> - **Elige el tipo de diagrama antes que la herramienta:** define qué quieres contar (requisito, orden temporal, ciclo de vida o flujo) y luego dibuja.
> - **Dibuja en papel antes de Mermaid:** el algoritmo se diseña en papel; la herramienta solo lo pone bonito.
> - **Empieza siempre por el límite del sistema o por el inicio del flujo:** así nada se queda fuera.
> - **Revisa los nombres:** un mensaje llamado `proceso2` no le dice nada a nadie; usa verbos (`calcularTotal`, `validarStock`).

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Diseño estático** | Qué objetos y relaciones tiene el sistema: el plano (clases) |
| **Diseño dinámico** | Qué ocurre y en qué orden cuando el sistema funciona |
| **Casos de uso** | Qué hace el sistema para el usuario (requisitos) |
| **Secuencia** | Cómo colaboran los objetos, en orden temporal |
| **Estados** | Cómo cambia un objeto a lo largo de su ciclo de vida |
| **Actividad** | Un flujo de trabajo con decisiones y ramas paralelas |
| **Evento** | Algo que sucede y dispara una acción |
| **Mensaje** | Una llamada a un método entre dos objetos |
| **Mermaid** | Herramienta principal: diagramas escritos en código dentro de Markdown |

> 💡 **¿Qué viene después?** En el **Punto 02: diagramas de casos de uso** empezamos por el primer diagrama de comportamiento: qué hace el sistema desde el punto de vista del usuario, su simbología y sus relaciones `include` y `extend`.
