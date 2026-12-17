# La IA como herramienta cognitiva

> **En esta unidad** vas a descubrir qué significa pensar *con* una herramienta, cuándo delegar trabajo intelectual a una IA amplía lo que puedes hacer y cuándo lo reduce, y cómo distinguir lo que logras con la IA de lo que aprendes.

| | |
|---|---|
| **Capítulo** | 07. Filosofía y sociedad de la IA |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Uso cotidiano de asistentes de IA. Aritmética básica. Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Explicar qué es una herramienta cognitiva y qué es la delegación cognitiva; construir una matriz de delegación para un proyecto; distinguir desempeño con ayuda de aprendizaje propio; y diseñar formas de evidenciar ese aprendizaje. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Dos estudiantes, Ana y Luis, deben construir un modelo que estime el consumo diario de agua de una vivienda. Ambos usan IA.

- **Luis** pide a la IA el modelo completo. Recibe un programa, lo ejecuta, funciona y lo entrega.
- **Ana** pide a la IA tres formas diferentes de representar el problema. Elige una, define sus unidades y supuestos, escribe pruebas para casos que puede calcular a mano y compara las predicciones con el consumo que aparece en el recibo de agua de su casa.

Ambos entregan modelos que funcionan y obtienen resultados parecidos. Una semana después, el docente les pide, **sin IA**, adaptar el modelo a una escuela de 300 estudiantes y explicar por qué el resultado es razonable. Ana lo logra en pocos minutos. Luis no sabe por dónde empezar.

Antes de seguir, intenta responder por tu cuenta:

- ¿El problema de Luis fue usar IA? ¿Ana no la usó también?
- ¿Qué decisiones tomó cada uno y cuáles delegó?
- Si solo se hubiera evaluado el modelo entregado, ¿se habría notado la diferencia?
- ¿Qué prueba permitiría saber, sin esperar una semana, qué aprendió cada uno?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 Pensamos con herramientas

Una **herramienta cognitiva** es un recurso que cambia la forma en que representamos, exploramos y transformamos problemas. La escritura nos permite recordar y reorganizar ideas fuera de la cabeza. Un diagrama hace visibles relaciones que en un texto pasarían inadvertidas. Una calculadora libera la atención de las operaciones para dedicarla al planteamiento. Un lenguaje de programación permite probar ideas que serían imposibles de calcular a mano.

En todos estos casos, parte del trabajo intelectual se **externaliza**: se coloca en un artefacto. La IA generativa agrega algo nuevo: puede **producir y transformar representaciones** a partir de instrucciones y contexto. Puede proponer un modelo, reescribir un texto, generar código o sugerir alternativas.

### 2.2 Dos perspectivas teóricas

Dos ideas de las ciencias cognitivas ayudan a pensar esta situación:

- La **cognición distribuida** propone que, para entender ciertas tareas, la unidad de análisis no es solo la persona, sino el sistema formado por personas, artefactos y prácticas. Navegar un barco, por ejemplo, depende de instrumentos, mapas y coordinación entre tripulantes.
- La tesis de la **mente extendida** propone condiciones bajo las cuales un recurso externo, como una libreta que se consulta siempre, podría considerarse parte de un proceso cognitivo.

Aplicar estas ideas a la IA es una **interpretación teórica**, útil para pensar, no una prueba de que un modelo tenga conciencia ni de que cualquier uso de la IA amplíe nuestras capacidades.

### 2.3 Delegar: lo que se gana y lo que se puede perder

La **delegación cognitiva** consiste en transferir parte de una tarea intelectual a otra persona o a un artefacto. Bien usada, libera esfuerzo para lo importante: formular hipótesis, comparar diseños, revisar resultados. Mal usada, puede reducir la práctica, la comprensión o el control, sobre todo cuando se aceptan salidas sin examinarlas.

En la situación, ambos estudiantes delegaron. La diferencia está en **qué** delegaron. Ana delegó la generación de alternativas y conservó la definición del problema, la elección del modelo y la verificación. Luis delegó todo, incluida la comprensión.

Hay una distinción clave para evaluar: el **desempeño conjunto**, lo que la persona logra con la herramienta, no es lo mismo que el **aprendizaje individual**, lo que la persona puede hacer, explicar o transferir sin ella. Ambos son valiosos, pero se miden de formas diferentes.

### 2.4 Autonomía no es prescindir de herramientas

**Autonomía** no significa trabajar sin IA. Significa conservar la capacidad efectiva de **dirigir** el proceso, **cuestionar** lo que la herramienta produce y **modificarlo** cuando hace falta. Incluye saber decidir cuándo **no** delegar. Una persona autónoma puede usar intensamente la IA y, aun así, explicar por qué acepta, modifica o descarta cada sugerencia.

