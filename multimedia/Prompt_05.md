# Prompt Videos YouTube — UD05: Desarrollo OO y UML: Diagramas de Comportamiento

## Para NotebookLM: Generar 5 Vídeos

---

# VÍDEO 1: Resumen (7 min)

## Para NotebookLM: Generar Vídeo de Resumen

---

Crea un vídeo de resumen para el ciclo DAW en IES Luis Vives de Leganés. El profesor es José Luis González Sánchez.

Duración: 7 minutos. Idioma: español de España (castellano). Voz masculina. Tono descriptivo, didáctico, cercano y comparativo.

Portada (primer frame): título exacto "Resumen" y subtítulo "1DAW · IES Luis Vives de Leganés · Curso 2026/2027". No debe aparecer ningún otro título.

Metáfora visual: la película terminada. Repasamos el rodaje completo, desde el guion hasta el estreno.

Secciones:

1. El guion — qué hace el sistema (1 min)
- Casos de uso: actores, óvalos y límite del sistema
- include obligatorio frente a extend opcional
- Frase: "El include va del base al incluido y el extend del opcional al base"
- Ejemplo real: Amazon incluye Pagar en Realizar pedido y extiende con PayPal

2. El storyboard — en qué orden pasan las cosas (1,5 min)
- Líneas de vida, mensajes y orden temporal
- Fragmentos alt, loop, par y opt
- Frase: "Arriba el primer mensaje, abajo el último: el tiempo corre hacia abajo"
- Ejemplo real: un pago con TPV donde el banco autoriza o rechaza

3. La biografía — cómo cambia un objeto (1,5 min)
- Estados, transiciones, eventos y guardas
- Frase: "Una guarda es una condición; sin ella, el estado cambia a lo loco"
- Ejemplo real: un pedido que pasa de Pendiente a Entregado o Cancelado

4. El plano de rodaje — el flujo completo (1,5 min)
- Decisiones, bifurcaciones, unión y carriles
- Frase: "En la decisión sigue una rama; en la bifurcación siguen todas"
- Ejemplo real: Glovo cocina y el repartidor viaja a la vez

5. El montaje — coherencia entre diagramas (1 min)
- Las cuatro reglas de trazabilidad
- Frase: "Si en la secuencia hay un método, tiene que existir en la clase"
- Ejemplo real: añades un mensaje y descubres que falta el método

Cierre: consejo para el examen (una frase): dibuja primero el guion, después el storyboard; los estados y las actividades salen solos. Despedida estándar: "Like y Suscripción para codificar un montón y nos vemos en el próximo deploy."

---

---

# VÍDEO 2: Casos de Uso (9 min)

## Para NotebookLM: Generar Vídeo de Casos de Uso

---

Crea un vídeo de clase práctica para el ciclo DAW en IES Luis Vives de Leganés. El profesor es José Luis González Sánchez.

Duración: 9 minutos. Idioma: español de España (castellano). Voz masculina. Tono descriptivo, didáctico, cercano y comparativo.

Portada (primer frame): título exacto "Casos de Uso" y subtítulo "1DAW · IES Luis Vives de Leganés · Curso 2026/2027". No debe aparecer ningún otro título.

Metáfora visual: el guion de una película. El caso de uso es la escena que el usuario quiere vivir.

Secciones:

1. El reparto — quién es actor (1,5 min)
- Actor humano, sistema externo o dispositivo
- Nada dentro del sistema es actor: ni la base de datos ni el teclado
- Frase: "Si vive dentro de tu aplicación, no es actor"
- Ejemplo real: en Glovo, el restaurante y el repartidor son actores externos

2. El título de la escena — nombres correctos (1,5 min)
- Verbo en infinitivo con objeto
- El anti-patrón "Gestionar": qué significa y por qué falla
- Frase: "Un caso de uso es un objetivo de negocio, no un paso técnico"
- Ejemplo real: "Gestionar productos" frente a Crear, Modificar, Eliminar y Buscar

3. Las dos flechas — include y extend (2 min)
- include: del caso base al incluido, obligatorio
- extend: del caso opcional al base, al revés
- Frase: "El include va de origen a destino y el extend vuelve atrás"
- Ejemplo real: Amazon incluye Pagar y extiende con cupón o PayPal

4. El guion escrito — narrativa del caso de uso (2 min)
- Plantilla: actores, precondiciones, flujo principal, alternativos, postcondiciones
- Precondición en pasado, postcondición como garantía
- Frase: "La precondición ya ocurrió; la postcondición promete cómo queda el sistema"
- Ejemplo real: Reproducir vídeo en Netflix con la precondición "suscripción activa"

