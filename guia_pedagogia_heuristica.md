# Guía básica para aplicar la pedagogía heurística

Una propuesta metodológica para aprender a descubrir, pensar y resolver problemas en la era de la inteligencia artificial.

## 1. ¿Qué entendemos por pedagogía heurística?

La **pedagogía heurística** es un enfoque educativo orientado al desarrollo de la capacidad de las personas para construir, seleccionar, adaptar y evaluar estrategias de descubrimiento y resolución de problemas, especialmente cuando la información es incompleta, existe incertidumbre o no se conoce de antemano el camino hacia una solución.

Una heurística es una estrategia que permite orientar la búsqueda de una solución sin garantizar necesariamente que se encuentre la respuesta correcta o la mejor solución posible. Formular una conjetura, simplificar un problema, buscar patrones, razonar por analogía, explorar casos particulares o modificar una hipótesis son ejemplos de heurísticas.

El propósito no es que el estudiante memorice un conjunto de heurísticas, sino que aprenda a reconocer cuándo utilizarlas, cuándo modificarlas y cuándo abandonarlas, e incluso a construir las propias.

## 2. ¿Por qué enseñar de esta manera?

Durante buena parte de la educación, los problemas que enfrentan los estudiantes tienen información suficiente, preguntas bien definidas, procedimientos conocidos y respuestas que el docente puede anticipar.

Fuera del aula, las condiciones suelen ser distintas. La información puede ser contradictoria, las restricciones cambian, las preguntas no siempre están bien formuladas y pueden existir varias soluciones razonables.

La inteligencia artificial introduce además una nueva posibilidad. Podemos generar explicaciones, alternativas, código, modelos y propuestas con gran rapidez. Sin embargo, generar una respuesta no equivale a comprender un problema, determinar si la respuesta es pertinente o verificar que sea correcta.

Por eso, la pedagogía heurística desplaza parte del énfasis educativo desde la ejecución de procedimientos conocidos hacia la capacidad de orientar, conducir y verificar procesos de descubrimiento.

Esto no elimina la enseñanza de contenidos fundamentales. Los conocimientos conceptuales y técnicos son indispensables para elaborar buenas hipótesis, reconocer patrones y evaluar la calidad de una solución. Lo que cambia es la manera en que esos conocimientos se utilizan.

## 3. Principios para diseñar una experiencia de aprendizaje

| Principio | Aplicación en el aula |
|---|---|
| Partir de una situación problemática | Presentar un fenómeno, necesidad, pregunta o reto antes de indicar el procedimiento de solución. |
| Introducir incertidumbre manejable | Permitir que parte de la información deba ser identificada, obtenida o estimada por el estudiante. |
| Admitir diferentes rutas | No exigir un único procedimiento, salvo cuando la naturaleza del contenido lo requiera. |
| Formular y revisar hipótesis | Pedir al estudiante que haga explícitas sus suposiciones y las modifique cuando aparezca evidencia. |
| Experimentar y aprender del error | Diseñar actividades en las que sea posible probar alternativas, observar resultados y cambiar de estrategia. |
| Verificar | Diferenciar una solución que parece funcionar de una solución sustentada por evidencia. |
| Reflexionar y transferir | Identificar qué estrategia resultó útil, por qué y en qué otros problemas podría aplicarse. |

La incertidumbre debe ser deliberada, no producto de instrucciones confusas. El docente debe proporcionar un propósito comprensible, límites claros, recursos accesibles y criterios de éxito.

## 4. Heurísticas que se pueden estimular

| Heurística | Pregunta que puede activar su uso |
|---|---|
| Reformular el problema | ¿Estamos tratando de resolver el problema correcto? |
| Descomponer | ¿Qué partes del problema podemos abordar de manera independiente? |
| Simplificar | ¿Podemos comenzar con una versión más sencilla? |
| Buscar patrones | ¿Qué regularidades aparecen en los datos o en los resultados? |
| Explorar casos particulares | ¿Qué sucede en un caso pequeño, extremo o especial? |
| Razonar por analogía | ¿A qué otro problema conocido se parece este? |
| Formular conjeturas | ¿Qué creemos que está ocurriendo y por qué? |
| Trabajar hacia atrás | Si alcanzáramos la solución, ¿qué condiciones tendrían que cumplirse? |
| Experimentar | ¿Qué prueba pequeña nos permitiría aprender algo nuevo? |
| Buscar contraejemplos | ¿En qué condiciones dejaría de funcionar nuestra propuesta? |
| Cambiar de representación | ¿Una gráfica, un diagrama, un modelo o una simulación ayudarían a entenderlo? |
| Comparar alternativas | ¿Qué ganamos y qué perdemos con cada opción? |

