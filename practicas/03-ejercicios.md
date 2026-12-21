- [Parte 1: Diagramas de Casos de Uso (10 Ejercicios)](#parte-1-diagramas-de-casos-de-uso-10-ejercicios)
    - [Ejercicio 1: La Tienda Online "CyberShop" (Carrito de Compra)](#ejercicio-1-la-tienda-online-cybershop-carrito-de-compra)
    - [Ejercicio 2: Gestión de Fincas "La Urbana" (CRUD Completo)](#ejercicio-2-gestión-de-fincas-la-urbana-crud-completo)
    - [Ejercicio 3: El Cajero Automático Avanzado](#ejercicio-3-el-cajero-automático-avanzado)
    - [Ejercicio 4: Sistema de Puntos de Información Universitaria (PIU)](#ejercicio-4-sistema-de-puntos-de-información-universitaria-piu)
    - [Ejercicio 5: App de Comida "Pesadilla en la Cocina"](#ejercicio-5-app-de-comida-pesadilla-en-la-cocina)
    - [Ejercicio 6: Gestión de Biblioteca Municipal](#ejercicio-6-gestión-de-biblioteca-municipal)
    - [Ejercicio 7: Red Social "FaceSpace"](#ejercicio-7-red-social-facespace)
    - [Ejercicio 8: Gestión de Calificaciones Académicas](#ejercicio-8-gestión-de-calificaciones-académicas)
    - [Ejercicio 9: Máquina Expendedora Inteligente](#ejercicio-9-máquina-expendedora-inteligente)
    - [Ejercicio 10: Clínica Veterinaria (Citas y CRUD)](#ejercicio-10-clínica-veterinaria-citas-y-crud)
- [Parte 2: Descripciones de Casos de Uso (5 Ejercicios)](#parte-2-descripciones-de-casos-de-uso-5-ejercicios)
    - [Ejercicio 11: Descripción de "Realizar Compra" (Tienda Online)](#ejercicio-11-descripción-de-realizar-compra-tienda-online)
    - [Ejercicio 12: Descripción de "Alquilar Piso" (Gestión Fincas)](#ejercicio-12-descripción-de-alquilar-piso-gestión-fincas)
    - [Ejercicio 13: Descripción de "Retirar Efectivo" (Cajero Automático)](#ejercicio-13-descripción-de-retirar-efectivo-cajero-automático)
    - [Ejercicio 14: Descripción de "Instalación de PIU" (Universidad)](#ejercicio-14-descripción-de-instalación-de-piu-universidad)
    - [Ejercicio 15: Descripción de "Poner Notas" (Calificaciones)](#ejercicio-15-descripción-de-poner-notas-calificaciones)
- [Parte 3: Diagramas de Secuencia del Sistema (10 Ejercicios)](#parte-3-diagramas-de-secuencia-del-sistema-10-ejercicios)
    - [Ejercicio 16: Comprar una Lata de Refresco](#ejercicio-16-comprar-una-lata-de-refresco)
    - [Ejercicio 17: Partida de "Las Siete y Media"](#ejercicio-17-partida-de-las-siete-y-media)
    - [Ejercicio 18: Aldeano Mina Oro (Age of Empires)](#ejercicio-18-aldeano-mina-oro-age-of-empires)
    - [Ejercicio 19: Validar Tarjeta de Crédito (TPV)](#ejercicio-19-validar-tarjeta-de-crédito-tpv)
    - [Ejercicio 20: Alquiler de Película Online](#ejercicio-20-alquiler-de-película-online)
    - [Ejercicio 21: Login en Facebook](#ejercicio-21-login-en-facebook)
    - [Ejercicio 22: Chicote evalúa un plato](#ejercicio-22-chicote-evalúa-un-plato)
    - [Ejercicio 23: Emisión de Recibo Mensual](#ejercicio-23-emisión-de-recibo-mensual)
    - [Ejercicio 24: Actualización de Software del PIU](#ejercicio-24-actualización-de-software-del-piu)
    - [Ejercicio 25: Devolución de Libro con Multa](#ejercicio-25-devolución-de-libro-con-multa)
- [Parte 4: Diagramas de Estados (5 Ejercicios)](#parte-4-diagramas-de-estados-5-ejercicios)
    - [Ejercicio 26: Ciclo de Vida de una Multa de Tráfico](#ejercicio-26-ciclo-de-vida-de-una-multa-de-tráfico)
    - [Ejercicio 27: Ciclo de Vida de una Mesa de Restaurante](#ejercicio-27-ciclo-de-vida-de-una-mesa-de-restaurante)
    - [Ejercicio 28: Estados de un Pedido Online](#ejercicio-28-estados-de-un-pedido-online)
    - [Ejercicio 29: Reloj Digital (Modos)](#ejercicio-29-reloj-digital-modos)
    - [Ejercicio 30: Lavadora](#ejercicio-30-lavadora)
- [Parte 5: Ejemplos de CRUD (Para practicar)](#parte-5-ejemplos-de-crud-para-practicar)


---

# Parte 1: Diagramas de Casos de Uso (10 Ejercicios)

*Instrucciones:* Para cada ejercicio, identifica los **Actores**, los **Casos de Uso** y las relaciones **<<include>>** (obligatorio/siempre ocurre) y **<<extend>>** (opcional/excepción). Dibuja el diagrama correspondiente.

> 💡 **Consejo:** los ejercicios 1 y 3 traen una **solución de ejemplo** comentada. El resto son para que los dibujes tú: cuando termines, compara con el de un compañero y discutid las diferencias, que es donde se aprende.

### Ejercicio 1: La Tienda Online "CyberShop" (Carrito de Compra)

Una empresa de e-commerce necesita modelar su proceso de ventas. Cualquier usuario web puede buscar productos en el catálogo. Sin embargo, para realizar una compra, el usuario debe ser un **Cliente Registrado**. El proceso de **"Realizar Compra"** es el núcleo del sistema.
Para realizar la compra, el sistema **siempre** debe **"Verificar Stock"** de los productos. Además, durante la compra, si el cliente tiene un cupón promocional, puede **"Aplicar Descuento"** (esto no pasa siempre).
El pago se realiza dentro del proceso de compra, pero puede fallar. Si el pago es con tarjeta de crédito, el sistema conecta con una pasarela externa.
Existe un **Administrador** que puede gestionar el catálogo (CRUD de productos) y bloquear usuarios fraudulentos.

**✅ Solución de ejemplo (Ejercicio 1):**

- **Actores:** Visitante (consulta el catálogo), Cliente registrado (compra), Administrador (catálogo y bloqueos) y Pasarela de pago (actor externo, sistema).
- **Casos de uso:** Buscar producto, Realizar compra, Verificar stock, Aplicar descuento, Pagar, Gestionar catálogo y Bloquear usuario.
- **Relaciones:** `Verificar stock` y `Pagar` son **include** de `Realizar compra` (siempre ocurren); `Aplicar descuento` es un **extend** (solo si el cliente tiene cupón).

**Diagrama de casos de uso:**

```mermaid
graph LR
    Visitante["Visitante"]
    Cliente["Cliente registrado"]
    Admin["Administrador"]
    Pasarela["Pasarela de pago"]

    subgraph CyberShop["CyberShop"]
        Buscar((Buscar producto))
        Comprar((Realizar compra))
        Stock((Verificar stock))
        Descuento((Aplicar descuento))
        Pagar((Pagar))
        Catalogo((Gestionar catalogo))
        Bloquear((Bloquear usuario))
    end

    Visitante --> Buscar
    Cliente --> Comprar
    Comprar -.->|include| Stock
    Descuento -.->|extend| Comprar
    Comprar -.->|include| Pagar
    Pagar --> Pasarela
    Admin --> Catalogo
    Admin --> Bloquear

    style Visitante fill:#607D8B,color:#fff
    style Cliente fill:#4CAF50,color:#fff
    style Admin fill:#FF9800,color:#fff
    style Pasarela fill:#607D8B,color:#fff
    style Comprar fill:#2196F3,color:#fff
    style Stock fill:#9C27B0,color:#fff
    style Descuento fill:#f44336,color:#fff
    style Pagar fill:#2196F3,color:#fff
```

> ⚠️ **Advertencia:** la flecha de `extend` va del caso que amplía **al caso base** (`Aplicar descuento → Realizar compra`), justo al revés que la de `include`. Es el error más habitual en los exámenes.

### Ejercicio 2: Gestión de Fincas "La Urbana" (CRUD Completo)

Una empresa propietaria de inmuebles necesita un sistema.

* El **Propietario** gestiona los inmuebles. Un inmueble puede ser un Edificio, un Piso o un Local. El propietario debe poder dar de **Alta**, **Baja**, **Modificar** y **Consultar** (CRUD) tanto Edificios como Pisos y Locales.
* Nota: La gestión de un Edificio puede conllevar opcionalmente la gestión de sus pisos o locales asociados.
* Existe un **Inquilino** (persona con nómina o aval). El inquilino puede **"Alquilar Inmueble"**. Esta acción puede especializarse en "Alquilar Piso", "Alquilar Local" o "Alquilar Edificio".
* Para alquilar, **siempre** es necesario **"Identificarse"**. El inquilino también puede "Desalquilar" o "Consultar sus recibos", acciones que también requieren identificación obligatoria.

### Ejercicio 3: El Cajero Automático Avanzado

Un cliente bancario se acerca a un cajero. Su objetivo principal es **"Sacar Dinero"**.
Para sacar dinero, el sistema **siempre** debe **"Validar PIN"** y **"Comprobar Saldo"**.
Si el cliente introduce mal el PIN tres veces, el sistema ejecutará la acción **"Retener Tarjeta"** (esto es una extensión de la validación).
El cliente también puede **"Realizar Transferencia"** y **"Consultar Movimientos"**. Todas estas operaciones requieren, por seguridad, **"Validar PIN"**.
Un **Técnico de Mantenimiento** puede acceder al cajero para **"Reponer Billetes"** y **"Reiniciar Sistema"**, pero requiere una autenticación especial mediante llave física.

**✅ Solución de ejemplo (Ejercicio 3):**

- **Actores:** Cliente bancario, Técnico de mantenimiento y Banco (actor externo que valida el PIN).
- **Casos de uso:** Sacar dinero, Validar PIN, Comprobar saldo, Retener tarjeta, Realizar transferencia, Consultar movimientos, Reponer billetes y Reiniciar sistema.
- **Relaciones:** `Validar PIN` es **include** de todas las operaciones del cliente; `Retener tarjeta` es un **extend** de la validación (solo cuando falla tres veces).

**Diagrama de casos de uso:**

```mermaid
graph LR
    Cliente["Cliente bancario"]
    Tecnico["Tecnico de mantenimiento"]

    subgraph Cajero["Cajero automatico"]
        Sacar((Sacar dinero))
        PIN((Validar PIN))
        Saldo((Comprobar saldo))
        Retener((Retener tarjeta))
        Transferir((Realizar transferencia))
        Movimientos((Consultar movimientos))
        Reponer((Reponer billetes))
        Reiniciar((Reiniciar sistema))
    end

    Cliente --> Sacar
    Cliente --> Transferir
    Cliente --> Movimientos
    Sacar -.->|include| PIN
    Sacar -.->|include| Saldo
    Retener -.->|extend| PIN
    Transferir -.->|include| PIN
    Movimientos -.->|include| PIN
    Tecnico --> Reponer
    Tecnico --> Reiniciar

    style Cliente fill:#4CAF50,color:#fff
    style Tecnico fill:#607D8B,color:#fff
    style Sacar fill:#2196F3,color:#fff
    style PIN fill:#9C27B0,color:#fff
    style Retener fill:#f44336,color:#fff
    style Saldo fill:#9C27B0,color:#fff
```

### Ejercicio 4: Sistema de Puntos de Información Universitaria (PIU)

La universidad instala kioscos informativos.

* **Usuario Final** (Alumno/Profesor/PAS): Puede **"Obtener Información"**. Para acceder a información privada (notas, nóminas), el sistema debe **"Identificar Usuario"** obligatoriamente.
* **Administrador**: Se encarga de la **"Instalación de PIUs"**. Esto puede implicar "Instalar Nuevo PIU" o "Instalar PIU Existente" (especialización). Esta acción siempre requiere registrar la ubicación.
* **Gestor**: Se encarga del **"Control de Funcionamiento"**. Si detecta un fallo, puede (opcionalmente) **"Realizar Acciones Correctivas"** (como reiniciar).
* **Operador**: Se encarga de la **"Gestión de Red"** y ver estadísticas.
* *Nota:* Todos los actores (Admin, Gestor, Operador, Usuario) deben autenticarse para entrar a sus menús, excepto para ver información pública.

### Ejercicio 5: App de Comida "Pesadilla en la Cocina"

Chicote diseña una app para controlar el caos.

* El **Camarero** utiliza la app para **"Gestionar Comanda"**. Esto incluye anotar platos y enviarlos a cocina.
* El **Cocinero** recibe la comanda y debe **"Confirmar Elaboración"**. Si faltan ingredientes (caso excepcional), debe **"Notificar Falta de Stock"** al sistema, lo cual cancela parcialmente la comanda.
* El **Cliente** (que descargó la app) puede **"Reservar Mesa"** y, tras comer, **"Evaluar Servicio"**.
* Chicote (**Supervisor**) puede ver todas las evaluaciones y **"Despedir Empleado"** si la media baja de 2 estrellas.
* Tanto "Reservar Mesa" como "Gestionar Comanda" incluyen obligatoriamente **"Verificar Disponibilidad"**.

### Ejercicio 6: Gestión de Biblioteca Municipal
Un **Socio** quiere llevarse libros. El caso de uso principal es **"Realizar Préstamo"**.
Para realizar un préstamo, el sistema debe **"Comprobar Sanciones"** (si tiene multas, no puede llevarse nada).
Si el libro no está disponible, el socio puede **"Realizar Reserva"**.
El **Bibliotecario** se encarga del CRUD de Libros (Alta, Baja, Modificación, Consulta) y del CRUD de Socios.
Además, el Bibliotecario registra la **"Devolución de Libro"**. Si el libro se devuelve tarde, el sistema extiende este caso de uso con **"Imponer Sanción"**.

### Ejercicio 7: Red Social "FaceSpace"
Un **Usuario Registrado** entra al sistema (Login). Puede **"Publicar Contenido"**.
Puede **"Comentar Publicación"** de otros.
Puede realizar un CRUD sobre su propio **Perfil** (Modificar foto, datos, etc.).
Si el sistema detecta palabras ofensivas en un comentario o publicación, extiende la acción con **"Bloquear Contenido Automáticamente"**.
Un usuario puede **"Denunciar Usuario"**.
Un **Moderador** recibe las denuncias y puede **"Banear Usuario"**.

### Ejercicio 8: Gestión de Calificaciones Académicas
El **Profesor** accede al sistema. Su tarea principal es **"Rellenar Acta"**.
Para rellenar el acta, puede ir alumno por alumno. El sistema le ofrece una herramienta de ayuda: **"Usar Calculadora"** (es opcional, un `<<extend>>` de rellenar acta) para sumar parciales.
El profesor puede **"Firmar Acta"**. Una vez firmada, no se puede tocar.
El **Alumno** solo puede **"Consultar Notas"**.
El **Administrador** gestiona el CRUD de Asignaturas y Grupos.
Al "Consultar Notas" o "Rellenar Acta", el sistema siempre registra un log de acceso (`<<include>>` **"Registrar Acceso"**).

### Ejercicio 9: Máquina Expendedora Inteligente
El **Cliente** se acerca a comprar. Selecciona un producto.
El caso de uso es **"Comprar Refresco"**.
Esto incluye siempre **"Validar Monedas"**.
Si el importe es superior, se ejecuta **"Devolver Cambio"**.
Si no hay stock, el sistema ejecuta **"Mostrar Error de Stock"** (extensión).
El **Reponedor** puede **"Reponer Stock"** y **"Recaudar Dinero"**. Ambas acciones requieren **"Abrir Máquina"** con llave electrónica.

### Ejercicio 10: Clínica Veterinaria (Citas y CRUD)

El sistema debe permitir a un **Recepcionista** gestionar a los pacientes (mascotas). Debe poder hacer CRUD de Mascotas y CRUD de Dueños.
El Recepcionista también puede **"Agendar Cita"**. Al agendar, debe **"Buscar Hueco Libre"** (include).
El **Veterinario** atiende la cita. Realiza el caso de uso **"Redactar Diagnóstico"**. Si es necesario operar, se extiende con **"Programar Cirugía"**.
Al finalizar la consulta, se genera el cobro. **"Cobrar Consulta"** puede hacerse en efectivo o con tarjeta. Si es con tarjeta, incluye **"Conectar con Banco"**.

---

# Parte 2: Descripciones de Casos de Uso (5 Ejercicios)

*Instrucciones:* Para los siguientes escenarios (basados en los diagramas anteriores), redacta el **Flujo de Eventos** (Escenario Principal y Flujos Alternativos/Excepciones).

> 💡 **Consejo:** el ejercicio 13 incluye una **solución de ejemplo** con la plantilla completa del Punto 03 (ID, actores, precondiciones, postcondiciones, flujo principal y alternativos). Úsala como molde para los demás.

### Ejercicio 11: Descripción de "Realizar Compra" (Tienda Online)

Detalla los pasos desde que el usuario pulsa "Comprar" en el carrito hasta que sale el mensaje de éxito.

* *Pistas:* Incluye la verificación de stock, el login si no estaba logueado, y el fallo en el pago con tarjeta.

### Ejercicio 12: Descripción de "Alquilar Piso" (Gestión Fincas)
Detalla cómo un inquilino alquila un piso.

* *Pistas:* El inquilino se identifica, selecciona el piso, el sistema valida que está libre, se registra el contrato. ¿Qué pasa si el aval bancario no es válido?

### Ejercicio 13: Descripción de "Retirar Efectivo" (Cajero Automático)

Detalla la interacción física y del sistema.

* *Pistas:* Introducir tarjeta, pedir PIN, validar PIN, pedir monto, validar saldo, entregar dinero, imprimir ticket. Excepción: PIN incorrecto 3 veces.

**✅ Solución de ejemplo (Ejercicio 13):**

- **ID:** CU-013
- **Nombre:** Retirar efectivo
- **Actores:** Cliente bancario (primario), Banco (secundario, valida el PIN).
- **Precondiciones:** el cajero está operativo y tiene billetes; el cliente posee una tarjeta válida.
- **Postcondiciones:** el cliente recibe el efectivo, el saldo de su cuenta se actualiza y se imprime el ticket.

**Flujo principal:**

1. El cliente introduce la tarjeta en el cajero.
2. El sistema pide el PIN.
3. El cliente teclea el PIN y el sistema lo valida.
4. El sistema muestra las operaciones y el cliente elige «Retirar efectivo».
5. El cliente indica la cantidad.
6. El sistema comprueba que hay saldo y que el cajero puede entregar esa cantidad.
7. El sistema entrega el dinero y actualiza el saldo.
8. El sistema imprime el ticket y devuelve la tarjeta.

**Flujo alternativo A (PIN incorrecto):**

- 3a. Si el PIN no es válido, el sistema muestra el error y pide que se repita (hasta 3 intentos).
- 3b. Tras el tercer intento fallido, el sistema **retiene la tarjeta** y termina el caso de uso sin alcanzar la postcondición.

**Flujo alternativo B (saldo insuficiente o importe no disponible):**

- 6a. Si no hay saldo suficiente o el cajero no tiene billetes de esa cantidad, el sistema avisa y el cliente puede teclear otra cantidad o cancelar.

### Ejercicio 14: Descripción de "Instalación de PIU" (Universidad)
El Administrador decide poner un punto de información en una facultad.

* *Pistas:* Seleccionar facultad, verificar que no existe ya uno de ese tipo (regla de negocio), activar contenidos iniciales.

### Ejercicio 15: Descripción de "Poner Notas" (Calificaciones)
El profesor entra al acta digital.

* *Pistas:* Selecciona asignatura y grupo, el sistema muestra lista de alumnos, profesor introduce nota numérica. Uso opcional de la calculadora interna para hacer la media. Guardado de datos.

---

# Parte 3: Diagramas de Secuencia del Sistema (10 Ejercicios)

*Instrucciones:* Dibuja el diagrama de secuencia (líneas de vida, mensajes síncronos/asíncronos, retornos, loops y alts) para los siguientes escenarios. Céntrate en la interacción **Actor <-> Sistema**.

### Ejercicio 16: Comprar una Lata de Refresco

Escenario: Comprar una Coca-Cola que vale 1€. El usuario inserta dos monedas de 0.50€.

* *Actores:* Usuario, Máquina.
*Mensajes:* Insertar moneda, mostrar saldo actual, seleccionar producto, dispensar producto, devolver cambio (si procede).

**✅ Solución de ejemplo (Ejercicio 16):**

Fíjate en tres detalles: los mensajes de retorno son discontinuos (`-->>`), el `alt` separa el camino feliz del error y el `opt` solo aparece cuando de verdad hay cambio que devolver.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant M as Maquina
    U->>M: insertarMoneda(0.50)
    M-->>U: mostrarSaldo(0.50)
    U->>M: insertarMoneda(0.50)
    M-->>U: mostrarSaldo(1.00)
    U->>M: seleccionarProducto(refresco)
    alt hay stock y saldo suficiente
        M->>M: dispensarProducto()
        M-->>U: entregarRefresco()
        opt el importe pagado supera el precio
            M-->>U: devolverCambio()
        end
    else sin stock o saldo insuficiente
        M-->>U: mostrarError("No disponible")
    end
```



### Ejercicio 17: Partida de "Las Siete y Media"
Escenario: El jugador pide carta hasta que decide plantarse.

* *Loop:* El jugador pide carta, el Sistema la saca del mazo, se la da, suma el valor, muestra total.
* *Alt:* Si se pasa, pierde. Si se planta, turno a la máquina.

### Ejercicio 18: Aldeano Mina Oro (Age of Empires)
Escenario: Simulación de 1 minuto de minería.

* *Actores:* Simulador (Reloj), Aldeano, Mina.
* *Loop:* Cada 'x' tiempo, el aldeano extrae recurso. La mina decrementa cantidad. El aldeano va al depósito.
* *Alt:* Si la mina llega a 0, se destruye o avisa "Mina agotada".

### Ejercicio 19: Validar Tarjeta de Crédito (TPV)

Escenario: Un cliente paga en una tienda.

* *Actores:* Cajero (Persona), Sistema TPV, Banco Externo.
* *Secuencia:* Cajero introduce monto -> TPV pide tarjeta -> Cliente pasa tarjeta -> TPV solicita PIN -> Cliente introduce PIN -> TPV envía datos al Banco -> Banco valida -> Banco responde OK -> TPV imprime ticket.

**✅ Solución de ejemplo (Ejercicio 19):**

Aquí el `alt` modela la autorización del banco: el mismo fragmento cubre el pago aceptado y el rechazado, que es justo lo que el cajero debe manejar sin romperse.

```mermaid
sequenceDiagram
    actor C as Cajero
    actor Cli as Cliente
    participant T as TPV
    participant B as Banco externo
    C->>T: introducirMonto(45.90)
    T->>Cli: solicitarTarjeta()
    Cli->>T: pasarTarjeta()
    T->>Cli: solicitarPIN()
    Cli->>T: introducirPIN()
    T->>B: autorizar(tarjeta, PIN, monto)
    alt el banco autoriza
        B-->>T: OK
        T->>C: imprimirTicket()
    else el banco rechaza
        B-->>T: DENEGADO
        T-->>C: mostrarError("Pago rechazado")
    end
```

### Ejercicio 20: Alquiler de Película Online

Escenario: Usuario alquila una película en streaming.

* Usuario selecciona película -> Sistema verifica edad (si es +18) -> Sistema pide confirmación pago -> Usuario confirma -> Sistema habilita visualización por 48h.

### Ejercicio 21: Login en Facebook
Escenario: Usuario intenta entrar.

* Usuario introduce email/pass -> Sistema busca usuario -> Sistema comprueba hash contraseña.
* *Alt:* Si ok, redirige a Home. Si fail, muestra error y limpia campos.

### Ejercicio 22: Chicote evalúa un plato
Escenario: Chicote pide un plato y lo prueba.

* Chicote -> Camarero: Solicitar plato.
* Camarero -> Cocina: Marchar comanda.
* Cocina -> Camarero: Plato listo.
* Camarero -> Chicote: Servir.
* Chicote -> Sistema (Cuaderno): Anotar "Es una mierda".

### Ejercicio 23: Emisión de Recibo Mensual
Escenario: El sistema genera los recibos a fin de mes (Batch).

* *Actor:* Reloj/Sistema Automático (o Secretario).
* *Loop:* Para cada Inmueble alquilado -> Calcular conceptos (Luz, Agua, Renta) -> Generar Objeto Recibo -> Guardar en BD -> Enviar email a inquilino.

### Ejercicio 24: Actualización de Software del PIU
Escenario: El Gestor detecta un fallo y reinicia un PIU remotamente.

* Gestor solicita estado -> PIU responde "Error memoria" -> Gestor envía comando "Reiniciar" -> PIU confirma recepción -> PIU inicia secuencia boot -> PIU envía señal "Online".

### Ejercicio 25: Devolución de Libro con Multa

Escenario: Socio devuelve libro tarde.

* Socio entrega libro -> Bibliotecario escanea código -> Sistema calcula fecha devolución prevista -> Sistema detecta retraso (Alt) -> Sistema calcula multa -> Sistema marca socio como "Sancionado" -> Sistema confirma devolución.

---

# Parte 4: Diagramas de Estados (5 Ejercicios)

*Instrucciones:* Dibuja el diagrama de máquina de estados (estados, transiciones, eventos, condiciones de guarda) para los siguientes objetos.

> 💡 **Consejo:** los cinco ejercicios traen su **solución de ejemplo** en Mermaid. Tápala, dibuja la tuya en papel y después compara: si te falta una transición, pregúntate qué evento la dispara.

### Ejercicio 26: Ciclo de Vida de una Multa de Tráfico
Estados: **Impuesta**, **Comunicada**, **Notificada**, **Recurrida**, **Confirmada**, **Anulada**, **Cobrada**, **En Embargo**.

* Eventos clave: Enviar notificación, Acuse de recibo, Rechazo notificación, Paso de 30 días, Recurso recibido, Pago realizado.

**✅ Solución de ejemplo:**

Observa que una multa puede acabar en tres estados finales distintos (Anulada, Cobrada) y que el rechazo de la notificación también la da por notificada: por eso hay dos flechas hacia `Notificada`.

```mermaid
stateDiagram-v2
    [*] --> Impuesta
    Impuesta --> Comunicada: enviar notificacion
    Comunicada --> Notificada: acuse de recibo
    Comunicada --> Notificada: rechazo de notificacion
    Notificada --> Recurrida: recurso recibido
    Recurrida --> Confirmada: recurso desestimado
    Recurrida --> Anulada: recurso estimado
    Notificada --> Cobrada: pago realizado
    Confirmada --> Cobrada: pago realizado
    Notificada --> EnEmbargo: pasan 30 dias sin pago
    EnEmbargo --> Cobrada: embargo ejecutado
    Anulada --> [*]
    Cobrada --> [*]
```

### Ejercicio 27: Ciclo de Vida de una Mesa de Restaurante
Estados: **Libre**, **Reservada**, **Ocupada**, **Pidiendo**, **En espera comida**, **Servidos**, **Esperando cuenta**, **Pagando**.

* Transición temporal: Si está Reservada y pasan 20 min sin aparecer -> pasa a Libre.

**✅ Solución de ejemplo:**

La transición temporal se modela como una transición normal cuyo evento es «pasan 20 minutos»: un evento puede ser un temporizador, no solo un clic.

```mermaid
stateDiagram-v2
    [*] --> Libre
    Libre --> Reservada: reservar
    Reservada --> Ocupada: llega el cliente
    Reservada --> Libre: pasan 20 min sin aparecer
    Ocupada --> Pidiendo: tomar la comanda
    Pidiendo --> EnEsperaComida: enviar a cocina
    EnEsperaComida --> Servidos: platos servidos
    Servidos --> EsperandoCuenta: pedir la cuenta
    EsperandoCuenta --> Pagando: cobrar
    Pagando --> Libre: fin del servicio
```

### Ejercicio 28: Estados de un Pedido Online

El objeto es el **Pedido**.
Nace en estado **Carrito (En proceso)**.
Al pagar pasa a **Pagado**.
El almacén lo prepara: **En Preparación**.
Sale de almacén: **Enviado**.
El mensajero intenta entrega:

* Si éxito -> **Entregado** (Estado Final).
* Si ausente -> **Incidencia**. (Puede volver a Enviado).
El usuario puede **Cancelar** si está en Pagado o Preparación, pasando a **Cancelado** (Final).

**✅ Solución de ejemplo:**

`Incidencia` no es un estado final: es un bucle que devuelve el pedido a `Enviado` en el siguiente intento de entrega.

```mermaid
stateDiagram-v2
    [*] --> Carrito
    Carrito --> Pagado: pagar
    Pagado --> EnPreparacion: el almacen prepara
    EnPreparacion --> Enviado: sale del almacen
    Enviado --> Entregado: entrega con exito
    Enviado --> Incidencia: destinatario ausente
    Incidencia --> Enviado: reintentar entrega
    Pagado --> Cancelado: cancelar
    EnPreparacion --> Cancelado: cancelar
    Entregado --> [*]
    Cancelado --> [*]
```

### Ejercicio 29: Reloj Digital (Modos)
Estados principales (Modos): **Visualizar Hora**, **Modificar Hora**, **Modificar Minutos**.
Transiciones disparadas por el **Botón A**.
Acciones internas disparadas por el **Botón B** (incrementar dígito).

**✅ Solución de ejemplo:**

Aquí el «evento» es el botón y la «acción» es lo que ocurre al cambiar: la diagonal `/` separa evento de acción (`botón B / incrementar hora`).

```mermaid
stateDiagram-v2
    [*] --> VisualizarHora
    VisualizarHora --> ModificarHora: boton A
    ModificarHora --> ModificarMinutos: boton A
    ModificarMinutos --> VisualizarHora: boton A
    ModificarHora --> ModificarHora: boton B / incrementar hora
    ModificarMinutos --> ModificarMinutos: boton B / incrementar minutos
```

### Ejercicio 30: Lavadora

Objeto: **Lavadora**.
Estados: **Apagada**, **En Espera** (Encendida), **Llenando Agua**, **Lavando**, **Drenando**, **Centrifugando**, **Fin**.
Transiciones automáticas por temporizador entre las fases de lavado.
Botón de "Pausa" que lleva al estado **Pausado** desde cualquier estado activo, y "Reanudar" que devuelve al historial.

**✅ Solución de ejemplo:**

`Pausado` es el caso típico de estado que se alcanza desde varios estados (por eso salen tantas flechas hacia él); al reanudar se vuelve a un estado seguro y no exactamente al anterior.

```mermaid
stateDiagram-v2
    [*] --> Apagada
    Apagada --> EnEspera: encender
    EnEspera --> Llenando: iniciar
    Llenando --> Lavando: nivel de agua alcanzado
    Lavando --> Drenando: fin del tiempo de lavado
    Drenando --> Centrifugando: tambor vacio
    Centrifugando --> Fin: fin del tiempo
    Fin --> EnEspera: abrir la puerta
    EnEspera --> Pausado: pausa
    Llenando --> Pausado: pausa
    Lavando --> Pausado: pausa
    Drenando --> Pausado: pausa
    Centrifugando --> Pausado: pausa
    Pausado --> EnEspera: reanudar
    EnEspera --> Apagada: apagar
```

---

# Parte 5: Ejemplos de CRUD (Para practicar)

*Nota Teórica:* CRUD es el acrónimo de **Create, Read, Update, Delete**. En UML (Casos de Uso), suele representarse como un único caso de uso llamado "Gestionar [Entidad]" o desglosado en 4 si la lógica es muy distinta.

**Ejemplo Práctico 1: Gestión de Usuarios (Admin)**

* **Create (Alta):** El admin introduce nombre, email, password. El sistema valida que el email no exista.
* **Read (Consulta):** El admin busca por nombre. El sistema muestra una lista. Al hacer clic, ve el detalle.
* **Update (Modificación):** El admin cambia el email. El sistema vuelve a validar duplicados.
* **Delete (Baja):** El admin borra al usuario. El sistema pregunta "¿Está seguro?".

**Ejemplo Práctico 2: Gestión de Asignaturas (Ejercicio Calificaciones)**

* Define los atributos: Nombre, Código, Créditos, Curso.
* Intenta modelar en un diagrama de secuencia cómo sería el "Update". Aquí tienes una propuesta de solución: fíjate en que la base de datos es una línea de vida más y en que el retorno (`-->>`) viaja de vuelta hasta el actor.

```mermaid
sequenceDiagram
    actor A as Admin
    participant S as Sistema
    participant BD as BaseDatos
    A->>S: solicitarFormularioEdicion(id)
    S-->>A: mostrarDatosActuales()
    A->>S: enviarNuevosDatos()
    S->>BD: update(asignatura)
    BD-->>S: OK
    S-->>A: mensaje("Asignatura modificada")
```