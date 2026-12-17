# Modelos multimodales

> **En esta unidad** vas a descubrir cómo un sistema de IA puede relacionar texto, imágenes, audio u otras señales, por qué una descripción de una imagen puede sonar convincente y estar equivocada, y qué se pierde cuando una señal se convierte en números.

| | |
|---|---|
| **Capítulo** | 05. Agentes y sistemas inteligentes |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Uso cotidiano de asistentes de IA. Idea básica de vector como lista de números. Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Distinguir modalidades de entrada, de salida y tareas; calcular la similitud entre dos representaciones; explicar la diferencia entre recuperar y describir; y diseñar pruebas que revelen los límites de un sistema multimodal. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Un estudiante arma un circuito en una protoboard y algo no funciona. Le toma una fotografía y la envía a un asistente de IA con la pregunta: “¿Qué está mal en mi circuito?”.

1. El asistente responde con seguridad que **el LED rojo** está conectado al revés. Pero el LED es **amarillo**, y el asistente **no menciona** un cable que está claramente suelto.
2. Luego el estudiante usa un buscador de imágenes de su laboratorio. Cuando escribe “circuito con LED”, encuentra la foto correcta. Cuando escribe “LED **a la izquierda** de la resistencia”, el buscador devuelve también fotos donde la resistencia está a la izquierda del LED.
3. Por último, conecta un sensor de corriente al circuito. El sensor indica **cero corriente**, mientras el asistente, mirando la foto, afirma que “el LED parece encendido”.

Antes de seguir, intenta responder por tu cuenta:

- ¿Por qué un sistema que “ve” la imagen podría equivocarse en el color y omitir el cable suelto?
- ¿Por qué el buscador confundiría “a la izquierda” con “a la derecha”? ¿Qué información podría estar perdiendo?
- Si la foto y el sensor se contradicen, ¿a cuál le creerías? ¿Por qué?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 ¿Qué es una modalidad?

Una **modalidad** es una forma de representar información: texto, imagen, audio, video, lecturas de sensores o series temporales. Un sistema es **multimodal** cuando procesa o relaciona más de una modalidad.

Conviene separar tres preguntas, porque un mismo sistema puede responder de forma diferente a cada una:

- **¿Qué recibe?** (modalidades de entrada). Por ejemplo, texto e imágenes.
- **¿Qué produce?** (modalidades de salida). Por ejemplo, solo texto.
- **¿Qué tareas puede hacer?** Por ejemplo, describir, clasificar, buscar o generar.

Un asistente que acepta fotografías y responde con texto **no** necesariamente puede generar imágenes. Suponer capacidades que el sistema no tiene es un error frecuente.

### 2.2 Cada modalidad tiene su propia estructura

Una imagen organiza la información en el **espacio**: qué está junto a qué, arriba, abajo, a la izquierda. El audio la organiza en el **tiempo**: qué sonido viene antes y después. El texto es una **secuencia de símbolos**. Un sensor produce **mediciones** con unidades y ruido.

Para que un sistema pueda relacionar estas señales, un componente llamado **codificador** transforma cada una en un **vector**: una lista de números. Hay un codificador para imágenes, otro para texto, otro para audio. La transformación siempre **conserva algo y pierde algo**. Si el codificador de texto resume una frase como “qué conceptos aparecen” sin registrar su orden, “LED a la izquierda de la resistencia” y “resistencia a la izquierda del LED” quedan casi iguales. Esa es una explicación posible para el fenómeno 2 de la situación.

### 2.3 Un espacio compartido para comparar

Si los codificadores de imagen y de texto se entrenan juntos con muchos pares de imágenes y descripciones, pueden aprender a colocar en **lugares cercanos** los vectores de una imagen y de su descripción correcta, y en lugares lejanos los de descripciones que no corresponden. Esto se llama aprendizaje **contrastivo**. Con ese espacio compartido se puede **recuperar**: dada una frase, encontrar las imágenes más cercanas, o al revés.

