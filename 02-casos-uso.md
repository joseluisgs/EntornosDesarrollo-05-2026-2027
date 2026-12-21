- [2. Diagramas de casos de uso (UML Use Case)](#2-diagramas-de-casos-de-uso-uml-use-case)
  - [2.1. Simbología y notación UML](#21-simbología-y-notación-uml)
    - [Elementos básicos](#elementos-básicos)
  - [2.2. La frontera entre análisis y diseño: los RF](#22-la-frontera-entre-análisis-y-diseño-los-rf)
  - [2.3. Tipos de actores: ¿quién interactúa con el sistema?](#23-tipos-de-actores-quién-interactúa-con-el-sistema)
    - [Actores válidos](#actores-válidos)
    - [Contraejemplos: lo que NO es un actor](#contraejemplos-lo-que-no-es-un-actor)
  - [2.4. El anti-patrón de gestionar: por qué ser específico](#24-el-anti-patrón-de-gestionar-por-qué-ser-específico)
  - [2.5. Relaciones críticas: include y extend](#25-relaciones-críticas-include-y-extend)
    - [La relación include (obligatoriedad)](#la-relación-include-obligatoriedad)
    - [La relación extend (opcionalidad y variantes)](#la-relación-extend-opcionalidad-y-variantes)
  - [2.6. Ejemplo maestro integrador: sistema de ventas](#26-ejemplo-maestro-integrador-sistema-de-ventas)
    - [Representación en ASCII (referencia original)](#representación-en-ascii-referencia-original)
    - [Diagrama en Mermaid (alternativa visual)](#diagrama-en-mermaid-alternativa-visual)
    - [Relaciones del ejemplo maestro](#relaciones-del-ejemplo-maestro)
  - [2.7. Contraejemplos: lo que NO es un caso de uso](#27-contraejemplos-lo-que-no-es-un-caso-de-uso)


# 2. Diagramas de casos de uso (UML Use Case)

> 💡 **Punto de partida:** Si tuvieras que contarle a tu familia, sin enseñar ni una sola línea de código, qué hace la app de una tienda online, ¿qué dibujarías: un montón de botones o un mapa de lo que la gente puede hacer y quién lo hace?

> 💡 **¿Por qué me importa?**
> Un caso de uso vago ("Gestionar productos") obliga al programador a decidir por su cuenta qué significa gestionar, y el cliente acaba aprobando un sistema que no es el que quería. Este mapa es el primer entregable que el cliente entiende y firma antes de que exista una línea de C#.
>
> 🔗 **Conexión con otros puntos:** En el **Punto 01 de la UD05** clasificaste los diagramas de comportamiento y viste los casos de uso como el primer paso del modelado dinámico. Aquí los interpretamos a fondo (CCEE b): simbología, tipos de actores y relaciones `include`/`extend`. En el **Punto 03** redactaremos la narrativa de cada caso de uso y en el **Punto 04** pasaremos a los diagramas de secuencia.

En el Punto 01 identificaste qué es un diagrama de casos de uso y para qué sirve. Ahora vamos a dibujarlo bien: la simbología exacta de UML, quién puede ser actor, qué nombres NO acepta un caso de uso y cómo se conectan entre sí con `include` y `extend`.

**Objetivos de aprendizaje:**

- Interpretar la simbología UML de un diagrama de casos de uso (CCEE b)
- Distinguir el análisis (qué quiere el usuario) del diseño (cómo se agrupa para programarlo)
- Identificar los tipos válidos de actores y descartar los falsos actores
- Evitar el anti-patrón "Gestionar" nombrando casos de uso específicos con verbo en infinitivo
- Diferenciar `include` de `extend` y dibujar cada flecha en la dirección correcta
- Interpretar un diagrama integrador completo del sistema de ventas (CCEE b)

El diagrama de casos de uso es el puente definitivo entre el **análisis de requisitos** y el **diseño del sistema**: nos permite visualizar **qué** hará el sistema sin entrar todavía en **cómo** lo programaremos.

> 💡 **Analogía:** Imagina que diseñas un sistema de gestión hotelero. El diagrama de casos de uso es como el folleto del hotel para los clientes: muestra qué servicios ofrece (check-in, check-out, reserva de habitaciones, servicio de habitaciones) y quiénes pueden usarlos (huésped, recepcionista, servicio de limpieza). No muestra cómo funciona internamente el programa.

> 📝 **Nota:** El diagrama de casos de uso es el único diagrama UML que se puede enseñar al cliente sin que se asuste. Es lenguaje de negocio, no técnico.

## 2.1. Simbología y notación UML

Aunque en herramientas como **Mermaid** o **Rider** la representación se adapta al entorno digital, el estándar UML define símbolos específicos que todo analista debe conocer.

### Elementos básicos

Los cuatro elementos que aparecen en cualquier diagrama de casos de uso son estos:

**Representación en ASCII:**

```text
  ACTOR             ASOCIACIÓN          CASO DE USO           LÍMITE SISTEMA
    (o)               --->              (   )                    +----+
      |                               |                          |    |
      |                               v                          | CU |
      +------------------------------------------------>        +----+
```

| Elemento           | Símbolo | Descripción                               |
| ------------------ | ------- | ----------------------------------------- |
| **Actor**          | (o)     | Rol externo que interactúa con el sistema |
| **Asociación**     | --->    | Línea que conecta actor con caso de uso   |
| **Caso de uso**    | (  )    | Función del sistema (verbo en infinitivo) |
| **Límite sistema** | +--+    | Rectángulo que agrupa casos de uso        |

1. **El actor (el "muñeco de palo" o *stick man*):** representa un rol externo al sistema. No es una persona física, sino una entidad que interactúa con el software.
2. **El caso de uso (el óvalo):** representa una función o unidad de trabajo que el sistema realiza para un actor. Siempre se nombra con un **verbo en infinitivo** (por ejemplo, *Pagar*, *Validar usuario*).
3. **El límite del sistema (el rectángulo):** define qué está dentro de nuestra aplicación y qué es externo. Los casos de uso van dentro; los actores van fuera.
4. **La línea de asociación:** una línea sólida que conecta al actor con el caso de uso e indica interacción.

> ⚠️ **Advertencia:** Poner el actor **dentro** del límite del sistema. Los actores son externos por definición: si entra en el rectángulo, estás describiendo una clase interna, no un usuario.

## 2.2. La frontera entre análisis y diseño: los RF

Los **requisitos funcionales (RF)** son los servicios que el cliente pide ("El sistema debe permitir pagar con PayPal"). El diagrama de casos de uso toma esos RF y los organiza en un mapa de acciones.

> 📝 **Nota:** El análisis identifica **qué** quiere el usuario. El diseño decide **cómo** se agrupan esas acciones para luego crear los métodos en nuestras clases.

* **Análisis:** identificamos qué quiere el usuario.
* **Diseño:** decidimos cómo se agrupan esas acciones para luego crear los métodos en nuestras clases.

> 💡 **Analogía:** Cuando vas a un restaurante, le dices al camarero "quiero una paella" (requisito funcional = caso de uso). No le dices "coge la olla, pon agua, enciende el fuego..." (eso es código). El camarero traduce tu solicitud al equipo de cocina.

> 💡 **Consejo:** En el enunciado de un ejercicio, cada frase que empiece por "El sistema debe..." es un candidato a RF y, por tanto, a un caso de uso. Márcalas antes de dibujar nada.

## 2.3. Tipos de actores: ¿quién interactúa con el sistema?

Un actor no es "una persona": es cualquier rol externo que intercambia información con el sistema. Veamos primero los tipos válidos y después los que parecen actores pero no lo son.

### Actores válidos

* **Humanos:** usuarios que desempeñan un rol (*Administrador*, *Cliente*, *Alumno*).
* **Sistemas externos:** aplicaciones que nuestro software necesita. **PayPal** es el ejemplo perfecto: es un actor externo porque nuestro sistema no lo controla, solo le envía datos y espera una respuesta.
* **Dispositivos:** un sensor de temperatura, un lector de huellas o una impresora de tickets.

El siguiente diagrama resume los tres tipos de actor que sí puedes dibujar:

```mermaid
graph TD
    A["Actor (rol externo)"] --> H["Humano<br/>Cliente, Administrador"]
    A --> S["Sistema externo<br/>PayPal, pasarela de pago"]
    A --> D["Dispositivo<br/>sensor, lector de huellas"]

    style A fill:#607D8B,color:#fff
    style H fill:#4CAF50,color:#fff
    style S fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
```

> 💡 **Analogía:** Los actores en UML son como los personajes de una obra de teatro. Pueden ser humanos (el protagonista, el antagonista), sistemas externos ("el gobierno" que aparece en la trama para sellar documentos) o dispositivos ("el detector de humo" que suena en el tercer acto). Todos interactúan con la historia, aunque no sean personas de carne y hueso.

### Contraejemplos: lo que NO es un actor

* **La base de datos propia:** la base de datos está *dentro* del sistema. No es un actor externo.
* **El teclado o el ratón:** son medios físicos, no roles. El actor es el usuario.
* **El programador:** a menos que el sistema sea para programadores, ellos no interactúan con el software en producción.

> ⚠️ **Advertencia:** La base de datos **no** es un actor. Si la pones como actor, estás diciendo que tu base de datos toma decisiones por sí misma, lo cual es un error de diseño conceptual.

> 💡 **Truco:** Regla del pulgar: si algo está **dentro** de tu aplicación (clases que tú programas), no es actor. Si algo está **fuera** (usuarios, servicios externos, dispositivos), sí puede ser actor.

## 2.4. El anti-patrón de gestionar: por qué ser específico

Es un error grave dibujar un óvalo que diga **"Gestionar productos"**.

> 📝 **Nota:** He visto cientos de exámenes donde aparece "Gestionar X". ¡Es demasiado vago! Un caso de uso debe ser una acción específica que el usuario puede explicar en una frase.

* **El problema:** ¿qué significa gestionar? ¿Incluye borrar? ¿Incluye cambiar el precio? "Gestionar" no es un requisito funcional atómico.
* **La solución:** descomponerlo en acciones reales. Si el usuario ve un botón de "Eliminar", el caso de uso es **"Eliminar producto"**.

> ❌ **Malo:** «Gestionar productos» · «Administrar usuarios» · «Controlar inventario»
>
> ✅ **Bien:** «Crear producto» · «Modificar producto» · «Eliminar producto» · «Buscar producto»

> 💡 **Consejo:** Pregúntate "¿puede el usuario describir esta acción en una frase simple?". Si la respuesta es "más o menos", probablemente esté demasiado abstracto y haya que descomponerlo.

## 2.5. Relaciones críticas: include y extend

En UML, la precisión en las flechas define la lógica de tu código futuro. Son dos relaciones con reglas de dirección muy distintas.

### La relación include (obligatoriedad)

Se usa cuando un caso de uso **no puede existir** sin llamar a otro.

> 💡 **Analogía:** Para "Conducir" necesitas obligatoriamente "Obtener carné". No puedes conducir legalmente sin tener el carné: es una relación `include`.

* **Dirección de la flecha:** del caso de uso base al incluido.
* **Lógica:** "para A, necesito obligatoriamente B".
* **Ejemplo:** *Modificar producto* `<<include>>` *Buscar producto* (si no lo encuentro, no puedo modificarlo).

### La relación extend (opcionalidad y variantes)

Se usa para añadir funcionalidades solo si se cumple una condición o para modelar variantes.

> 💡 **Analogía:** El "plato principal" es el caso de uso base. "Añadir bebida" es un `extend` opcional: puedes pedir solo el plato, o plato + bebida, o plato + bebida + postre. Las extensiones son opcionales.

* **Dirección de la flecha:** del caso de uso opcional al caso de uso base (**flecha hacia atrás**).
* **Lógica:** "B puede extender a A si el usuario lo elige".
* **Ejemplo:** *Pago por PayPal* `<<extend>>` *Pagar* (el pago general existe, PayPal es solo una opción).

Para fijar las direcciones, este diagrama enfocado muestra solo las relaciones del sistema de ventas, con las flechas apuntando en la dirección legal:

```mermaid
graph LR
    subgraph Sistema ["Sistema de ventas"]
        CU1["Modificar producto"]
        CU2["Buscar producto"]
        CU3["Realizar pedido"]
        CU4["Pagar"]
        CU5["Pagar con PayPal"]
        CU6["Pagar con transferencia"]
    end

    CU1 -->|"<<include>>"| CU2
    CU3 -->|"<<include>>"| CU4
    CU5 -->|"<<extend>>"| CU4
    CU6 -->|"<<extend>>"| CU4

    style CU1 fill:#2196F3,color:#fff
    style CU2 fill:#4CAF50,color:#fff
    style CU3 fill:#2196F3,color:#fff
    style CU4 fill:#4CAF50,color:#fff
    style CU5 fill:#FF9800,color:#fff
    style CU6 fill:#FF9800,color:#fff
```

> ⚠️ **Advertencia:** Invertir la dirección de las flechas. Recuerda:
> - **include:** base → incluido (obligatorio)
> - **extend:** extensor → base (opcional)

> 🔧 **Truco:** Nemotécnicas para el examen: **I** de **i**nclude = **I** de **i**mprescindible (obligatorio); **E** de **e**xtender = **E** de **e**xtra (opcional).

## 2.6. Ejemplo maestro integrador: sistema de ventas

Vamos a modelar una tienda donde el administrador mantiene el catálogo y el cliente realiza pedidos pagando con diferentes métodos, interactuando con el sistema externo de PayPal. Este ejemplo integra todo lo visto hasta aquí.

### Representación en ASCII (referencia original)

Esta es la representación en texto plano que usábamos como referencia original del ejemplo, antes de pasarla a una herramienta visual:

```text
  ACTOR ADMIN                      SISTEMA                                      ACTOR EXTERNO
 (Stick Man)                      (Boundary)                                     (Sistema API)
      |         /----------\
      +-------> |  Crear   |
      |         \----------/
      |                                              /----------\
      |         /----------\       <<include>>       |  BUSCAR  |
      +-------> |Modificar | ----------------------> | (Común)  |
                \----------/         (flecha a)      \----------/


  ACTOR CLIENTE
      |         /----------\       <<include>>       /----------\
      +-------> | REALIZAR | ----------------------> |  PAGAR   |
                |  PEDIDO  |                         \----------/
                \----------/                              ^
                                                          |
                                            <<extend>>    | (flecha al base)
                                           /--------------+-------------+
                                           |                            |
                                    /--------------\             /--------------\
                                    | PAGO TRANSF. |             | PAGO PAYPAL  | <---> [ PAYPAL ]
                                    \--------------/             \--------------/
```

### Diagrama en Mermaid (alternativa visual)

El mismo ejemplo, ya dibujado con la notación visual de Mermaid para que puedas verlo y editar en tu IDE:

```mermaid
graph LR
    subgraph Sistema
        CU1[Crear]
        CU2[Modificar]
        CU3[Buscar]
        CU4[Realizar Pedido]
        CU5[Pagar]
        CU6[Pago Transf]
        CU7[Pago PayPal]
    end

    ADMIN --> CU1
    ADMIN --> CU2
    CU2 -. include .-> CU3

    CLIENTE --> CU4
    CU4 -. include .-> CU5

    CU6 -. extend .-> CU5
    CU7 -. extend .-> CU5

    PAYPAL --> CU7
```

### Relaciones del ejemplo maestro

La tabla siguiente resume quién hace qué, qué incluye y qué extiende en este sistema de ventas:

| Actor         | Caso de uso base   | Incluye         | Extiende                        |
| ------------- | ------------------ | --------------- | ------------------------------- |
| Administrador | Crear producto     | -               | -                               |
| Administrador | Modificar producto | Buscar producto | -                               |
| Cliente       | Realizar pedido    | Pagar           | -                               |
| -             | Pagar              | -               | Pago PayPal, pago transferencia |
| PayPal (externo) | Pago PayPal     | -               | -                               |

> 📝 **Nota:** Fíjate cómo el administrador solo puede crear y modificar productos (eliminarlos también sería correcto añadirlo). El cliente puede realizar pedidos. El caso de uso *Pagar* está **incluido** dentro de *Realizar pedido* porque no tiene sentido pedir sin pagar. Los diferentes métodos de pago (PayPal, transferencia) **extienden** el caso de uso base *Pagar*.

## 2.7. Contraejemplos: lo que NO es un caso de uso

* **"Introducir password":** no es un objetivo del usuario, es un paso dentro de un caso de uso mayor como *Iniciar sesión*.
* **"Hacer un bucle for":** es implementación técnica, no un caso de uso.
* **"Enviar datos a la base de datos":** los casos de uso hablan de objetivos de negocio, no de movimientos técnicos de bits.

> ⚠️ **Advertencia:** Si tu diagrama muestra un mapa claro de todas las acciones (RF) que el sistema permite, con sus actores correctamente identificados y las flechas de `include` y `extend` apuntando en la dirección legal, tienes la base perfecta para escribir la narrativa del Punto 03 y, después, diseñar los diagramas de secuencia.

📌 **Ejemplo real:** En Amazon, *Realizar pedido* es el caso de uso base e **incluye** obligatoriamente *Pagar*. Añadir un producto a la lista de deseos con cupón o elegir *Pagar con PayPal* son **extensiones**: solo ocurren si el cliente lo elige. Si Amazon hubiera dibujado un "Gestionar compra", nadie sabría si eso significa comprar, devolver o solo mirar.

> 💡 **Buenas prácticas con casos de uso:**
> - **Verbo en infinitivo + objeto y nada de "Gestionar".** Si el usuario no puede contarlo en una frase, descomponlo en Crear, Modificar, Eliminar y Buscar.
> - **Actores solo fuera del rectángulo.** Nada que viva dentro de tu aplicación (ni la base de datos, ni el teclado) es actor.
> - **Flechas en su dirección:** `include` va del base al incluido; `extend` va del opcional al base.
> - **Un caso de uso, un objetivo de negocio.** Los pasos técnicos ("introducir password", "enviar datos") se quedan dentro del flujo, no en el óvalo.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Actor** | Rol externo (humano, sistema externo o dispositivo) que interactúa con el sistema |
| **Caso de uso** | Función del sistema nombrada con verbo en infinitivo, dentro del rectángulo de límite |
| **Requisito funcional (RF)** | Servicio que pide el cliente; el diagrama los agrupa en un mapa de acciones |
| **Análisis vs. diseño** | El análisis dice **qué** quiere el usuario; el diseño decide cómo agruparlo para programarlo |
| **Anti-patrón "Gestionar"** | Demasiado vago; se descompone en Crear, Modificar, Eliminar y Buscar producto |
| **include** | Obligatoriedad: la flecha va del caso base al caso incluido |
| **extend** | Opcionalidad o variante: la flecha va del caso opcional al caso base |
| **Límite del sistema** | Rectángulo que separa lo interno (casos de uso) de lo externo (actores) |
| **Falsos actores** | La base de datos propia, el teclado y el programador no son actores |

> 💡 **¿Qué viene después?** En el **Punto 03: documentación narrativa de casos de uso** convertiremos cada óvalo de este mapa en una especificación escrita: actores, precondiciones, flujo principal, excepciones y postcondiciones, con la plantilla oficial que entenderá el programador.
