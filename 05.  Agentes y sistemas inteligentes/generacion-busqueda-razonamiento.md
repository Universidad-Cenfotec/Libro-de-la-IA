# Generación, búsqueda y razonamiento

> **En esta unidad** vas a descubrir que un sistema de IA puede hacer tres cosas muy distintas, generar, buscar y razonar, y que muchos errores se entienden mejor cuando identificamos cuál de las tres falló.

| | |
|---|---|
| **Capítulo** | 05. Agentes y sistemas inteligentes |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Uso cotidiano de asistentes de IA. Nociones de lógica (“si… entonces…”). Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Distinguir generación, búsqueda y razonamiento en un sistema de IA; explicar qué es la generación aumentada por recuperación (RAG); derivar conclusiones a partir de reglas; y diseñar pruebas que evalúen cada función por separado. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Una comunidad quiere un asistente que responda preguntas sobre el riesgo de deslizamientos usando sus propios documentos técnicos. Durante las pruebas ocurre lo siguiente:

1. Alguien pregunta “¿Hay riesgo en mi lote si llueve mucho?”. El asistente responde con un párrafo claro y convincente, pero **no cita ningún documento** de la comunidad.
2. Otra persona hace la misma pregunta con otras palabras: “¿Qué riesgo hay?”. El sistema **recupera un documento sobre el riesgo financiero** de un proyecto.
3. En una tercera prueba, el sistema recupera el documento correcto, lo cita y concluye: “Por lo tanto, su lote está en riesgo”. Pero **nadie dijo que el lote tuviera pendiente**, y el documento solo habla de terrenos con pendiente.

Antes de seguir, intenta responder por tu cuenta:

- ¿Las tres fallas son el mismo problema o son problemas diferentes?
- En cada caso, ¿qué parte del sistema crees que falló?
- ¿Qué prueba pequeña permitiría saber si el problema está en encontrar la información o en sacar conclusiones de ella?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 Tres funciones diferentes

Una analogía ayuda a separarlas. Imagina un equipo de tres personas:

- La **bibliotecaria** busca: recorre los estantes y trae los documentos que parecen relacionados con la pregunta. No decide si lo que dicen es verdad.
- El **redactor** genera: escribe un texto fluido a partir de lo que tiene enfrente y de lo que ya sabe. Puede escribir bien aunque no tenga documentos.
- La **lógica** razona: revisa si la conclusión se sigue de las premisas. Puede decir “esto se deduce” o “esto no se deduce de lo que tenemos”.

En un sistema de IA:

- **Generar** es construir una salida, como un texto, a partir de una representación y unas condiciones. Un modelo de lenguaje puede producir una explicación sin consultar ninguna fuente externa.
- **Buscar** es explorar un conjunto de candidatos, como documentos indexados o posibles caminos en un problema, y seleccionar los más adecuados según un criterio.
- **Razonar** es establecer relaciones entre premisas y conclusiones: aplicar reglas, verificar restricciones, comparar consecuencias.

Son funciones distintas que pueden coexistir en un mismo sistema. Con esta distinción, la situación se aclara: en el caso 1 hubo generación sin búsqueda; en el caso 2 falló la búsqueda; en el caso 3 la búsqueda funcionó, pero el razonamiento usó una premisa que nadie había dado.

### 2.2 Válido no es lo mismo que verdadero

Un razonamiento es **válido** cuando la conclusión se sigue de las premisas. Eso no garantiza que la conclusión sea **verdadera**: si una premisa es falsa, la conclusión puede serlo también. Del mismo modo, un buscador puede encontrar un documento sin determinar si lo que dice es correcto, y una cita no garantiza que la fuente respalde lo que se afirma.

Hay un punto adicional: cuando un modelo de lenguaje escribe una explicación paso a paso, ese texto **no demuestra** que internamente haya seguido esos pasos. La explicación es también una salida generada que puede evaluarse.

### 2.3 Generación aumentada por recuperación (RAG)

