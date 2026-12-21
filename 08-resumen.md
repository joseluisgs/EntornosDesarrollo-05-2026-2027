- [8. Resumen y conclusiones](#8-resumen-y-conclusiones)
  - [8.1. Mapa conceptual de la unidad](#81-mapa-conceptual-de-la-unidad)
  - [8.2. Conceptos clave](#82-conceptos-clave)
  - [8.3. Herramientas y perfiles](#83-herramientas-y-perfiles)
  - [8.4. Errores comunes a evitar](#84-errores-comunes-a-evitar)
  - [8.5. Checklist de supervivencia](#85-checklist-de-supervivencia)
  - [8.6. Glosario de términos](#86-glosario-de-términos)
  - [8.7. Ejercicios de repaso](#87-ejercicios-de-repaso)
  - [8.8. ¿Qué viene después?](#88-qué-viene-después)
  - [8.9. Mapa de conexiones entre temas](#89-mapa-de-conexiones-entre-temas)


# 8. Resumen y conclusiones

> 💡 **Punto de partida:** Si tuvieras que repasar toda la unidad en cinco minutos antes del examen, ¿qué te llevarías? Este resumen es esa hoja: el mapa, los conceptos, las herramientas, los errores que no debes cometer y un checklist para comprobar que lo tienes todo.

> 💡 **¿Por qué me importa?**
> Un resumen no es repetir: es ordenar. Aquí tienes toda la unidad en una sola página navegable, con el enlace a cada punto por si necesitas volver atrás.
> 
> 🔗 **Conexión con otros puntos:** Este punto cierra la **UD05**. Recorre desde el **Punto 01** (el sistema en movimiento) hasta el **Punto 07** (trazabilidad), y te prepara para las prácticas de la unidad y para la **UD06**.

Has aprendido a modelar el sistema «en movimiento»: desde los casos de uso hasta la trazabilidad entre diagramas. Aquí tienes los puntos clave para llevarte.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad en una sola vista
- Consolidar el vocabulario técnico con el glosario
- Comprobar tu dominio con el checklist de supervivencia ligado a las CCEE
- Tener a mano los ejercicios de repaso y el mapa de conexiones con otras unidades

> 💡 **Consejo del profesor:** Los diagramas de comportamiento son como aprender a mirar una película por dentro: al principio solo ves escenas sueltas, pero con la práctica empiezas a ver el guion completo. Repasa el mapa conceptual y luego vuelve a los puntos que se te resistan.

## 8.1. Mapa conceptual de la unidad

Este es el mapa completo de la unidad: cada punto cuelga del tema general y sus ramas son los conceptos que debes dominar.

```mermaid
graph TD
    UD05[UD05: Diagramas de comportamiento UML] --> P1[Punto 1: Introducción]
    UD05 --> P2[Punto 2: Casos de uso]
    UD05 --> P3[Punto 3: Documentación narrativa]
    UD05 --> P4[Punto 4: Secuencia]
    UD05 --> P5[Punto 5: Estados]
    UD05 --> P6[Punto 6: Actividad]
    UD05 --> P7[Punto 7: Trazabilidad]

    P1 --> P1A[Estático frente a dinámico]
    P1 --> P1B[Mensajes y eventos]
    P1 --> P1C[Herramientas Mermaid]

    P2 --> P2A[Actores y símbolos]
    P2 --> P2B[Include y extend]
    P2 --> P2C[Anti-patrón gestionar]

    P3 --> P3A[Plantilla estándar]
    P3 --> P3B[Pre y postcondiciones]
    P3 --> P3C[Excepciones y retornos]

    P4 --> P4A[Componentes de secuencia]
    P4 --> P4B[Creación y destrucción]
    P4 --> P4C[Alt y loop]
    P4 --> P4D[Regla de la existencia]

    P5 --> P5A[Estados y transiciones]
    P5 --> P5B[Eventos y guardas]
    P5 --> P5C[Estado inicial y final]
    P5 --> P5D[Regla del estado]

    P6 --> P6A[Nodos y flujo]
    P6 --> P6B[Decisiones y bifurcaciones]
    P6 --> P6C[Particiones swimlanes]
    P6 --> P6D[Flujos paralelos]

    P7 --> P7A[Mapa de coherencia]
    P7 --> P7B["Implementación en C#"]
    P7 --> P7C[Matriz de verificación]
    P7 --> P7D[Checklist final]

    style UD05 fill:#2196F3,color:#fff
    style P1 fill:#4CAF50,color:#fff
    style P2 fill:#4CAF50,color:#fff
    style P3 fill:#4CAF50,color:#fff
    style P4 fill:#FF9800,color:#fff
    style P5 fill:#FF9800,color:#fff
    style P6 fill:#FF9800,color:#fff
    style P7 fill:#9C27B0,color:#fff
```

## 8.2. Conceptos clave

Repasamos los conceptos clave de cada punto de la unidad:

- **Punto 1. Introducción:** los diagramas de clases muestran la **estructura estática** del sistema; los de comportamiento, la **dinámica**: qué sucede cuando el sistema está en funcionamiento. Aquí entran los mensajes, los eventos y las herramientas Mermaid.
- **Punto 2. Casos de uso:** actores, sistema frontera y casos de uso; relaciones `include` (obligatoria) y `extend` (opcional); cuidado con el anti-patrón «gestionar».
- **Punto 3. Documentación narrativa:** plantilla estándar, precondiciones y postcondiciones, excepciones y valores de retorno de cada paso.
- **Punto 4. Secuencia:** líneas de vida, mensajes síncronos y asíncronos, creación (`<<new>>`) y destrucción (`X`) de objetos, bloques `alt` y `loop`, y la **regla de la existencia**.
- **Punto 5. Estados:** estados, transiciones, eventos, guardas, estado inicial y final, estados compuestos, y la **regla del estado**.
- **Punto 6. Actividad:** nodos de acción, nodos de decisión y fusión, bifurcaciones (fork/join), particiones (swimlanes), flujos paralelos y la **regla del flujo**.
- **Punto 7. Trazabilidad:** las **4 reglas de oro** de la coherencia, el mapa de coherencia, la implementación en C#, la matriz de verificación y el checklist final.

El mapa de los cuatro diagramas de comportamiento y la pregunta que responde cada uno:

| Diagrama         | Propósito                | Pregunta que responde                |
| ---------------- | ------------------------ | ------------------------------------ |
| **Casos de uso** | Requisitos funcionales   | ¿Qué puede hacer el sistema?         |
| **Secuencia**    | Interacciones temporales | ¿Cómo colaboran los objetos?         |
| **Estados**      | Ciclo de vida de objetos | ¿Cómo cambia un objeto en el tiempo? |
| **Actividad**    | Flujo de trabajo         | ¿Cuál es el proceso de negocio?      |

📌 **Ejemplo real:** Cuando en Glovo añades un restaurante al pedido, el sistema pasa por los cuatro diagramas a la vez: el caso de uso «realizar pedido» dice **qué** se puede hacer, la actividad dice **en qué orden**, la secuencia dice **qué objetos hablan** y los estados dicen **cómo cambia** el pedido. Si uno de los cuatro se desincroniza, la app falla en producción.

## 8.3. Herramientas y perfiles

Estas son las herramientas que has usado en la unidad y en qué te sirve cada una:

| Herramienta | Para qué la usas en esta unidad |
|---|---|
| **Mermaid** | Escribir los diagramas como texto y versionarlos con Git |
| **Mermaid Live Editor** | Previsualizar y exportar tus diagramas ([mermaid.live](https://mermaid.live/)) |
| **Draw.io** | Bocetos rápidos a mano antes de pasarlo a Mermaid ([app.diagrams.net](https://app.diagrams.net/)) |
| **StarUML** | Ingeniería directa: generar el esqueleto de código desde el diagrama ([staruml.io](https://staruml.io/)) |
| **JetBrains Rider** | Comprobar con ingeniería inversa que el código y el diagrama dicen lo mismo |
| **mermaid.js.org** | Documentación oficial de cada tipo de diagrama |

> 💡 **Documentación oficial de Mermaid:** consulta la referencia directa de cada tipo de diagrama: [sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html), [state diagrams](https://mermaid.js.org/syntax/stateDiagram.html) y [flowcharts](https://mermaid.js.org/syntax/flowchart.html).

> 💡 **El flujo completo:** analiza el enunciado en papel, boceta en Draw.io, escribe el diagrama en Mermaid, verifica la coherencia con las 4 reglas y comprueba el código en Rider. Si las piezas coinciden, el diseño es sólido.

## 8.4. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
|-------|------------------|---------------|
| **Mensajes fantasma en secuencia** | Un mensaje sin método en la clase no se puede implementar | Verifica cada flecha contra el diagrama de clases |
| **Estados sin respaldo en clases** | Un estado sin atributo ni método es decoración | Dibuja el `enum` y los métodos que disparan cada transición |
| **Objetos sin clase dibujada** | Una línea de vida sin clase es una incógnita para quien programa | Comprueba que todo participante tiene su clase |
| **Actividad desincronizada del caso de uso** | El flujo dibujado no es el acordado con el usuario | Sigue el orden exacto de la narrativa |
| **Diseñar sobre la marcha** | El diseño se improvisa y los diagramas se desconectan | Sigue las 4 reglas de oro y usa el checklist |
| **Diagramas que no se revisan juntos** | Cada diagrama puede estar bien por solo y fallar al combinarlos | Recorre el mapa de coherencia antes de entregar |

## 8.5. Checklist de supervivencia

Antes de dar por cerrada la unidad, asegúrate de poder responder **SÍ** a estas preguntas. Están vinculadas con los criterios de evaluación (CCEE) del tema:

- [ ] **(a)** ¿Señalo qué tipo de diagrama de comportamiento corresponde a cada situación?
- [ ] **(b)** ¿Explico el significado de un diagrama de casos de uso (actor, frontera, include y extend)?
- [ ] **(c)** ¿Interpreto un diagrama de secuencia: quién habla con quién, cómo y en qué orden?
- [ ] **(d)** ¿Elaboro un diagrama de secuencia sencillo a partir de un enunciado?
- [ ] **(e)** ¿Interpreto un diagrama de actividades: flujo, decisiones y particiones?
- [ ] **(f)** ¿Elaboro un diagrama de actividades sencillo a partir de un enunciado?
- [ ] **(g)** ¿Interpreto un diagrama de estados: estados, eventos y guardas?
- [ ] **(h)** ¿Planteo un diagrama de estados sencillo para un objeto con ciclo de vida?
- [ ] ¿Aplico las 4 reglas de oro de la coherencia (existencia, estado, participación y flujo)?
- [ ] ¿Uso la matriz de verificación y el checklist final antes de entregar un diseño?

> 🔧 **Truco:** imprime esta lista, márcala en papel y solo pasa al examen cuando todas las casillas estén marcadas. Si alguna se te queda en blanco, vuelve al punto correspondiente del tema.

## 8.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **Actor** | Entidad externa que interactúa con el sistema |
| **Caso de uso** | Función del sistema desde la perspectiva del usuario |
| **Include** | Relación obligatoria entre casos de uso |
| **Extend** | Relación opcional que añade funcionalidad |
| **Línea de vida** | Representación temporal de un objeto en la secuencia |
| **Mensaje síncrono** | El emisor espera respuesta antes de continuar |
| **Mensaje asíncrono** | El emisor continúa sin esperar respuesta |
| **Guarda** | Condición que debe cumplirse para una transición |
| **Estado compuesto** | Estado que contiene subestados internos |
| **Transición** | Cambio de un estado a otro disparado por un evento |
| **Partición (swimlane)** | Carril que agrupa las actividades de un actor |
| **Nodo de decisión** | Rombo que bifurca el flujo según una condición |
| **Bucle (loop)** | Repetición de mensajes mientras se cumpla una condición |
| **Alternativa (alt)** | Bloque de mensajes con ramas condicionales |
| **Coherencia** | Correspondencia exacta entre los distintos diagramas |
| **Trazabilidad** | Conexión coherente entre todos los diagramas del diseño |

## 8.7. Ejercicios de repaso

1. **Caso de uso:** dibuja el diagrama de casos de uso de *«Realizar un pedido»* con al menos un `include` y un `extend`, y descríbelo con la plantilla del Punto 03.
2. **Secuencia:** a partir de ese caso de uso, dibuja el diagrama de secuencia del pago y verifica la regla de la existencia: cada mensaje, un método en la clase.
3. **Estados:** diseña el diagrama de estados de un `Pedido` (nuevo → pagado → enviado → entregado) y comprueba que cada transición tiene su atributo y su método.
4. **Actividad:** convierte el flujo principal del caso de uso en un diagrama de actividad con particiones (swimlanes) para cliente y sistema.
5. **Coherencia:** aplica la matriz de verificación a tus cuatro diagramas y corrige las incoherencias que encuentres.
6. **Errores:** busca en un diseño ajeno un mensaje sin método o un estado sin atributo y explica qué fallaría en el código.

## 8.8. ¿Qué viene después?

La teoría de la unidad está completa; ahora toca practicar. En las prácticas de la UD05 aplicarás todo lo aprendido: el test y el cuestionario de repaso (`practicas/01-test.md` y `practicas/02-cuestionario.md`) y, sobre todo, los ejercicios de diagramas (`practicas/03-ejercicios.md`), donde diseñarás casos de uso, secuencias, estados y actividades de principio a fin.

Después, en la **UD06: Optimización y refactorización**, darás el siguiente salto: una vez que el diseño está documentado y es coherente, toca medirlo, detectar puntos débiles y mejorarlo sin romper lo que ya funciona.

| Qué haces ahora | Para qué te sirve después |
|-----------------|---------------------------|
| Dibujar casos de uso y secuencia | Entender el código que vas a optimizar en la UD06 |
| Verificar la coherencia entre diagramas | Detectar rápidamente qué parte del sistema está desviada |
| Documentar estados y actividades | Trazar los cambios que hará la refactorización |

## 8.9. Mapa de conexiones entre temas

```mermaid
graph LR
    UD04[UD04: Diseño OO y UML] -->|dibuja la estructura| UD05[UD05: Diagramas de comportamiento]
    UD05 -->|optimiza y refactoriza| UD06[UD06: Optimización y refactorización]

    style UD04 fill:#4CAF50,color:#fff
    style UD05 fill:#2196F3,color:#fff
    style UD06 fill:#FF9800,color:#fff
```

📌 **Ejemplo real:** El equipo de una app como Netflix modela primero el requisito «reproducir un vídeo» como caso de uso, después dibuja quién habla con quién (secuencia), cómo cambia el reproductor (estados) y qué pasos da el usuario (actividad); antes de escribir una sola línea de código, revisan con las 4 reglas que los cuatro diagramas se cuentan la misma historia. Ese mismo recorrido es el que seguirás en las prácticas de la unidad.

> 💡 **Buenas prácticas de la unidad:**
> - **Dibuja en papel antes que en la herramienta:** el análisis y el algoritmo primero, el diagrama después.
> - **Un diagrama, una pregunta:** casos de uso para el «qué», secuencia para el «cómo colaboran», estados para el «cómo cambia» y actividad para el «qué proceso».
> - **Verifica la coherencia al terminar:** recorre las 4 reglas de oro y la matriz de verificación.
> - **Versiona tus diagramas:** Mermaid es texto, así que Git guarda el historial completo de tu diseño.
> - **Repasa con el checklist:** marca las CCEE una a una antes del examen.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Casos de uso** | Requisitos funcionales: qué puede hacer el sistema |
| **Secuencia** | Cómo colaboran los objetos, mensaje a mensaje |
| **Estados** | Ciclo de vida de un objeto: estados, eventos y guardas |
| **Actividad** | Flujo de trabajo del proceso de negocio |
| **Trazabilidad** | Conexión coherente entre todos los diagramas |
| **4 reglas de oro** | Existencia, estado, participación y flujo |
| **Matriz de verificación** | Tabla que cruza lo que ves en un diagrama con lo que debe haber en otro |
| **Herramientas** | Mermaid, Draw.io, StarUML y la documentación de mermaid.js.org |

> 💡 **¿Qué viene después?** Cierra la teoría y pasa a las prácticas de la UD05: test, cuestionario y ejercicios de diagramas. Después, la **UD06: Optimización y refactorización** te enseñará a mejorar el código que has diseñado aquí.
