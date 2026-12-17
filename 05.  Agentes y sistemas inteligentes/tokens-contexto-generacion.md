# Tokens, contexto y generación de respuestas

> **En esta unidad** vas a descubrir cómo un modelo de lenguaje construye una respuesta pieza por pieza, por qué la misma pregunta puede producir respuestas diferentes y qué significa que un modelo tenga una “ventana de contexto”.

| | |
|---|---|
| **Capítulo** | 05. Agentes y sistemas inteligentes |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Uso cotidiano de asistentes de IA; nociones básicas de probabilidad (porcentajes). Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Explicar qué es un token, calcular cómo la temperatura cambia las probabilidades de selección, estimar si un texto cabe en una ventana de contexto y diseñar un experimento para observar estos fenómenos. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Una estudiante prepara un trabajo con un asistente de IA y observa tres cosas que no logra explicarse:

1. Hace **la misma pregunta dos veces** y obtiene respuestas con palabras, orden y ejemplos diferentes.
2. Pega un **documento muy largo** y pide un resumen. El resumen parece ignorar información que aparecía al principio.
3. Una compañera le comenta que escribir en español “**cuesta más tokens**” que escribir en inglés y que por eso algunas respuestas se cortan antes.

Antes de seguir, intenta responder por tu cuenta:

- ¿Qué crees que ocurre en cada caso? Escribe una conjetura para cada uno, aunque sea provisional.
- ¿Qué cosas das por ciertas sin haberlas comprobado? Por ejemplo, ¿un “token” es lo mismo que una palabra?
- ¿Qué pequeña prueba podrías hacer hoy, con los recursos que tienes, para saber si tu conjetura es razonable?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 El texto se convierte en tokens

Un modelo de lenguaje no lee letras ni palabras como lo hacemos nosotros. Primero, un programa llamado **tokenizador** divide el texto en piezas llamadas **tokens**. Cada token pertenece a un **vocabulario** fijo, que puede tener decenas de miles de elementos, y se identifica con un número.

Un token puede ser una palabra completa (`casa`), una parte de una palabra (`des` + `cubr` + `imiento`), un signo de puntuación o incluso un fragmento de bytes. Las palabras frecuentes en los datos con los que se construyó el vocabulario suelen quedar como un solo token. Las palabras raras, largas o de idiomas menos representados tienden a dividirse en más piezas. Por eso la afirmación de la compañera puede ser cierta para algunos tokenizadores y no para otros: **depende del vocabulario y del algoritmo**, no del idioma en sí.

Después, cada número de token se transforma en un **vector**, una lista de números que el modelo aprendió durante su entrenamiento. Ese vector no es una definición del significado; es una representación útil para hacer cálculos.

### 2.2 La respuesta se genera un token a la vez

Los modelos de lenguaje más usados son **autorregresivos**: producen la respuesta un token a la vez. En cada paso, el modelo mira todo lo que hay antes (tu pregunta y lo que ya escribió) y calcula, para cada token del vocabulario, qué tan adecuado sería como siguiente pieza. Luego se **elige** un token, se agrega al texto y el proceso se repite. Termina cuando aparece un token especial de parada o se alcanza un límite de longitud.

Una analogía útil es el autocompletado del teléfono, pero con dos diferencias importantes: el modelo considera un texto mucho más largo y la elección del siguiente token puede incluir **azar controlado**. Esa elección es la clave del primer fenómeno de la situación.

### 2.3 Elegir no es lo mismo que calcular

El modelo calcula una puntuación para cada token candidato. Esas puntuaciones se llaman **logits**. Luego se convierten en probabilidades. Con esas probabilidades hay dos formas básicas de elegir:

- **Selección voraz:** se toma siempre el token más probable. La respuesta es más estable, pero puede volverse repetitiva.
- **Muestreo:** se sortea el token según sus probabilidades. Un token con probabilidad 0.6 saldrá aproximadamente 6 de cada 10 veces. Así aparecen respuestas diferentes ante la misma pregunta.

La **temperatura** es un parámetro que ajusta qué tan concentradas están esas probabilidades. Con temperatura baja, el token favorito se vuelve todavía más probable. Con temperatura alta, las probabilidades se parecen más entre sí y aumenta la diversidad. La temperatura **no** controla si la respuesta es verdadera; solo controla cuánto varía la elección.