5. La tabla del reparto — RF y trazabilidad (1 min)
- Requisitos funcionales y su mapa en el diagrama
- Frase: "Si no aparece en el mapa de acciones, no es un requisito"
- Ejemplo real: un catálogo con doce RF y ocho casos de uso

6. Contraejemplos — lo que no es un caso de uso (1 min)
- "Introducir password" es un paso; "hacer un bucle for" es código
- Frase: "Si no lo puede contar el usuario en una frase, no es caso de uso"
- Ejemplo real: un enunciado con "guardar en base de datos" como caso de uso

Cierre: consejo para el examen (una frase): dibuja primero el rectángulo del sistema, después los actores fuera y al final las flechas con su dirección. Despedida estándar: "Like y Suscripción para codificar un montón y nos vemos en el próximo deploy."

---

---

# VÍDEO 3: Diagramas de Secuencia (10 min)

## Para NotebookLM: Generar Vídeo de Diagramas de Secuencia

---

Crea un vídeo de clase práctica para el ciclo DAW en IES Luis Vives de Leganés. El profesor es José Luis González Sánchez.

Duración: 10 minutos. Idioma: español de España (castellano). Voz masculina. Tono descriptivo, didáctico, cercano y comparativo.

Portada (primer frame): título exacto "Diagramas de Secuencia" y subtítulo "1DAW · IES Luis Vives de Leganés · Curso 2026/2027". No debe aparecer ningún otro título.

Metáfora visual: el storyboard técnico de una película. Quién le dice qué a quién y en qué orden.

Secciones:

1. El casting — actores, líneas de vida y mensajes (1,5 min)
- Línea de vida vertical y rectángulo de activación
- Mensaje síncrono, asíncrono y de retorno
- Frase: "El tiempo corre de arriba abajo; no leas el diagrama al revés"
- Ejemplo real: el login de Netflix: usuario, servidor y base de datos

2. La escena repetida — bucles (1,5 min)
- loop y foreach: cuándo se repite y cuántas veces
- Frase: "Si algo se repite tres veces, es un bucle y no tres escenas"
- Ejemplo real: cada línea de un carrito de compra

3. La escena alternativa — alt, opt y par (2 min)
- alt como if-else, opt como opción opcional, par como paralelo
- Frase: "El alt elige un camino; el par hace los dos a la vez"
- Ejemplo real: la autorización de un pago con tarjeta en el TPV

4. Nacer y morir — creación y destrucción (1,5 min)
- Mensaje de creación y X de destrucción
- Frase: "Una X no es un error: es el fin de la vida del objeto"
- Ejemplo real: un temporizador que se crea al empezar y se destruye al terminar

5. El guion completo — el ejemplo CRUD (2,5 min)
- GetAll, GetById, Add, Update y Delete con sus retornos
- La clase repositorio como protagonista
- Frase: "Cada flecha es un método; si no existe, el diseño está roto"
- Ejemplo real: el repositorio de productos de una tienda

6. El truco del diseñador — mensajes vagos (1 min)
- Mensaje mal nombrado frente a firma exacta
- Frase: "proceso2 no le dice nada a nadie; calcularTotal sí"
- Ejemplo real: refactorizar un mensaje "hacer cosas" en cinco métodos

Cierre: consejo para el examen (una frase): dibuja primero las líneas de vida, después los mensajes de arriba abajo y al final los fragmentos. Despedida estándar: "Like y Suscripción para codificar un montón y nos vemos en el próximo deploy."

---

---

# VÍDEO 4: Diagramas de Estados (9 min)

## Para NotebookLM: Generar Vídeo de Diagramas de Estados

---

Crea un vídeo de clase práctica para el ciclo DAW en IES Luis Vives de Leganés. El profesor es José Luis González Sánchez.

Duración: 9 minutos. Idioma: español de España (castellano). Voz masculina. Tono descriptivo, didáctico, cercano y comparativo.

Portada (primer frame): título exacto "Diagramas de Estados" y subtítulo "1DAW · IES Luis Vives de Leganés · Curso 2026/2027". No debe aparecer ningún otro título.

Metáfora visual: la biografía de un personaje. Cómo evoluciona a lo largo de la historia.

Secciones:

