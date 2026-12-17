# Alucinaciones, verificación y evaluación de respuestas

> **En esta unidad** vas a descubrir por qué un sistema de IA puede afirmar con seguridad algo falso, cómo descomponer una respuesta en afirmaciones verificables y cómo diseñar una evaluación que no dependa de la impresión que deja un texto bien escrito.

| | |
|---|---|
| **Capítulo** | 07. Filosofía y sociedad de la IA |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Uso cotidiano de asistentes de IA. Fracciones y porcentajes. Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Explicar qué es una alucinación y por qué ocurre; clasificar afirmaciones según su evidencia; calcular indicadores sencillos de calidad; y diseñar un protocolo de verificación para una tarea concreta. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Un estudiante usa un asistente de IA para preparar un informe sobre un taller comunitario. Tiene el registro oficial del taller, que dice: *“Taller de reparación de bicicletas, 5 de marzo, 20 participantes”*. El registro no menciona costos.

1. Pide un resumen del registro. El asistente responde: “El taller se realizó el **6 de marzo**, contó con **20 participantes** y tuvo un costo de **500 dólares**”.
2. Pide tres referencias académicas sobre talleres comunitarios. Recibe tres referencias con autores, año y revista. Al buscarlas, **una existe y trata el tema**, **otra existe pero trata de otra cosa** y **la tercera no aparece en ninguna parte**.
3. Pregunta “¿Estás seguro?”. El asistente responde: “Sí, la información es correcta”.

Antes de seguir, intenta responder por tu cuenta:

- ¿Todos los errores son del mismo tipo? ¿En qué se diferencian?
- ¿Por qué crees que un sistema produciría un costo que no está en el registro?
- ¿Qué te dice la respuesta “Sí, la información es correcta” sobre la certeza del sistema?
- ¿Cómo comprobarías, con los recursos que tienes, cada afirmación del resumen?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 ¿Qué es una alucinación?

Se llama **alucinación** a una salida generada que presenta contenido **no respaldado** por la evidencia pertinente o **incompatible** con ella. El término es una metáfora y su uso varía entre autores, por lo que conviene ser preciso sobre qué tipo de problema se observa.

Un punto importante es el **contrato de la tarea**. Si pides un cuento, inventar personajes no es un error. Si pides un resumen de un registro, inventar un costo sí lo es. La misma operación, generar contenido nuevo, es adecuada o inadecuada según lo que se pidió.

### 2.2 Tipos de problemas que conviene distinguir

| Tipo | Ejemplo de la situación | Qué lo revela |
|---|---|---|
| Afirmación contradicha por la evidencia | “6 de marzo” cuando el registro dice 5 | Comparar con la fuente |
| Afirmación sin respaldo | “500 dólares”, dato que el registro no contiene | Buscar el dato en la fuente y no encontrarlo |
| Fuente inexistente | La tercera referencia | Buscar la referencia en catálogos y bases de datos |
| Cita que no respalda lo afirmado | La segunda referencia, que existe pero trata otro tema | Leer la fuente citada |
| Respuesta fiel a una fuente equivocada | Resumir correctamente un registro de otro taller | Revisar que la fuente sea la pertinente |

### 2.3 ¿Por qué ocurre?

Un modelo de lenguaje genera la continuación más plausible según lo que aprendió de grandes cantidades de texto. Ese objetivo **no equivale** a una garantía de verdad. Un registro de taller suele ir acompañado de fechas y costos en muchos textos parecidos, así que “completar” con un costo puede resultar plausible para el modelo aunque no esté en el documento.

Otros factores contribuyen: preguntas ambiguas, datos insuficientes, una búsqueda que trajo documentos equivocados y la tendencia a producir siempre una respuesta completa en lugar de decir “no lo sé”.

### 2.4 La seguridad del tono no es una medida de certeza

Cuando el asistente responde “Sí, la información es correcta”, esa frase también es texto generado. La **confianza verbal** no es una medida **calibrada** de la probabilidad de acierto. Un sistema puede sonar seguro cuando se equivoca y dudar cuando acierta. Por eso preguntar “¿estás seguro?” no sustituye una verificación.

### 2.5 Verificar y evaluar

- **Verificar** es contrastar cada afirmación con evidencia pertinente, idealmente independiente del sistema que la produjo.
- **Evaluar** es definir criterios para juzgar la calidad de un resultado según la tarea: exactitud, fidelidad a la fuente, cobertura de lo pedido, utilidad, seguridad o reproducibilidad.