### 2.4 El contexto es la mesa de trabajo, no la memoria

El **contexto** es todo el texto que el modelo tiene disponible al generar una respuesta: instrucciones, conversación previa, documentos adjuntos y resultados de herramientas. La **ventana de contexto** es el tamaño máximo de esa mesa de trabajo, medido en tokens, y en muchos sistemas incluye también los tokens de la respuesta.

Conviene distinguir dos tipos de conocimiento:

- Lo que el modelo aprendió durante el entrenamiento queda guardado en sus **parámetros**. No cambia mientras conversas.
- Lo que tú entregas en la conversación está en el **contexto**. Influye en la respuesta, pero normalmente **no modifica los parámetros**. Si abres una conversación nueva, ese documento ya no está.

Que un documento quepa en la ventana tampoco garantiza que el modelo use bien toda su información. Esto ayuda a pensar el segundo fenómeno de la situación.

### 2.5 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Un token es una palabra. | Un token puede ser una palabra, una parte de ella, un signo o bytes. Depende del tokenizador. |
| Si le doy un documento, el modelo lo “aprende”. | El documento está en el contexto de esa conversación; los parámetros normalmente no cambian. |
| La ventana de contexto es la memoria del modelo. | Es el espacio disponible en una llamada. Lo que queda fuera no se considera. |
| Temperatura baja significa respuesta correcta. | Temperatura baja significa respuesta más predecible, que puede ser igualmente incorrecta. |
| El mecanismo de atención es atención consciente. | Es una operación matemática que relaciona posiciones del texto entre sí. |
| Si cabe en la ventana, el modelo lo usará todo. | Caber no garantiza un buen uso de toda la información. |

## 3. El modelo, paso a paso

Esta sección expresa con símbolos lo que ya explicamos con palabras. Los símbolos permiten hacer cálculos y construir simulaciones.

### 3.1 Símbolos que usaremos

| Símbolo | Significado |
|---|---|
| $V$ | Vocabulario: el conjunto de todos los tokens posibles. |
| $x$ | Secuencia de tokens de entrada (el contexto). |
| $y_1, y_2, \ldots, y_m$ | Tokens de la respuesta, en orden. |
| $y_{<i}$ | Todos los tokens de la respuesta generados antes de la posición $i$. |
| $z_j$ | Logit (puntuación) del token candidato $j$. |
| $\tau$ | Temperatura. Debe ser mayor que cero. |
| $C$ | Tamaño de la ventana de contexto en tokens. |

### 3.2 La generación como una cadena de probabilidades

La probabilidad de una respuesta completa es el producto de las probabilidades de cada token, dado todo lo anterior:

$$P(y \mid x) = \prod_{i=1}^{m} P(y_i \mid x, y_{<i})$$

Léelo así: “la probabilidad de la respuesta es la probabilidad del primer token, por la del segundo sabiendo el primero, por la del tercero sabiendo los dos anteriores, y así sucesivamente”.

### 3.3 De logits a probabilidades con temperatura

$$p_j = \frac{e^{z_j/\tau}}{\sum_{k \in V} e^{z_k/\tau}}$$

Cada logit se divide entre la temperatura, se aplica la función exponencial y se divide entre la suma de todos los valores para que las probabilidades sumen 1.

**Ejemplo resuelto.** Supongamos solo tres tokens candidatos con logits `agua = 2`, `luz = 1` y `suelo = 0`.

| Temperatura | agua | luz | suelo |
|---|---|---|---|
| $\tau = 0.5$ | 0.867 | 0.117 | 0.016 |
| $\tau = 1$ | 0.665 | 0.245 | 0.090 |
| $\tau = 2$ | 0.506 | 0.307 | 0.186 |

Para $\tau = 1$: $e^2 \approx 7.39$, $e^1 \approx 2.72$ y $e^0 = 1$. La suma es 11.11. Entonces $p(\text{agua}) = 7.39 / 11.11 \approx 0.665$. Verifica tú una de las otras filas. Observa el patrón: al bajar la temperatura, el favorito concentra casi toda la probabilidad; al subirla, la distribución se aplana.