Un modelo **generativo** multimodal hace algo distinto: produce texto nuevo, como una descripción o una respuesta, **condicionado** por una imagen. Recuperar y describir son capacidades diferentes. Un sistema puede ser bueno para encontrar la foto correcta y malo para describirla con precisión, o al revés.

### 2.4 Combinar señales: fusión temprana y tardía

Cuando un sistema usa varias modalidades para decidir algo, puede combinarlas de dos maneras básicas:

- **Fusión temprana:** se combinan las representaciones antes de tomar la decisión. El sistema “mira” todo junto.
- **Fusión tardía:** cada modalidad produce su propia predicción y después se combinan las predicciones.

En ambos casos hace falta una **política** para dos situaciones inevitables: cuando una señal **falta** y cuando dos señales **se contradicen**, como la foto y el sensor del fenómeno 3.

### 2.5 El alineamiento entre modalidades es imperfecto

Una descripción plausible puede **omitir** objetos o **inventar** atributos. Una imagen no establece por sí sola causas, identidades ni intenciones: una foto muestra un LED, no demuestra que esté pasando corriente. El desempeño depende de la resolución, la iluminación, el ruido y de qué tan parecidos son tus datos a los datos con los que se entrenó el sistema.

### 2.6 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Si acepta imágenes, también puede crearlas. | Entrada, salida y tareas son capacidades separadas. |
| Si encuentra la imagen correcta, la entiende. | Recuperar por similitud no es lo mismo que describir con precisión. |
| Una similitud alta es una probabilidad de que sea verdad. | La similitud mide cercanía entre vectores, no veracidad. |
| Más modalidades siempre mejoran el resultado. | Una señal ruidosa o contradictoria puede empeorarlo si no hay una política para manejarla. |
| La descripción de una imagen es una observación neutral. | Es una generación que puede omitir, inventar o interpretar. |

## 3. El modelo, paso a paso

### 3.1 Símbolos que usaremos

| Símbolo | Significado |
|---|---|
| $a$, $b$ | Una entrada de la modalidad A (por ejemplo, una imagen) y una de la modalidad B (por ejemplo, un texto). |
| $f_A$, $f_B$ | Codificadores que transforman cada entrada en un vector. |
| $\mathbf{u} = f_A(a)$, $\mathbf{v} = f_B(b)$ | Los vectores resultantes. Deben tener la misma dimensión para compararse. |
| $\mathbf{u}\cdot\mathbf{v}$ | Producto punto: suma de los productos componente a componente. |
| $\lVert\mathbf{u}\rVert$ | Norma (longitud) del vector. |

### 3.2 Similitud coseno

$$s(a,b) = \frac{\mathbf{u}\cdot\mathbf{v}}{\lVert\mathbf{u}\rVert\,\lVert\mathbf{v}\rVert}$$

La similitud coseno mide el **ángulo** entre dos vectores, sin importar su longitud. Vale 1 si apuntan en la misma dirección, 0 si son perpendiculares y −1 si apuntan en direcciones opuestas. Solo está definida si ningún vector es nulo.

**Ejemplo resuelto.** Imagina un espacio de solo dos dimensiones inventadas: “qué tan rojo” y “qué tan circular”. Una imagen de un botón rojo y redondo se representa como $\mathbf{u} = (1, 1)$.

| Descripción | Vector | Cálculo | Similitud |
|---|---|---|---|
| “rojo y circular” | $(1, 1)$ | $\frac{1+1}{\sqrt2\cdot\sqrt2}$ | 1.00 |
| “rojo” | $(1, 0)$ | $\frac{1+0}{\sqrt2\cdot 1}$ | 0.71 |
| “circular” | $(0, 1)$ | $\frac{0+1}{\sqrt2\cdot 1}$ | 0.71 |
| “ni rojo ni circular” | $(-1, -1)$ | $\frac{-1-1}{\sqrt2\cdot\sqrt2}$ | −1.00 |