### 2.5 Preguntas para decidir qué delegar

Antes de delegar una parte de la tarea, conviene preguntarse:

- ¿Esta parte es justamente lo que quiero aprender?
- ¿Podré verificar el resultado?
- ¿Qué pasa si el resultado está mal y no lo noto?
- ¿Podría explicar o rehacer esta parte si la herramienta no estuviera disponible?

### 2.6 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Usar IA impide aprender. | Depende de qué se delega y de qué se conserva. |
| Si el producto funciona, aprendí. | El desempeño conjunto no garantiza aprendizaje individual. |
| Ser autónomo es no usar herramientas. | Es conservar la capacidad de dirigir, cuestionar y modificar el proceso. |
| La IA piensa como una persona. | Puede producir representaciones útiles, pero eso no implica que tenga experiencia o comprensión humanas. |
| Delegar es siempre más eficiente. | Delegar sin poder verificar puede costar más tiempo después. |

## 3. El modelo, paso a paso

### 3.1 La actividad como un sistema

Podemos representar una actividad de aprendizaje con IA como un estado con cuatro componentes:

$$S = (I, K, A, E)$$

| Símbolo | Significado | En la situación |
|---|---|---|
| $I$ | Intención humana: qué se quiere lograr y por qué | Estimar el consumo de agua de una vivienda |
| $K$ | Conocimiento disponible | Unidades, supuestos, aritmética, datos del recibo |
| $A$ | Artefactos producidos | El programa, las tablas, los diagramas |
| $E$ | Evidencia | Pruebas, comparación con el recibo |

Ese estado cambia mediante **operaciones humanas** ($H$) u **operaciones asistidas por IA** ($G$). Antes de aceptar un resultado, un **evaluador** ($V$) lo contrasta con criterios explícitos. El ciclo se ve así:

```mermaid
flowchart LR
    I[Intención humana] --> R[Representación del problema]
    R --> G[Construcción asistida por IA]
    G --> A[Artefacto]
    A --> V[Validación humana y evidencia]
    V -->|Revisar| R
    V -->|Aceptar| K[Conocimiento revisado]
```

Es un modelo analítico para organizar la reflexión, no una descripción de cómo funciona el cerebro.

### 3.2 La matriz de delegación

Una **matriz de delegación** registra, para cada operación, quién la realiza, qué evidencia la respalda y quién tiene el derecho de revisarla. Comparemos a los dos estudiantes:

| Operación | Responsable en el caso de Ana | Responsable en el caso de Luis | Evidencia en el caso de Ana |
|---|---|---|---|
| Definir el problema | Ana | IA | Pregunta escrita y unidades |
| Proponer modelos | Ana e IA | IA | Tres alternativas registradas |
| Elegir el modelo | Ana | IA | Justificación escrita |
| Calcular | Programa | Programa | Casos de prueba |
| Aceptar o revisar | Ana | Nadie | Comparación con el recibo |

La última fila es la más reveladora: en el caso de Luis, nadie verificó.

### 3.3 Ejemplo resuelto

El modelo más simple supone que cada persona consume la misma cantidad de agua por día:

$$\text{consumo diario} = \text{personas} \times \text{litros por persona}$$

Con 4 personas y un supuesto de 100 litros por persona al día, el modelo predice 400 litros diarios. Este modelo **no representa** fugas, riego ni lavado de ropa compartido. Dos formas de incorporar pérdidas son:

- **Pérdida fija:** sumar una cantidad constante, por ejemplo 50 litros diarios por una fuga. Resultado: 450 litros.
- **Pérdida proporcional:** aumentar el consumo un porcentaje, por ejemplo 10 %. Resultado: 440 litros.

Para 4 personas, ambos modelos dan valores parecidos. ¿Seguirá siendo así para 300 personas?

## 4. Experimentar con ejemplos reproducibles

El programa funciona con Python 3, sin bibliotecas adicionales. Los valores de consumo y pérdida son **supuestos ilustrativos**, no datos de referencia. Antes de ejecutar, **predice** los tres valores para 300 personas.