1. Los capítulos — estados, inicio y fin (1,5 min)
- Círculo sólido de inicio, circulito de fin, rectángulo redondeado de estado
- Frase: "Un estado es una situación estable, no una acción"
- Ejemplo real: el semáforo: Verde, Amarillo y Rojo

2. Los guionistas — transiciones, eventos y guardas (2 min)
- Flecha con etiqueta de evento
- Guarda entre corchetes: condición para que la transición ocurra
- Frase: "La guarda es el portero: sin permiso, no se pasa"
- Ejemplo real: un préstamo en la biblioteca con la guarda [hayMultas]

3. Las ramificaciones — estados compuestos (1,5 min)
- Subestados dentro de un estado padre
- Frase: "Un estado puede tener su propia película dentro"
- Ejemplo real: un pedido Enviado con subestados En reparto y En incidencia

4. La receta — plantear un diagrama desde cero (2 min)
- Cuatro pasos: listar estados, eventos, guardas y transiciones
- Frase: "Primero los estados en una lista, después las flechas"
- Ejemplo real: el ciclo de vida de una multa de tráfico

5. Enum frente a patrón State (1,5 min)
- enum simple frente a clase con comportamiento propio
- Frase: "Si los estados solo guardan datos, un enum basta"
- Ejemplo real: un pedido con cinco estados frente a un documento con lógica propia

6. El correcto — trazabilidad con la clase (0,5 min)
- El estado se refleja en un atributo de la clase
- Frase: "Si el estado no está en la clase, el diagrama es mentira"
- Ejemplo real: la propiedad EstadoPedido del objeto Pedido

Cierre: consejo para el examen (una frase): si el diagrama tiene más de ocho estados, probablemente estés mezclando dos objetos. Despedida estándar: "Like y Suscripción para codificar un montón y nos vemos en el próximo deploy."

---

---

# VÍDEO 5: Diagramas de Actividad (9 min)

## Para NotebookLM: Generar Vídeo de Diagramas de Actividad

---

Crea un vídeo de clase práctica para el ciclo DAW en IES Luis Vives de Leganés. El profesor es José Luis González Sánchez.

Duración: 9 minutos. Idioma: español de España (castellano). Voz masculina. Tono descriptivo, didáctico, cercano y comparativo.

Portada (primer frame): título exacto "Diagramas de Actividad" y subtítulo "1DAW · IES Luis Vives de Leganés · Curso 2026/2027". No debe aparecer ningún otro título.

Metáfora visual: el plano de rodaje de una película. En qué orden se rueda cada toma y quién la rueda.

Secciones:

1. El plano general — qué es un diagrama de actividad (1,5 min)
- Flujo de trabajo con inicio, acciones y final
- Diferencia con el diagrama de secuencia: uno muestra el proceso, el otro la conversación
- Frase: "La actividad te cuenta el qué; la secuencia te cuenta el quién"
- Ejemplo real: el proceso de matrícula en un ciclo formativo

2. Las bifurcaciones — decisiones y ramas (2 min)
- Rombo de decisión con ramas etiquetadas
- Fusión de ramas antes del final
- Frase: "En la decisión solo sigue una rama; no mezcles las dos"
- Ejemplo real: el cajero con PIN correcto o incorrecto

3. El rodaje en paralelo — fork y join (1,5 min)
- Bifurcación y unión: todas las ramas a la vez y espera a todas
- Frase: "La unión no espera a la más rápida, espera a la más lenta"
- Ejemplo real: Glovo cocina mientras el repartidor viaja

4. Los carriles — swimlanes (1,5 min)
- Quién hace cada acción: cliente, sistema, banco
- Frase: "Si no sabes quién hace la tarea, el carril te obliga a decidirlo"
- Ejemplo real: una compra online con carriles de cliente, tienda y banco

5. Las señales — enviar y recibir (1 min)
- Nodos de señal para eventos entre procesos
- Frase: "Una señal no espera: avisa y sigue"
- Ejemplo real: el gestor reinicia un PIU a distancia

6. La receta — elaborar un diagrama de actividad (1,5 min)
- Seis pasos: actividades, actores, flujo, decisiones, carriles, revisión
- Frase: "Dibuja el flujo en papel antes de abrir Mermaid"
- Ejemplo real: devolver un libro en la biblioteca

Cierre: consejo para el examen (una frase): cuenta las decisiones; si no puedes nombrar la pregunta de cada rombo, el diagrama no está listo. Despedida estándar: "Like y Suscripción para codificar un montón y nos vemos en el próximo deploy."