Observa que “rojo” y “circular” empatan: en esta representación son igualmente parecidos a la imagen. ¿Te parece razonable?

### 3.3 Recuperar y generar

- **Recuperar** es elegir, entre candidatos, los que tienen mayor similitud con la consulta.
- **Generar** es producir una salida nueva condicionada por las entradas, lo que se escribe como $P(y \mid a, b)$: la probabilidad de la salida $y$ dadas las entradas $a$ y $b$.

La similitud no es una probabilidad de verdad, y una salida generada probable no es necesariamente correcta.

## 4. Experimentar con ejemplos reproducibles

Los programas funcionan con Python 3, sin bibliotecas adicionales. Los vectores son **inventados** para que puedas ver el mecanismo; no son representaciones aprendidas por un modelo real.

### 4.1 Ordenar descripciones por similitud

Antes de ejecutar, **predice** el orden en que quedarán las descripciones.

```python
from math import sqrt

def coseno(a, b):
    """Similitud coseno entre dos vectores de igual dimensión y no nulos."""
    assert len(a) == len(b), "Los vectores deben tener la misma dimensión"
    na = sqrt(sum(x * x for x in a))
    nb = sqrt(sum(x * x for x in b))
    assert na > 0 and nb > 0, "Ningún vector puede ser nulo"
    return sum(x * y for x, y in zip(a, b)) / (na * nb)

# Dimensiones inventadas: [qué tan rojo, qué tan circular]
imagen = [1, 1]
descripciones = {
    "rojo y circular": [1, 1],
    "rojo": [1, 0],
    "ni rojo ni circular": [-1, -1],
}

ranking = sorted(descripciones, key=lambda d: coseno(imagen, descripciones[d]), reverse=True)
for d in ranking:
    print(f"{coseno(imagen, descripciones[d]):6.2f}  {d}")
```

Resultado esperado:

```text
  1.00  rojo y circular
  0.71  rojo
 -1.00  ni rojo ni circular
```

### 4.2 Lo que una representación no puede distinguir

Este programa representa cada frase como la **suma** de los vectores de sus conceptos, sin registrar el orden. Antes de ejecutar, **predice**: ¿qué frase quedará más cerca de la imagen?

```python
from math import sqrt

def coseno(a, b):
    na, nb = sqrt(sum(x * x for x in a)), sqrt(sum(x * x for x in b))
    return sum(x * y for x, y in zip(a, b)) / (na * nb)

# Dimensiones inventadas: [led, resistencia, izquierda, derecha]
CONCEPTOS = {
    "led": [1, 0, 0, 0],
    "resistencia": [0, 1, 0, 0],
    "izquierda": [0, 0, 1, 0],
    "derecha": [0, 0, 0, 1],
}

def codificar(conceptos):
    """Suma los vectores de los conceptos: pierde el orden y las relaciones."""
    return [sum(CONCEPTOS[c][i] for c in conceptos) for i in range(4)]

# La imagen muestra el LED a la izquierda de la resistencia
imagen = codificar(["led", "izquierda", "resistencia"])

frases = {
    "LED a la izquierda de la resistencia": ["led", "izquierda", "resistencia"],
    "resistencia a la izquierda del LED": ["resistencia", "izquierda", "led"],
    "LED a la derecha de la resistencia": ["led", "derecha", "resistencia"],
}
for frase, conceptos in frases.items():
    print(f"{coseno(imagen, codificar(conceptos)):.2f}  {frase}")
```

Resultado esperado:

```text
1.00  LED a la izquierda de la resistencia
1.00  resistencia a la izquierda del LED
0.67  LED a la derecha de la resistencia
```

Las dos primeras frases describen situaciones opuestas y, sin embargo, obtienen la misma similitud: la representación perdió **quién** está a la izquierda de **quién**. Los modelos reales son mucho más sofisticados, pero las relaciones espaciales y de orden siguen siendo un punto débil documentado. ¿Cómo modificarías la representación para distinguir ambas frases?

