# Guía para la generación de contenidos de aprendizaje generativos

## 1. Propósito

Generar contenidos de aprendizaje que no solamente permitan a las personas comprender conceptos, sino que también constituyan una base de conocimiento que pueda ser utilizada por personas y sistemas de inteligencia artificial para explorar, experimentar, diseñar, construir y generar nuevo conocimiento.

El contenido debe tener capacidad generativa posterior. Esto significa que, a partir del material original, una persona en colaboración con una inteligencia artificial pueda construir aplicaciones, modelos, simulaciones, visualizaciones, experimentos, investigaciones y otros artefactos que no necesariamente fueron anticipados por el autor.

El contenido no debe limitarse a transmitir información, sino que debe proporcionar los elementos conceptuales, formales y metodológicos necesarios para operar con el conocimiento.

Los contenidos siguen el enfoque de la [guía de pedagogía heurística](guia_pedagogia_heuristica.md): el estudiante se enfrenta primero a una situación problemática, formula conjeturas, propone estrategias, experimenta, verifica y reflexiona sobre lo aprendido. Las seis capas de conocimiento descritas a continuación son el **qué** del contenido; la pedagogía heurística determina el **cómo** se presentan al estudiante.

## 2. Parámetros de generación

Antes de generar el contenido, considerar los siguientes parámetros.

- **Tema:** [Tema que se desea desarrollar]
- **Disciplina:** [Área de conocimiento]
- **Público objetivo:** [Características de las personas destinatarias]
- **Nivel de profundidad:** [Introductorio, intermedio o avanzado]
- **Conocimientos previos:** [Conceptos que se pueden asumir]
- **Contexto de aplicación:** [Académico, profesional, científico, tecnológico o social]
- **Extensión:** [Extensión aproximada del contenido]

Cuando alguno de estos parámetros no esté especificado, establecer supuestos razonables e indicarlos al inicio del documento.

## 3. Arquitectura del contenido

Cada unidad de aprendizaje debe desarrollarse utilizando las siguientes seis capas. Estas capas constituyen una arquitectura de conocimiento y no necesariamente tienen que corresponder de manera rígida con las secciones visibles del material.

### Capa 1. Fundamentación conceptual

Desarrollar una explicación que permita comprender el tema, sus principios, su relevancia y su relación con otros conocimientos.

Incluir, cuando corresponda:

- Definiciones fundamentales.
- Origen y motivación de los conceptos.
- Principios que explican el fenómeno.
- Relaciones entre conceptos.
- Contexto histórico, científico o tecnológico.
- Supuestos fundamentales.
- Diferencias con conceptos similares.
- Limitaciones y errores conceptuales frecuentes.

La explicación debe permitir que una persona comprenda no solamente qué es algo, sino por qué funciona de determinada manera.

Evitar definiciones aisladas. Construir una estructura de conocimiento en la que los conceptos se relacionen explícitamente.

### Capa 2. Formalización

Representar el conocimiento mediante estructuras explícitas que puedan ser interpretadas, manipuladas y utilizadas tanto por personas como por sistemas de inteligencia artificial.

Utilizar, según la naturaleza del tema:

- Modelos matemáticos.
- Expresiones lógicas.
- Algoritmos.
- Reglas y restricciones.
- Estructuras de datos.
- Modelos de procesos.
- Diagramas de relaciones.
- Grafos de conocimiento.
- Taxonomías.
- Variables y parámetros.
- Representaciones computacionales.

Definir el significado de los elementos utilizados, sus relaciones, sus unidades cuando corresponda y las condiciones bajo las cuales son válidos.

No introducir formalizaciones innecesarias. El propósito es hacer explícita la estructura del conocimiento y facilitar su utilización posterior.

Distinguir entre hechos, supuestos, convenciones, hipótesis y modelos simplificados de la realidad.

### Capa 3. Instanciación

Proporcionar ejemplos concretos que permitan observar cómo los conceptos y sus formalizaciones se manifiestan en situaciones particulares.

Incluir elementos como:

- Casos reales o hipotéticos claramente identificados.
- Ejemplos resueltos.
- Implementaciones computacionales.
- Fragmentos de código.
- Conjuntos de datos.
- Demostraciones.
- Simulaciones.
- Modelos funcionales.
- Aplicaciones en diferentes disciplinas.