Estas estrategias constituyen un repertorio inicial, no una lista obligatoria ni una taxonomía definitiva. Un estudiante puede combinar varias de ellas o desarrollar una estrategia que no aparezca en la tabla.

## 5. Un ciclo de aprendizaje heurístico

Se propone un ciclo de seis momentos que puede repetirse tantas veces como sea necesario.

```mermaid
flowchart TD
    A["1. Explorar la situación"] --> B["2. Formular el problema"]
    B --> C["3. Proponer estrategias e hipótesis"]
    C --> D["4. Experimentar"]
    D --> E["5. Verificar y contrastar"]
    E -->|"Evidencia insuficiente"| B
    E -->|"Cambiar estrategia"| C
    E -->|"Evidencia suficiente para el propósito"| F["6. Reflexionar y transferir"]
```

| Momento | Actividad del estudiante | Evidencia observable |
|---|---|---|
| 1. Explorar | Observar, preguntar, identificar lo conocido y lo desconocido. | Registro de observaciones y preguntas. |
| 2. Formular | Definir qué se quiere resolver y qué restricciones existen. | Formulación del problema y supuestos. |
| 3. Proponer | Generar hipótesis y elegir estrategias justificadas. | Alternativas y razones para seleccionar una ruta. |
| 4. Experimentar | Realizar cálculos, pruebas, simulaciones, prototipos o búsquedas. | Resultados de los intentos, incluidos los fallidos. |
| 5. Verificar | Contrastar resultados, buscar errores y determinar el alcance de la solución. | Evidencia de verificación, limitaciones y ajustes. |
| 6. Reflexionar | Identificar lo aprendido sobre el problema y sobre la propia forma de resolverlo. | Síntesis y propuesta de transferencia a otro contexto. |

El ciclo no es un algoritmo rígido. Es una estructura de apoyo para un proceso que puede ser no lineal. Un experimento puede cambiar la formulación del problema, y una verificación puede dar origen a nuevas hipótesis.

## 6. El papel del docente y la mayéutica

El docente cumple una función de diseñador de experiencias, orientador y observador del aprendizaje. Decide qué conocimientos son necesarios, qué incertidumbre es conveniente introducir y qué formas de verificación son apropiadas.

La **mayéutica** puede utilizarse como metodología de apoyo mediante preguntas que ayuden al estudiante a descubrir relaciones, examinar sus supuestos y encontrar caminos que aún no había considerado.

Algunas preguntas útiles son:

- ¿Qué sabes hasta el momento y cómo lo sabes?
- ¿Qué estás dando por cierto sin haberlo comprobado?
- ¿Por qué decidiste comenzar por ahí?
- ¿Qué podrías probar con los recursos que ya tienes?
- ¿Qué resultado te haría cambiar de opinión?
- ¿Qué otra interpretación podría tener ese resultado?
- ¿Cómo podrías demostrar que tu propuesta no depende de un caso particular?
- ¿Qué harías diferente si comenzaras de nuevo?

El docente evita dar inmediatamente la solución, pero tampoco convierte la actividad en una búsqueda a ciegas. Si el estudiante carece de conocimientos previos o no logra avanzar, puede ofrecer una pista, modelar una estrategia, explicar un concepto o proporcionar un ejemplo parcial.

La intervención debe propiciar autonomía progresiva, no dejar al estudiante sin apoyo.

## 7. Integración de inteligencia artificial

La IA puede convertirse en un instrumento de exploración, pero no debe sustituir las decisiones cognitivas que se pretende desarrollar.