```python
# Modelo simplificado del consumo diario de agua (litros por día).
# Supuestos: consumo igual para todas las personas y pérdidas constantes.

def consumo_basico(personas, litros_por_persona):
    """Consumo sin pérdidas: personas × litros por persona."""
    assert personas >= 0 and litros_por_persona >= 0
    return personas * litros_por_persona

def con_perdida_fija(personas, litros_por_persona, perdida_litros):
    """Agrega una pérdida diaria fija, por ejemplo una fuga constante."""
    return consumo_basico(personas, litros_por_persona) + perdida_litros

def con_perdida_proporcional(personas, litros_por_persona, fraccion):
    """Agrega una pérdida proporcional al consumo, por ejemplo 0.10 = 10 %."""
    assert 0 <= fraccion < 1
    return consumo_basico(personas, litros_por_persona) * (1 + fraccion)

# Pruebas: comprueban casos cuyo resultado conocemos de antemano
assert consumo_basico(4, 100) == 400
assert consumo_basico(0, 100) == 0
assert con_perdida_fija(4, 100, 50) == 450
assert abs(con_perdida_proporcional(4, 100, 0.10) - 440) < 1e-9

print(f"{'Personas':>8} {'Básico':>8} {'Fija 50 L':>10} {'Prop. 10 %':>11}")
for personas in (1, 4, 300):
    print(f"{personas:>8} {consumo_basico(personas, 100):>8} "
          f"{con_perdida_fija(personas, 100, 50):>10} "
          f"{con_perdida_proporcional(personas, 100, 0.10):>11.0f}")
```

Resultado esperado:

```text
Personas   Básico  Fija 50 L  Prop. 10 %
       1      100        150         110
       4      400        450         440
     300    30000      30050       33000
```

Con 4 personas los dos modelos de pérdida casi coinciden; con 300 personas difieren en casi 3000 litros. Elegir un modelo es una decisión con consecuencias, y esa decisión es justamente la que Luis delegó sin saberlo.

Hay algo más que observar: el modelo supone 100 litros por persona al día. ¿Tiene sentido ese supuesto para estudiantes que pasan solo parte del día en la escuela? Las **pruebas** (`assert`) confirman que el programa calcula lo que dice calcular, pero no confirman que los supuestos sean adecuados. Esa verificación requiere comprender el problema.

## 5. Qué puedes cambiar y qué puedes investigar

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Delegación | Alternar qué hace la persona y qué hace la IA | Que la responsabilidad quede explícita | ¿Qué cambia en el aprendizaje según lo que se delega? |
| Representación | Texto, diagrama, ecuación o código | Que el significado sea coherente entre representaciones | ¿Qué representación produjo una comprensión nueva? |
| Retroalimentación | Inmediata o diferida | Criterios comunes para comparar | ¿Revisar después ayuda más que recibir ayuda inmediata? |
| Evidencia | Datos, pruebas, explicaciones orales | Procedencia registrada | ¿Qué evidencia distingue desempeño de aprendizaje? |
| Momento de evaluación | Inmediata o semanas después | Tareas comparables | ¿Lo aprendido se mantiene y se transfiere? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Reformular el problema | Antes de pedir una solución, escribe con tus palabras qué problema estás resolviendo y para qué. |
| Cambiar de representación | Pide a la IA el mismo problema como ecuación, diagrama y código; observa qué entiendes con cada una. |
| Explorar casos extremos | ¿Qué pasa con 0 personas, con 1, con 300? Los extremos revelan supuestos ocultos. |
| Trabajar hacia atrás | Si quisieras demostrar que aprendiste, ¿qué podrías hacer sin la IA? Diseña tu proceso para llegar ahí. |
| Comparar alternativas | Compara dos modelos de pérdida y explica qué ganas y qué pierdes con cada uno. |
| Formular conjeturas | Predice el resultado antes de pedirlo o ejecutarlo; comparar tu predicción con el resultado es una fuente de aprendizaje. |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: el cuaderno de investigación

- **Situación:** al trabajar con IA es fácil perder la pista de qué ideas fueron propias y cuáles sugeridas.
- **Intención:** construir un cuaderno o plantilla que registre hipótesis, aportes humanos, aportes de la IA, decisiones y revisiones a lo largo de un proyecto.
- **Conceptos que usarás:** delegación, representación, evidencia.
- **Producto posible:** una plantilla en Markdown, una hoja de cálculo o una pequeña aplicación.
- **Condiciones:** probarlo en un problema real, aunque sea pequeño.
- **Preguntas que pueden surgir:** ¿qué transformación aportó comprensión nueva? ¿Cuánto registro es útil sin volverse una carga?

### Reto B · Intermedio: el mapa de delegación de un proyecto

- **Situación:** en un proyecto técnico, algunas decisiones deberían permanecer bajo control humano.
- **Intención:** crear una matriz de delegación para un proyecto propio e identificar qué decisiones no conviene delegar.
- **Conceptos que usarás:** matriz de delegación, autonomía, derecho de revisión.
- **Producto posible:** un mapa visual o una tabla justificada.
- **Condiciones:** justificar cada decisión de delegar o conservar.
- **Preguntas que pueden surgir:** ¿qué se pierde si se elimina la posibilidad de revisión? ¿Quién responde si algo sale mal?