Los ejemplos deben ser comprensibles, reproducibles y modificables.

Cuando se incluya código, procurar que sea funcional, autocontenido y suficientemente documentado para que una inteligencia artificial pueda modificarlo o incorporarlo a una construcción más compleja.

Identificar dependencias, condiciones iniciales, entradas, salidas y resultados esperados.

No presentar los ejemplos como soluciones definitivas, sino como instancias particulares de estructuras más generales.

### Capa 4. Espacio de posibilidades

Identificar las dimensiones del conocimiento que pueden ser exploradas, modificadas, combinadas o extendidas.

Explicar:

- Qué elementos pueden cambiarse.
- Qué parámetros pueden modificarse.
- Qué supuestos pueden cuestionarse.
- Qué restricciones pueden incorporarse o eliminarse.
- Qué conceptos pueden combinarse.
- Qué relaciones pueden investigarse.
- Qué fenómenos podrían emerger.
- En qué otros contextos puede aplicarse el conocimiento.
- Cuáles son las preguntas abiertas.
- Cuáles son los límites de las posibles extensiones.

Cuando sea pertinente, construir una tabla con las siguientes columnas.

| Elemento | Posibilidad de modificación | Restricciones | Consecuencias potenciales |
|---|---|---|---|
| Variable, regla, componente o supuesto | Forma en que puede modificarse | Condiciones que deben respetarse | Comportamientos que podrían resultar |

Esta capa debe permitir que una persona y una inteligencia artificial identifiquen oportunidades de construcción que van más allá de los ejemplos presentados.

No intentar enumerar todas las aplicaciones posibles. Describir las dimensiones que permiten generar nuevas aplicaciones.

### Capa 5. Activación generativa

Proponer intenciones de construcción que puedan ser desarrolladas mediante la colaboración entre una persona y sistemas de inteligencia artificial.

Los activadores generativos deben permitir:

- Construir aplicaciones.
- Diseñar experimentos.
- Generar simulaciones.
- Explorar comportamientos.
- Desarrollar modelos.
- Visualizar fenómenos.
- Analizar datos.
- Resolver problemas.
- Formular nuevas preguntas.
- Integrar conocimientos de diferentes disciplinas.

Cada activador debe especificar:

1. Una intención de construcción.
2. Los conceptos del contenido que pueden utilizarse.
3. Las posibilidades de exploración.
4. El tipo de artefacto que podría producirse.
5. Las restricciones o condiciones relevantes.
6. Las preguntas que podrían surgir durante el proceso.

No proporcionar instrucciones excesivamente prescriptivas ni determinar anticipadamente todos los pasos para construir el artefacto.

El estudiante debe tener la posibilidad de definir su propia trayectoria de exploración y construcción en colaboración con la inteligencia artificial.

Los activadores no son necesariamente prompts. Son intenciones que pueden convertirse en procesos de interacción, experimentación y construcción asistida por IA.

Incluir activadores de diferentes tipos y niveles de complejidad.

### Capa 6. Validación y reflexión

Proporcionar criterios que permitan determinar si los artefactos construidos representan adecuadamente el conocimiento utilizado.

Considerar:

- Corrección conceptual.
- Consistencia lógica.
- Validez matemática.
- Funcionamiento técnico.
- Calidad de los resultados.
- Reproducibilidad.
- Coherencia con los supuestos.
- Evidencia empírica.
- Limitaciones del modelo.
- Capacidad de generalización.
- Implicaciones éticas y sociales, cuando corresponda.

Cuando sea posible, incluir mecanismos concretos de validación como pruebas unitarias, casos límite, resultados esperados, contraejemplos o comparaciones con datos reales.

Incorporar preguntas metacognitivas que permitan a las personas reflexionar sobre su proceso de aprendizaje.

Por ejemplo:

