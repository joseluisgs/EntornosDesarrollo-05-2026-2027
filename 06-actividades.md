- [6. Diagramas de actividad (Activity Diagram)](#6-diagramas-de-actividad-activity-diagram)
  - [6.1. ¿Qué es un diagrama de actividad?](#61-qué-es-un-diagrama-de-actividad)
    - [Diferencia con diagramas de flujo](#diferencia-con-diagramas-de-flujo)
  - [6.2. Elementos básicos del diagrama de actividad](#62-elementos-básicos-del-diagrama-de-actividad)
    - [Nodos fundamentales](#nodos-fundamentales)
    - [Nodos de acción y actividad](#nodos-de-acción-y-actividad)
    - [Flujos](#flujos)
  - [6.3. Nodos de decisión y fusión](#63-nodos-de-decisión-y-fusión)
    - [Nodo de decisión](#nodo-de-decisión)
    - [Nodo de fusión](#nodo-de-fusión)
  - [6.4. Bifurcaciones y convergencias (Fork/Join)](#64-bifurcaciones-y-convergencias-forkjoin)
    - [Nodo de bifurcación (Fork)](#nodo-de-bifurcación-fork)
    - [Nodo de convergencia (Join)](#nodo-de-convergencia-join)
  - [6.5. Señales (Signals)](#65-señales-signals)
  - [6.6. Particiones (Swimlanes)](#66-particiones-swimlanes)
    - [¿Por qué usar swimlanes?](#por-qué-usar-swimlanes)
    - [Consejos de uso](#consejos-de-uso)
  - [6.7. Cómo dibujar un diagrama de actividad](#67-cómo-dibujar-un-diagrama-de-actividad)
    - [Paso 1: identificar las actividades](#paso-1-identificar-las-actividades)
    - [Paso 2: identificar a los actores](#paso-2-identificar-a-los-actores)
    - [Paso 3: encontrar el flujo](#paso-3-encontrar-el-flujo)
    - [Paso 4: asignar swimlanes](#paso-4-asignar-swimlanes)
    - [Elaborar un diagrama de actividad sencillo](#elaborar-un-diagrama-de-actividad-sencillo)
  - [6.8. Ejemplo 1: proceso de login](#68-ejemplo-1-proceso-de-login)
    - [Explicación del diagrama](#explicación-del-diagrama)
    - [Elementos UML utilizados](#elementos-uml-utilizados)
  - [6.9. Ejemplo 2: sistema de compras online](#69-ejemplo-2-sistema-de-compras-online)
    - [Explicación del diagrama](#explicación-del-diagrama-1)
    - [Elementos UML utilizados](#elementos-uml-utilizados-1)
  - [6.10. Ejemplo 3: reserva y pago de lugar (con swimlanes)](#610-ejemplo-3-reserva-y-pago-de-lugar-con-swimlanes)
    - [Explicación del diagrama](#explicación-del-diagrama-2)
    - [¿Por qué usar swimlanes aquí?](#por-qué-usar-swimlanes-aquí)
    - [Elementos UML utilizados](#elementos-uml-utilizados-2)
  - [6.11. Ejemplo 4: cajero automático (ATM)](#611-ejemplo-4-cajero-automático-atm)
    - [Explicación del diagrama](#explicación-del-diagrama-3)
    - [Elementos UML utilizados](#elementos-uml-utilizados-3)
    - [Casos de uso del mundo real que ilustra](#casos-de-uso-del-mundo-real-que-ilustra)
  - [6.12. Diferencia con diagramas de secuencia](#612-diferencia-con-diagramas-de-secuencia)
  - [6.13. Implementación en código](#613-implementación-en-código)
  - [6.14. Cuándo usar diagramas de actividad](#614-cuándo-usar-diagramas-de-actividad)
  - [Recursos adicionales](#recursos-adicionales)


# 6. Diagramas de actividad (Activity Diagram)

> 💡 **Punto de partida:** Si el diagrama de clases es el plano de una casa y el de casos de uso describe qué quiere el usuario, ¿qué dibujas para mostrar el recorrido paso a paso que hace el sistema cuando pides turno online? En el Punto 02 modelaste *qué* hace el sistema; aquí vamos a dibujar *cómo* lo hace, decisión a decisión.

> 💡 **¿Por qué me importa?**
> Un flujo mal dibujado se implementa mal: si en el diagrama no aparece la rama de error, esa rama faltará también en el código C#. El diagrama de actividad es la traducción visual del flujo de trabajo; detectar un fallo aquí cuesta un lápiz, detectarlo en producción cuesta una incidencia.
> 
> 🔗 **Conexión con otros puntos:** En el **Punto 02** y el **Punto 03** modelaste los casos de uso con su flujo básico, alternativo y de excepción: el diagrama de actividad es el siguiente nivel de detalle, el «cómo» de ese mismo caso de uso. En el **Punto 04** pasarás al diagrama de secuencia, donde ya no importa solo el flujo, sino qué objeto habla con cuál y en qué orden.

En el Punto 02 aprendiste a describir casos de uso en texto. Ahora vamos a dibujar ese mismo flujo: los diagramas de actividad UML modelan el comportamiento dinámico de un sistema, es decir, el sistema «en movimiento».

Son especialmente útiles para:

- Modelar procesos de negocio
- Representar flujos de decisión
- Mostrar operaciones paralelas
- Detallar la lógica de algoritmos

**Objetivos de aprendizaje:**

- Interpretar un diagrama de actividad y reconocer sus elementos básicos (CCEE e)
- Distinguir los nodos de decisión y fusión, y los de bifurcación y convergencia (fork/join)
- Interpretar las particiones (swimlanes) y las señales en un diagrama de actividad (CCEE e)
- Diferenciar un diagrama de actividad de un diagrama de flujo y de uno de secuencia
- Elaborar un diagrama de actividad sencillo a partir de un enunciado (CCEE f)
- Traducir un diagrama de actividad a código C# con `if`, `Task` y métodos

A diferencia de los diagramas de clases (que muestran la estructura estática), los diagramas de actividad muestran las actividades y acciones que se realizan, las decisiones que se toman y los caminos alternativos que pueden seguirse.

> 📝 **Nota:** Los diagramas de actividad son muy similares a los diagramas de flujo tradicionales, pero con la ventaja de estar orientados a objetos y de soportar elementos como swimlanes (particiones) y flujos paralelos.


## 6.1. ¿Qué es un diagrama de actividad?

Un diagrama de actividad UML ayuda a visualizar un determinado caso de uso a un nivel más detallado. Es un diagrama de comportamiento que ilustra el flujo de actividades a través de un sistema, y también puede usarse para representar un flujo de eventos en un proceso comercial.

Para que lo veas enseguida, este es el recorrido mínimo de cualquier diagrama de actividad: se empieza, se hace algo, se decide, se elige una rama y se termina.

```mermaid
flowchart TD
    Inicio([Inicio]) --> Pedir[Pedir usuario y contraseña]
    Pedir --> Correctos{¿Datos correctos?}
    Correctos -->|Sí| Entrar[Entrar al sistema]
    Correctos -->|No| Error[Mostrar mensaje de error]
    Error --> Pedir
    Entrar --> Fin([Fin])
    style Inicio fill:#4CAF50,color:#fff
    style Pedir fill:#2196F3,color:#fff
    style Correctos fill:#FF9800,color:#fff
    style Entrar fill:#4CAF50,color:#fff
    style Error fill:#f44336,color:#fff
    style Fin fill:#f44336,color:#fff
```

> 📝 **Nota:** Fíjate en las tres formas básicas: el círculo de inicio, el rectángulo redondeado de la actividad y el rombo de decisión. Todo lo demás de este punto son variantes de estos tres símbolos.

### Diferencia con diagramas de flujo

El diagrama de actividad no sustituye al diagrama de flujo: lo estandariza. La tabla siguiente resume en qué se parecen y en qué se diferencian.

| Aspecto          | Diagrama de flujo                | Diagrama de actividad         |
| ---------------- | -------------------------------- | ----------------------------- |
| **Historia**     | Larga historia, muchas variantes | Estándar UML claro y definido |
| **Orientación**  | Procesos                         | Objetos                       |
| **Concurrencia** | No soporta                       | Soporta flujos paralelos      |
| **Swimlanes**    | No tiene                         | Soporta particiones           |

> 💡 **Analogía:** Si el diagrama de clases es el «plano de una cocina» (qué elementos hay), el diagrama de actividad es la «receta de cocina» (qué pasos sigues y en qué orden).


## 6.2. Elementos básicos del diagrama de actividad

En UML los elementos del diagrama de actividad se agrupan en tres familias: nodos (dónde está el flujo), acciones (qué se hace) y flujos (cómo se conecta). Vamos a verlas con su símbolo oficial.

### Nodos fundamentales

Los nodos marcados con un círculo son los puntos de entrada y salida del flujo: el inicial no tiene entradas y el final detiene los flujos de control.

| Elemento                    | Símbolo                          | Descripción                                                                                                                      |
| --------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Nodo Inicial**            | ![](./images/01-inicio.png)      | Punto de inicio del flujo. Representado por un círculo sólido negro. Es el punto de partida sin entradas.                        |
| **Nodo Final de Actividad** | ![](./images/06-nodo-final.png)  | Marca el final de TODOS los flujos de control dentro de la actividad. Representado por un círculo sólido dentro de otro círculo. |
| **Nodo Final de Flujo**     | ![](./images/07-flujo-final.png) | Marca el final de un flujo de control único. No detiene toda la actividad, solo ese camino específico.                           |

### Nodos de acción y actividad

Mientras que la actividad engloba una tarea completa, la acción es la pieza ejecutable más pequeña dentro de esa tarea.

| Elemento      | Símbolo                        | Descripción                                                                                        |
| ------------- | ------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Actividad** | ![](./images/02-actividad.png) | Representa una acción o tarea completa que se realiza. Se representa con un rectángulo redondeado. |
| **Acción**    | ![](./images/03-accion.png)    | Representa una subárea ejecutable dentro de una actividad. Es más específica que la actividad.     |

> 💡 **Analogía:** Una «actividad» sería «hacer la comida», mientras que una «acción» sería «picar las verduras» o «freír el arroz».

### Flujos

Los flujos son las flechas que unen los nodos: la sólida marca el orden de ejecución y la discontinua transporta objetos entre actividades.

| Elemento             | Símbolo                            | Descripción                                                                      |
| -------------------- | ---------------------------------- | -------------------------------------------------------------------------------- |
| **Flujo de Control** | ![](./images/04-flujo-control.png) | Flecha sólida que conecta actividades y representa el orden de ejecución.        |
| **Flujo de Objetos** | ![](./images/05-flujo-objetos.png) | Flecha discontinua que representa la transferencia de objetos entre actividades. |


## 6.3. Nodos de decisión y fusión

Cuando un proceso puede seguir varios caminos necesitamos dos piezas extra: un sitio donde el flujo se separa (decisión) y un sitio donde vuelve a unirse (fusión).

### Nodo de decisión

Este es el símbolo oficial del nodo de decisión, ese rombo que verás en todos los ejemplos de este punto:

![](./images/08-decision.png)

- **Propósito:** Representa un punto de ramificación condicional
- **Características:** Tiene una entrada y múltiples salidas, cada una asociada a una condición
- **Uso:** Se usa cuando hay diferentes caminos a seguir según una condición (Sí/No, >, <, etc.)

### Nodo de fusión

Y este es el nodo de fusión, donde los caminos alternativos vuelven a unirse en uno solo:

![](./images/09-fusion.png)

- **Propósito:** Fusionar múltiples flujos alternativos en uno solo
- **Características:** Tiene varias entradas pero una sola salida
- **Diferencia clave:** No espera a que terminen todos los flujos (relación OR), basta con que llegue uno

> ⚠️ **Advertencia:** No confundas el nodo de fusión con el nodo de convergencia. La fusión es para flujos alternativos (solo necesito que llegue uno); la convergencia es para flujos paralelos (necesito que lleguen todos).


## 6.4. Bifurcaciones y convergencias (Fork/Join)

Hasta ahora el flujo iba por un único camino. Cuando varias actividades pueden ejecutarse al mismo tiempo aparecen la bifurcación (fork) y la convergencia (join).

### Nodo de bifurcación (Fork)

El fork reparte el flujo en varias ramas que avanzan en paralelo:

![](./images/10-bifurcacion.png)

- **Propósito:** Dividir un flujo en múltiples flujos paralelos
- **Características:** Una entrada, múltiples salidas que se ejecutan simultáneamente
- **Uso:** Cuando varias actividades pueden ejecutarse al mismo tiempo

### Nodo de convergencia (Join)

El join vuelve a reunir esas ramas antes de continuar:

![](./images/11-convergencia.png)

- **Propósito:** Unir múltiples flujos paralelos en uno solo
- **Características:** Múltiples entradas, una salida
- **Importante:** SOLO continúa cuando TODAS las entradas han llegado (sincronización)

> 💡 **Consejo:** El fork y el join van siempre en pareja. Si abres un fork, debes cerrar con un join para asegurar que las tareas paralelas terminan antes de continuar. Fíjate en cómo queda un proceso de pedido con tres tareas simultáneas:

```mermaid
flowchart TD
    Inicio([Inicio]) --> Recibir[Recibir pedido]
    Recibir --> Fork[[Fork]]
    Fork --> Email[Enviar email de confirmación]
    Fork --> Factura[Generar factura]
    Fork --> Inventario[Actualizar inventario]
    Email --> Join[[Join]]
    Factura --> Join
    Inventario --> Join
    Join --> Fin([Fin])
    style Inicio fill:#4CAF50,color:#fff
    style Fork fill:#FF9800,color:#fff
    style Join fill:#FF9800,color:#fff
    style Email fill:#2196F3,color:#fff
    style Factura fill:#2196F3,color:#fff
    style Inventario fill:#2196F3,color:#fff
    style Fin fill:#f44336,color:#fff
```

> 📝 **Nota:** En el diagrama vemos el fork (una entrada, tres salidas) y el join (tres entradas, una salida). El proceso no puede continuar hasta que las tres tareas han terminado.


## 6.5. Señales (Signals)

Los diagramas de actividad también pueden representar comunicación asíncrona entre procesos: alguien envía una señal y otro proceso la espera.

| Elemento               | Símbolo                              | Descripción                                         |
| ---------------------- | ------------------------------------ | --------------------------------------------------- |
| **Envío de Señal**     | ![](./images/12-envio-senal.png)     | Acción de enviar una señal a otro proceso o sistema |
| **Recepción de Señal** | ![](./images/13-recepcion-senal.png) | Acción de esperar y recibir una señal               |

> 📝 **Nota:** Las señales son útiles para modelar procesos que se comunican de forma asíncrona, como sistemas de mensajería o eventos.


## 6.6. Particiones (Swimlanes)

Las particiones (también llamadas **swimlanes** o carriles de nado) dividen el diagrama en zonas de responsabilidad, mostrando quién realiza cada actividad. Es uno de los elementos más poderosos de los diagramas de actividad UML.

![](./images/14-swimlanes.png)

### ¿Por qué usar swimlanes?

Los swimlanes resuelven un problema fundamental: en un proceso de negocio, frecuentemente diferentes actores o departamentos realizan diferentes tareas. Sin swimlanes, perdemos esta información de responsabilidad.

**Beneficios:**

- **Claridad sobre responsabilidades:** Cada actor sabe exactamente qué tiene que hacer
- **Identificación de huecos:** Facilita ver qué tareas no tienen responsable asignado
- **Comunicación entre departamentos:** Ideal para procesos que involucran múltiples departamentos
- **Análisis de procesos:** Permite identificar cuellos de botella y redundancias

### Consejos de uso

- Máximo 5-6 carriles para mantener legibilidad
- Organizar los carriles de forma lógica (izquierda a derecha o arriba abajo según el flujo)
- Cada actividad debe pertenecer a un único carril
- Usa nombres claros para cada swimlane (actor, sistema, departamento, etc.)


## 6.7. Cómo dibujar un diagrama de actividad

Dibujar un diagrama de actividad es un proceso de cuatro pasos. Como siempre en desarrollo: primero el papel, después la herramienta.

### Paso 1: identificar las actividades

Analiza el proceso y identifica todas las actividades y acciones que lo componen.

### Paso 2: identificar a los actores

Determina qué actores o sistemas participan en el proceso.

### Paso 3: encontrar el flujo

Establece el orden de las actividades. Identifica:

- Cuáles deben ejecutarse secuencialmente
- Dónde hay decisiones (condiciones)
- Dónde hay operaciones paralelas
- Dónde hay caminos alternativos

### Paso 4: asignar swimlanes

Agrupa las actividades por responsable (actor, sistema, departamento).

### Elaborar un diagrama de actividad sencillo

Cuando el enunciado pide «elaborar un diagrama de actividad sencillo» (CCEE f), no hace falta nada espectacular: basta con seguir una receta fija. Vamos a aplicarla a un caso cotidiano, devolver un libro en la biblioteca:

1. **Lee el enunciado y subraya los verbos.** Cada verbo será una actividad («entregar», «comprobar», «dar de alta»).
2. **Busca las condiciones.** Cada pregunta del enunciado será un nodo de decisión («¿está en buen estado?», «¿está a tiempo?»).
3. **Dibuja el camino feliz.** Encadena inicio → actividades → fin en una sola línea vertical.
4. **Añade las ramas.** De cada decisión sale la rama «sí» y la rama «no»; la rama «no» suele llevar a una actividad de corrección (multa, reintento) y de vuelta al flujo.
5. **Etiqueta todo.** Sin etiquetas en las ramas, el diagrama no significa nada.
6. **Revisa a la inversa.** Pregunta «¿y si...?» en cada decisión: si no encuentras la rama, te falta una.

El resultado, listo para copiar y adaptar en un ejercicio, es este:

```mermaid
flowchart TD
    Inicio([Inicio]) --> Entregar[El alumno entrega el libro]
    Entregar --> Estado{¿Libro en buen estado?}
    Estado -->|No| Multa[Poner multa por deterioro]
    Multa --> Fin([Fin])
    Estado -->|Sí| Fecha{¿Devuelto a tiempo?}
    Fecha -->|No| Multa2[Poner multa por retraso]
    Multa2 --> Fin
    Fecha -->|Sí| Alta[Dar de alta la devolución]
    Alta --> Aviso[Avisar al siguiente de la cola]
    Aviso --> Fin
    style Inicio fill:#4CAF50,color:#fff
    style Entregar fill:#2196F3,color:#fff
    style Estado fill:#FF9800,color:#fff
    style Fecha fill:#FF9800,color:#fff
    style Alta fill:#4CAF50,color:#fff
    style Aviso fill:#2196F3,color:#fff
    style Multa fill:#f44336,color:#fff
    style Multa2 fill:#f44336,color:#fff
    style Fin fill:#f44336,color:#fff
```

> 🔧 **Truco:** Si tu diagrama tiene más de dos decisiones seguidas sin actividades de por medio, probablemente estés metiendo lógica de negocio en el dibujo. Sepáralo: el diagrama muestra el flujo, la clase `Validator` decidirá.


## 6.8. Ejemplo 1: proceso de login

Este es el diagrama oficial del proceso de inicio de sesión, con swimlanes y decisiones:

![](./images/15-ejemplo-login.png)

La misma idea dibujada en Mermaid, para que veas cómo se traduce cada elemento del anterior:

```mermaid
flowchart TD
    Inicio([Inicio]) --> Cred[Usuario introduce credenciales]
    Cred --> Validas{¿Credenciales válidas?}
    Validas -->|No| Reintenta{¿Quiere reintentar?}
    Reintenta -->|Sí| Cred
    Reintenta -->|No| Bloqueo[Usuario bloqueado]
    Bloqueo --> Fin([Fin])
    Validas -->|Sí| Activo{¿Usuario activo?}
    Activo -->|No| Bloqueo
    Activo -->|Sí| Acceso[Acceso concedido]
    Acceso --> Fin
    style Inicio fill:#4CAF50,color:#fff
    style Cred fill:#2196F3,color:#fff
    style Validas fill:#FF9800,color:#fff
    style Activo fill:#FF9800,color:#fff
    style Reintenta fill:#FF9800,color:#fff
    style Acceso fill:#4CAF50,color:#fff
    style Bloqueo fill:#f44336,color:#fff
    style Fin fill:#f44336,color:#fff
```

### Explicación del diagrama

Este ejemplo muestra el flujo de inicio de sesión utilizando **swimlanes** (particiones) para diferenciar las responsabilidades:

**Carril 1 - Usuario:**

- El usuario introduce sus credenciales
- El usuario recibe la validación del sistema
- Si es exitoso, accede al sistema
- Si falla, puede reintentar o el sistema lo bloquea

**Carril 2 - Sistema:**

- El sistema valida las credenciales
- El sistema verifica si el usuario está activo
- El sistema decide si permitir acceso o bloquear

### Elementos UML utilizados

- **Nodos de decisión:** Para verificar credenciales válidas y usuario activo
- **Flujos alternativos:** Reintentar o bloquear según el caso
- **Swimlanes:** Para separar responsabilidades Usuario vs Sistema


## 6.9. Ejemplo 2: sistema de compras online

Este es el diagrama oficial de un proceso de compra online:

![](./images/16-ejemplo-compras.png)

Y esta es su versión en Mermaid, con las mismas decisiones y el mismo camino feliz:

```mermaid
flowchart TD
    Inicio([Inicio]) --> Sel[Cliente selecciona productos]
    Sel --> Stock{¿Hay stock?}
    Stock -->|No| Sel
    Stock -->|Sí| Carrito[Añadir al carrito]
    Carrito --> Pago[Seleccionar método de pago]
    Pago --> Aprobado{¿Pago aprobado?}
    Aprobado -->|No| Pago
    Aprobado -->|Sí| Pedido[Generar pedido y confirmar al cliente]
    Pedido --> Fin([Fin])
    style Inicio fill:#4CAF50,color:#fff
    style Sel fill:#2196F3,color:#fff
    style Carrito fill:#2196F3,color:#fff
    style Pago fill:#2196F3,color:#fff
    style Stock fill:#FF9800,color:#fff
    style Aprobado fill:#FF9800,color:#fff
    style Pedido fill:#4CAF50,color:#fff
    style Fin fill:#f44336,color:#fff
```

### Explicación del diagrama

Este es un ejemplo completo de un proceso de compra online. No utiliza swimlanes explícitos en la imagen, pero el flujo muestra claramente las diferentes etapas:

**Fase 1 - Selección:**

- El cliente selecciona productos
- El sistema verifica el stock
- Si no hay stock, vuelve a seleccionar productos
- Si hay stock, continúa al carrito

**Fase 2 - Pago:**

- El cliente confirma la compra
- Selecciona método de pago (tarjeta, PayPal, etc.)
- El sistema procesa el pago

**Fase 3 - Confirmación:**

- Se genera el pedido
- Se confirma al cliente
- El proceso termina

### Elementos UML utilizados

- **Decisiones:** Stock disponible, confirmación de compra
- **Flujos alternativos:** Volver a seleccionar si no hay stock
- **Flujo secuencial:** Selección → Carrito → Pago → Confirmación


## 6.10. Ejemplo 3: reserva y pago de lugar (con swimlanes)

Este es el diagrama oficial del ejemplo más completo, porque utiliza **swimlanes** (particiones) para mostrar las responsabilidades de cada actor:

![](./images/20-pago-reserva.png)

La misma reserva en Mermaid, con un carril por actor:

```mermaid
flowchart TD
    subgraph Cliente
        C1[Realizar la reserva]
        C2[Recibir confirmación]
        C3[Realizar el pago]
    end
    subgraph Sistema
        S1[Procesar la reserva]
        S2[Verificar disponibilidad]
        S3{¿Hay sitio?}
        S4[Confirmar la reserva]
        S5[Procesar el pago]
        S6[Enviar notificación]
    end
    subgraph Restaurante
        R1[Confirmar disponibilidad]
    end
    C1 --> S1 --> S2 --> S3
    S3 -->|No| C1
    S3 -->|Sí| R1 --> S4 --> C2 --> C3 --> S5 --> S6
    style C1 fill:#2196F3,color:#fff
    style C2 fill:#2196F3,color:#fff
    style C3 fill:#2196F3,color:#fff
    style S1 fill:#607D8B,color:#fff
    style S2 fill:#607D8B,color:#fff
    style S3 fill:#FF9800,color:#fff
    style S4 fill:#4CAF50,color:#fff
    style S5 fill:#607D8B,color:#fff
    style S6 fill:#9C27B0,color:#fff
    style R1 fill:#9C27B0,color:#fff
```

> 📝 **Nota:** En Mermaid los carriles se dibujan con `subgraph`. La caja del subgraph queda transparente: el color va siempre en los nodos de dentro, nunca en el contenedor.

### Explicación del diagrama

El flujo recorre los tres carriles en este orden:

**Carril 1 - Cliente:**

- El cliente hace la reserva
- El cliente recibe confirmación
- El cliente realiza el pago

**Carril 2 - Sistema:**

- El sistema procesa la reserva
- El sistema verifica disponibilidad
- El sistema confirma la reserva
- El sistema procesa el pago
- El sistema envía notificación

**Carril 3 - Restaurante:**

- El restaurante recibe la reserva
- El restaurante confirma disponibilidad

### ¿Por qué usar swimlanes aquí?

Este proceso involucra a **tres actores diferentes** (Cliente, Sistema, Restaurante). Sin swimlanes, sería muy difícil entender:

1. Quién hace cada tarea
2. Dónde hay huecos en el proceso
3. Cuándo hay comunicación entre actores

### Elementos UML utilizados

- **Swimlanes:** Tres carriles para tres actores
- **Decisiones:** Disponibilidad del lugar
- **Flujos de objeto:** La reserva que pasa de un actor a otro
- **Confirmaciones:** Notificaciones entre carriles


## 6.11. Ejemplo 4: cajero automático (ATM)

Este es el diagrama oficial del cajero automático, uno de los ejemplos más clásicos del tema:

![](./images/17-ejemplo-cajero.png)

### Explicación del diagrama

Este es uno de los ejemplos más completos y clásicos de diagrama de actividad. Muestra el flujo completo de un cajero automático (ATM) con múltiples operaciones y decisiones:

**Operaciones disponibles:**

- Consulta de saldo
- Retirada de efectivo
- Depósito
- Transferencia

### Elementos UML utilizados

- **Nodos de decisión:**
  - ¿Tarjeta válida?
  - ¿PIN correcto?
  - ¿Operación válida?
  - ¿Saldo suficiente?

- **Flujos alternativos:**
  - Tarjeta retenida si es inválida
  - PIN bloqueado tras 3 intentos
  - Distintas opciones según el tipo de operación

- **Flujos paralelos (fork/join):**
  - En la fase de operación, se pueden realizar múltiples acciones simultáneas

- **Swimlanes (implícitos):**
  - Cliente (introducir tarjeta, seleccionar operación)
  - ATM (validar, procesar)
  - Banco (verificar cuenta, autorizar operaciones)

### Casos de uso del mundo real que ilustra

1. **Seguridad:** Validación de tarjeta y PIN con intentos limitados
2. **Decisiones:** Cada operación tiene su propio flujo (consulta vs retirada)
3. **Excepciones:** Qué hacer cuando el saldo es insuficiente o la tarjeta está bloqueada
4. **Confirmaciones:** Mostrar comprobantes y actualizar saldo

> 💡 **Consejo:** Este ejemplo es tan útil en examen porque concentra casi todos los elementos del punto: decisiones anidadas, flujos alternativos, fork/join e swimlanes implícitos. Un cajero automático es un sistema real donde la claridad del flujo es crítica: un error en el diagrama significaría dinero perdido o clientes insatisfechos.


## 6.12. Diferencia con diagramas de secuencia

Hasta aquí hemos visto el «qué» y el «cómo» del flujo. Cuando necesites saber qué objeto habla con cuál, el diagrama de actividad se queda corto: esa es la función del diagrama de secuencia del Punto 04.

| Aspecto               | Diagrama de actividad          | Diagrama de secuencia            |
| --------------------- | ------------------------------ | -------------------------------- |
| **Énfasis**           | Flujo de trabajo               | Interacción entre objetos        |
| **Tiempo**            | Orden general                  | Orden cronológico exacto         |
| **Objetos**           | No muestra objetos específicos | Muestra objetos y líneas de vida |
| **Uso principal**     | Procesos de negocio            | Diseño de métodos/clases         |
| **Responsabilidades** | Por swimlanes                  | Por actor/objeto                 |

> 💡 **Consejo:** Usa diagramas de actividad cuando necesites mostrar el flujo de un proceso de negocio completo. Usa diagramas de secuencia cuando necesites mostrar la interacción exacta entre objetos específicos en el tiempo.


## 6.13. Implementación en código

Los diagramas de actividad se traducen frecuentemente a código de control: cada decisión es un `if`, cada flujo paralelo es un `Task.Run` y cada actividad es una llamada a método. Este es el código C# del ejemplo de compras online:

```csharp
public void ProcesarPedido(Pedido pedido)
{
    // Inicio
    if (!VerificarStock(pedido))
    {
        MostrarError("Stock insuficiente");
        return;
    }

    // Decisión: método de pago
    var pago = SeleccionarMetodoPago(pedido);
    if (!pago.Procesar())
    {
        MostrarError("Pago fallido");
        return;
    }

    // Flujo paralelo (ejemplo)
    Task.Run(() => EnviarEmailConfirmacion(pedido));
    Task.Run(() => GenerarFactura(pedido));
    Task.Run(() => ActualizarInventario(pedido));

    ConfirmarPedido(pedido);
    // Fin
}
```

> 💡 **Analogía:** El diagrama es el plano y el código es la obra. Si el plano dice que falta una rama de error, el programador la implementará tal cual; si el plano está bien, el `if` escribirá solo.


## 6.14. Cuándo usar diagramas de actividad

Para decidir rápido en un ejercicio o en el examen, compara este diagrama con el de secuencia:

✅ **Usa diagramas de actividad cuando:**

- Modeles procesos de negocio
- Necesites mostrar flujos de decisión simples
- Quieras identificar responsabilidades por actor
- Modeles operaciones que pueden ejecutarse en paralelo
- Necesites documentar algoritmos o flujos de trabajo

❌ **Usa diagramas de secuencia cuando:**

- Modeles interacción entre objetos específicos
- Necesites mostrar el orden exacto de mensajes
- Diseñes métodos o clases
- Quieras mostrar el ciclo de vida de objetos

> 💡 **Consejo:** En un examen, si te piden «modelar el comportamiento», considera usar ambos tipos de diagramas. El diagrama de actividad muestra la visión general del proceso, y el diagrama de secuencia muestra los detalles técnicos de la interacción.

> 📝 **Nota:** Los diagramas de actividad son ideales para complementar los casos de uso, mostrando el «cómo» del flujo de trabajo. Antes de programar, es mucho más fácil detectar errores lógicos en un diagrama que en el código.

### Recursos adicionales

- **Mermaid:** Los diagramas de actividad pueden crearse con Mermaid usando `flowchart TD` o `stateDiagram-v2`
- **Draw.io:** Herramienta gratuita para diagramas UML
- **StarUML:** Herramienta CASE profesional con generación de código

📌 **Ejemplo real:** Cuando pides comida en Glovo, la app te muestra pasos encadenados (elige restaurante → añade productos → paga → sigues el repartidor). Ese recorrido que ves en pantalla nació en un diagrama de actividad parecido a los de este punto: el equipo de producto lo dibuja, lo discute con el cliente, detecta que falta la rama «restaurante cerrado» y solo después un programador lo convierte en código C#.

> 💡 **Buenas prácticas con diagramas de actividad:**
> - **Un nodo = una acción concreta.** Si el rectángulo dice «procesar pedido completo», divídelo: un nodo por paso que se pueda probar por separado.
> - **Etiqueta todas las ramas de decisión.** Un rombo sin etiquetas en las flechas no significa nada y nadie puede implementarlo.
> - **Fork y join siempre en pareja.** Abrir un flujo paralelo y no cerrarlo deja el proceso sin sincronizar.
> - **Máximo 5-6 swimlanes.** Si te pasas, agrupa responsabilidades: la legibilidad va primero.
> - **Primero en papel, luego en la herramienta.** Dibuja a mano el flujo entero antes de abrir Mermaid o Draw.io.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Nodo inicial y final** | Círculo sólido para empezar; círculo doble para terminar todos los flujos |
| **Actividad y acción** | Rectángulo redondeado: la actividad engloba la tarea, la acción es el paso ejecutable |
| **Decisión y fusión** | Rombo que ramifica según una condición; fusión que une caminos alternativos (OR) |
| **Fork y join** | Bifurcan y sincronizan flujos paralelos: el join espera a TODAS las ramas |
| **Señales** | Envío y recepción asíncrona entre procesos |
| **Swimlanes** | Carriles de responsabilidad: quién realiza cada actividad (máx. 5-6) |
| **Flujo de control / objetos** | Flecha sólida = orden; flecha discontinua = transferencia de objetos |
| **Actividad vs secuencia** | Actividad = flujo del proceso; secuencia = mensajes entre objetos en el tiempo |
| **Traducción a código** | Cada decisión es un `if`, cada paralelismo un `Task.Run`, cada actividad un método |

> 💡 **¿Qué viene después?** En el **Punto 07: Trazabilidad y Coherencia entre Diagramas** comprobarás que tus diagramas de casos de uso, de secuencia y de actividad cuentan la misma historia: que cada paso de la actividad aparece en el caso de uso y que ningún mensaje de la secuencia se queda sin actividad que lo justifique.