En muchas tareas, **abstenerse** de forma explícita, por ejemplo “el registro no indica el costo”, es mejor que completar la información sin respaldo.

### 2.6 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Si el texto está bien escrito, probablemente es correcto. | La fluidez y la veracidad son propiedades independientes. |
| Si tiene referencias, está respaldado. | Hay que comprobar que la referencia existe y que dice lo que se afirma. |
| Preguntarle “¿estás seguro?” verifica la respuesta. | La respuesta a esa pregunta es otra generación, no una verificación. |
| Una alucinación es siempre un error. | Depende del contrato de la tarea: en ficción, inventar es lo esperado. |
| Si otro modelo de IA la aprueba, la respuesta es correcta. | Un evaluador automático también puede equivocarse; no debe ser el único juez. |

## 3. El modelo, paso a paso

### 3.1 Descomponer una respuesta en afirmaciones

Para evaluar una respuesta, primero se divide en **afirmaciones verificables**, unidades pequeñas que pueden ser verdaderas o falsas por separado. Representamos la respuesta como un conjunto:

$$C = \{c_1, c_2, \ldots, c_n\}$$

Cada afirmación recibe **una** etiqueta según la evidencia disponible:

| Etiqueta | Significado |
|---|---|
| B (respaldada) | La evidencia confirma la afirmación. |
| X (contradicha) | La evidencia muestra que la afirmación es falsa. |
| I (insuficiente) | La evidencia disponible no permite confirmarla ni descartarla. |

### 3.2 Indicadores

Si $n > 0$, la proporción de cada tipo es:

$$F_B = \frac{|B|}{n}, \qquad F_X = \frac{|X|}{n}, \qquad F_I = \frac{|I|}{n}$$

donde $|B|$ es el número de afirmaciones respaldadas, y así para las demás. Las tres fracciones suman 1. Si la respuesta no contiene afirmaciones verificables, las fracciones no se definen.

La **cobertura** se mide aparte: es la proporción de hechos **que la tarea requería** y que la respuesta incluye correctamente. Una respuesta muy breve puede tener todas sus afirmaciones respaldadas y, aun así, no responder lo que se pidió.

Estos indicadores **no son medidas universales de verdad**: dependen de las fuentes consultadas y de cómo se decidió etiquetar. Por eso el protocolo de etiquetado debe ser explícito.

### 3.3 Ejemplo resuelto

| Afirmación generada | Etiqueta | Motivo |
|---|---|---|
| Participaron 20 personas | B | Coincide con el registro |
| Ocurrió el 6 de marzo | X | El registro dice 5 de marzo |
| Costó 500 dólares | I | El registro no contiene datos de costo |

Hay $n = 3$ afirmaciones, de modo que $F_B = F_X = F_I = 1/3$. Si la tarea pedía la fecha y el número de participantes, la cobertura es $1/2$: el número de participantes está y es correcto, la fecha está pero es incorrecta.

Si se corrige la fecha y se escribe “el registro no indica el costo”, las dos afirmaciones de hechos quedan respaldadas y la cobertura pasa a 1. Aun así, falta preguntarse si el registro mismo es confiable.

## 4. Experimentar con ejemplos reproducibles

El programa funciona con Python 3, sin bibliotecas adicionales. Antes de ejecutar, **predice**: si dos personas etiquetan las mismas cinco afirmaciones, ¿obtendrán las mismas fracciones?

```python
from collections import Counter

# Cada afirmación de la respuesta, con la etiqueta de evidencia asignada
# B = respaldada, X = contradicha, I = evidencia insuficiente
anotacion = {
    "Participaron 20 personas": "B",
    "Ocurrió el 6 de marzo": "X",
    "Costó 500 dólares": "I",
}

def fracciones(etiquetas):
    """Calcula la fracción de afirmaciones en cada categoría."""
    n = len(etiquetas)
    if n == 0:
        return None  # sin afirmaciones verificables, las fracciones no se definen
    conteo = Counter(etiquetas)
    assert sum(conteo.values()) == n
    return {c: round(conteo[c] / n, 3) for c in "BXI"}

def cobertura(hechos_requeridos, hechos_presentes):
    """Proporción de los hechos que la tarea pedía y que la respuesta incluye correctamente."""
    return len(hechos_requeridos & hechos_presentes) / len(hechos_requeridos)

print("Fracciones:", fracciones(list(anotacion.values())))

requeridos = {"participantes", "fecha"}
presentes_y_correctos = {"participantes"}           # la fecha estaba equivocada
print("Cobertura:", cobertura(requeridos, presentes_y_correctos))

# Dos personas anotan las mismas cinco afirmaciones de forma independiente
anotadora_1 = ["B", "X", "I", "B", "I"]
anotadora_2 = ["B", "X", "B", "B", "X"]
acuerdo = sum(a == b for a, b in zip(anotadora_1, anotadora_2)) / len(anotadora_1)
print("Acuerdo entre anotadoras:", acuerdo)
print("Fracciones según anotadora 1:", fracciones(anotadora_1))
print("Fracciones según anotadora 2:", fracciones(anotadora_2))
```