- ¿Qué conceptos fueron necesarios para construir el artefacto?
- ¿Qué decisiones tomé y cuáles fueron delegadas a la IA?
- ¿Qué supuestos fueron incorporados durante la construcción?
- ¿Cómo puedo verificar que el resultado es correcto?
- ¿Qué limitaciones tiene lo construido?
- ¿Qué comprendí durante la construcción que no comprendía al leer el contenido?
- ¿Qué nuevas preguntas surgieron?
- ¿Qué otras construcciones serían posibles a partir de este conocimiento?

La validación no debe limitarse a comprobar que un artefacto funciona. Debe permitir determinar si existe una comprensión adecuada de los principios sobre los cuales fue construido.

### Integración pedagógica de las capas

Las capas deben presentarse como recursos de un proceso de descubrimiento, no como una exposición que el estudiante recibe pasivamente. Para ello, cada unidad debe incorporar los siguientes elementos.

| Elemento | Cómo se incorpora | Capa con la que se relaciona |
|---|---|---|
| Situación problemática | Un fenómeno, caso o problema concreto presentado **antes** de la explicación, con preguntas que inviten a formular conjeturas por escrito. | Fundamentación conceptual |
| Incertidumbre manejable | La situación no se resuelve de inmediato; parte de la información debe ser identificada, estimada o descubierta. El propósito y los límites deben ser claros. | Todas |
| Confusiones frecuentes | Una tabla que contraste creencias frecuentes con lo que conviene saber. | Fundamentación conceptual |
| Formalización explicada | Cada símbolo definido en una tabla, cada fórmula leída en palabras y al menos un ejemplo resuelto a mano. | Formalización |
| Predicción antes de experimentar | Antes de cada ejemplo ejecutable, pedir al estudiante que prediga el resultado. Mostrar el resultado esperado verificado. | Instanciación |
| Preguntas de investigación | En la tabla del espacio de posibilidades, cada elemento modificable se asocia con una pregunta que permite investigarlo. | Espacio de posibilidades |
| Heurísticas del tema | Una tabla con heurísticas (simplificar, buscar contraejemplos, explorar casos extremos, etc.) aplicadas al tema. Son un repertorio, no una lista obligatoria. | Espacio de posibilidades y activación |
| Retos graduados | Activadores en niveles inicial, intermedio y avanzado, cada uno con situación, intención, conceptos, producto posible, condiciones y preguntas que pueden surgir. Indican **qué** se busca, no **cómo** hacerlo. | Activación generativa |
| Acompañamiento con IA | Orientaciones para usar la unidad como contexto con una IA que actúe como interlocutor mayéutico, y preguntas para que el estudiante conserve el control del proceso. | Activación generativa |
| Lista de verificación | Comprobaciones concretas, casos límite y contraejemplos en forma de lista. | Validación |
| Reflexión y transferencia | Preguntas que remitan a las conjeturas iniciales y pidan identificar en qué otros problemas sirve la estrategia utilizada. | Reflexión |
| Orientación docente | Una sesión posible de 60 minutos y las evidencias de proceso que conviene recoger. | Todas |

## 4. Principios de escritura

### Modularidad

Organizar el conocimiento en unidades que puedan ser comprendidas y utilizadas de manera relativamente independiente.

### Composicionalidad

Escribir los conceptos de manera que puedan combinarse con otros conceptos para construir estructuras y sistemas de mayor complejidad.

### Explicitud

Hacer explícitas las definiciones, relaciones, dependencias, reglas, restricciones y supuestos que normalmente podrían quedar implícitos en una explicación.

### Parametrización

Identificar las variables y dimensiones que pueden modificarse para explorar diferentes comportamientos, configuraciones y resultados.

### Computabilidad

Cuando la naturaleza del conocimiento lo permita, proporcionar representaciones que puedan convertirse en programas, simulaciones, modelos computacionales o procedimientos ejecutables.

No forzar la representación computacional de conocimientos cuya naturaleza requiera otras formas de interpretación.

### Extensibilidad

Evitar presentar el conocimiento como una estructura cerrada. Identificar posibilidades de ampliación, adaptación, combinación y transformación.

### Verificabilidad

Proporcionar criterios y mecanismos que permitan evaluar las afirmaciones realizadas y los artefactos generados.

### Interoperabilidad

Utilizar formatos, estructuras y representaciones que puedan ser interpretados por diferentes personas, herramientas y sistemas de inteligencia artificial, sin depender de una plataforma específica.

