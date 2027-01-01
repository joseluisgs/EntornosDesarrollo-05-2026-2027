- [4. Diagramas de interacción: secuencia (Sequence diagram)](#4-diagramas-de-interacción-secuencia-sequence-diagram)
  - [4.1. Elementos y simbología técnica](#41-elementos-y-simbología-técnica)
    - [Tutorial: componentes del diagrama de secuencia en Mermaid](#tutorial-componentes-del-diagrama-de-secuencia-en-mermaid)
  - [4.2. Creación y destrucción de objetos](#42-creación-y-destrucción-de-objetos)
    - [A) creación (`<<new>>`)](#a-creación-new)
    - [B) destrucción (`X`)](#b-destrucción-x)
  - [4.3. Condicional con alt (if-else)](#43-condicional-con-alt-if-else)
  - [4.4. Bucles (loop / foreach)](#44-bucles-loop--foreach)
  - [4.5. Operaciones del repositorio (CRUD completo)](#45-operaciones-del-repositorio-crud-completo)
    - [1. GetAll (Obtener todos)](#1-getall-obtener-todos)
    - [2. GetById (Obtener por ID con alt)](#2-getbyid-obtener-por-id-con-alt)
    - [3. Create (Crear con new)](#3-create-crear-con-new)
    - [4. Update (Actualizar con alt)](#4-update-actualizar-con-alt)
    - [5. Delete (Borrar con alt y destrucción)](#5-delete-borrar-con-alt-y-destrucción)
    - [6. Código completo: clase ProductoRepository](#6-código-completo-clase-productorepository)
  - [4.6. Ejemplo de carrito de compra](#46-ejemplo-de-carrito-de-compra)
    - [Fragmentos par y opt: paralelo y opción](#fragmentos-par-y-opt-paralelo-y-opción)
  - [4.7. Cómo se modela un error en la secuencia](#47-cómo-se-modela-un-error-en-la-secuencia)


# 4. Diagramas de interacción: secuencia (Sequence diagram)

> 💡 **Punto de partida:** Cuando pulsas "Iniciar sesión" en Netflix, en menos de un segundo se comprueban tus credenciales, se carga tu perfil y empieza a reproducirse el último episodio. ¿Qué objeto le dice a qué otro objeto qué tiene que hacer, y en qué orden? Ese guión es exactamente lo que vamos a dibujar en este punto.

> 💡 **¿Por qué me importa?**
> El diagrama de casos de uso te dice *qué* hace el sistema, pero se queda corto: no cuenta qué objetos intervienen, en qué orden se hablan ni qué pasa si algo falla por el camino. Sin ese guión, cada quien programa "a su manera" y al final las piezas no encajan.
> 
> 🔗 **Conexión con otros puntos:** En el **Punto 02: Diagramas de casos de uso** definiste qué pide el usuario (por ejemplo, *Iniciar sesión* o *Finalizar compra*); aquí bajamos un nivel y dibujamos la secuencia exacta de mensajes que hace posible ese caso de uso. En el **Punto 03: Documentación narrativa de casos de uso** escribiste ese flujo en palabras; ahora lo traducimos a UML. Y en el **Punto 05: Diagramas de estados** verás la otra cara del comportamiento: el ciclo de vida de un solo objeto frente a la conversación que se produce entre varios.

El **diagrama de secuencia** modela la lógica de ejecución: representa cómo los objetos se envían mensajes entre sí en un orden temporal concreto. Es la guía técnica para que el programador sepa qué métodos llamar y qué condiciones controlar.

**Objetivos de aprendizaje:**

- Interpretar un diagrama de secuencia completo a partir de su simbología (CCEE c)
- Elaborar diagramas de interacción sencillos con Mermaid y comprobar su equivalente en ASCII (CCEE d)
- Identificar los elementos del diagrama: actores, participantes, líneas de vida y activaciones
- Representar la creación (`<<new>>`) y la destrucción (`X`) de objetos dentro de un flujo
- Aplicar los fragmentos de interacción `alt`, `loop`, `par` y `opt`
- Traducir un diagrama de secuencia a las cinco operaciones CRUD de un repositorio en C#

> 💡 **Analogía:** El diagrama de secuencia es el *storyboard* de una película: cada participante es una escena, los mensajes son los diálogos y el eje vertical es el tiempo. Es como ver la película con marcas de tiempo en cada fotograma.

> 📝 **Nota:** Si el diagrama de clases es el "reparto de actores" (quiénes hay), el diagrama de secuencia es el "guión técnico" (qué se dicen y cuándo). Ninguna película se filma sin guion; ningún proyecto serio se codifica sin diagrama de secuencia. Piensa en él como la partitura de tu sistema: indica qué objetos participan, qué mensajes se envían, en qué orden y bajo qué condiciones. Si lo tienes claro antes de programar, el código sale solo.

## 4.1. Elementos y simbología técnica

Antes de tocar la notación técnica, vamos a mirar un ejemplo mínimo para que cojas el punto de partida visual: un usuario que inicia sesión, un sistema que lo valida y una base de datos que confirma la operación.

**Tu primer diagrama de secuencia: iniciar sesión**

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as Sistema
    participant B as Base de datos

    U->>S: iniciarSesion(usuario, password)
    activate S
    S->>B: buscarUsuario(usuario)
    activate B
    B-->>S: usuario encontrado
    deactivate B
    S-->>U: sesión iniciada
    deactivate S
```

Cada flecha es un **mensaje** que viaja de un objeto a otro, y las barras que crean `activate` y `deactivate` dicen en qué momento está trabajando cada uno. El actor inicia la conversación, el sistema hace su trabajo consultando los datos y devuelve el resultado: ese es el esquema de cualquier diagrama de secuencia, por grande que sea.

> 💡 **Consejo:** Dibuja siempre primero en papel quiénes participan y qué mensajes se cruzan. Cuando el flujo ya se entiende, tradúcelo a Mermaid: la herramienta solo pinta lo que tú ya has decidido.

### Tutorial: componentes del diagrama de secuencia en Mermaid

Con el ejemplo anterior en la cabeza, vamos a bajar a la notación concreta. Este es el mismo patrón en su versión más genérica, tal como lo usarás como plantilla para tus propios diagramas:

**Representación en Mermaid de la plantilla genérica:**

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as Sistema
    participant B as Base de datos

    U->>S: solicitud
    activate S
    S->>B: consulta
    activate B
    B-->>S: resultados
    deactivate B
    S-->>U: respuesta
    deactivate S
```

Con esa plantilla en mente, estos son los elementos que Mermaid entiende y que verás en todos los diagramas de secuencia:

| Elemento                 | Símbolo/Notación    | Mermaid                  | Descripción                            |
| ------------------------ | ------------------- | ------------------------ | -------------------------------------- |
| **Actor**                | 🥷                   | `actor`                  | Entidad externa que inicia el flujo    |
| **Participante/Sistema** | ⬜                   | `participant`            | Objeto o clase en el sistema           |
| **Línea de Vida**        | &#12494;            | `rectángulo/discontinua` | Existencia del objeto en el tiempo     |
| **Activación**           | ⬛                   | `activate/deactivate`    | Período donde el objeto ejecuta código |
| **Mensaje Síncrono**     | &#8594; sólida      | `->>`                    | El emisor espera respuesta             |
| **Mensaje de Retorno**   | &#8592; discontinua | `-->>`                   | Valor devuelto                         |
| **Mensaje Asíncrono**    | &#8594; abierta     | `->`                     | El emisor NO espera                    |

> 💡 **Consejo:** En Mermaid, `activate` y `deactivate` crean las "barras de activación" que indican cuándo un objeto está "trabajando". Úsalas siempre que un objeto ejecute lógica.

> ⚠️ **Advertencia:** Olvidar las activaciones. Sin ellas, no sabes qué objeto está procesando en cada momento y el diagrama se lee como una lista de mensajes sueltos.

Para que el diagrama sirva de especificación de verdad, los mensajes tienen que escribirse exactamente como llegarán al código:

**Código en C#:**

```csharp
// ❌ MALO: mensajes vagos en el diagrama → nadie sabe qué método llamar
//    "el sistema comprueba todo y devuelve la respuesta"

// ✅ BUENO: el mensaje es literalmente la llamada que se va a codificar
//    Admin->>Repo: GetById(id)
public Producto? GetById(int id)
{
    return _db.FirstOrDefault(p => p.Id == id);
}
```

## 4.2. Creación y destrucción de objetos

En un flujo real los objetos no existen desde el principio: nacen cuando alguien los necesita y desaparecen cuando dejan de ser útiles. Vamos a ver cómo se marca cada uno de esos dos instantes.

### A) creación (`<<new>>`)

Se representa con una flecha que apunta directamente al **rectángulo del objeto** que nace: el mensaje `<<new>>` es el momento exacto en el que deja de no existir.

**Diagrama en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Sistema
    Admin->>Sistema: registrarUsuario(datos)
    activate Sistema
    create participant U as u:Usuario
    Sistema->>U: <<new>>(datos)
    Sistema-->>Admin: usuario creado
    deactivate Sistema
```

En texto plano se ve la misma historia con menos adornos: el Admin lanza el mensaje y, a partir de ese punto, `u:Usuario` ya tiene su propia columna.

**Representación en ASCII:**

```text
  [ ADMIN ]            [ SISTEMA ]             [ u:USUARIO ]
      |                     |                       |
      |--- registrar() ---->|                       |
      |                     |------- <<new>> ------>[ ]
      |                     |                       |
```

Y este es el fragmento de C# que produce esa creación: la propia palabra `new` es el mensaje del diagrama.

**Código en C#:**

```csharp
public void RegistrarUsuario(string nombre) {
    // La instanciación de la clase es el mensaje <<new>>
    Usuario u = new Usuario(nombre); 
}
```

> 💡 **Analogía:** Crear un objeto es como el nacimiento de una persona. El hospital (el sistema) recibe la solicitud y el bebé (el objeto nuevo) viene al mundo: antes no existía, después de `new` existe.

> 📝 **Nota:** En Mermaid, `create participant` debe aparecer ANTES del primer mensaje al objeto. Si lo escribes después, la barra de vida aparece tarde y el orden se lee mal.

### B) destrucción (`X`)

Representa el fin de la vida de un objeto. Se marca con una **X** al final de la línea de vida.

**Diagrama en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :Repository
    participant P as p:Producto

    Admin->>Repo: Delete(id)
    activate Repo
    Repo->>Repo: GetById(id)

    alt id no existe
        Repo-->>Admin: false
    else id existe
        Repo->>P: eliminar()
        destroy P
        P-->>Repo: x
        Repo-->>Admin: true
    end
    deactivate Repo
```

En ASCII la X aparece al final de la columna del objeto, justo donde su línea de vida se corta:

**Representación en ASCII:**

```text
  [ REPOSITORIO ]          [ p:PRODUCTO ]
         |                       |
         |------- Remove() ----->|
         |                       X  <-- Destrucción (Fin de vida)
```

En C#, la destrucción lógica es dejar de referenciar al objeto y quitarlo de la colección:

**Código en C#:**

```csharp
public void Eliminar(Producto p) {
    _db.Remove(p); // El objeto deja de estar referenciado y el recolector de basura lo destruye (X)
}
```

> ⚠️ **Advertencia:** En C# la destrucción real no es inmediata (se encarga el recolector de basura), pero en el diagrama marcamos la "destrucción lógica": el instante en el que el objeto ya no se usa más en nuestro flujo.

> 💡 **Analogía:** Destruir un objeto es como cuando alguien se va de una fiesta. La línea de vida llega a su fin y se marca con una X: esa persona (ese objeto) ya no participará más en la conversación.

## 4.3. Condicional con alt (if-else)

El fragmento **alt** representa una decisión lógica donde solo una de las opciones se ejecuta: es el `if` y el `else` del diagrama dibujados como una caja con dos (o más) compartimentos.

**Diagrama en Mermaid:**

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as Sistema

    U->>S: verificarAcceso(edad)
    alt edad >= 18
        S-->>U: "✅ Bienvenido"
    else edad < 18
        S-->>U: "❌ Acceso Denegado"
    end
```

En ASCII la caja del alt envuelve las dos ramas y deja claro que solo una se recorre:

**Representación en ASCII:**

```text
  +---------------------------------------+
  | alt [edad >= 18]                        |
  | --------------------------------------- |
  | Sistema -> Usuario: "Bienvenido"        |
  | --------------------------------------- |
  | [else]                                  |
  | Sistema -> Usuario: "Acceso Denegado"   |
  +---------------------------------------+
```

La condición del `alt` es exactamente la condición del `if` en C#: si cambia una, tiene que cambiar la otra.

**Código en C#:**

```csharp
public string VerificarAcceso(int edad) {
    if (edad >= 18) { // Bloque ALT principal
        return "Bienvenido";
    } else { // Bloque ELSE del ALT
        return "Acceso Denegado";
    }
}
```

> 💡 **Analogía:** Es el portero de una discoteca: evalúa la edad (la condición) y, si tiene 18 o más, entra (rama true); si no, no entra (rama false). Solo una opción se ejecuta, nunca ambas.

> 📝 **Nota:** `alt` significa que SOLO UNA de las ramas se ejecutará. Si necesitas que se ejecuten varias a la vez, usa `par` (paralelo); si ninguna es obligatoria, usa `opt` (opción). Los veremos en el último apartado de este punto.

## 4.4. Bucles (loop / foreach)

El fragmento **loop** representa la repetición de una serie de mensajes: lo que en C# es un `foreach`, en el diagrama es una caja que se recorre una vez por cada elemento.

**Diagrama en Mermaid:**

```mermaid
sequenceDiagram
    participant S as Sistema
    participant L as List<Producto>

    S->>L: procesarLista()
    loop para cada producto
        L->>L: aplicarDescuento()
    end
```

En ASCII la caja del loop encierra el mensaje que se repite:

**Representación en ASCII:**

```text
  +---------------------------------------+
  | loop [para cada producto en lista]      |
  | --------------------------------------- |
  | Sistema -> Producto: AplicarDescuento() |
  +---------------------------------------+
```

Y en C# la traducción es directa: el contenido de la caja es el cuerpo del bucle.

**Código en C#:**

```csharp
public void ProcesarLista(List<Producto> lista) {
    foreach (var p in lista) { // El bloque loop
        p.AplicarDescuento(); // Mensaje síncrono
    }
}
```

> 💡 **Consejo:** El loop en el diagrama debe indicar la condición o el rango, por ejemplo "para cada producto" o "mientras stock > 0". Un `loop` sin etiqueta es un hueco que el programador rellenará a su manera.

> 💡 **Analogía:** Imagina una cadena de montaje en la que cada producto pasa por la misma máquina (el mismo mensaje). El loop representa esa repetición: cada uno de los 1000 productos fabricados hoy pasa por la misma estación de trabajo.

## 4.5. Operaciones del repositorio (CRUD completo)

Ya conocemos los elementos, la creación, la destrucción, las decisiones y los bucles. Ahora los combinamos en el caso de uso que más vas a ver en proyectos y exámenes: un repositorio con las cinco operaciones CRUD. Cada operación se dibuja con su diagrama Mermaid, su representación en ASCII y su código C#.

### 1. GetAll (Obtener todos)

Obtiene la lista completa de objetos sin condiciones. Es la operación más simple: un mensaje de ida y una colección de vuelta.

**Representación en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :ProductoRepository
    Admin->>Repo: GetAll()
    activate Repo
    Repo-->>Admin: List<Producto>
    deactivate Repo
```

En ASCII queda como un simple intercambio entre el Admin y el repositorio:

**Representación en ASCII:**

```text
  [ ADMIN ]            [ :REPO ]
      |                    |
      |----- GetAll() ---->|
      |<-- List<Producto> -|
```

El método en C# solo devuelve la colección interna:

**Código en C#:**

```csharp
public List<Producto> GetAll() {
    return _db; // Retorna la colección completa
}
```

### 2. GetById (Obtener por ID con alt)

Busca un objeto específico y maneja el caso de que no exista: aquí el fragmento `alt` es imprescindible, porque hay dos resultados posibles y mutuamente excluyentes.

**Representación en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :ProductoRepository
    Admin->>Repo: GetById(id)
    activate Repo
    alt el ID existe
        Repo-->>Admin: objetoProducto
    else el ID no existe
        Repo-->>Admin: null
    end
    deactivate Repo
```

En ASCII la caja del alt se dibuja dentro del recorrido del mensaje:

**Representación en ASCII:**

```text
  [ ADMIN ]               [ :REPO ]
      |                       |
      |----- GetById(id) ---->|
      |      +----------------|------------------+
      |      | alt [encontrado]                  |
      |      |<--- return objetoProducto --------|
      |      |-----------------------------------|
      |      | [else]                            |
      |      |<--- return null ------------------|
      |      +-----------------------------------+
```

En C#, el `alt` se resuelve con un `FirstOrDefault` que devuelve el objeto o `null`:

**Código en C#:**

```csharp
public Producto? GetById(int id) {
    return _db.FirstOrDefault(p => p.Id == id);
}
```

### 3. Create (Crear con new)

Instanciación de un nuevo objeto y su persistencia: aquí conviven el fragmento `create participant` del apartado 4.2 y el mensaje `Add`.

**Representación en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :ProductoRepository
    create participant P as p:Producto
    Admin->>P: <<new>>(datos)
    Admin->>Repo: Add(p)
    Repo-->>Admin: void
```

En ASCII vemos cómo el Admin crea el producto y a continuación se lo entrega al repositorio:

**Representación en ASCII:**

```text
  [ ADMIN ]          [ p:PRODUCTO ]          [ :REPO ]
      |                   |                      |
      |---- <<new>> ---->[ ]                     |
      |     |     |
      | --- | --- |Add(p) ------>|
```

El método en C# es una línea, pero en el diagrama se ve todo lo que ocurre antes:

**Código en C#:**

```csharp
public void Add(Producto p) {
    _db.Add(p);
}
```

### 4. Update (Actualizar con alt)

Busca primero el objeto; si existe, modifica sus propiedades. Otra vez aparece el `alt`, porque actualizar algo que no existe es un error que hay que prever.

**Representación en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :Repo
    participant P as p:Producto
    Admin->>Repo: Update(id, nuevoNombre)
    activate Repo
    Repo->>Repo: GetById(id)
    alt p == null
        Repo-->>Admin: false
    else p != null
        Repo->>P: setNombre(nuevoNombre)
        Repo-->>Admin: true
    end
    deactivate Repo
```

En ASCII se aprecia la llamada interna a `GetById` antes de entrar en la caja de decisión:

**Representación en ASCII:**

```text
  [ ADMIN ]               [ :REPO ]              [ p:PRODUCTO ]
      |                       |                       |
      |--- Update(id) ------->|                       |
      |      +----------------|-----------------------|-----------+
      |      | alt [p == null]|                       |           |
      |      |<-- return false|                       |           |
      |      |----------------|-----------------------|-----------|
      |      | [else]         |                       |           |
      |      |                |----- setNombre() ---->|           |
      |      |<-- return true |                       |           |
      |      +----------------|-----------------------|-----------+
```

Y en C# el flujo es idéntico al diagrama: buscar, comprobar y modificar.

**Código en C#:**

```csharp
public bool Update(int id, string nuevoNombre) {
    var p = GetById(id); 
    if (p == null) return false; // Bloque ALT
    // Rama [else]
    p.Nombre = nuevoNombre;
    return true; // Bloque ELSE
}
```

### 5. Delete (Borrar con alt y destrucción)

Busca el objeto y lo elimina de la colección. Es la única operación que combina las tres ideas del punto: búsqueda con `alt`, mensaje `eliminar()` y destrucción marcada con `X`.

**Representación en Mermaid:**

```mermaid
sequenceDiagram
    actor Admin
    participant Repo as :Repository
    participant P as p:Producto

    Admin->>Repo: Delete(id)
    activate Repo
    Repo->>Repo: GetById(id)

    alt id no existe
        Repo-->>Admin: false
    else id existe
        Repo->>P: eliminar()
        destroy P
        P-->>Repo: x
        Repo-->>Admin: true
    end
    deactivate Repo
```

En ASCII aparecen las dos ramas del alt y la X de destrucción en la columna del producto:

**Representación en ASCII:**

```text
   [ ADMIN ]               [ : REPO ]              [ p: PRODUCTO ]
      |                       |                       |
      |--- Delete(id) ------->|                       |
      |                       +--- GetById(id)        |
      |      +----------------|-----------------------------------+
      |      | alt [p == null]|                       |           |
      |      |                |                       |           |
      |      |<-- false ------|                       |           |
      |      |----------------|-----------------------------------+
      |      | [else]         |                       |           |
      |      |                |---- eliminar() ------>|           |
      |      |                |                       X (destroy) |
      |      |                |<------ x -------------|           |
      |      |<-- true -------|                       |           |
      |      +----------------|-----------------------------------+
      |                       |                       |
```

El método en C# devuelve `true` si borró y `false` si el objeto ni siquiera existía:

**Código en C#:**

```csharp
public bool Delete(int id) {
    var p = GetById(id);
    if (p == null) return false;
    _db.Remove(p);
    return true;
}
```

### 6. Código completo: clase ProductoRepository

Una vez dibujadas las cinco operaciones, así queda la clase completa con sus cinco métodos y, debajo, el modelo `Producto` con el que trabaja. Compáralo con tus diagramas: cada método es, literalmente, uno de ellos.

**Código en C#:**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace SistemaVentas.Persistencia
{
    public class ProductoRepository
    {
        private List<Producto> _db = new List<Producto>();

        public List<Producto> GetAll() 
        {
            return _db; 
        }

        public Producto? GetById(int id) 
        {
            return _db.FirstOrDefault(p => p.Id == id);
        }

        public void Add(Producto p) 
        {
            _db.Add(p);
        }

        public bool Update(int id, string nuevoNombre) 
        {
            var p = GetById(id); 
            if (p == null) return false;
            p.Nombre = nuevoNombre;
            return true;
        }

        public bool Delete(int id) 
        {
            var p = GetById(id);
            if (p == null) return false;
            _db.Remove(p);
            return true;
        }
    }

    public class Producto 
    {
        public int Id { get; set; }
        public string Nombre { get; set; }
        public int Stock { get; set; }

        public bool HayStock(int cantidad) => Stock >= cantidad;
        public void DescontarStock(int cantidad) => Stock -= cantidad;
    }
}
```

## 4.6. Ejemplo de carrito de compra

Vamos a montar un caso real con dos repositorios y la lógica de negocio repartida donde toca: la validación de stock vive en el repositorio de productos, la venta se crea como objeto nuevo y su persistencia ocurre en el repositorio de ventas. Este es el flujo completo de `finalizarCompra()`, con bucle por los items y decisión `alt` por cada uno.

**Diagrama en Mermaid:**

```mermaid
sequenceDiagram
    actor Cliente
    participant C as :Carrito
    participant RP as :ProductoRepo
    participant RV as :VentaRepo

    Cliente->>C: finalizarCompra()
    activate C
    create participant V as v:Venta
    C->>V: <<new>>(fecha, cliente)
    
    loop para cada item
        C->>RP: GetById(item.Id)
        RP-->>C: p:Producto
        
        alt p.HayStock(item.Cantidad)
            C->>p: descontarStock(item.Cantidad)
            C->>RP: Update(p)
            create participant LV as lv:LineaVenta
            C->>LV: <<new>>(p, item.Cantidad)
            C->>V: agregarLinea(lv)
        else sin stock
            C-->>Cliente: "Error: Stock insuficiente"
        end
    end
    
    C->>RV: Add(v)
    RV-->>C: void
    C-->>Cliente: "Compra finalizada con exito"
    deactivate C
```

La misma historia, dibujada en texto plano para que puedas copiarla y pegarla donde no haya renderizado de Mermaid:

**Representación en ASCII:**

```text
 [ CLIENTE ]      [ :CARRITO ]      [ :PROD_REPO ]      [ :VENTA_REPO ]      [ v:VENTA ]
      |                |                  |                   |                   |
      |-- finalizar()->|                  |                   |                   |
      |                |------- <<new>> ---------------------------------------->[ ]
      |                |                  |                   |                   |
      |          +-----|------------------|-------------------|-------------------|-----+
      |          | loop [cada item]       |                   |                   |     |
      |          |     |                  |                   |                   |     |
      |          |     |--- GetById() --->|                   |                   |     |
      |          |     |<--- p:Producto --|                   |                   |     |
      |          |     |                  |                   |                   |     |
      |          |   +-|------------------|-------------------|-------------------|--+  |
      |          |   | alt [HayStock]     |                   |                   |  |  |
      |          |   | |--- descontar() --------------------->[p:Producto]        |  |  |
      |          |   | |--- Update(p) --->|                   |                   |  |  |
      |          |   | |                  |                   |                   |  |  |
      |          |   | |------- <<new LineaVenta>> ---------->[lv]                |  |  |
      |          |   | |--- agregarLinea(lv) ------------------------------------>|  |  |
      |          |   |--------------------|-------------------|-------------------|--|  |
      |          |   | [else]             |                   |                   |  |  |
      |          |   |<-- "Error stock"-|                   |                   |  |  |
      |          |   +-|------------------|-------------------|-------------------|--+  |
      |          +-----|------------------|-------------------|-------------------|-----+
      |                |                  |                   |                   |
      |                |------------------------- Add(v) ---->|                   |
      |                |<--- void ----------------------------|                   |
      | <--- "OK" -----|                                                          |
```

Y así se ve ese mismo flujo traducido a C#, con la clase `FinalizarCompra()` recorriendo los items, descontando stock y guardando la venta:

**Código en C#:**

```csharp
public class Carrito 
{
    private List<ItemCarrito> _items = new List<ItemCarrito>();
    private ProductoRepository _prodRepo;
    private VentaRepository _ventaRepo;

    public void FinalizarCompra(Cliente cliente) 
    {
        Venta nuevaVenta = new Venta(DateTime.Now, cliente);

        foreach (var item in _items) 
        {
            Producto p = _prodRepo.GetById(item.ProductoId);

            if (p != null && p.HayStock(item.Cantidad)) 
            {
                p.DescontarStock(item.Cantidad);
                _prodRepo.Update(p.Id, p.Nombre);
                LineaVenta linea = new LineaVenta(p, item.Cantidad);
                nuevaVenta.AgregarLinea(linea);
            } 
            else 
            {
                Console.WriteLine("Error: No hay stock suficiente para " + item.Nombre);
                return;
            }
        }

        _ventaRepo.Add(nuevaVenta);
        _items.Clear();
    }
}
```

### Fragmentos par y opt: paralelo y opción

Además de `alt` y `loop`, Mermaid ofrece dos fragmentos muy útiles cuando el flujo se complica. **`par`** divide un paso en varias ramas que se ejecutan a la vez (en paralelo) y se separan con `and`; **`opt`** envuelve un paso opcional que solo se ejecuta si se cumple la condición. En el carrito, al confirmar la compra podríamos enviar el correo al cliente y registrar la operación en el log al mismo tiempo.

**Fragmento `par` (paralelo):**

```mermaid
sequenceDiagram
    participant C as :Carrito
    participant Mail as :EmailService
    participant Log as :LogService

    C->>C: finalizarCompra()
    par enviar correo al cliente
        C->>Mail: enviarConfirmacion(v)
    and registrar en el log
        C->>Log: registrar("compra finalizada")
    end
    C-->>C: listo
```

El fragmento `opt` funciona igual, pero con una sola rama condicional: dentro solo se escribe lo que ocurre si la condición se cumple.

**Fragmento `opt` (opcional):**

```mermaid
sequenceDiagram
    participant C as :Carrito
    participant Cup as :CuponesService

    C->>C: finalizarCompra()
    opt cupón introducido por el cliente
        C->>Cup: aplicar(codigo)
        Cup-->>C: descuento aplicado
    end
    C->>C: guardarVenta()
```

> ⚠️ **Advertencia:** No mezcles `alt` con `par`. `alt` es exclusivo (solo se ejecuta una rama) y `par` es simultáneo (se ejecutan todas); usar uno donde toca el otro hace que el diagrama mienta sobre lo que hará el código.

> 💡 **Consejo:** Etiqueta siempre el `par` y el `opt` con la razón de ser del fragmento ("enviar correo", "cupón introducido"), no con un genérico "opcional". Quien lea el diagrama debe entender el porqué sin preguntar.

## 4.7. Cómo se modela un error en la secuencia

Un flujo puede terminar mal, y el diagrama tiene que contarlo: el error no es un pie de página, es **un mensaje más**. En este curso el error vuelve como dato (el patrón `Result` del ejemplo de gestión académica), así que se dibuja como un retorno normal cuyo valor es el error:

```mermaid
sequenceDiagram
    participant P as Programa
    participant S as Servicio
    participant R as Repositorio
    P->>S: GetById(999)
    S->>R: GetById(999)
    alt Existe
        R-->>S: persona
        S-->>P: Persona
    else No existe
        R-->>S: null
        S-->>P: PersonaError.PersonaNoExiste
    end
    Note over P: el menú pinta el Código y el Mensaje del error
```

> 💡 **Consejo:** si la operación no tiene nada que devolver en el éxito («liberar butaca», «vaciar la caché»), el retorno es la forma sin dato: `Result(Exito, PersonaError)`, donde `Exito` es solo un marcador. Nunca devuelvas un `bool` para esto: `false` puede significar «hecho, resultado negativo» («no existía»), el error no estaría en la unión y el `switch` exhaustivo no lo cubriría.

> 💡 **Consejo:** la jerarquía de errores se declara **`closed`** (C# 15), no `abstract`: así el compilador comprueba la exhaustividad de los `switch` y, si falta una hoja, te dice cuál es (CS8509) en vez de exigirte un `_` que se traga los errores nuevos.

> 📝 **Nota:** si trabajas con la versión de excepciones, el mensaje se etiqueta `<<throw>>` y hay que dibujar también quién lo captura con `<<catch>>`; si nadie lo atrapa, el flujo se corta ahí mismo.

> ⚠️ **Advertencia:** un diagrama que solo dibuja el camino feliz miente sobre el sistema. Si el enunciado dice «si el DNI no existe», esa rama tiene que estar en el dibujo: es la que el programador tendrá que implementar.

📌 **Ejemplo real:** Cuando inicias sesión en Netflix, el cliente envía tus credenciales al servidor (mensaje síncrono), el servidor consulta la base de datos y el `alt` decide entre cargar el perfil o devolver un error de acceso. Si la autenticación va bien, en paralelo se descargan las recomendaciones mientras se recupera el historial de visualización: ese guión, con sus ramas y sus paralelismos, es exactamente un diagrama de secuencia.

> 💡 **Buenas prácticas con diagramas de secuencia:**
> - **Un diagrama, un caso de uso.** Si el dibujo supera una pantalla, estás mezclando flujos: divide en varios diagramas.
> - **Activa lo que trabaja.** Usa `activate` y `deactivate` en todo objeto que ejecute lógica; sin barras no se ve quién hace qué.
> - **Nombra los mensajes como métodos.** La flecha debe ser literalmente la llamada que se va a programar (`GetById(id)`), no "hacer la búsqueda".
> - **`alt` solo para decisiones reales.** Si no hay dos resultados mutuamente excluyentes, no pongas caja de decisión.
> - **Cuida el orden de creación.** `create participant` antes del primer mensaje y `destroy` en el momento exacto en que el objeto deja de usarse.
> - **Del diagrama al código, y del código al diagrama.** Si cambia el código, actualiza el dibujo: son dos vistas de la misma verdad.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Línea de vida** | Rectángulo vertical que representa la existencia de un objeto a lo largo del tiempo |
| **Activación** | Barra `activate`/`deactivate` que indica cuándo un objeto está ejecutando código |
| **Mensaje síncrono** | `->>`: el emisor espera la respuesta del receptor |
| **Mensaje de retorno** | `-->>`: devuelve un valor al emisor (línea discontinua) |
| **Creación** | `create participant` + mensaje `<<new>>`: el instante en que nace un objeto |
| **Destrucción** | `destroy` + `X` al final de la línea de vida (destrucción lógica) |
| **Fragmento `alt`** | Decisión if-else: solo se ejecuta una rama |
| **Fragmento `loop`** | Repetición de mensajes equivalente a un `foreach` |
| **Fragmento `par`** | Ramas que se ejecutan en paralelo, separadas con `and` |
| **Fragmento `opt`** | Paso opcional que solo se ejecuta si se cumple la condición |

> 💡 **¿Qué viene después?** En el **Punto 05: Diagramas de estados** cambiaremos de perspectiva: en lugar de seguir la conversación entre varios objetos, nos fijaremos en la vida de un solo objeto y en los estados por los que pasa ("disponible", "agotado", "eliminado") hasta que aprendas a modelar sus transiciones.