### Reto C · Avanzado: ¿desempeño o aprendizaje?

- **Situación:** queremos saber si una forma de usar IA favorece el aprendizaje, no solo el producto.
- **Intención:** diseñar un experimento que compare resolución individual, resolución asistida por IA y revisión de una solución ajena, evaluando la transferencia a una tarea nueva.
- **Conceptos que usarás:** desempeño conjunto, aprendizaje individual, transferencia.
- **Producto posible:** un protocolo de investigación, materiales de prueba y una rúbrica común.
- **Condiciones:** si participan personas, obtener consentimiento; registrar experiencia previa; no extraer conclusiones causales sin un diseño adecuado.
- **Preguntas que pueden surgir:** ¿se transfiere lo aprendido a una tarea nueva? ¿Cuánto tiempo debe pasar para medirlo?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto B con mi proyecto. No completes la matriz por mí: ayúdame a identificar lo que sé, lo que no sé y mis supuestos, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Esta unidad trata precisamente de cómo trabajas con la IA. Mientras lo haces, observa tu propio proceso:

- ¿Qué parte de esta tarea es la que quiero aprender? ¿La estoy delegando?
- ¿Podría explicar esta sugerencia de la IA con mis palabras?
- ¿Qué verifiqué y qué acepté sin verificar?
- Si mañana no tuviera acceso a la IA, ¿qué podría hacer por mi cuenta?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Evaluaste no solo el tiempo y la calidad del producto, sino también la explicación independiente, la detección de errores y la transferencia a un problema nuevo.
- [ ] Registraste la experiencia previa de las personas y las diferencias entre tareas.
- [ ] Distinguiste el desempeño conjunto del aprendizaje individual.
- [ ] Las pruebas de tus modelos verifican el cálculo y, por separado, revisaste la pertinencia de los supuestos.
- [ ] No concluiste efectos duraderos a partir de una comparación breve.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Cambió tu respuesta sobre si el problema de Luis fue usar IA?
- ¿Qué pude hacer con la IA que antes no podía?
- ¿Qué puedo explicar sin ella?
- ¿Qué decisiones transferí y cuáles conservé? ¿Volvería a decidir igual?
- ¿Qué evidencia justifica que acepté un resultado?
- La pregunta “¿qué parte de esta tarea es la que quiero aprender?” también sirve al trabajar en equipo o al usar cualquier herramienta. ¿Dónde más la aplicarías?

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación de Ana y Luis; pedir conjeturas individuales. |
| 10 min | Construir en grupo la matriz de delegación de ambos estudiantes. |
| 10 min | Calcular a mano los modelos para 4 y 300 personas antes de ejecutar el código. |
| 20 min | Cada grupo adapta el modelo a la escuela y discute si el supuesto de 100 litros es razonable; pueden usar IA, pero deben registrar qué delegaron. |
| 10 min | Comparar adaptaciones y matrices de delegación entre grupos. |
| 5 min | Reflexión individual: ¿qué puedo explicar sin la IA? |

**Evidencias del proceso:** matriz de delegación propia, predicciones antes de ejecutar, justificación de supuestos y reflexión final. Una buena forma de evaluar el aprendizaje individual es pedir, días después, una explicación oral o una adaptación del modelo a una situación nueva. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Tokens, contexto y generación de respuestas](../05.%20%20Agentes%20y%20sistemas%20inteligentes/tokens-contexto-generacion.md): qué hace realmente la herramienta a la que delegamos.
- [Generación, búsqueda y razonamiento](../05.%20%20Agentes%20y%20sistemas%20inteligentes/generacion-busqueda-razonamiento.md): qué partes del razonamiento conviene conservar bajo control humano.
- [Alucinaciones, verificación y evaluación de respuestas](alucinaciones-verificacion-evaluacion.md): cómo verificar lo que se delega.
- [Apropiación comunitaria, autonomía y construcción colectiva de conocimiento](apropiacion-comunitaria-conocimiento.md): la autonomía a escala de una comunidad.

## Referencias

- Clark, A. y Chalmers, D. (1998). [The Extended Mind](https://doi.org/10.1093/analys/58.1.7). *Analysis*, 58(1).
- Hutchins, E. (1995). [Cognition in the Wild](https://mitpress.mit.edu/9780262581462/cognition-in-the-wild/). MIT Press.

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
