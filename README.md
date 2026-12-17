# Libro Digital de la IA

Dr. Tomás de Camino Beck, Director Escuela de Sistemas Inteligentes, Universidad CENFOTEC  
Ing. Gabriela Urbina, Profesora Universidad CENFOTEC

Un libro para aprender inteligencia artificial **descubriendo y construyendo**, no solo leyendo. Cada unidad puede leerse como el capítulo de un libro, pero también está escrita para que la entregues a una IA como contexto y, a partir de ella, construyas algo propio: una simulación, un experimento, un programa, una investigación o una explicación adaptada a tu contexto.

> **Estado:** libro en desarrollo. Hay seis unidades disponibles en los capítulos 05 y 07. Los demás capítulos se irán incorporando.

---

## Contenido de esta guía

1. [Qué es un texto generativo](#qué-es-un-texto-generativo)
2. [El enfoque pedagógico: aprender a descubrir](#el-enfoque-pedagógico-aprender-a-descubrir)
3. [Cómo está organizada cada unidad](#cómo-está-organizada-cada-unidad)
4. [El ciclo de aprendizaje](#el-ciclo-de-aprendizaje)
5. [Cómo usar el libro paso a paso](#cómo-usar-el-libro-paso-a-paso)
6. [Cómo trabajar con una IA](#cómo-trabajar-con-una-ia)
7. [Un ejemplo de principio a fin](#un-ejemplo-de-principio-a-fin)
8. [Para docentes](#para-docentes)
9. [Contenidos disponibles](#contenidos-disponibles)
10. [Simulaciones interactivas](#simulaciones-interactivas)
11. [Un libro vivo](#un-libro-vivo)

---

## Qué es un texto generativo

Un libro tradicional termina en lo que el autor escribió. Un **texto generativo** está pensado para que, a partir de él, cada persona pueda **reconstruir el contenido con su propio contexto** y **extenderlo hacia lo que quiere hacer**, con ayuda de una IA.

| Libro tradicional | Texto generativo |
|---|---|
| Se lee de principio a fin. | Se lee, se explora y se usa como base para construir. |
| Todas las personas obtienen el mismo producto. | Cada persona o equipo puede construir algo distinto. |
| Los ejemplos son el final del camino. | Los ejemplos son puntos de partida que se pueden modificar. |
| La IA, si se usa, resume el libro. | La IA trabaja **con** el libro como fundamento para construir y verificar. |

Para que esto funcione, cada unidad incluye no solo explicaciones, sino también modelos formales, código que se puede ejecutar, dimensiones que se pueden modificar, retos abiertos y criterios para verificar lo construido. Así, una IA que recibe la unidad como contexto tiene fundamentos suficientes para ayudarte sin inventar supuestos arbitrarios. La metodología con la que se escriben las unidades está en la [guía de contenidos generativos](guia_contenidos.md).

Los documentos están en Markdown, un formato de texto sencillo que pueden leer tanto las personas como cualquier sistema de IA, sin depender de una plataforma específica.

## El enfoque pedagógico: aprender a descubrir

El libro sigue una **pedagogía heurística**: el propósito no es solo aprender contenidos, sino desarrollar la capacidad de **descubrir, formular problemas, proponer estrategias, experimentar y verificar**, especialmente cuando no se conoce de antemano el camino hacia la solución.

Una **heurística** es una estrategia que orienta la búsqueda de una solución sin garantizar el resultado: simplificar el problema, buscar patrones, explorar casos extremos, razonar por analogía, buscar contraejemplos. En cada unidad encontrarás heurísticas útiles para ese tema, pero no se trata de memorizarlas, sino de aprender cuándo usarlas, cuándo modificarlas y cuándo abandonarlas.

Esto importa especialmente en la era de la IA. Hoy es fácil **generar** una respuesta, un programa o un modelo. Lo difícil es **comprender** el problema, decidir si la respuesta es pertinente y **verificar** que sea correcta. Este libro está diseñado para ejercitar justamente esas capacidades. El conocimiento técnico no se abandona: se convierte en la herramienta para formular mejores hipótesis y evaluar mejores soluciones.

La propuesta completa está en la [guía de pedagogía heurística](guia_pedagogia_heuristica.md).

## Cómo está organizada cada unidad

Todas las unidades siguen la misma estructura. Una vez que conoces una, sabes moverte en todas.

| Sección | Para qué te sirve |
|---|---|
| **Ficha inicial** | Saber de qué trata, qué necesitas saber antes, cuánto tiempo toma y qué podrás hacer al terminar. |
| **1. Situación para explorar** | Enfrentarte a un fenómeno o problema **antes** de recibir la explicación, y escribir tus propias conjeturas. |
| **2. Ideas clave** | Comprender los conceptos fundamentales en lenguaje claro, con analogías y una tabla de confusiones frecuentes. |
| **3. El modelo, paso a paso** | Ver los conceptos expresados con símbolos, con cada símbolo explicado y un ejemplo resuelto a mano. |
| **4. Experimentar** | Ejecutar y modificar código y experimentos. Antes de cada uno se te pide **predecir** el resultado. |
| **5. Qué puedes cambiar** | Descubrir qué dimensiones del tema se pueden modificar y qué pregunta permite investigar cada una. |
| **6. Heurísticas útiles** | Conocer estrategias de descubrimiento aplicadas al tema. |
| **7. Retos de construcción** | Elegir un reto abierto (inicial, intermedio o avanzado) que indica **qué** se busca, no **cómo** hacerlo. |
| **8. Trabajar con una IA** | Saber cómo pedir ayuda a una IA sin que resuelva por ti, y qué preguntas hacerte durante el proceso. |
| **9. Verificación** | Comprobar con una lista concreta si lo que construiste es correcto. |
| **10. Reflexión y transferencia** | Revisar tus conjeturas iniciales, identificar qué aprendiste y en qué otros problemas te sirve. |
| **11. Para docentes** | Una propuesta de sesión de 60 minutos y las evidencias de aprendizaje que conviene recoger. |

No es necesario leer las secciones en orden. Puedes ir de la situación a los experimentos, volver a las ideas cuando las necesites o saltar directamente a un reto.

## El ciclo de aprendizaje

Trabajar con una unidad sigue un ciclo de seis momentos que puede repetirse tantas veces como haga falta:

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

| Momento | Qué haces | Qué sección de la unidad te ayuda |
|---|---|---|
| 1. Explorar | Observas, preguntas, identificas lo que sabes y lo que no. | Situación para explorar |
| 2. Formular | Defines qué quieres resolver o construir y con qué restricciones. | Ideas clave, Retos de construcción |
| 3. Proponer | Formulas hipótesis y eliges una estrategia justificada. | El modelo, Heurísticas útiles |
| 4. Experimentar | Calculas, programas, simulas, pruebas, incluidos los intentos fallidos. | Experimentar, Qué puedes cambiar |
| 5. Verificar | Contrastas resultados, buscas errores y reconoces límites. | Verificación |
| 6. Reflexionar | Identificas lo aprendido y dónde más puede servirte. | Reflexión y transferencia |

El ciclo no es un procedimiento rígido. Un experimento puede obligarte a reformular el problema, y una verificación puede abrir hipótesis nuevas. Eso es parte del aprendizaje.

## Cómo usar el libro paso a paso

1. **Elige una unidad.** Revisa los [contenidos disponibles](#contenidos-disponibles) y elige la que se relacione con una pregunta, un problema o un interés tuyo. Lee su ficha inicial para saber qué necesitas.
2. **Enfrenta la situación antes de leer.** Lee la sección 1 y escribe tus conjeturas, aunque sean provisionales. Guárdalas: las vas a revisar al final.
3. **Comprende las ideas a tu ritmo.** Lee las ideas clave y el modelo. Si algo no queda claro, pide a una IA que te lo explique de otra manera usando la unidad como contexto, y verifica la explicación con el ejemplo resuelto.
4. **Experimenta.** Ejecuta el código o el experimento propuesto. **Predice** el resultado antes de ejecutar y compara. Luego cambia algo y vuelve a predecir.
5. **Elige un reto y define tu intención.** Escoge un reto de la sección 7 o inventa uno propio. Escribe en una o dos frases qué quieres construir o investigar y por qué.
6. **Construye con la IA como interlocutor.** Entrega la unidad como contexto, explica tu intención y pide a la IA que te acompañe sin darte la solución (ver la siguiente sección). Registra tus decisiones, los intentos que fallaron y lo que cambiaste.
7. **Verifica.** Usa la lista de la sección 9. Una construcción que funciona no es necesariamente una construcción correcta.
8. **Reflexiona.** Responde las preguntas de la sección 10. Vuelve a tus conjeturas iniciales: ¿qué cambió y por qué?

**Cómo entregar una unidad a una IA.** Abre el archivo `.md` de la unidad en GitHub y usa el botón para descargarlo o para ver el texto sin formato (*Raw*). Luego adjunta el archivo a la conversación o pega su contenido. Si el sistema de IA puede leer enlaces, también puedes darle la dirección del archivo. En cualquier caso, **comprueba que la IA realmente lo leyó**, por ejemplo pidiéndole que te diga cuál es la situación de la sección 1. Puedes entregar varias unidades a la vez si tu proyecto combina temas.

## Cómo trabajar con una IA

La IA es un instrumento de exploración muy poderoso: puede proponer hipótesis, construir prototipos y simulaciones, sugerir contraejemplos o revisar código. Pero **no debe tomar por ti las decisiones que quieres aprender a tomar**. Si la IA formula el problema, elige la estrategia y declara que la solución es correcta, el producto puede funcionar sin que tú hayas aprendido.

Puedes iniciar cualquier conversación con un mensaje como este, adaptado a tu caso:

> Actúa como un interlocutor que me ayuda a desarrollar estrategias de descubrimiento. Usa como fundamento el documento adjunto. No me entregues inmediatamente la solución. Ayúdame a identificar lo que conozco, lo que desconozco, mis supuestos y las posibles estrategias. Haz una pregunta relevante a la vez, adapta tus preguntas a mis respuestas y ofrece pistas graduales si me estanco. Ayúdame a diseñar pruebas, buscar contraejemplos y verificar resultados. Al finalizar, pídeme que explique qué estrategia utilicé, qué aprendí y cómo podría aplicar esa estrategia a otro problema.

Tres reglas para mantener el control del proceso:

- **Debes poder explicar** por qué aceptas, modificas o descartas cada sugerencia de la IA.
- **Toda afirmación importante se verifica** con el ejemplo resuelto de la unidad, con pruebas, con datos o con fuentes, no con la seguridad con la que la IA la expresa.
- **Conserva evidencias suficientes** de tus decisiones, cambios y aprendizajes. No hace falta guardar toda la conversación, sino lo que muestre cómo avanzaste.

No necesitas una plataforma específica ni una colección de prompts predeterminados. Cada persona puede definir su propia trayectoria.

## Un ejemplo de principio a fin

Una estudiante quiere entender por qué un asistente de IA responde diferente a la misma pregunta. Elige la unidad [Tokens, contexto y generación de respuestas](05.%20%20Agentes%20y%20sistemas%20inteligentes/tokens-contexto-generacion.md).

1. **Explora.** Lee la situación y escribe su conjetura: “la IA busca en internet y encuentra cosas distintas cada vez”.
2. **Formula.** Al leer las ideas clave descubre que la variación puede venir del muestreo. Reformula su pregunta: “¿cómo cambia la variedad de las respuestas al modificar la temperatura?”.
3. **Propone.** Calcula a mano una fila de la tabla de temperatura y predice qué pasará con temperaturas extremas.
4. **Experimenta.** Elige el reto B. Entrega la unidad a una IA con el mensaje de acompañamiento y, con su ayuda, construye un simulador interactivo con barras de probabilidad. Un primer intento muestra probabilidades que no suman 1; lo registra y lo corrige.
5. **Verifica.** Comprueba con la lista de la sección 9: las probabilidades suman 1, la misma semilla reproduce los resultados y los valores coinciden con su cálculo a mano.
6. **Reflexiona.** Descubre que su conjetura inicial era incompleta: la variación no necesita búsquedas en internet. Anota que la estrategia de “cambiar una sola variable a la vez” le servirá también para depurar programas.

Otra persona, con la misma unidad, podría haber construido un explorador de tokenización o un experimento sobre la ventana de contexto. **El valor del libro está en que permite múltiples construcciones** y no determina de antemano cuál debe ser el producto del aprendizaje.

## Para docentes

Cada unidad incluye en su sección 11 una propuesta de sesión de 60 minutos y las evidencias de aprendizaje que conviene recoger. Algunas recomendaciones generales:

- **Plantea una intención común y permite rutas distintas.** En lugar de pedir a todo el grupo que reproduzca el mismo ejemplo, presenta la situación de la unidad y deja que cada estudiante o equipo elija su reto y su camino.
- **Introduce incertidumbre deliberada, no confusión.** El propósito, los límites, los recursos y los criterios de éxito deben estar claros, aunque el camino no lo esté.
- **Interviene con preguntas antes que con respuestas.** Por ejemplo: ¿qué sabes hasta ahora y cómo lo sabes?, ¿qué estás dando por cierto sin haberlo comprobado?, ¿qué resultado te haría cambiar de opinión? Si alguien no logra avanzar, ofrece una pista, modela una estrategia o explica un concepto: el objetivo es la autonomía progresiva, no dejar a nadie sin apoyo.
- **Evalúa el proceso y el producto.** Que una aplicación funcione no implica que la persona comprenda los principios sobre los que se construyó. La [guía de pedagogía heurística](guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje) incluye una rúbrica que valora la formulación del problema, la selección de heurísticas, la experimentación, la verificación y la reflexión, además de una [plantilla para diseñar actividades](guia_pedagogia_heuristica.md#11-plantilla-reutilizable-para-diseñar-una-actividad).
- **Define el uso permitido de IA** y los mecanismos de verificación de cada actividad.

## Contenidos disponibles

| Capítulo | Unidades | Estado |
|---|---|---|
| 01. [Infraestructura computacional](01.%20%20Infraestructura%20computacional) | — | En desarrollo |
| 02. [Representación del conocimiento](02.%20Representaci%C3%B3n%20del%20conocimiento) | — | En desarrollo |
| 03. [Aprendizaje estadístico](03.%20%20Aprendizaje%20estad%C3%ADstico) | — | En desarrollo |
| 04. [Sistemas neuronales y aprendizaje profundo](04%20.%20Sistemas%20neuronales%20y%20aprendizaje%20profundo) | — | En desarrollo |
| 05. [Agentes y sistemas inteligentes](05.%20%20Agentes%20y%20sistemas%20inteligentes) | [Tokens, contexto y generación de respuestas](05.%20%20Agentes%20y%20sistemas%20inteligentes/tokens-contexto-generacion.md)<br>[Modelos multimodales](05.%20%20Agentes%20y%20sistemas%20inteligentes/modelos-multimodales.md)<br>[Generación, búsqueda y razonamiento](05.%20%20Agentes%20y%20sistemas%20inteligentes/generacion-busqueda-razonamiento.md) | Disponible |
| 06. [Aplicaciones de la inteligencia artificial](06.%20%20Aplicaciones%20de%20la%20inteligencia%20artificial) | — | En desarrollo |
| 07. [Filosofía y sociedad de la IA](07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA) | [Alucinaciones, verificación y evaluación de respuestas](07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/alucinaciones-verificacion-evaluacion.md)<br>[La IA como herramienta cognitiva](07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/ia-herramienta-cognitiva.md)<br>[Apropiación comunitaria, autonomía y construcción colectiva de conocimiento](07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/apropiacion-comunitaria-conocimiento.md) | Disponible |

**¿Por dónde empezar?** Si es tu primer contacto con el libro, la unidad de [tokens, contexto y generación](05.%20%20Agentes%20y%20sistemas%20inteligentes/tokens-contexto-generacion.md) explica cómo funcionan los asistentes de IA que usarás con las demás unidades. Después, la de [alucinaciones y verificación](07.%20Filosof%C3%ADa%20y%20sociedad%20de%20la%20IA/alucinaciones-verificacion-evaluacion.md) te dará herramientas para revisar críticamente todo lo que construyas con IA.

## Simulaciones interactivas

El libro incluye experiencias interactivas que se ejecutan en el navegador, disponibles en <https://universidad-cenfotec.github.io/Libro-de-la-IA/>. Puedes usarlas para explorar un fenómeno antes de leer una unidad o como punto de partida para un reto.

| Simulación | Qué permite explorar |
|---|---|
| [Laboratorio de modelos de lenguaje](https://universidad-cenfotec.github.io/Libro-de-la-IA/smallLM/) | Tokenización, temperatura y estrategias de selección con un modelo pequeño que corre en el navegador. |
| [Perceptrón de letras](https://universidad-cenfotec.github.io/Libro-de-la-IA/perceptron/) | Cómo un perceptrón aprende a distinguir patrones visuales sencillos. |
| [Perceptrón simple AND y OR](https://universidad-cenfotec.github.io/Libro-de-la-IA/and_or/) | Ajuste de pesos y sesgo para construir compuertas lógicas. |
| [Perceptrón multicapa XOR](https://universidad-cenfotec.github.io/Libro-de-la-IA/xor/) | Por qué una capa oculta resuelve un problema que un perceptrón simple no puede. |
| [Ajuste de una línea](https://universidad-cenfotec.github.io/Libro-de-la-IA/ajuste_linea/) | Cómo un modelo ajusta una línea para separar dos grupos de puntos. |
| [Transmisión neuronal](https://universidad-cenfotec.github.io/Libro-de-la-IA/neuronas/) | Cómo se propaga un impulso nervioso entre dos neuronas. |
| [Teachable IdeaSense](https://universidad-cenfotec.github.io/Libro-de-la-IA/teachable-ideasense/) | Entrenar modelos en Teachable Machine y conectarlos con dispositivos físicos por Bluetooth. |

## Un libro vivo

El libro está organizado como un repositorio de conocimiento en evolución. Las simulaciones, aplicaciones, experimentos y descubrimientos que surjan al usarlo pueden convertirse en nuevas contribuciones.

Para contribuir puedes usar los mecanismos de colaboración de GitHub:

- **Issues** para reportar errores, proponer mejoras o sugerir nuevos temas.
- **Pull requests** para proponer ampliaciones, correcciones, nuevos ejemplos o nuevas unidades.

Toda contribución debe documentar sus **fundamentos y fuentes**, sus **supuestos**, sus **resultados** y cómo se **verificó**. Si se usó IA para producirla, conviene indicarlo. Las unidades nuevas se escriben siguiendo la [guía de contenidos generativos](guia_contenidos.md) y la [guía de pedagogía heurística](guia_pedagogia_heuristica.md).

El objetivo es que el aprendizaje no termine con la lectura, sino que contribuya a ampliar el conocimiento disponible para otras personas.