Un sistema **RAG** (del inglés *retrieval-augmented generation*) combina dos funciones: primero **busca** documentos relevantes y luego los coloca en el **contexto** del generador para que la respuesta se apoye en ellos. Cuando funciona bien, la respuesta puede citar evidencia concreta. Cuando la búsqueda falla, el generador trabaja con documentos equivocados y puede producir una respuesta bien escrita pero mal fundamentada.

### 2.4 Agentes y herramientas

Un **agente** es un sistema que, además de generar, puede **invocar herramientas**: un buscador, una calculadora, un programa que verifica restricciones o una base de datos. Puede planificar pasos, revisar resultados y corregirse. La calidad del conjunto depende de cómo se conectan sus partes, no solo del modelo de lenguaje.

### 2.5 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Si la respuesta suena lógica, el sistema razonó. | La fluidez es una propiedad de la generación; el razonamiento se verifica revisando premisas y reglas. |
| Si cita una fuente, la afirmación está respaldada. | Hay que comprobar que la fuente dice lo que se afirma. |
| Un buscador encuentra lo que es verdad. | Un buscador encuentra lo que se parece a la consulta según su criterio. |
| Un razonamiento válido produce conclusiones verdaderas. | Solo si las premisas también son verdaderas. |
| La explicación paso a paso muestra cómo pensó el modelo. | Es una salida generada; no es una ventana directa a su mecanismo interno. |

## 3. El modelo, paso a paso

### 3.1 Símbolos que usaremos

| Símbolo | Significado |
|---|---|
| $q$ | Consulta: la pregunta de la persona usuaria. |
| $D$ | Conjunto de documentos disponibles. |
| $s(q, d)$ | Función de relevancia: puntúa qué tan relacionado está el documento $d$ con la consulta $q$. |
| $R_k(q)$ | Los $k$ documentos con mayor puntuación. |
| $\Gamma$ | Conjunto de premisas (hechos y reglas). |
| $\Gamma \vdash \phi$ | “A partir de $\Gamma$ se puede derivar $\phi$” con las reglas establecidas. |

### 3.2 Buscar, luego generar

La búsqueda selecciona los $k$ documentos más relevantes:

$$R_k(q) = \operatorname{top}_k \{\, s(q,d) : d \in D \,\}$$

El generador produce una respuesta condicionada por la consulta y por esos documentos:

$$y \sim P_\theta\big(y \mid q, R_k(q)\big)$$

Léelo así: “la respuesta $y$ se obtiene de las probabilidades del modelo $\theta$, dadas la pregunta y los documentos recuperados”. Si $R_k(q)$ contiene documentos equivocados, el generador parte de una base equivocada.

### 3.3 Derivar conclusiones con reglas

Tomemos dos reglas hipotéticas y dos hechos:

- Regla 1: si hay **lluvia**, entonces el **suelo está mojado**.
- Regla 2: si el **suelo está mojado** y hay **pendiente**, entonces hay **riesgo**.
- Hechos: hay **lluvia** y hay **pendiente**.

**Ejemplo resuelto.** Aplicamos las reglas en rondas hasta que no aparezca nada nuevo. Esto se llama calcular el **cierre**.

| Ronda | Hechos conocidos | Regla que se activa | Hecho nuevo |
|---|---|---|---|
| 0 | lluvia, pendiente | Regla 1 | suelo mojado |
| 1 | lluvia, pendiente, suelo mojado | Regla 2 | riesgo |
| 2 | lluvia, pendiente, suelo mojado, riesgo | ninguna | — |

Conclusión: $\Gamma \vdash \text{riesgo}$. Ahora quita el hecho “pendiente” y repite la tabla. ¿Se puede derivar “riesgo”? Este es exactamente el error del caso 3 de la situación.

### 3.4 Buscar en un espacio de estados