### Trazabilidad

Permitir identificar el origen de los conceptos, modelos, datos y afirmaciones, así como las transformaciones realizadas sobre ellos.

## 5. Estilo de escritura

El contenido debe estar escrito principalmente para ser comprendido por personas, pero estructurado de manera que también pueda ser utilizado como contexto por sistemas de inteligencia artificial.

Utilizar las siguientes directrices:

- Escribir con claridad, precisión conceptual y profundidad.
- Desarrollar explicaciones mediante párrafos coherentes.
- Evitar lenguaje ornamental, afirmaciones grandilocuentes y frases innecesarias.
- Evitar fragmentar excesivamente las explicaciones en listas.
- Utilizar terminología propia de la disciplina.
- Definir los términos especializados cuando se introducen.
- Utilizar consistentemente los nombres de los conceptos.
- Incorporar ejemplos que permitan comprender relaciones y mecanismos.
- Evitar repeticiones que no contribuyan a la comprensión.
- No simplificar un concepto hasta el punto de perder su significado.
- Distinguir el conocimiento establecido de las interpretaciones y posibilidades especulativas.
- No inventar referencias, datos, resultados científicos ni atribuciones.

Para que el contenido sea pedagógico y fácil de interpretar:

- Dirigirse directamente al estudiante y usar un lenguaje claro antes que un lenguaje técnico denso.
- Introducir cada concepto con una explicación en palabras y, cuando ayude, con una analogía; luego presentar su definición precisa.
- No comprimir varias ideas en una sola oración. Preferir párrafos breves, cada uno con una idea principal.
- Explicar qué significa cada fórmula en palabras y mostrar un ejemplo numérico resuelto.
- Comentar el código para que pueda leerse sin conocimientos avanzados de programación, y verificar que el resultado esperado coincide con la ejecución real.
- Indicar explícitamente cuándo un ejemplo usa datos inventados o un modelo simplificado.

El contenido debe poder leerse como un capítulo de un libro, no como una colección de instrucciones para una inteligencia artificial.

## 6. Formato de salida

Generar el contenido utilizando Markdown estándar.

Utilizar:

- Encabezados jerárquicos.
- Párrafos explicativos.
- Tablas para representar relaciones y comparaciones.
- Expresiones matemáticas en LaTeX.
- Bloques de código con identificación del lenguaje.
- Diagramas Mermaid cuando faciliten la comprensión.
- Referencias bibliográficas y enlaces verificables.
- Enlaces relativos cuando se haga referencia a otros contenidos del repositorio.

El documento debe ser autocontenido o indicar explícitamente sus dependencias conceptuales y técnicas.

Evitar depender de plataformas propietarias, servicios específicos de inteligencia artificial o herramientas particulares, salvo cuando constituyan el tema de aprendizaje.

## 7. Estructura recomendada del documento

Utilizar la siguiente estructura como referencia, adaptándola a la naturaleza del conocimiento. Las unidades existentes del libro pueden servir como modelo.

```markdown
# Título de la unidad

> En esta unidad vas a descubrir… (una o dos oraciones)

Ficha: capítulo, nivel, conocimientos previos, tiempo sugerido, al terminar podrás…

Cómo recorrerla (dos o tres líneas con enlace al README)

## 1. Situación para explorar          ← situación problemática y conjeturas
## 2. Ideas clave                      ← fundamentación conceptual y confusiones frecuentes
## 3. El modelo, paso a paso           ← formalización con símbolos explicados y ejemplo resuelto
## 4. Experimentar con ejemplos reproducibles  ← instanciación, con predicción previa
## 5. Qué puedes cambiar y qué puedes investigar  ← espacio de posibilidades
## 6. Heurísticas útiles para este tema
## 7. Retos de construcción            ← activadores generativos graduados
## 8. Trabajar con una IA usando esta unidad
## 9. ¿Cómo sé que mi construcción es correcta?  ← validación
## 10. Reflexión y transferencia
## 11. Para docentes: una sesión posible de 60 minutos
## Conexiones con otras unidades
## Referencias
```