### 4.3 Un experimento con un sistema real

Con un asistente que acepte imágenes:

1. Fotografía objetos propios sobre una mesa y escribe una descripción verificada de cada foto (colores, cantidades, posiciones).
2. Pide al asistente que describa cada foto.
3. Clasifica cada atributo de su respuesta como **correcto**, **omitido** o **inventado**.
4. Repite con la misma foto más oscura, recortada o con un objeto tapado parcialmente.

¿Qué tipo de atributo falla más: color, cantidad o posición? Usa solo imágenes que tengas derecho a usar y que no incluyan datos personales.

## 5. Qué puedes cambiar y qué puedes investigar

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Modalidades | Agregar audio, sensores o video | Sincronizar las señales; obtener consentimiento | ¿Qué modalidad aporta la evidencia decisiva? |
| Representación | Agregar dimensiones, orden o relaciones | Que los vectores sean comparables | ¿Qué información se pierde al codificar? |
| Fusión | Temprana o tardía | Representaciones compatibles; política ante señales ausentes | ¿Cuál es más robusta ante ruido? |
| Datos | Introducir ruido, oscuridad u oclusiones | Conservar la versión original como referencia | ¿Qué tan sensible es el sistema? |
| Tarea | Describir, clasificar o recuperar | Las capacidades reales del sistema | ¿Un buen resultado en una tarea predice el de otra? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Reformular el problema | ¿Necesitas que el sistema **describa** la imagen o que **encuentre** la imagen correcta? Son problemas distintos. |
| Simplificar | Usa dos o cuatro dimensiones inventadas antes de trabajar con vectores de cientos de dimensiones. |
| Buscar contraejemplos | Busca dos frases distintas que el sistema trate como iguales, como en el ejemplo 4.2. |
| Explorar casos extremos | Prueba imágenes muy oscuras, muy pequeñas o con objetos parcialmente cubiertos. |
| Descomponer | Evalúa por separado color, cantidad y posición en lugar de calificar la descripción completa. |
| Comparar alternativas | Contrasta fusión temprana y tardía en el mismo problema y con los mismos datos. |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: un buscador de objetos por descripción

- **Situación:** en un laboratorio hay muchas fotos de componentes y cuesta encontrar la que se necesita.
- **Intención:** construir un buscador que reciba una descripción en texto y devuelva las imágenes más parecidas.
- **Conceptos que usarás:** codificador, vector, similitud coseno, recuperación.
- **Producto posible:** un programa o página que ordene imágenes por similitud y muestre la puntuación.
- **Condiciones:** usar imágenes autorizadas; incluir distractores con atributos intercambiados; registrar los fallos.
- **Preguntas que pueden surgir:** ¿qué atributos son difíciles de recuperar? ¿Cómo elijo un umbral a partir del cual considero que “no hay resultado”?

### Reto B · Intermedio: foto y sensor, ¿quién tiene razón?

- **Situación:** la foto de un circuito y las lecturas de un sensor pueden contradecirse.
- **Intención:** diseñar un asistente que combine una fotografía de un circuito con lecturas de sensores y señale discrepancias.
- **Conceptos que usarás:** modalidades, fusión temprana o tardía, política ante señales ausentes o contradictorias.
- **Producto posible:** una interfaz que muestre ambas evidencias, marque contradicciones y solicite datos faltantes.
- **Condiciones:** el asistente no debe controlar dispositivos sin validación humana.
- **Preguntas que pueden surgir:** ¿qué modalidad aporta la evidencia decisiva en cada caso? ¿Qué hace el sistema si falta una de ellas?

### Reto C · Avanzado: descripciones de imágenes accesibles