“Buscar” no se limita a documentos. Un problema de planificación también es una búsqueda, y se especifica con cinco elementos: un **estado inicial**, unas **acciones** posibles, una **función de transición** que indica a qué estado lleva cada acción, una **meta** y un **costo**. Encontrar una ruta en un mapa o una demostración en lógica son búsquedas de este tipo. Por eso las tres funciones no son compartimentos cerrados: razonar puede requerir buscar, y buscar puede apoyarse en razonamientos.

## 4. Experimentar con ejemplos reproducibles

Los programas funcionan con Python 3, sin bibliotecas adicionales. Los documentos y las reglas son **hipotéticos**: sirven para observar los mecanismos, no son conocimiento técnico sobre deslizamientos.

### 4.1 Un buscador por palabras en común

Antes de ejecutar, **predice**: para la consulta “riesgo de lluvia en pendiente”, ¿qué dos documentos se recuperarán? ¿Y para “riesgo del proyecto”?

```python
DOCUMENTOS = {
    "D1": "la lluvia intensa satura el suelo y aumenta el riesgo de deslizamiento en terrenos con pendiente",
    "D2": "el riesgo financiero de un proyecto depende de su presupuesto y de su calendario",
    "D3": "en temporada de lluvia conviene revisar los desagües del edificio",
    "D4": "las pendientes pronunciadas requieren muros de contención",
}

def palabras(texto):
    """Convierte un texto en el conjunto de sus palabras, en minúsculas."""
    return set(texto.lower().split())

def buscar(consulta, k=2):
    """Devuelve los k documentos con más palabras en común con la consulta."""
    q = palabras(consulta)
    puntuaciones = {d: len(q & palabras(t)) for d, t in DOCUMENTOS.items()}
    ranking = sorted(puntuaciones, key=puntuaciones.get, reverse=True)
    return [(d, puntuaciones[d]) for d in ranking[:k]]

for consulta in ["riesgo de lluvia en pendiente", "riesgo del proyecto"]:
    print(consulta, "->", buscar(consulta))
```

Resultado esperado:

```text
riesgo de lluvia en pendiente -> [('D1', 5), ('D3', 3)]
riesgo del proyecto -> [('D2', 2), ('D1', 1)]
```

Observa con atención:

- D3 obtiene 3 puntos, pero dos de ellos vienen de las palabras “de” y “en”, que no aportan significado.
- D4 habla de pendientes y no obtiene puntos, porque “pendientes” y “pendiente” son palabras diferentes para este buscador.
- “riesgo” significa cosas distintas en D1 y en D2, y el buscador no lo sabe.

¿Cómo mejorarías el buscador? Los buscadores reales usan técnicas más elaboradas, como ponderar las palabras poco frecuentes o comparar vectores de significado, pero cada técnica tiene sus propios puntos débiles.

### 4.2 Derivar hechos con reglas

Antes de ejecutar, **predice** cuántas rondas hacen falta.

```python
def cierre(hechos, reglas, mostrar=True):
    """Aplica las reglas hasta que no se pueda derivar ningún hecho nuevo."""
    hechos = set(hechos)
    ronda = 0
    while True:
        # Una regla se activa si todos sus antecedentes ya son hechos conocidos
        nuevos = {cabeza for cuerpo, cabeza in reglas
                  if set(cuerpo) <= hechos and cabeza not in hechos}
        if mostrar:
            print(f"Ronda {ronda}: hechos={sorted(hechos)} nuevos={sorted(nuevos)}")
        if not nuevos:
            return hechos
        hechos |= nuevos
        ronda += 1

REGLAS = [
    (["lluvia"], "suelo_mojado"),
    (["suelo_mojado", "pendiente"], "riesgo"),
]

resultado = cierre(["lluvia", "pendiente"], REGLAS)
assert "riesgo" in resultado          # se deriva con estas reglas
assert "inundacion" not in resultado  # no se deriva: ninguna regla lo produce
```

Resultado esperado:

```text
Ronda 0: hechos=['lluvia', 'pendiente'] nuevos=['suelo_mojado']
Ronda 1: hechos=['lluvia', 'pendiente', 'suelo_mojado'] nuevos=['riesgo']
Ronda 2: hechos=['lluvia', 'pendiente', 'riesgo', 'suelo_mojado'] nuevos=[]
```

El programa garantiza solamente lo que se deriva **de las reglas dadas**. Si una regla es incorrecta, la conclusión también puede serlo. Prueba ahora con `cierre(["lluvia"], REGLAS)` y con una regla cíclica, como `(["riesgo"], "lluvia")`. ¿El programa termina? ¿Por qué?

### 4.3 Un experimento con un sistema real

Elige un documento corto que conozcas bien, como un reglamento o una guía de laboratorio, y prepara tres tipos de preguntas:

1. Preguntas cuya respuesta **aparece literalmente** en el documento.
2. Preguntas que se **deducen** del documento combinando dos partes.
3. Preguntas que **no pueden responderse** con el documento.

Hazlas a un asistente con el documento como contexto y sin él. Clasifica cada respuesta: ¿recuperó, generó o infirió? ¿Se abstuvo cuando correspondía?

## 5. Qué puedes cambiar y qué puedes investigar

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Índice de búsqueda | Por palabras o por vectores de significado | Un conjunto de documentos definido | ¿Qué consultas falla cada tipo de índice? |
| Número de documentos $k$ | Recuperar más o menos | El tamaño del contexto del generador | ¿Más documentos ayudan o confunden? |
| Reglas | Agregar antecedentes o reglas nuevas | Que su significado sea explícito | ¿Qué conclusiones aparecen o desaparecen? |
| Generador | Cambiar la evidencia en el contexto | Que la evidencia sea trazable | ¿Cuánto cambia la explicación con otra evidencia? |
| Verificador | Agregar pruebas o restricciones | Criterios independientes del generador | ¿Qué fallos detecta y cuáles no? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Descomponer | Evalúa por separado la búsqueda, la generación y el razonamiento antes de evaluar el sistema completo. |
| Trabajar hacia atrás | Si la conclusión es “hay riesgo”, ¿qué premisas tendrían que ser verdaderas? ¿Están todas presentes? |
| Buscar contraejemplos | Encuentra una consulta razonable que el buscador del ejemplo 4.1 responda mal. |
| Explorar casos extremos | Prueba sin hechos, con reglas cíclicas, con documentos vacíos o con una consulta de una sola palabra. |
| Cambiar de representación | Dibuja las reglas como un grafo de flechas; las premisas faltantes se ven con más facilidad. |
| Comparar alternativas | Compara respuestas con y sin documentos recuperados para la misma pregunta. |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: el sistema que sabe decir “no sé”

- **Situación:** un asistente responde preguntas sobre un pequeño conjunto de documentos y a veces inventa respuestas.
- **Intención:** construir un sistema de preguntas y respuestas con recuperación y citas que se abstenga cuando no encuentre evidencia suficiente.
- **Conceptos que usarás:** búsqueda, función de relevancia, RAG, abstención.
- **Producto posible:** un programa o una aplicación sencilla con un banco de preguntas de prueba.
- **Condiciones:** comparar las respuestas con y sin evidencia; medir si se recuperaron los documentos correctos.
- **Preguntas que pueden surgir:** ¿cuándo debe abstenerse? ¿Cómo decido el umbral de relevancia?

### Reto B · Intermedio: un planificador de rutas que se explica

- **Situación:** queremos encontrar la mejor ruta entre lugares con costos y restricciones, y explicar la elección en lenguaje natural.
- **Intención:** diseñar un planificador de rutas en un grafo e integrar un generador que explique la ruta elegida.
- **Conceptos que usarás:** espacio de estados, acciones, costo, meta, generación.
- **Producto posible:** un programa con visualización del grafo y una explicación generada.
- **Condiciones:** el costo de la ruta se verifica con un cálculo independiente, no con la explicación generada.
- **Preguntas que pueden surgir:** ¿qué cambia si se elimina un camino? ¿La explicación generada coincide siempre con la ruta calculada?

