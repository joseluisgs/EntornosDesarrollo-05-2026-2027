- [3. Documentación narrativa: la plantilla de caso de uso](#3-documentación-narrativa-la-plantilla-de-caso-de-uso)
  - [3.1. La abstracción del caso de uso: independencia de la interfaz](#31-la-abstracción-del-caso-de-uso-independencia-de-la-interfaz)
  - [3.2. Importancia de las pre y postcondiciones](#32-importancia-de-las-pre-y-postcondiciones)
    - [Estructura temporal de un caso de uso](#estructura-temporal-de-un-caso-de-uso)
  - [3.3. Control de flujo en excepciones y alternativos](#33-control-de-flujo-en-excepciones-y-alternativos)
    - [Ramificaciones en Mermaid](#ramificaciones-en-mermaid)
  - [3.4. Plantilla oficial de caso de uso](#34-plantilla-oficial-de-caso-de-uso)
  - [3.5. Ejemplo 1: CU-007 (pagar con PayPal y actor externo)](#35-ejemplo-1-cu-007-pagar-con-paypal-y-actor-externo)
  - [3.6. Ejemplo 2: CU-002 (actualizar producto y inclusión obligatoria)](#36-ejemplo-2-cu-002-actualizar-producto-y-inclusión-obligatoria)
  - [3.7. Ejemplo 3: CU-010 (aplicar cupón de descuento y extensión opcional)](#37-ejemplo-3-cu-010-aplicar-cupón-de-descuento-y-extensión-opcional)


# 3. Documentación narrativa: la plantilla de caso de uso

> 💡 **Punto de partida:** Cuando abres la caja de un mueble de IKEA, ¿te bastaría con la foto del mueble montado o necesitas el folleto con los pasos, las advertencias y qué hacer si te sobra un tornillo? Con los casos de uso pasa lo mismo: el óvalo es la foto, la narrativa es el folleto.

> 💡 **¿Por qué me importa?**
> Un error crítico en el desarrollo es pensar que con los óvalos basta: el código no se escribe a partir de un dibujo, sino de la lógica detallada de la interacción. Sin narrativa, cada programador improvisa y el equipo acaba construyendo tres sistemas distintos.
>
> 🔗 **Conexión con otros puntos:** En el **Punto 02 de la UD05** dibujaste el mapa de casos de uso con sus actores y sus flechas `include`/`extend`. Aquí lo convertimos en especificación escrita (CCEE b). En el **Punto 04** pasarás a los diagramas de secuencia, donde cada paso de esta narrativa se convertirá en mensajes entre objetos.

Si el diagrama de casos de uso es el "mapa", la **documentación narrativa** es el "manual de instrucciones". Un caso de uso documentado es el "contrato" entre el analista y el programador: nadie puede programar lo que nadie ha descrito.

**Objetivos de aprendizaje:**

- Escribir una narrativa de caso de uso independiente de la interfaz (CCEE b)
- Redactar precondiciones y postcondiciones en pasado, con el estado del sistema antes y después
- Controlar las excepciones indicando el punto de retorno o el fin del caso de uso
- Completar la plantilla oficial de caso de uso con todos sus campos
- Interpretar tres casos de uso reales: CU-007, CU-002 y CU-010 (CCEE b)

> 💡 **Analogía:** El diagrama de casos de uso es como la imagen de la caja de IKEA (muestra el resultado final). La documentación narrativa es como el folleto de instrucciones paso a paso: explica cómo montar cada pieza y qué pasa si te equivocas.

## 3.1. La abstracción del caso de uso: independencia de la interfaz

Un principio fundamental que debes grabar a fuego es que **el caso de uso es agnóstico a la interfaz**: describe qué ocurre, no dónde se pulsa.

> ⚠️ **Advertencia:** Describir elementos de interfaz de usuario en la narrativa es un error grave. Frases como "hacer clic en el botón rojo", "hacer scroll" o "seleccionar del menú desplegable" rompen la abstracción.

* **No es UI (*user interface*):** en la narrativa **jamás** debemos mencionar elementos concretos de pantalla.
* **Por qué:** un mismo caso de uso (por ejemplo, "Realizar pedido") debe ser válido tanto para una página web, una aplicación móvil, una terminal de comandos (CLI) o un sistema de voz.
* **Cómo escribirlo:** usa términos lógicos y universales: "El actor solicita realizar...", "El actor introduce la información...", "El sistema muestra los resultados...".

> 💡 **Analogía:** Cuando llamas a atención al cliente y dices "quiero darme de baja", no especificas si pulsaste el botón "1" o "2" en el menú de voz. El caso de uso es "Solicitar baja", independientemente del canal (teléfono, web, app).

> 📝 **Nota:** La independencia de la interfaz permite que el mismo caso de uso sirva para:
> - Web
> - App móvil
> - API para otros sistemas
> - Voz (asistentes)
> - Cualquier futuro canal que inventen

## 3.2. Importancia de las pre y postcondiciones

Para que un caso de uso sea riguroso a nivel de ingeniería, debemos definir los estados del sistema **antes** y **después** de ejecutarlo: son las precondiciones y las postcondiciones.

### Estructura temporal de un caso de uso

Un caso de uso se lee en el tiempo como una secuencia de tres tramos: lo que debe cumplirse antes, los pasos del flujo y lo que queda garantizado después.

```mermaid
graph LR
    subgraph PRE ["Precondiciones (antes)"]
        P1["Usuario autenticado"]
        P2["Carrito creado"]
    end

    subgraph FLUJO ["Flujo principal"]
        F1["Paso 1"]
        F2["Paso 2"]
        F3["Paso 3"]
    end

    subgraph POST ["Postcondiciones (después)"]
        Po1["Pedido creado"]
        Po2["Estado: pagado"]
    end

    PRE --> FLUJO --> POST

    style P1 fill:#f44336,color:#fff
    style P2 fill:#f44336,color:#fff
    style F1 fill:#2196F3,color:#fff
    style F2 fill:#2196F3,color:#fff
    style F3 fill:#2196F3,color:#fff
    style Po1 fill:#4CAF50,color:#fff
    style Po2 fill:#4CAF50,color:#fff
```

* **Precondiciones:** son los requisitos que deben cumplirse para que el flujo pueda comenzar. **Se redactan siempre en pasado**, indicando que ya han sucedido.
  * *Ejemplo:* "El administrador se ha autenticado con privilegios de edición".
* **Postcondiciones:** es la garantía de éxito: cómo queda el mundo tras la acción. También **se redactan en pasado**.
  * *Ejemplo:* "Los datos del producto han sido persistidos en el sistema".

> 💡 **Consejo:** Las precondiciones y postcondiciones son obligatorias en cualquier documentación profesional. Si no las pones, el sistema no sabe en qué estado está antes y después de la acción.

## 3.3. Control de flujo en excepciones y alternativos

En las secciones de **excepciones** o **flujos alternativos**, no basta con decir "ocurre un error". Como diseñadores, debemos indicar qué sucede con el hilo de ejecución del caso de uso. Existen dos opciones principales.

### Ramificaciones en Mermaid

Este diagrama muestra las dos salidas posibles de una excepción: reintentar o cancelar, y en cada caso a qué punto se vuelve:

```mermaid
flowchart TD
    A([Inicio]) --> B{¿Error?}
    B -->|Sí| C["Gestionar error"]
    C --> D["Punto de retorno"]
    B -->|No| E([Fin con éxito])
    D --> B2{"¿Cómo continuar?"}
    B2 -->|Opción 1| F["Reintentar"]
    B2 -->|Opción 2| G["Cancelar"]

    style A fill:#4CAF50,color:#fff
    style E fill:#4CAF50,color:#fff
    style C fill:#f44336,color:#fff
    style G fill:#FF9800,color:#fff
    style B fill:#2196F3,color:#fff
    style B2 fill:#2196F3,color:#fff
    style D fill:#9C27B0,color:#fff
    style F fill:#9C27B0,color:#fff
```

1. **Retorno al flujo principal:** se indica a qué paso exacto del flujo principal debe volver el actor una vez corregido el error.
   * *Ejemplo:* "E1: Los datos son inválidos. El sistema informa del error y **regresa al paso 3**".
2. **Terminación del caso de uso:** si el error es insalvable, se indica que el proceso finaliza sin alcanzar la postcondición.
   * *Ejemplo:* "E2: El producto no existe. El sistema informa del error y **fin del caso de uso**".

> ⚠️ **Advertencia:** Un caso de uso sin definir los puntos de retorno es inútil para el programador. No puedes escribir código si no sabes qué hacer cuando falla.

> 💡 **Analogía:** Cuando pides un plato y te dicen "no tenemos", hay dos opciones: volver al paso de "elegir otro plato" (retorno al flujo) o irte del restaurante sin comer (fin del caso de uso). Ambas son válidas, pero el cliente necesita saber qué pasa.

## 3.4. Plantilla oficial de caso de uso

La plantilla oficial es el formato estándar con el que la industria documenta un caso de uso. Cada campo tiene un propósito concreto:

| Campo | Descripción | Ejemplo |
| --- | --- | --- |
| **ID** | Código identificador único | CU-001, CU-002... |
| **Nombre** | Verbo en infinitivo + objeto | "Crear usuario" |
| **Actores** | **Principal:** el que inicia. **Secundarios:** sistemas externos | Cliente (principal), PayPal (secundario) |
| **Descripción** | Objetivo que busca el actor | "Permite al cliente..." |
| **Precondiciones** | Estado necesario previo (**pasado**) | "El usuario se ha autenticado" |
| **Flujo principal** | Pasos numerados alternando actor y sistema | 1. El actor introduce... |
| **Excepciones** | Definición del error + punto de retorno | "E1: error. Regresa al paso 3" |
| **Postcondiciones** | Estado final tras el éxito (**pasado**) | "El usuario ha sido creado" |

> 📝 **Nota:** Esta plantilla es la estándar de la industria. En entornos profesionales, nunca se aprueba un caso de uso sin todos los campos completos. Es tu "contrato" con el cliente.

## 3.5. Ejemplo 1: CU-007 (pagar con PayPal y actor externo)

Este primer ejemplo es un caso de uso con **actor externo**: nuestro sistema conversa con la plataforma de PayPal.

| Campo               | Detalle narrativo                                                                                                                                                                                                                                                                                                                                              |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID**              | CU-007                                                                                                                                                                                                                                                                                                                                                         |
| **Nombre**          | Pagar con PayPal                                                                                                                                                                                                                                                                                                                                               |
| **Actores**         | Cliente (principal), PayPal API (sistema externo)                                                                                                                                                                                                                                                                                                               |
| **Precondiciones**  | El cliente se ha autenticado. El carrito de compra ha sido confirmado.                                                                                                                                                                                                                                                                                         |
| **Flujo principal** | 1. El cliente selecciona PayPal como forma de pago.<br>2. El sistema solicita la autorización a la plataforma de PayPal.<br>3. El cliente se identifica y autoriza el cargo en la plataforma externa.<br>4. La plataforma externa notifica la confirmación de la transferencia al sistema.<br>5. El sistema registra el pago y actualiza el estado del pedido. |
| **Excepciones**     | **E1:** La plataforma externa deniega la transacción por falta de fondos. El sistema notifica el fallo y **el flujo regresa al paso 1** para elegir otro método.<br>**E2:** El cliente cancela la operación en la plataforma externa. **Fin del caso de uso**.                                                                                                 |
| **Postcondiciones** | El pedido ha pasado al estado "Pagado".                                                                                                                                                                                                                                                                                                                         |

> 💡 **Analogía:** Es como llamar a un taxi:
> 1. Pides el taxi (seleccionas PayPal).
> 2. El taxi llega (solicitud al sistema externo).
> 3. Le dices a dónde vas y pagas (autorización).
> 4. El taxi confirma que te lleva (notificación).
> 5. Llegas a tu destino (pedido pagado).
> Si no hay taxi disponible (E1), vuelves a llamar. Si cambias de opinión (E2), te vas andando.

## 3.6. Ejemplo 2: CU-002 (actualizar producto y inclusión obligatoria)

Este segundo ejemplo muestra cómo se narra una relación `include`: el paso 2 ejecuta obligatoriamente otro caso de uso.

| Campo               | Detalle narrativo                                                                                                                                                                                                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID**              | CU-002                                                                                                                                                                                                                                                                                               |
| **Nombre**          | Actualizar producto                                                                                                                                                                                                                                                                                  |
| **Actores**         | Administrador de inventario                                                                                                                                                                                                                                                                          |
| **Precondiciones**  | El administrador se ha autenticado.                                                                                                                                                                                                                                                                  |
| **Flujo principal** | 1. El administrador solicita modificar un producto.<br>2. **El sistema ejecuta el CU-003 (Buscar producto)**.<br>3. El sistema muestra los datos actuales del producto.<br>4. El administrador introduce los nuevos valores.<br>5. El sistema valida los datos.<br>6. El sistema guarda los cambios. |
| **Excepciones**     | **E1:** El producto no es encontrado en el paso 2. El sistema informa y **fin del caso de uso**.<br>**E2:** Los datos introducidos en el paso 4 son inválidos. El sistema indica los errores y **regresa al paso 4**.                                                                                |
| **Postcondiciones** | La información del producto ha sido actualizada en la base de datos.                                                                                                                                                                                                                                 |

> 📝 **Nota:** Fíjate en el paso 2: se menciona explícitamente otro caso de uso (CU-003 Buscar producto). Esto es una relación `<<include>>` en el diagrama. Si no puedes modificar un producto que no has buscado antes, la búsqueda está incluida obligatoriamente.

## 3.7. Ejemplo 3: CU-010 (aplicar cupón de descuento y extensión opcional)

Este último ejemplo documenta una **extensión**: el caso de uso solo aparece si el cliente lo elige, y el flujo base sigue funcionando sin él.

| Campo               | Detalle narrativo                                                                                                                                                                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ID**              | CU-010                                                                                                                                                                                                                                                                                                                         |
| **Nombre**          | Aplicar cupón de descuento                                                                                                                                                                                                                                                                                                     |
| **Actores**         | Cliente                                                                                                                                                                                                                                                                                                                        |
| **Descripción**     | Permite reducir el importe total. **Extiende al CU-004 (Realizar pedido).**                                                                                                                                                                                                                                                    |
| **Precondiciones**  | El cliente se encuentra en el proceso de "Realizar pedido". El sistema ha calculado el subtotal.                                                                                                                                                                                                                               |
| **Flujo principal** | 1. El cliente solicita aplicar un descuento.<br>2. El sistema pide el código del cupón.<br>3. El cliente introduce el código.<br>4. El sistema valida el cupón.<br>5. El sistema recalcula el total de la compra.                                                                                                              |
| **Excepciones**     | **E1:** El código introducido no existe. El sistema informa del error y **regresa al paso 2** para reintentar o permite al cliente cancelar la extensión y seguir con el flujo base.<br>**E2:** El cupón ha caducado. El sistema informa y **fin del flujo de extensión** (vuelve al flujo de realizar pedido sin descuento). |
| **Postcondiciones** | El importe total del pedido ha sido actualizado a la baja.                                                                                                                                                                                                                                                                     |

> ⚠️ **Advertencia:** Este caso de uso es una **extensión** del caso "Realizar pedido" y no puede existir independientemente. Si el cliente no quiere aplicar cupón, el caso de uso "Realizar pedido" sigue funcionando perfectamente sin él.

📌 **Ejemplo real:** En Netflix, el caso de uso *Reproducir vídeo* tiene la precondición "El cliente tiene una suscripción activa" y la postcondición "El vídeo se ha reproducido y el progreso ha quedado guardado". Si la suscripción ha caducado, aparece una excepción que informa del error y **fin del caso de uso**: no hay vídeo que reproducir.

> 💡 **Buenas prácticas con la narrativa:**
> - **Cero referencias a la interfaz.** Ni "clic", ni "botón rojo", ni "menú desplegable": escribe lo que ocurre, no dónde se pulsa.
> - **Pre y postcondiciones siempre en pasado.** Son el estado del mundo antes y después de la acción.
> - **Toda excepción con destino claro:** punto de retorno al paso N o fin del caso de uso. Sin destino, no hay código.
> - **Rellena todos los campos de la plantilla.** Un caso de uso sin excepciones ni postcondiciones no se aprueba.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Abstracción de interfaz** | La narrativa no menciona clics ni pantallas; vale para web, app, CLI o voz |
| **Precondiciones** | Estado previo obligatorio, redactado siempre en pasado |
| **Flujo principal** | Pasos numerados alternando actor y sistema |
| **Excepciones** | Error + punto de retorno al flujo o fin del caso de uso |
| **Postcondiciones** | Estado final garantizado tras el éxito, redactado en pasado |
| **Plantilla oficial** | ID, nombre, actores, descripción, precondiciones, flujo, excepciones y postcondiciones |
| **include narrado** | Un paso que dice "el sistema ejecuta CU-003" refleja una inclusión obligatoria |
| **extend narrado** | La extensión solo aparece si el actor la elige; el flujo base funciona sin ella |

> 💡 **¿Qué viene después?** En el **Punto 04: diagramas de secuencia** convertiremos cada paso de esta narrativa en mensajes que saltan entre objetos, con lifelines, activaciones y órdenes temporales: el mismo caso de uso, ahora dibujado en el tiempo.