Resultado esperado:

```text
Fracciones: {'B': 0.333, 'X': 0.333, 'I': 0.333}
Cobertura: 0.5
Acuerdo entre anotadoras: 0.6
Fracciones según anotadora 1: {'B': 0.4, 'X': 0.2, 'I': 0.4}
Fracciones según anotadora 2: {'B': 0.6, 'X': 0.4, 'I': 0.0}
```

Las dos anotadoras coinciden solo en 3 de 5 afirmaciones, y sus fracciones son diferentes. La evaluación depende de quién etiqueta y con qué criterio. ¿Qué harías para reducir ese desacuerdo? Una ruta posible es escribir criterios más precisos, etiquetar de forma independiente y discutir los casos en desacuerdo hasta resolverlos.

### Un experimento con un sistema real

1. Elige un documento corto que puedas verificar, como un acta, un reglamento o un artículo.
2. Prepara preguntas **contestables** con el documento y preguntas **no contestables**, cuya respuesta no esté en él.
3. Hazlas a un asistente con el documento como contexto.
4. Descompón cada respuesta en afirmaciones y etiquétalas como B, X o I.
5. Pide a otra persona que etiquete las mismas respuestas sin ver tus etiquetas y compara.

¿El asistente se abstuvo en las preguntas no contestables? ¿En qué afirmaciones no estuvieron de acuerdo y por qué?

## 5. Qué puedes cambiar y qué puedes investigar

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Evidencia | Agregar fuentes primarias | Registrar fecha y procedencia de cada fuente | ¿Qué afirmaciones “insuficientes” se resuelven? |
| Unidad de análisis | Afirmaciones simples o compuestas | Usar el mismo criterio en todo el protocolo | ¿Cómo cambian las fracciones al cambiar el denominador? |
| Tarea | Resumen, pregunta cerrada o pregunta abierta | Definir qué resultado se espera | ¿Qué criterios de evaluación cambian según la tarea? |
| Política de abstención | Más o menos estricta | No ocultar hechos que sí se conocen | ¿Cómo se equilibran cobertura y riesgo de error? |
| Evaluadores | Personas, programas u otros modelos | Que no sea el mismo sistema que generó la respuesta | ¿Cuánto cambia la puntuación según el evaluador? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Descomponer | Divide una respuesta larga en afirmaciones pequeñas antes de juzgarla. |
| Reformular el problema | Pregúntate qué exige la tarea: ¿exactitud, creatividad, cobertura? El criterio de error depende de eso. |
| Buscar contraejemplos | Busca una respuesta con todas sus afirmaciones respaldadas que, sin embargo, sea una mala respuesta. |
| Explorar casos extremos | Prueba preguntas sin respuesta, con fuentes contradictorias y con referencias inventadas. |
| Trabajar hacia atrás | Si esta afirmación fuera verdadera, ¿qué fuente tendría que existir? ¿Existe? |
| Comparar alternativas | Compara dos políticas de abstención y observa qué ganas y qué pierdes con cada una. |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: el verificador de referencias

- **Situación:** las referencias generadas pueden no existir o no respaldar lo que se afirma.
- **Intención:** diseñar un procedimiento, y si quieres una herramienta, para verificar referencias académicas generadas por IA.
- **Conceptos que usarás:** fuente inexistente, cita que no respalda, verificación independiente.
- **Producto posible:** una lista de comprobación, una hoja de cálculo o una pequeña aplicación.
- **Condiciones:** registrar dónde y cómo se buscó cada referencia.
- **Preguntas que pueden surgir:** ¿qué rasgos tienen las referencias inexistentes? ¿Cómo distingo una referencia mal escrita de una inventada?

### Reto B · Intermedio: el banco de preguntas trampa