No es necesario utilizar literalmente estos encabezados cuando una organización diferente facilite la comprensión. Sin embargo, las seis capas de la arquitectura y los elementos de la integración pedagógica deben estar representados en el contenido.

## 8. Integración con sistemas de inteligencia artificial

El documento debe poder utilizarse como contexto para que una inteligencia artificial pueda:

- Explicar el contenido desde diferentes perspectivas.
- Adaptarlo a diferentes niveles de conocimiento.
- Generar nuevas representaciones visuales.
- Construir aplicaciones interactivas.
- Implementar modelos computacionales.
- Diseñar experimentos.
- Generar y analizar datos.
- Relacionar el conocimiento con otras disciplinas.
- Evaluar artefactos construidos por estudiantes.
- Identificar inconsistencias conceptuales.
- Proponer extensiones del conocimiento original.

Los sistemas de inteligencia artificial deben encontrar en el documento suficientes elementos para fundamentar sus construcciones, reduciendo la necesidad de introducir supuestos arbitrarios o reconstruir conocimiento que debería estar explícito.

El material no debe imponer una trayectoria única de interacción con la IA ni depender de una colección de prompts predeterminados.

## 9. Evolución del contenido

Considerar cada documento como una unidad viva de conocimiento.

Los artefactos, experimentos, modelos, simulaciones y descubrimientos generados a partir del contenido pueden incorporarse posteriormente al material original, siempre que hayan sido validados.

Cuando se trabaje en repositorios de conocimiento, procurar mantener:

- Historial de modificaciones.
- Referencias a contribuciones.
- Registro de experimentos.
- Evidencia de validación.
- Conexiones con otras unidades de aprendizaje.
- Versiones de modelos e implementaciones.

El proceso de aprendizaje debe contribuir también a la evolución del recurso educativo.

## 10. Evaluación de la capacidad generativa

Antes de finalizar el documento, realizar una revisión utilizando los siguientes criterios.

| Criterio | Pregunta de evaluación |
|---|---|
| Situación inicial | ¿La unidad parte de una situación que invite a formular conjeturas antes de recibir explicaciones? |
| Claridad | ¿Una persona del público objetivo puede leer la unidad sin perderse en términos o símbolos no explicados? |
| Comprensión | ¿El contenido permite comprender los conceptos fundamentales? |
| Formalización | ¿Las estructuras y relaciones del conocimiento son explícitas? |
| Reproducibilidad | ¿Los ejemplos pueden reproducirse y modificarse? |
| Construcción | ¿Es posible construir artefactos a partir del contenido? |
| Exploración | ¿Se identifican dimensiones que pueden modificarse e investigarse? |
| Composicionalidad | ¿El conocimiento puede combinarse con otros conocimientos? |
| Extensibilidad | ¿Es posible generar aplicaciones no anticipadas por el autor? |
| Contextualización | ¿Una IA puede utilizar el documento como contexto suficiente para una tarea de construcción? |
| Validación | ¿Existen criterios para evaluar los resultados generados? |
| Autonomía | ¿El estudiante puede definir su propia trayectoria de aprendizaje? |
| Transferencia | ¿El conocimiento puede aplicarse en contextos diferentes al original? |
| Metacognición | ¿La unidad invita a revisar las conjeturas iniciales y a reconocer las estrategias utilizadas? |
| Evolución | ¿El material puede enriquecerse con nuevas contribuciones? |

Si alguno de estos criterios no se cumple, revisar y ampliar el contenido antes de generar la versión final.

## 11. Instrucción final de generación

A partir del tema y de los parámetros proporcionados, generar un contenido de aprendizaje completo siguiendo esta arquitectura y estos principios.

No generar únicamente un resumen, un esquema temático, una colección de ejercicios o una lista de prompts.

Generar una estructura de conocimiento que permita comprender, representar, operar, experimentar, construir y validar.

El contenido debe ser suficientemente rico para que diferentes personas, utilizando el mismo material como contexto para una inteligencia artificial, puedan construir artefactos distintos, desarrollar diferentes trayectorias de aprendizaje y producir nuevo conocimiento.

El criterio fundamental de calidad es tanto lo que una persona puede comprender al leer el contenido como lo que puede llegar a construir a partir de él.