### Reto C · Avanzado: el mapa de las afirmaciones

- **Situación:** en una respuesta larga se mezclan información recuperada, deducida e inventada.
- **Intención:** construir una herramienta que clasifique cada afirmación de una respuesta como recuperada, inferida o generada, y que conserve de qué depende cada una.
- **Conceptos que usarás:** las tres funciones, premisas, trazabilidad.
- **Producto posible:** una interfaz que muestre las afirmaciones y sus dependencias como un grafo.
- **Condiciones:** definir criterios explícitos de clasificación y probarlos con varias personas.
- **Preguntas que pueden surgir:** ¿una afirmación puede pertenecer a varias categorías? ¿Qué pasa si una premisa cambia?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto A. No me des la solución completa: ayúdame a identificar lo que sé, lo que no sé y mis supuestos, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Durante el trabajo, aplica a la propia IA lo que aprendiste en esta unidad:

- Cuando la IA afirma algo, ¿lo recuperó de una fuente, lo dedujo o lo generó?
- Si cita una fuente, ¿revisé que la fuente realmente lo dice?
- Si presenta un razonamiento, ¿todas las premisas están explícitas y son verdaderas?
- ¿Qué evidencia me haría cambiar la conclusión?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Evaluaste por separado la búsqueda (¿recuperó los documentos correctos?), la fidelidad de las citas (¿el documento dice eso?) y la validez del razonamiento (¿la conclusión se sigue?).
- [ ] Probaste casos sin hechos, con reglas cíclicas y con antecedentes incompletos; el cierre termina siempre.
- [ ] Incluiste preguntas que no pueden responderse con los documentos.
- [ ] Tu sistema se abstiene o advierte cuando no hay evidencia suficiente.
- [ ] Las cifras o costos se verifican con un cálculo independiente del texto generado.
- [ ] No tomaste un texto convincente como prueba ni una cita como garantía.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Identificaste correctamente qué función falló en cada caso de la situación? ¿Qué te hizo cambiar de idea?
- ¿Qué parte de tu construcción recupera, cuál genera y cuál infiere información?
- ¿Qué evidencia cambiaría tu conclusión?
- ¿Qué decisiones de tu sistema deberían requerir revisión humana?
- La pregunta “¿qué premisa falta para que esta conclusión sea válida?” sirve para analizar una noticia, un argumento político o una demostración matemática. ¿Dónde la aplicarías esta semana?

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación y pedir que cada estudiante identifique qué falló en cada caso. |
| 10 min | Discutir la analogía de la bibliotecaria, el redactor y la lógica; revisar conjeturas. |
| 10 min | Completar a mano la tabla del cierre, con y sin el hecho “pendiente”. |
| 20 min | Ejecutar y modificar el buscador del ejemplo 4.1; proponer y probar una mejora. |
| 10 min | Comparar mejoras entre grupos: ¿qué consultas resuelve cada una y cuáles empeora? |
| 5 min | Reflexión individual sobre premisas faltantes en otros contextos. |

**Evidencias del proceso:** conjeturas sobre la situación, predicciones antes de ejecutar, consultas de prueba con sus resultados, mejora propuesta con evidencia y reflexión final. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Tokens, contexto y generación de respuestas](tokens-contexto-generacion.md): cómo el generador usa los documentos colocados en su contexto.
- [Modelos multimodales](modelos-multimodales.md): la búsqueda por similitud de vectores también funciona con imágenes.
- [Alucinaciones, verificación y evaluación de respuestas](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/alucinaciones-verificacion-evaluacion.md): cómo comprobar que una cita respalda lo que se afirma.
- [La IA como herramienta cognitiva](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/ia-herramienta-cognitiva.md): qué parte del razonamiento conviene conservar.

## Referencias

- Lewis, P. et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401).
- Yao, S. et al. (2022). [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629).

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