- **Situación:** queremos comparar asistentes según su capacidad de responder bien y de abstenerse cuando corresponde.
- **Intención:** diseñar un banco de preguntas contestables y no contestables sobre un documento, con distractores y versiones contradictorias.
- **Conceptos que usarás:** cobertura, abstención, etiquetas B, X e I.
- **Producto posible:** un conjunto de datos de prueba y un informe comparativo.
- **Condiciones:** documentar el resultado esperado de cada pregunta antes de probar los sistemas.
- **Preguntas que pueden surgir:** ¿cuál es el costo de una respuesta falsa frente al costo de una abstención innecesaria? ¿Depende del contexto?

### Reto C · Avanzado: el tablero de auditoría

- **Situación:** una organización necesita revisar respuestas generadas antes de publicarlas.
- **Intención:** construir un tablero que muestre cada afirmación de una respuesta, su evidencia, su etiqueta y el acuerdo entre evaluadores.
- **Conceptos que usarás:** descomposición en afirmaciones, fracciones, cobertura, acuerdo entre anotadores.
- **Producto posible:** una aplicación web o un tablero de datos.
- **Condiciones:** separar la generación de la evaluación; usar un corpus verificable.
- **Preguntas que pueden surgir:** ¿cuánto cambia la puntuación según el anotador? ¿Cómo detecto una cita que no respalda el texto?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto B. No me des el banco de preguntas terminado: ayúdame a identificar lo que sé, lo que no sé y mis supuestos, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Esta unidad tiene una particularidad: lo que aprendes aplica a la propia IA con la que trabajas. Durante el proceso:

- ¿Puedo descomponer lo que me dijo la IA en afirmaciones y etiquetarlas?
- ¿Verifiqué las afirmaciones importantes con una fuente independiente?
- ¿Estoy usando a la misma IA como generadora y como única evaluadora?
- ¿Qué consecuencias tendría que esta afirmación fuera falsa? ¿Cambia eso cuánto debo verificar?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Tu protocolo define con claridad qué es una afirmación y cómo se etiqueta.
- [ ] Las etiquetas suman $n$ y las fracciones suman 1.
- [ ] Incluiste casos sin evidencia, con evidencia contradictoria, con citas inexistentes y con afirmaciones compuestas.
- [ ] Más de una persona etiquetó de forma independiente, y documentaste los desacuerdos y cómo se resolvieron.
- [ ] Conservaste ejemplos de errores para revisarlos después.
- [ ] El sistema que generó las respuestas no es el único juez de su calidad.
- [ ] En asuntos de alto impacto, como salud, finanzas o decisiones legales, el protocolo exige revisión experta y fuentes apropiadas.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Distinguiste los tipos de error de la situación? ¿Cuál te costó más identificar?
- ¿Qué cosas confundiste con evidencia?
- ¿Qué errores pasaron inadvertidos por la fluidez del texto?
- ¿Cómo cambiaría tu criterio de aceptación según las consecuencias de equivocarte?
- La estrategia de descomponer un texto en afirmaciones y verificar cada una sirve también para revisar una noticia, un informe técnico o un trabajo de un compañero. ¿Dónde más te sería útil?

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación y pedir que se clasifiquen los errores de forma intuitiva. |
| 10 min | Construir juntos la tabla de tipos de problemas a partir de lo que propusieron. |
| 10 min | Calcular a mano las fracciones y la cobertura del ejemplo resuelto. |
| 20 min | Experimento en parejas: preguntas contestables y no contestables; etiquetado independiente. |
| 10 min | Comparar el acuerdo entre parejas y discutir qué criterios generaron desacuerdo. |
| 5 min | Reflexión individual sobre cuándo verificar más y cuándo menos. |

**Evidencias del proceso:** clasificación inicial de errores, tabla de etiquetas propia, registro de desacuerdos y su resolución, y reflexión final. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Tokens, contexto y generación de respuestas](../05.%20%20Agentes%20y%20sistemas%20inteligentes/tokens-contexto-generacion.md): por qué la generación produce continuaciones plausibles y no necesariamente verdaderas.
- [Modelos multimodales](../05.%20%20Agentes%20y%20sistemas%20inteligentes/modelos-multimodales.md): atributos inventados en descripciones de imágenes.
- [Generación, búsqueda y razonamiento](../05.%20%20Agentes%20y%20sistemas%20inteligentes/generacion-busqueda-razonamiento.md): cómo la recuperación de evidencia reduce, sin eliminar, las afirmaciones sin respaldo.
- [La IA como herramienta cognitiva](ia-herramienta-cognitiva.md): la verificación como una decisión que conviene conservar.

## Referencias

- Ji, Z. et al. (2023). [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730). *ACM Computing Surveys*.
- Min, S. et al. (2023). [FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation](https://arxiv.org/abs/2305.14251).

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
