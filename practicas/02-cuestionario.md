- [Práctica 2: preguntas de investigación y desarrollo](#práctica-2-preguntas-de-investigación-y-desarrollo)
  - [Preguntas de investigación y desarrollo (I+D)](#preguntas-de-investigación-y-desarrollo-id)


# Práctica 2: preguntas de investigación y desarrollo

> 💡 **Punto de partida:** Un test te dice qué sabes; estas preguntas te obligan a decidir qué harías tú en un proyecto real. No hay una única respuesta correcta: hay respuestas bien argumentadas.

**Objetivos de aprendizaje:**

- Explicar con tus propias palabras los conceptos clave de la unidad
- Comparar opciones de diseño y justificar cuál eliges
- Investigar más allá de los apuntes

**Instrucciones:** elige 4 de las 11 preguntas, investígalas (apuntes, documentación oficial o un pequeño experimento en Mermaid o C#) y redacta una respuesta de 5-10 líneas con un ejemplo. Cita el Punto del temario que te haya servido de base.

## Preguntas de investigación y desarrollo (I+D)

1. **Optimización de la generación de código mediante herramientas CASE:** ¿cómo facilita el uso de herramientas como **StarUML** la transición del diseño dinámico a la implementación real en **C#**, y qué ventajas ofrece la generación automática de esqueletos de clases frente al picado de código manual?

2. **Desacoplamiento de la interfaz de usuario (UI) en la lógica de negocio:** analiza por qué la **abstracción del caso de uso** y su independencia de la interfaz son críticas para el desarrollo multiplataforma. ¿Cómo afecta el redactar narrativas sin mencionar elementos de UI (como «botones») a la escalabilidad del sistema?

3. **Refactorización de patrones «anti-Gestionar» en sistemas complejos:** investiga cómo la descomposición de un caso de uso genérico como **«Gestionar Productos»** en acciones atómicas (eliminar, actualizar, etc.) mejora la definición de **requisitos funcionales (RF)** y facilita la creación de métodos específicos en el diagrama de clases.

4. **Gestión de estados complejos mediante el patrón State vs. enumerados:** compara la implementación del ciclo de vida de un objeto (como un «Pedido») utilizando un simple **enum** frente al **patrón de diseño State** en C#. ¿En qué escenarios de I+D es preferible una estructura sobre la otra para mantener la coherencia del sistema?

5. **Impacto de las reglas de trazabilidad en la reducción de deuda técnica:** ¿de qué manera el cumplimiento estricto de la **«regla de la existencia»** (donde cada mensaje en secuencia debe ser un método en clases) previene la aparición de «código espagueti» y métodos huérfanos durante la fase de desarrollo?

6. **Modelado de interacciones con sistemas externos y APIs:** tomando como base el ejemplo de **PayPal**, investiga los desafíos de diseñar flujos de secuencia donde un **actor externo** tiene el control de una parte del proceso. ¿Cómo deben gestionarse las excepciones técnicas cuando la API externa no responde según lo previsto en la narrativa?

7. **Automatización de la documentación técnica con Mermaid:** evalúa la eficiencia de utilizar **Mermaid** como herramienta de *diagram as code*. ¿Cómo mejora la mantenibilidad de la documentación de comportamiento el hecho de que los diagramas de secuencia y estados se almacenen en archivos de texto simple (Markdown)?

8. **Formalización de flujos de excepción y puntos de retorno:** en el diseño de sistemas críticos, ¿cómo influye la definición precisa de los **puntos de retorno al flujo principal** en las excepciones de un caso de uso para evitar estados inconsistentes en la base de datos?

9. **Validación de lógica de negocio mediante guardas y acciones:** investiga cómo las **guardas [condición]** en los diagramas de estados y de secuencia se traducen directamente en **sentencias if** en C#. ¿Cómo asegura esta correspondencia que el software respete las reglas de negocio definidas en la fase de análisis?

10. **Implementación de operaciones CRUD mediante diagramas de interacción:** explora el flujo técnico de un repositorio (como `ProductoRepository`) al ejecutar una operación de **GetById o Update**. ¿Cómo ayuda el uso de fragmentos **alt** y **mensajes de retorno** a visualizar la lógica de manejo de errores antes de la codificación?

11. **Actividades frente a secuencia:** compara un diagrama de secuencia y uno de actividad para el mismo escenario (por ejemplo, «retirar efectivo» en un cajero). ¿Qué muestra cada uno que el otro no muestra, y cuándo te decantarías por un diagrama de actividad (CCEE e) frente a uno de secuencia (CCEE c)?

> 💡 **Consejo:** la pregunta 4 es la más útil para tus proyectos: la respuesta corta es «enum si los estados y transiciones son simples y fijos; patrón State si cada estado tiene comportamiento propio y crecerá». Argumenta con un ejemplo de tu solución de `GestionAcademica`.