| Uso de IA | Intención pedagógica |
|---|---|
| Generar hipótesis y alternativas | Ampliar el espacio de búsqueda del estudiante. |
| Actuar como interlocutor mayéutico | Cuestionar supuestos y ayudar a reformular problemas. |
| Construir modelos, prototipos o simulaciones | Reducir el costo y el tiempo de experimentar. |
| Proponer contraejemplos | Poner a prueba ideas y detectar casos no contemplados. |
| Revisar argumentos o código | Identificar posibles errores que luego deben verificarse. |
| Comparar enfoques | Explorar sus ventajas, restricciones y supuestos. |

### Prompt de acompañamiento heurístico

> Actúa como un interlocutor que me ayuda a desarrollar estrategias de descubrimiento. No me entregues inmediatamente la solución. Ayúdame a identificar lo que conozco, lo que desconozco, mis supuestos y las posibles estrategias. Haz una pregunta relevante a la vez, adapta tus preguntas a mis respuestas y ofrece pistas graduales si me estanco. Ayúdame a diseñar pruebas, buscar contraejemplos y verificar resultados. Al finalizar, pídeme que explique qué estrategia utilicé, qué aprendí y cómo podría aplicar esa estrategia a otro problema.

El estudiante debe poder explicar por qué acepta, modifica o descarta una sugerencia de la IA. Las afirmaciones generadas se contrastan con fuentes, datos, pruebas, demostraciones u otros mecanismos adecuados al área de estudio.

## 8. Cómo preparar una primera clase

Para una sesión de 60 minutos, se puede comenzar con una actividad pequeña.

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar una situación problemática y el propósito general de la actividad. |
| 10 min | Explorar la situación y formular preguntas, restricciones y supuestos. |
| 10 min | Proponer alternativas y seleccionar una estrategia inicial. |
| 20 min | Experimentar, registrar resultados y ajustar el enfoque. |
| 10 min | Comparar soluciones, verificar resultados y discutir limitaciones. |
| 5 min | Reflexionar individualmente sobre las heurísticas utilizadas. |

Esta distribución es orientativa. En actividades más complejas, el proceso puede extenderse durante varias sesiones, con momentos de enseñanza conceptual y revisión intermedia.

## 9. Ejemplo práctico de una actividad

### ¿Cómo reducir el tiempo de espera en una cafetería universitaria?

**Situación:** durante el descanso, se forman filas en la cafetería. La universidad desea reducir el tiempo de espera sin contratar más personal.

Se proporciona inicialmente un registro breve de las llegadas y salidas de clientes, una descripción básica del proceso de atención y la restricción de personal. Los estudiantes pueden identificar otros datos necesarios, formular supuestos o proponer cómo obtenerlos.

**Desarrollo posible**

1. Los estudiantes discuten qué significa reducir el tiempo de espera. Pueden optar por estudiar el tiempo promedio, el máximo o la variabilidad.
2. Identifican los posibles factores que producen las filas y formulan hipótesis.
3. Proponen estrategias, como separar pedidos simples y complejos, reorganizar estaciones de servicio o modificar la distribución de tareas.
4. Construyen una representación del proceso mediante diagramas, una hoja de cálculo, un modelo o una simulación. Pueden utilizar IA para facilitar la construcción.
5. Comparan alternativas bajo diferentes escenarios de demanda, explicando los supuestos y comprobando que la solución no perjudique injustificadamente a ciertos usuarios.
6. Presentan una recomendación provisional sustentada en resultados, sus limitaciones y una forma de comprobarla en condiciones reales.

El resultado no tiene que ser igual para todos los grupos. Lo importante es que cada grupo pueda justificar su formulación del problema, su estrategia y la evidencia obtenida.

### Otras situaciones aplicables

| Área | Situación problemática |
|---|---|
| Matemáticas | Construir una regla para una sucesión, buscar contraejemplos y determinar cuándo se cumple. |
| Robótica | Conseguir que un robot navegue en un entorno con obstáculos desconocidos y recursos limitados. |
| Analítica de datos | Investigar por qué cambió un indicador a partir de datos incompletos o contradictorios. |
| Programación | Diseñar una solución que cumpla una intención y comprobar su comportamiento mediante pruebas. |
| Ciencias | Proponer explicaciones alternativas para un fenómeno observado y diseñar experimentos que permitan diferenciarlas. |
| Ciencias sociales | Comparar interpretaciones de un problema a partir de testimonios y evidencia diversa. |