- **Situación:** las personas ciegas o con baja visión dependen de descripciones de imágenes, y lo que necesitan depende de su propósito.
- **Intención:** crear una evaluación de la calidad de descripciones generadas automáticamente, con criterios explícitos y la participación de personas usuarias voluntarias.
- **Conceptos que usarás:** generación condicionada, atributos omitidos e inventados, evaluación por propósito.
- **Producto posible:** un protocolo de evaluación, un conjunto de datos anotado y un informe.
- **Condiciones:** obtener consentimiento; no inferir atributos personales de las personas fotografiadas.
- **Preguntas que pueden surgir:** ¿qué detalles son necesarios para cada propósito? ¿Una descripción más larga es siempre mejor?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto B. No me des el diseño completo: ayúdame a identificar qué sé, qué no sé y qué estoy suponiendo, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Si usas una IA que analiza imágenes, recuerda que su descripción es también una salida generada que debes verificar. Estas preguntas te ayudan durante el trabajo:

- ¿La IA está describiendo lo que hay en la imagen o lo que suele haber en imágenes parecidas?
- ¿Qué atributo de su respuesta puedo comprobar directamente?
- ¿Qué haría el sistema si una de las señales faltara?
- ¿Estoy aceptando una sugerencia porque la verifiqué o porque suena segura?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Los vectores que comparas tienen la misma dimensión y ninguno es nulo.
- [ ] La similitud coseno es simétrica: $s(a,b) = s(b,a)$.
- [ ] En recuperación, mediste cuántas veces la respuesta correcta aparece entre los primeros $k$ resultados de un conjunto etiquetado.
- [ ] En descripción, contaste atributos correctos, omitidos e inventados por separado.
- [ ] Separaste los ejemplos usados para ajustar el sistema de los usados para evaluarlo.
- [ ] Probaste señales ausentes y contradictorias.
- [ ] No asumiste que agregar modalidades siempre mejora el resultado.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Cuál de tus explicaciones sobre el buscador y la palabra “izquierda” se sostuvo?
- ¿Qué información se perdió al codificar? ¿Cómo lo descubriste?
- ¿Cómo resolviste la contradicción entre la foto y el sensor? ¿Qué criterio usaste?
- ¿Qué resultados dependían más de la calidad de los datos que del sistema?
- La pregunta “¿qué se pierde al representar algo de otra forma?” aparece en muchos campos: un mapa, una gráfica o un resumen también pierden información. ¿Dónde más podrías aplicarla?

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación del circuito y pedir conjeturas individuales. |
| 10 min | Calcular a mano la tabla de similitud coseno y discutir el empate. |
| 10 min | Ejecutar el ejemplo 4.2 después de que cada grupo registre su predicción. |
| 20 min | Experimento con un asistente real: fotos propias y clasificación de atributos. |
| 10 min | Comparar entre grupos qué atributos fallaron más y proponer explicaciones. |
| 5 min | Reflexión individual sobre qué se pierde al representar. |

**Evidencias del proceso:** conjeturas, predicciones antes de ejecutar, tabla de atributos correctos, omitidos e inventados, y reflexión final. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Tokens, contexto y generación de respuestas](tokens-contexto-generacion.md): cómo se genera el texto que describe una imagen.
- [Generación, búsqueda y razonamiento](generacion-busqueda-razonamiento.md): la recuperación por similitud también se usa para buscar documentos.
- [Alucinaciones, verificación y evaluación de respuestas](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/alucinaciones-verificacion-evaluacion.md): cómo evaluar atributos inventados.
- [Apropiación comunitaria, autonomía y construcción colectiva de conocimiento](../07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/apropiacion-comunitaria-conocimiento.md): consentimiento y gobernanza de imágenes y datos.

## Referencias

- Radford, A. et al. (2021). [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020).
- Alayrac, J.-B. et al. (2022). [Flamingo: a Visual Language Model for Few-Shot Learning](https://arxiv.org/abs/2204.14198).
- Thrush, T. et al. (2022). [Winoground: Probing Vision and Language Models for Visio-Linguistic Compositionality](https://arxiv.org/abs/2204.03162).

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