### 3.4 El presupuesto de contexto

En un modelo simplificado donde entrada y salida comparten la ventana:

$$|x| + m \le C$$

Si la ventana es de 8000 tokens y tu documento con instrucciones ocupa 6500, quedan como máximo 1500 tokens para la respuesta. Los sistemas reales pueden tener reglas distintas, por ejemplo límites separados para la salida, así que esta fórmula es un **modelo simplificado**, no una especificación universal.

## 4. Experimentar con ejemplos reproducibles

Los siguientes programas funcionan con Python 3, sin bibliotecas adicionales. **No son modelos entrenados**: usan datos inventados para que puedas observar los mecanismos con claridad.

### 4.1 Un tokenizador de juguete

Antes de ejecutar, **predice**: ¿en cuántos tokens quedará dividida la palabra `descubrimiento`? ¿Y `ornitorrinco`?

```python
# Tokenizador de juguete: toma siempre la pieza más larga del vocabulario
# que coincida con el inicio del texto restante. Si no hay coincidencia,
# toma una sola letra. Los tokenizadores reales usan algoritmos más
# elaborados (por ejemplo BPE), pero la idea de dividir en piezas es la misma.

VOCAB = {"des", "cubr", "imiento", "casa", "agua", "orn", "it", "o"}

def tokenizar(palabra):
    tokens = []
    i = 0
    while i < len(palabra):
        for largo in range(len(palabra) - i, 0, -1):   # de la pieza más larga a la más corta
            pieza = palabra[i:i + largo]
            if pieza in VOCAB or largo == 1:
                tokens.append(pieza)
                i += largo
                break
    return tokens

for palabra in ["casa", "descubrimiento", "ornitorrinco"]:
    t = tokenizar(palabra)
    print(f"{palabra:15} -> {len(t):2} tokens: {t}")
```

Resultado esperado:

```text
casa            ->  1 tokens: ['casa']
descubrimiento  ->  3 tokens: ['des', 'cubr', 'imiento']
ornitorrinco    ->  9 tokens: ['orn', 'it', 'o', 'r', 'r', 'i', 'n', 'c', 'o']
```

Una palabra que el vocabulario “conoce” ocupa un token; una que no conoce se fragmenta en muchas piezas. Ahora **modifica** el vocabulario agregando `"rrinco"` y vuelve a predecir antes de ejecutar.

### 4.2 Muestreo con temperatura

Antes de ejecutar, **predice**: con temperatura 0.2, ¿cuántas veces de cada 1000 saldrá `agua`? ¿Y con temperatura 3?

```python
import math
import random

TOKENS = ["agua", "luz", "suelo"]
LOGITS = [2.0, 1.0, 0.0]   # puntuaciones inventadas, no provienen de un modelo real

def probabilidades(logits, tau):
    """Convierte logits en probabilidades aplicando temperatura."""
    assert tau > 0, "La temperatura debe ser positiva"
    m = max(logits)                        # restar el máximo evita desbordamientos numéricos
    pesos = [math.exp((z - m) / tau) for z in logits]
    total = sum(pesos)
    return [w / total for w in pesos]

def contar_muestras(tau, semilla=7, n=1000):
    """Sortea n tokens y cuenta cuántas veces sale cada uno."""
    rng = random.Random(semilla)           # la semilla hace reproducible el sorteo
    elegidos = rng.choices(TOKENS, weights=probabilidades(LOGITS, tau), k=n)
    return {t: elegidos.count(t) for t in TOKENS}

for tau in (0.2, 1.0, 3.0):
    p = [round(x, 3) for x in probabilidades(LOGITS, tau)]
    print(f"tau={tau}: probabilidades={p} conteos={contar_muestras(tau)}")
```

Con la semilla 7, el resultado es:

```text
tau=0.2: probabilidades=[0.993, 0.007, 0.0] conteos={'agua': 996, 'luz': 4, 'suelo': 0}
tau=1.0: probabilidades=[0.665, 0.245, 0.09] conteos={'agua': 685, 'luz': 218, 'suelo': 97}
tau=3.0: probabilidades=[0.448, 0.321, 0.23] conteos={'agua': 484, 'luz': 289, 'suelo': 227}
```