## 10. ¿Cómo evaluar el aprendizaje?

Además del resultado final, se evalúa la capacidad del estudiante para conducir el proceso de descubrimiento. Una solución incorrecta o incompleta puede revelar aprendizaje valioso, pero debe distinguirse de una solución validada.

La siguiente rúbrica es una propuesta inicial y puede adaptarse al contenido, nivel educativo y objetivos del curso.

| Criterio | Inicial (1) | En desarrollo (2) | Logrado (3) | Avanzado (4) |
|---|---|---|---|---|
| Formulación del problema | Repite el enunciado. | Identifica algunas condiciones. | Formula el problema y sus supuestos. | Reformula el problema a partir de nueva evidencia. |
| Selección de heurísticas | Depende de instrucciones. | Aplica una estrategia con apoyo. | Elige y justifica estrategias. | Adapta, combina o construye estrategias pertinentes. |
| Experimentación | Realiza intentos sin registro. | Registra algunos resultados. | Diseña pruebas y aprende de los resultados. | Usa resultados para redirigir sistemáticamente la búsqueda. |
| Verificación | Acepta el resultado sin comprobarlo. | Realiza comprobaciones parciales. | Contrasta la solución con evidencia y criterios. | Busca contraejemplos y reconoce límites de validez. |
| Metacognición y transferencia | Describe lo que hizo. | Identifica alguna estrategia. | Explica por qué funcionó o no y cómo reutilizarla. | Propone ajustes y transfiere la estrategia a otra situación. |

Cada criterio puede puntuarse de 1 a 4, para un total de 5 a 20 puntos con ponderación igual. La calidad técnica del producto y el dominio disciplinar también deben evaluarse cuando formen parte del resultado de aprendizaje.

### Evidencias que puede conservar el estudiante

- Formulación inicial del problema y sus revisiones.
- Hipótesis y estrategias consideradas.
- Bitácora breve de experimentos, decisiones y resultados.
- Evidencia de verificación y limitaciones.
- Producto o solución alcanzada, aunque sea provisional.
- Reflexión final y propuesta de transferencia.

No se trata de documentar cada pensamiento ni toda conversación con la IA, sino de conservar evidencias suficientes de las decisiones, cambios y aprendizajes relevantes.

## 11. Plantilla reutilizable para diseñar una actividad

El docente puede copiar esta plantilla y completarla antes de una clase.

- **Situación problemática:** 
- **Propósito de aprendizaje disciplinar:** 
- **Capacidad heurística que se pretende desarrollar:** 
- **Información que se entrega inicialmente:** 
- **Información que los estudiantes deberán investigar o determinar:** 
- **Restricciones y recursos disponibles:** 
- **Heurísticas que podrían resultar útiles, sin imponerlas:** 
- **Preguntas orientadoras:** 
- **Uso permitido de IA y mecanismos de verificación:** 
- **Evidencias esperadas del proceso:** 
- **Criterios para evaluar el producto o resultado:** 
- **Pregunta final de reflexión y transferencia:** 

## 12. Lista de comprobación para el docente

- [ ] La actividad tiene un propósito claro, pero no prescribe un único camino.
- [ ] La incertidumbre es apropiada para el nivel y los conocimientos previos.
- [ ] Los estudiantes tienen oportunidades reales de tomar decisiones.
- [ ] Es posible experimentar, equivocarse y revisar propuestas.
- [ ] Existen recursos y mecanismos para obtener evidencia y verificar.
- [ ] Las intervenciones docentes promueven autonomía sin retirar el apoyo necesario.
- [ ] La evaluación reconoce tanto el proceso como la calidad del resultado.
- [ ] Hay un momento de reflexión sobre las estrategias y su posible transferencia.

---

La pedagogía heurística busca que el estudiante aprenda algo más que resolver un problema particular. Busca que, al enfrentarse a una situación nueva, sea capaz de construir una forma de abordarla, aprender mientras la explora y determinar con fundamento si lo que ha encontrado constituye una solución.

*Esta guía constituye una propuesta metodológica básica para su aplicación y refinamiento mediante experiencias educativas. El ciclo, los tiempos y la rúbrica son estructuras propuestas, no instrumentos estandarizados o validados empíricamente.*
