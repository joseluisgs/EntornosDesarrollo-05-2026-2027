- [7. Trazabilidad y coherencia entre diagramas](#7-trazabilidad-y-coherencia-entre-diagramas)
  - [7.1. Las 4 reglas de oro de la coherencia](#71-las-4-reglas-de-oro-de-la-coherencia)
    - [Regla 1: la existencia entre clases y secuencia](#regla-1-la-existencia-entre-clases-y-secuencia)
    - [Regla 2: el estado entre estados y clases](#regla-2-el-estado-entre-estados-y-clases)
    - [Regla 3: la participación entre clases y secuencia](#regla-3-la-participación-entre-clases-y-secuencia)
    - [Regla 4: el flujo entre actividad y casos de uso](#regla-4-el-flujo-entre-actividad-y-casos-de-uso)
  - [7.2. Mapa de coherencia entre diagramas](#72-mapa-de-coherencia-entre-diagramas)
  - [7.3. Implementación de la trazabilidad en C#](#73-implementación-de-la-trazabilidad-en-c)
  - [7.4. Matriz de verificación y checklist final](#74-matriz-de-verificación-y-checklist-final)


# 7. Trazabilidad y coherencia entre diagramas

> 💡 **Punto de partida:** Si en el diagrama de secuencia añades un mensaje nuevo y el método que invoca no existe en el diagrama de clases, ¿qué pasa? El código no compilará. En este punto aprendes a comprobar que todos tus diagramas se cuentan la misma historia.

> 💡 **¿Por qué me importa?**
> Un diseño con diagramas bonitos pero incoherentes es peor que no tener diseño: da falsa confianza y el error aparece tarde, cuando ya has escrito código. La trazabilidad es lo que separa un diseño profesional de un dibujo bonito.
> 
> 🔗 **Conexión con otros puntos:** En los **Puntos 02 a 06** has dibujado por separado casos de uso, documentación narrativa, secuencia, estados y actividad. Aquí los conectas entre sí y con el diagrama de clases de la **UD04**: los diagramas no viven aislados, forman un sistema. En el **Punto 08** cerrarás la unidad con el resumen.

Los diagramas UML no son independientes: forman un sistema interconectado donde cada uno refleja y complementa a los demás. La **trazabilidad** es la garantía de que el diseño sea un bloque sólido: si los diagramas no coinciden, el código final fallará.

**Objetivos de aprendizaje:**

- Aplicar las 4 reglas de oro de la coherencia entre diagramas
- Comprobar que cada mensaje, objeto, estado y paso de un diagrama existe en los demás
- Interpretar el mapa de coherencia entre casos de uso, actividad, secuencia, clases y estados
- Implementar la trazabilidad entre diagramas en código C#
- Usar la matriz de verificación y el checklist final antes de entregar un diseño

> 🧠 **Analogía del puzzle:** Los diagramas UML son las piezas de un puzzle. El diagrama de clases muestra la imagen general, el de secuencia muestra los movimientos y el de estados muestra los cambios de color. Si las piezas no encajan, la imagen final no tiene sentido.

> 📝 **Nota del profesor:** He visto proyectos donde el diagrama de clases dice que existe un método, el diagrama de secuencia lo usa, pero en el código no está implementado. ¡Eso es un bug! La trazabilidad asegura que todo esté conectado.

## 7.1. Las 4 reglas de oro de la coherencia

Para que tus diagramas se cuenten la misma historia, sigues cuatro reglas. Cada una conecta un par de diagramas y te da una comprobación concreta que puedes hacer en dos minutos antes de entregar.

### Regla 1: la existencia entre clases y secuencia

Cualquier mensaje (la flecha que se envía en el diagrama de secuencia) debe existir como **método** en el diagrama de clases. El diagrama de secuencia describe cómo se **usa** la clase; no puede inventar funcionalidad.

```mermaid
graph LR
    subgraph DC[Diagrama de clases]
        C1[Producto]
        C2[ProductoRepository]
    end

    subgraph DS[Diagrama de secuencia]
        S1[":Repository"]
        S2[p:Producto]
    end

    DS -->|setNombre existe en| DC

    style C1 fill:#2196F3,color:#fff
    style C2 fill:#2196F3,color:#fff
    style S1 fill:#4CAF50,color:#fff
    style S2 fill:#4CAF50,color:#fff
```

También lo puedes ver en formato esquemático, comparando las dos columnas mensaje a mensaje:

```text
  DIAGRAMA DE CLASES           DIAGRAMA DE SECUENCIA
 +--------------------+       [ :REPOSITORIO ]    [ p:PRODUCTO ]
 |     Producto       |              |                  |
 +--------------------+              |-- setNombre() -->|  <-- ¡OK! (Existe en Clase)
 | + setNombre(str)   |              |                  |
 +--------------------+              |-- calcular() ---->|  <-- ERROR! (No está en Clase)
```

> 💡 **Tip del examinador:** Antes de entregar un diseño, verifica cada mensaje del diagrama de secuencia contra el diagrama de clases. Si falta un método, el código no compilará.

> ⚠️ **Error fatal:** Inventar mensajes que no existen en las clases. El diagrama de secuencia no puede inventar funcionalidad; solo describe cómo se usa lo que ya existe.

### Regla 2: el estado entre estados y clases

Cualquier cambio de estado del **diagrama de estados** debe estar respaldado por un atributo (normalmente un `enum`) y por métodos de acción en el **diagrama de clases**. Así se ve la clase que sostiene esos estados:

```mermaid
classDiagram
    class Pedido {
        - EstadoPedido estado
        + pagar()
        + enviar()
    }
```

Y así el diagrama de estados corregido, donde cada flecha coincide con un método de la clase:

```mermaid
stateDiagram-v2
    [*] --> Nuevo
    Nuevo --> Pagado: pagar()
    Pagado --> Enviado: enviar()
    Enviado --> [*]
```

> 💡 **Analogía del termostato:** El estado (la temperatura) es un atributo. Las transiciones (subir o bajar la temperatura) son métodos. El diagrama de estados muestra el «qué»; el diagrama de clases, el «cómo».

> 📝 **Nota del profesor:** Si tienes un estado «Pagado», debe haber:
> 1. Un atributo que almacene ese estado (`private EstadoPedido _estado`).
> 2. Un método que permita llegar a ese estado (`public void Pagar()`).
> 3. Lógica que valide si la transición es posible.

### Regla 3: la participación entre clases y secuencia

Cada línea de vida del diagrama de secuencia es una instancia de una clase definida en el diagrama de clases. No pueden aparecer objetos de clases que no hayas diseñado previamente.

```mermaid
sequenceDiagram
    participant R as :Repository
    participant P as p:Producto
    participant C as :Carrito
```

La validación es directa: cada participante tiene que tener su clase en el diagrama de clases.

| Si en secuencia veo... | Debe existir en clases...  |
| ---------------------- | -------------------------- |
| `:ProductoRepository`  | `class ProductoRepository` |
| `p:Producto`           | `class Producto`           |
| `:Carrito`             | `class Carrito`            |

> ⚠️ **Advertencia crítica:** Nunca uses un objeto de una clase que no exista en tu diagrama de clases. Es como llamar a un actor que no está en el reparto.

### Regla 4: el flujo entre actividad y casos de uso

El diagrama de actividad debe ser la representación visual del flujo descrito en el caso de uso (la narrativa del Punto 03). Cada paso del flujo principal corresponde a una actividad del diagrama.

```mermaid
flowchart LR
    subgraph CU[Caso de uso]
        A[1. Seleccionar producto]
        B[2. Añadir al carrito]
        C[3. Finalizar compra]
    end
    subgraph DA[Diagrama de actividad]
        D[Seleccionar producto]
        E[Añadir al carrito]
        F[Finalizar compra]
    end
    CU -->|Se representa en| DA

    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#FF9800,color:#fff
```

La validación entre ambos diagramas queda así:

| En el caso de uso veo... | En el diagrama de actividad debe haber... |
| ------------------------ | ----------------------------------------- |
| Flujo principal (A→B→C)  | Secuencia de actividades en el mismo orden |
| Decisión (sí/no)         | Nodo de decisión (rombo)                  |
| Include / extend         | Particiones o flujos alternativos          |
| Actor que interviene     | Partición (swimlane) del actor             |

> ⚠️ **Error común:** El diagrama de actividad no coincide con el caso de uso. Si el caso de uso dice «primero verificar stock» y luego «procesar pago», el diagrama debe seguir ese mismo orden.

## 7.2. Mapa de coherencia entre diagramas

Si conectamos todas las reglas en un solo esquema, obtenemos el mapa de coherencia: el recorrido que sigue un requisito desde el enunciado hasta el código. Úsalo como hoja de ruta para revisar que ninguna pieza quede suelta.

```mermaid
graph TD
    CU["Casos de uso<br/>Requisitos"] --> ACT["Actividad<br/>Flujo de trabajo"]
    ACT --> SEQ["Secuencia<br/>Mensajes entre objetos"]
    SEQ --> CLS["Clases<br/>Métodos y atributos"]
    CLS --> EST["Estados<br/>Ciclo de vida"]
    CLS --> COD["Código C#<br/>Implementación"]
    EST --> COD

    style CU fill:#4CAF50,color:#fff
    style ACT fill:#FF9800,color:#fff
    style SEQ fill:#2196F3,color:#fff
    style CLS fill:#9C27B0,color:#fff
    style EST fill:#f44336,color:#fff
    style COD fill:#607D8B,color:#fff
```

Cada flecha del mapa es una comprobación concreta que puedes hacer en dos minutos:

| Del diagrama... | Al diagrama... | Qué compruebas |
|-----------------|----------------|----------------|
| **Casos de uso** | **Actividad** | Que el flujo sigue los pasos del caso de uso (regla del flujo) |
| **Actividad** | **Secuencia** | Que cada paso relevante tiene sus mensajes |
| **Secuencia** | **Clases** | Que cada mensaje es un método y cada objeto, una clase (existencia y participación) |
| **Clases** | **Estados** | Que cada estado tiene atributo y método (regla del estado) |
| **Clases y estados** | **Código C#** | Que todo lo dibujado está implementado |

## 7.3. Implementación de la trazabilidad en C#

Para que el código sea trazable, unimos en una sola estructura los tres diagramas de comportamiento: el `enum` con los valores del diagrama de estados, la clase con su estructura del diagrama de clases y el método con la acción del diagrama de secuencia.

```csharp
// 1. Trazabilidad con el diagrama de ESTADOS (valores de los estados)
public enum EstadoVenta { Borrador, Procesada, Cancelada }

// 2. Trazabilidad con el diagrama de CLASES (estructura y métodos)
public class Venta
{
    public int Id { get; set; }
    public EstadoVenta Estado { get; private set; } // Atributo de estado

    public Venta()
    {
        Estado = EstadoVenta.Borrador; // Estado inicial del diagrama
    }

    // 3. Trazabilidad con el diagrama de SECUENCIA (acción invocada)
    public void Procesar()
    {
        // La "guarda" del diagrama de secuencia/estados
        if (Estado == EstadoVenta.Borrador)
        {
            Estado = EstadoVenta.Procesada; // Transición de estado
            Console.WriteLine("La venta ha pasado a estado Procesada.");
        }
    }
}
```

El mapa de trazabilidad resume cómo se conecta el diseño con la implementación:

```mermaid
graph TD
    A["Diagrama de clases<br/>Plantilla"] --> B["Diagrama de secuencia<br/>Flujo de mensajes"]
    A --> C["Diagrama de estados<br/>Ciclos de vida"]
    B --> D["Código C#<br/>Implementación"]
    C --> D

    style A fill:#9C27B0,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#f44336,color:#fff
    style D fill:#607D8B,color:#fff
```

> 💡 **Tip del programador:** Cada vez que escribas código, pregúntate:
> - ¿Este método está en el diagrama de clases?
> - ¿Esta transición está en el diagrama de estados?
> - ¿Este mensaje está en el diagrama de secuencia?
> - ¿Este flujo coincide con el caso de uso?
>
> Si la respuesta es «no», estás diseñando sobre la marcha, y eso es peligroso.

## 7.4. Matriz de verificación y checklist final

Antes de dar por finalizado un diseño, revisa estas dos matrices de coherencia: la primera conecta secuencia con clases y estados; la segunda, actividad con casos de uso.

| Si ves esto en secuencia... | Debe estar en clases...           | Debe estar en estados...          |
| ---------------------------- | --------------------------------- | --------------------------------- |
| Una flecha `-> metodo()`     | Como un método `+ metodo()`       | Como un disparador de transición  |
| Un objeto `p:Producto`       | Como una clase `class Producto`   | No aplica                         |
| Una guarda `[stock > 0]`     | Como un atributo o lógica en el método | Como una condición en la flecha |
| Un retorno `false` por error | Como un tipo de retorno (`bool`/`null`) | Como una transición a estado fallido |

| Si ves esto en actividad... | Debe estar en caso de uso...       |
| --------------------------- | ---------------------------------- |
| Secuencia de actividades    | Flujo principal (pasos en orden)   |
| Nodo de decisión (rombo)    | Condiciones sí/no en el flujo      |
| Particiones (swimlanes)     | Actores que intervienen            |
| Flujos paralelos            | Acciones simultáneas en el caso de uso |

> 📝 **Checklist final del diseñador:**

```markdown
## ✅ Lista de verificación UML

### Diagrama de clases
- [ ] Todas las clases tienen atributos correctamente tipados
- [ ] Todos los métodos están definidos
- [ ] Las relaciones (asociaciones, cardinalidad) están claras
- [ ] Los modificadores de acceso son correctos (private/protected/public)

### Diagrama de secuencia
- [ ] Cada mensaje tiene un método correspondiente en clases
- [ ] Los bucles (loop) tienen condición clara
- [ ] Los condicionales (alt) cubren todos los casos
- [ ] Las activaciones están correctamente abiertas/cerradas
- [ ] La creación (`<<new>>`) y destrucción (`X`) están marcadas

### Diagrama de estados
- [ ] El estado inicial está definido
- [ ] El estado final está definido (si aplica)
- [ ] Cada transición tiene evento disparador
- [ ] Las guardas cubren todos los casos
- [ ] No hay estados huérfanos (inaccesibles)
- [ ] No hay transiciones cruzadas imposibles

### Coherencia general
- [ ] Cada objeto en secuencia existe en clases
- [ ] Cada método en secuencia existe en clases
- [ ] Cada estado en estados tiene atributo en clases
- [ ] El código compila mentalmente con los diagramas
```

> 📝 **Conclusión del tema:** La trazabilidad es lo que separa un diseño profesional de un dibujo bonito. Si tus diagramas no se hablan entre sí, el código será un caos. Sigue las 4 reglas de oro y usa el checklist antes de entregar.

> ⚠️ **Advertencia final:** Un diseño sin coherencia es peor que no tener diseño: genera falsa confianza y errores difíciles de rastrear. Siempre verifica, siempre conecta, siempre coherente.

📌 **Ejemplo real:** Cuando añades un mensaje nuevo en el diagrama de secuencia de Glovo (por ejemplo, `confirmarRepartidor()`), antes de dibujarlo tienes que comprobar que el método existe en la clase `Pedido`: si no está, el diseño es incoherente y quien lo implemente no sabrá qué código escribir. Lo mismo ocurre con una transición de estado que ningún método dispare: será un estado decorativo que nadie podrá alcanzar.

> 💡 **Buenas prácticas de trazabilidad:**
> - **Verifica antes de entregar:** recorre cada mensaje de la secuencia contra el diagrama de clases.
> - **Un estado, un atributo y un método:** si dibujas «Pagado», debe existir el atributo `estado` y el método `Pagar()`.
> - **Nada de objetos fantasma:** todo objeto de la secuencia debe tener su clase dibujada.
> - **El caso de uso manda:** el diagrama de actividad sigue el mismo orden que la narrativa.
> - **Usa la matriz y el checklist:** dos minutos de revisión evitan horas de depuración.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Trazabilidad** | Conexión coherente entre todos los diagramas del diseño |
| **Regla de la existencia** | Todo mensaje de la secuencia existe como método en las clases |
| **Regla del estado** | Todo cambio de estado tiene atributo y método en las clases |
| **Regla de la participación** | Todo objeto de la secuencia tiene su clase dibujada |
| **Regla del flujo** | El diagrama de actividad sigue el flujo del caso de uso |
| **Mapa de coherencia** | Recorrido único: casos de uso → actividad → secuencia → clases → estados → código |
| **Matriz de verificación** | Tabla que cruza lo que ves en un diagrama con lo que debe haber en otro |
| **Checklist final** | Lista de comprobación por diagrama antes de entregar el diseño |

> 💡 **¿Qué viene después?** En el **Punto 08: resumen y conclusiones** cierras la UD05 con el mapa conceptual de la unidad, el glosario, los errores comunes, el checklist de supervivencia y los ejercicios de repaso para el examen.