Con temperatura 0.2, `agua` aparece casi siempre; con 3.0, los conteos son más parejos. Con otra semilla los números cambian un poco. Compara los conteos con las probabilidades: ¿se parecen? ¿Qué pasa si usas solo 10 muestras en lugar de 1000?

### 4.3 Un experimento con un modelo real

Con cualquier asistente de IA puedes diseñar este experimento sobre el contexto. Inventa un dato que el modelo no puede conocer, por ejemplo: “En el laboratorio, el código `K-27` significa *revisar la batería*”.

1. En una conversación nueva, pregunta: “¿Qué significa `K-27` en el laboratorio?” y registra la respuesta.
2. En otra conversación, entrega primero la definición y luego haz la misma pregunta.
3. Abre una tercera conversación y vuelve a preguntar sin dar la definición.

¿Qué esperas que ocurra en el paso 3? ¿Qué te dice eso sobre la diferencia entre contexto y parámetros? Ten cuidado con una trampa: que el modelo acierte por coincidencia no demuestra que haya aprendido algo de forma permanente.

Para observar tokenización y temperatura con un modelo pequeño real, puedes usar el [Laboratorio de modelos de lenguaje](https://universidad-cenfotec.github.io/Libro-de-la-IA/smallLM/) del libro, que ejecuta un modelo en el navegador.

## 5. Qué puedes cambiar y qué puedes investigar

Cada fila es una dimensión que puedes modificar para construir algo nuevo o formular una pregunta de investigación.

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Tokenizador | Comparar idiomas, vocabularios o algoritmos | Registrar qué tokenizador usaste | ¿Qué tipos de texto se fragmentan más? |
| Temperatura | Variar su valor | Debe ser positiva en la fórmula | ¿Dónde pasa de “estable” a “errático”? |
| Estrategia de selección | Voraz, muestreo, otras variantes | Usar las mismas probabilidades de partida | ¿Qué estrategia conviene para cada tipo de tarea? |
| Contexto | Orden, cantidad y calidad de la evidencia | La ventana y la privacidad de los datos | ¿Importa dónde coloco la información relevante? |
| Presupuesto de salida | Límite de tokens de la respuesta | El límite del sistema | ¿Cuándo una respuesta queda incompleta? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Simplificar | Empieza con tres tokens y logits inventados antes de pensar en un vocabulario de miles. |
| Explorar casos extremos | ¿Qué pasa con temperatura muy cercana a cero? ¿Y muy grande? ¿Y con un contexto vacío? |
| Cambiar de representación | Dibuja las probabilidades como barras para distintas temperaturas; el patrón se ve mejor que en una tabla. |
| Experimentar | Diseña una prueba pequeña en la que cambies **una sola cosa** a la vez: la temperatura, el orden o la longitud. |
| Razonar por analogía | Compara la ventana de contexto con una mesa de trabajo o con la memoria de trabajo humana, y busca dónde falla la analogía. |
| Buscar contraejemplos | Encuentra un texto en español que use menos tokens que su traducción al inglés. ¿Qué te dice eso? |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: el costo de escribir

- **Situación:** se dice que algunos textos “cuestan” más tokens que otros.
- **Intención:** construir un explorador que compare cuántos tokens ocupan textos tuyos en varios idiomas o estilos.
- **Conceptos que usarás:** token, vocabulario, presupuesto de contexto.
- **Producto posible:** una tabla, una visualización o una pequeña página web.
- **Condiciones:** registrar qué tokenizador usaste; no asumir que una palabra equivale a un token.
- **Preguntas que pueden surgir:** ¿qué textos son más costosos de representar? ¿Depende del idioma o del tema?

### Reto B · Intermedio: el laboratorio de la temperatura

- **Situación:** queremos entender cuándo conviene una respuesta estable y cuándo una diversa.
- **Intención:** diseñar un simulador de generación con distribuciones configurables y varias estrategias de selección.
- **Conceptos que usarás:** logits, temperatura, muestreo, selección voraz.
- **Producto posible:** una simulación interactiva o un cuaderno de experimentos.
- **Condiciones:** el simulador debe dejar claro que usa logits ficticios y no un modelo entrenado.
- **Preguntas que pueden surgir:** ¿cuándo sacrificar diversidad por estabilidad? ¿Cómo mediría la “diversidad”?

### Reto C · Avanzado: ¿dónde pongo la evidencia?

- **Situación:** al resumir documentos largos, cierta información parece perderse.
- **Intención:** investigar si la respuesta de un modelo cambia según la posición de la información relevante dentro de un documento.
- **Conceptos que usarás:** contexto, ventana, condiciones de un experimento.
- **Producto posible:** un informe de experimento con datos, gráficas y conclusiones provisionales.
- **Condiciones:** usar documentos sintéticos o sin datos personales; mantener constantes la pregunta, el modelo y su configuración; registrar todo.
- **Preguntas que pueden surgir:** ¿el efecto es igual con documentos cortos y largos? ¿Cuántas repeticiones necesito para confiar en el resultado?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto B. No me des la solución completa: ayúdame a identificar lo que sé, lo que no sé y mis supuestos, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Durante el trabajo, estas preguntas te ayudan a mantener el control del proceso:

- ¿Lo que me propone la IA usa logits reales o inventados? ¿Lo dice explícitamente?
- ¿Puedo verificar este cálculo a mano con tres tokens?
- ¿Qué resultado me haría cambiar de opinión sobre mi conjetura?
- ¿Estoy aceptando una sugerencia porque la entiendo o porque suena convincente?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Las probabilidades calculadas suman 1 (con un margen pequeño por redondeo).
- [ ] Los conteos de las muestras suman el número de muestras pedido.
- [ ] La misma semilla reproduce exactamente los mismos resultados.
- [ ] Con varias semillas, los resultados cambian un poco pero mantienen el patrón esperado.
- [ ] Probaste casos límite: temperatura muy baja, contexto vacío, evidencia contradictoria y presupuesto insuficiente.
- [ ] Si usaste un modelo real, registraste su versión, configuración y entradas exactas.
- [ ] Distinguiste el modelo simplificado que construiste del funcionamiento completo de un modelo real.
- [ ] No interpretaste una respuesta fluida como prueba de comprensión.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Cuáles se sostuvieron, cuáles cambiaste y qué evidencia te hizo cambiarlas?
- ¿Qué información estaba en los parámetros del modelo y cuál aportaste tú en el contexto?
- ¿Qué decisiones delegaste a la IA y cuáles conservaste?
- ¿Cómo distinguirías una respuesta diversa de una respuesta con un error factual?
- ¿Qué heurística te resultó más útil? ¿En qué otro problema podrías usarla? Por ejemplo, la estrategia de “cambiar una sola variable a la vez” sirve igual para depurar un programa o para un experimento de laboratorio.

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación y pedir conjeturas individuales por escrito. |
| 10 min | En parejas, explorar con un asistente real: repetir una pregunta y comparar respuestas. |
| 10 min | Calcular a mano una fila de la tabla de temperatura y discutir qué representa. |
| 20 min | Ejecutar y modificar el programa de muestreo; registrar predicciones y resultados. |
| 10 min | Comparar resultados entre grupos y discutir límites del modelo simplificado. |
| 5 min | Reflexión individual: ¿qué conjetura cambió y por qué? |

**Evidencias del proceso:** conjeturas iniciales, predicciones antes de ejecutar, registro de resultados (incluidos los inesperados) y la reflexión final. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Modelos multimodales](modelos-multimodales.md): cómo se representan imágenes y audio para que un modelo los relacione con texto.
- [Generación, búsqueda y razonamiento](generacion-busqueda-razonamiento.md): qué cambia cuando el contexto incluye documentos recuperados.
- [Alucinaciones, verificación y evaluación de respuestas](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/alucinaciones-verificacion-evaluacion.md): por qué una generación fluida no garantiza que sea verdadera.
- [La IA como herramienta cognitiva](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/ia-herramienta-cognitiva.md): qué decisiones conviene delegar y cuáles conservar.

## Referencias

- Vaswani, A. et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762).
- Sennrich, R., Haddow, B. y Birch, A. (2016). [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909).

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
