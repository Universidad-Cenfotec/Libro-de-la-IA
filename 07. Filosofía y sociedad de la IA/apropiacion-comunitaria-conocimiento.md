# Apropiación comunitaria, autonomía y construcción colectiva de conocimiento

> **En esta unidad** vas a descubrir qué significa que una comunidad se apropie de una tecnología, por qué el acceso no basta y cómo organizar el conocimiento colectivo para que un proyecto siga funcionando cuando cambian las personas o las herramientas.

| | |
|---|---|
| **Capítulo** | 07. Filosofía y sociedad de la IA |
| **Nivel** | Introductorio-intermedio |
| **Conocimientos previos** | Experiencia de trabajo en grupo. Nociones básicas de repositorios o carpetas compartidas. Leer Python ayuda, pero no es indispensable. |
| **Tiempo sugerido** | 1 hora de lectura y exploración, más el tiempo de un reto de construcción |
| **Al terminar podrás** | Distinguir acceso de apropiación; identificar dependencias críticas en un proyecto colectivo; calcular un indicador sencillo de continuidad; y diseñar mecanismos para documentar, revisar y compartir conocimiento en una comunidad. |

**Cómo recorrerla.** Empieza por la situación y anota tus conjeturas antes de leer las explicaciones. Las ideas, el modelo formal y el código son recursos para poner a prueba esas conjeturas. Si trabajas con una IA, entrégale este documento como contexto y sigue las indicaciones de la sección [Trabajar con una IA](#8-trabajar-con-una-ia-usando-esta-unidad). El ciclo completo de trabajo se explica en el [README del libro](../README.md#el-ciclo-de-aprendizaje).

---

## 1. Situación para explorar

Un grupo de un espacio *maker* comunitario construyó, con ayuda de IA, un sistema de sensores para medir la calidad del aire cerca de una escuela. Durante meses funcionó bien y los datos se usaron en reuniones con las familias. Entonces ocurrieron tres cosas en pocas semanas:

1. Diego, la única persona que sabía **diagnosticar** fallas de los sensores, se mudó a otra ciudad.
2. El servicio de IA que generaba los informes mensuales **cambió sus condiciones** y dejó de estar disponible para el grupo.
3. Un sensor empezó a dar lecturas extrañas. Las instrucciones de calibración estaban en **conversaciones privadas** de una persona con un asistente de IA.

Nadie pudo reparar el sistema. Antes de seguir, intenta responder por tu cuenta:

- ¿Esta comunidad se había apropiado de la tecnología o solo tenía acceso a ella?
- ¿Qué conocimiento hacía falta y dónde debería haber estado?
- ¿Qué dependencias eran aceptables y cuáles no?
- Si hubieras formado parte del grupo desde el inicio, ¿qué habrías hecho diferente?

Conserva tus respuestas. Al final de la unidad las vas a revisar.

## 2. Ideas clave

### 2.1 Acceso no es apropiación

**Tener acceso** a una tecnología significa poder usarla. **Apropiarse** de ella significa que la comunidad puede incorporarla, **adaptarla** y **gobernarla** para sus propios propósitos: modificar sus prácticas, decidir sus prioridades, comprender sus dependencias y compartir lo que aprende.

En la situación, el grupo tenía acceso a sensores, a un servicio de IA y a conocimientos técnicos, pero el conocimiento crítico estaba concentrado en pocas personas y en lugares que el grupo no controlaba.

### 2.2 Autonomía relacional

La **autonomía comunitaria** no significa hacerlo todo sin ayuda externa. Es **relacional**: una comunidad puede usar servicios externos y, aun así, conservar el control sobre sus decisiones, sus datos y la continuidad de sus proyectos. Algunas dependencias son razonables, como comprar componentes electrónicos a un proveedor. Otras son críticas, como que toda la documentación esté en una plataforma que puede desaparecer. La pregunta útil no es “¿dependemos de algo?”, sino “**¿qué pasaría si esto desapareciera y qué podríamos hacer?**”.

### 2.3 Construir conocimiento colectivamente

La construcción colectiva de conocimiento requiere cuatro mecanismos:

- **Contribución:** que distintas personas puedan aportar.
- **Contraste:** que los aportes se revisen y se pongan a prueba.
- **Memoria:** que lo aprendido quede registrado y se pueda encontrar.
- **Reconocimiento:** que se sepa quién aportó qué.

Un **repositorio compartido** puede funcionar como memoria viva si conserva versiones, fuentes y evidencia de que lo documentado funciona. Este mismo libro está organizado así.

### 2.4 El papel de la IA

Una IA puede ayudar mucho: transformar notas desordenadas en documentación, traducir materiales a otros idiomas, explicar un diseño técnico o explorar alternativas. Pero **no sustituye la deliberación** sobre qué conocimiento importa, quién puede usarlo y qué decisiones tomar. Además, si el conocimiento producido con la IA queda solo en conversaciones privadas, no pasa a ser conocimiento de la comunidad.

### 2.5 Apertura con cuidado y gobernanza

Compartir conocimiento no obliga a publicarlo todo. Una comunidad puede decidir proteger **datos personales** o conocimientos que prefiere conservar bajo su control. La **gobernanza** del conocimiento debe contemplar consentimiento, licencias de uso, participación equitativa, la posibilidad de disentir y mecanismos de continuidad.

### 2.6 Confusiones frecuentes

| Creencia frecuente | Lo que conviene saber |
|---|---|
| Si tenemos los equipos, ya nos apropiamos de la tecnología. | El acceso es una condición, no la apropiación. |
| Ser autónomos es no depender de nada externo. | La autonomía es relacional: importa qué dependencias son críticas y qué control se conserva. |
| Si alguien lo sabe hacer, el grupo lo sabe hacer. | El conocimiento que reside en una sola persona es una dependencia crítica. |
| Lo que la IA generó para mí ya está documentado. | Si queda en una conversación privada, no es memoria de la comunidad. |
| Abierto significa publicarlo todo. | La apertura puede ser selectiva y debe respetar consentimiento y privacidad. |

## 3. El modelo, paso a paso

### 3.1 La comunidad como una red

Podemos representar una comunidad como una red:

$$G = (P, R)$$

donde $P$ es el conjunto de participantes y $R$ el conjunto de relaciones de colaboración entre ellos. Esta representación permite preguntar, por ejemplo, quién está conectado con quién y qué pasa si una persona sale de la red.

### 3.2 Cada contribución con su historia

Para que una contribución sea útil para otras personas, conviene registrarla con siete elementos:

| Elemento | Pregunta que responde |
|---|---|
| Artefacto | ¿Qué se aportó? (código, esquema, datos, guía) |
| Autoría | ¿Quién lo aportó? |
| Licencia | ¿Cómo puede reutilizarse? |
| Procedencia | ¿De dónde viene? ¿Se usó IA? |
| Evidencia | ¿Cómo sabemos que funciona? |
| Revisión | ¿Quién lo revisó y qué encontró? |
| Versión | ¿Qué versión es y qué cambió? |

Una contribución sigue un proceso: se **propone**, se **revisa**, se **valida** y luego se **acepta** o se **devuelve** con observaciones.

```mermaid
flowchart LR
    N[Necesidad local] --> P[Propuesta colectiva]
    P --> C[Construcción con IA]
    C --> V[Validación comunitaria]
    V -->|Revisar| C
    V -->|Aceptar| M[Memoria compartida]
    M --> N
```

### 3.3 Un indicador de continuidad

Un indicador sencillo es la **proporción de tareas críticas que al menos dos personas pueden realizar**:

$$\text{continuidad} = \frac{\text{tareas críticas con al menos 2 personas capaces}}{\text{total de tareas críticas}}$$

En el desarrollo de software se habla del “factor autobús”: ¿cuántas personas tendrían que ausentarse para que un proyecto se detenga? Este indicador captura una idea parecida. Es **parcial**: no mide el poder de decisión, la calidad de la participación ni la autonomía completa.

**Ejemplo resuelto.** Datos inventados para mostrar el cálculo:

| Tarea crítica | Personas capaces antes | Después de un intercambio de saberes |
|---|---:|---:|
| Montaje | 1 | 3 |
| Calibración | 1 | 2 |
| Publicación | 2 | 2 |
| Diagnóstico | 1 | 1 |

Antes, solo la publicación cumple el criterio: continuidad $= 1/4$. Después, cumplen montaje, calibración y publicación: continuidad $= 3/4$. El diagnóstico sigue siendo una **dependencia crítica**, exactamente lo que ocurrió en la situación.

## 4. Experimentar con ejemplos reproducibles

El programa funciona con Python 3, sin bibliotecas adicionales. Los nombres y datos son inventados. Antes de ejecutar, **predice**: si Diego se va, ¿qué tareas quedan sin nadie capaz de realizarlas?

```python
# Quién puede realizar cada tarea crítica (datos inventados para el ejemplo)
antes = {
    "Montaje":     ["Rosa"],
    "Calibración": ["Diego"],
    "Publicación": ["Rosa", "Mei"],
    "Diagnóstico": ["Diego"],
}
despues = {
    "Montaje":     ["Rosa", "Mei", "Diego"],
    "Calibración": ["Diego", "Rosa"],
    "Publicación": ["Rosa", "Mei"],
    "Diagnóstico": ["Diego"],
}

def continuidad(capacidades, minimo=2):
    """Proporción de tareas críticas que al menos `minimo` personas pueden realizar."""
    cubiertas = [t for t, personas in capacidades.items() if len(set(personas)) >= minimo]
    return len(cubiertas) / len(capacidades)

def dependencias(capacidades, minimo=2):
    """Tareas que quedan en manos de menos de `minimo` personas."""
    return {t: p for t, p in capacidades.items() if len(set(p)) < minimo}

def si_se_va(capacidades, persona):
    """Simula la salida de una persona del grupo."""
    return {t: [p for p in ps if p != persona] for t, ps in capacidades.items()}

print("Continuidad antes:  ", continuidad(antes))
print("Continuidad después:", continuidad(despues))
print("Dependencias críticas:", dependencias(despues))
print("Si Diego se va:", dependencias(si_se_va(despues, "Diego"), minimo=1))
```

Resultado esperado:

```text
Continuidad antes:   0.25
Continuidad después: 0.75
Dependencias críticas: {'Diagnóstico': ['Diego']}
Si Diego se va: {'Diagnóstico': []}
```

Aunque la continuidad mejoró, la salida de una sola persona deja el diagnóstico sin nadie capaz de hacerlo. Ahora modifica los datos: ¿qué intercambio de saberes mínimo haría que la salida de cualquier persona no deje ninguna tarea vacía?

### Un experimento con tu propio grupo

Elige un proyecto en el que participes, como un curso, un club, un equipo de trabajo o un proyecto de código.

1. Haz una lista de las tareas críticas del proyecto.
2. Anota quién puede realizar cada una **sin ayuda**.
3. Calcula la continuidad y simula la salida de cada persona.
4. Identifica dónde está documentado cada conocimiento crítico. ¿Está en un lugar al que el grupo tiene acceso?

Si incluyes a otras personas, pídeles permiso y no publiques información personal.

## 5. Qué puedes cambiar y qué puedes investigar

| Elemento | Qué puedes cambiar | Qué debes respetar | Pregunta que te permite investigar |
|---|---|---|---|
| Roles | Rotación, mentoría, parejas de trabajo | Voluntariedad y acceso equitativo | ¿Qué forma de rotación distribuye mejor las capacidades? |
| Repositorio | Licencias y niveles de acceso | Consentimiento de quienes aportan | ¿Qué facilita que otra persona reutilice lo construido? |
| Infraestructura | Local o remota, abierta o comercial | Recursos disponibles y portabilidad | ¿Qué dependencias puede asumir la comunidad? |
| Validación | Revisión entre pares, pruebas compartidas | Criterios transparentes | ¿Qué errores se detectan con cada mecanismo? |
| Uso de la IA | Qué tareas apoya y dónde quedan sus resultados | Que lo producido llegue a la memoria compartida | ¿Cómo evitar que el conocimiento quede en conversaciones privadas? |

## 6. Heurísticas útiles para este tema

| Heurística | Cómo aplicarla aquí |
|---|---|
| Explorar casos extremos | Simula la salida de cada persona, la caída de cada servicio y la pérdida de conectividad. |
| Trabajar hacia atrás | Si dentro de un año alguien nuevo tuviera que reparar el sistema, ¿qué necesitaría encontrar documentado? |
| Descomponer | Divide el proyecto en tareas críticas antes de evaluar su continuidad. |
| Cambiar de representación | Dibuja la red de personas y tareas; las dependencias críticas aparecen como nodos con una sola conexión. |
| Razonar por analogía | Compara tu proyecto con una comunidad de software libre: ¿qué mecanismos podrías adaptar? |
| Comparar alternativas | Compara infraestructura local y remota: ¿qué ganas y qué pierdes en control, costo y mantenimiento? |

## 7. Retos de construcción

Elige un reto o inventa uno propio. Los retos indican **qué** se busca, no **cómo** hacerlo: la ruta la decides tú.

### Reto A · Inicial: el mapa de dependencias

- **Situación:** muchos proyectos colectivos dependen de personas, plataformas o servicios sin que nadie lo haya notado.
- **Intención:** diseñar un mapa de dependencias tecnológicas y humanas de un proyecto, y un plan de continuidad ante la pérdida de conectividad, de una plataforma o de una persona clave.
- **Conceptos que usarás:** autonomía relacional, dependencia crítica, indicador de continuidad.
- **Producto posible:** un diagrama, un inventario y un plan breve.
- **Condiciones:** ensayar al menos una recuperación; no exponer datos sensibles.
- **Preguntas que pueden surgir:** ¿qué dependencias son aceptables para la comunidad? ¿Quién debería decidirlo?

### Reto B · Intermedio: el repositorio comunitario

- **Situación:** una comunidad resuelve problemas locales, pero las soluciones se pierden o no llegan a otras personas.
- **Intención:** construir un repositorio comunitario de soluciones con documentación generativa, licencias y evidencia de funcionamiento.
- **Conceptos que usarás:** contribución con historia, procedencia, licencia, validación.
- **Producto posible:** un repositorio con plantillas de contribución y al menos dos soluciones documentadas.
- **Condiciones:** aceptar contribuciones en distintos formatos e idiomas; decidir colectivamente qué se publica.
- **Preguntas que pueden surgir:** ¿quién puede reutilizarlo sin depender de quien lo creó? ¿Cómo se reconoce cada aporte?

### Reto C · Avanzado: la clínica de prototipos

- **Situación:** al adaptar una solución a otro contexto se aprende mucho, pero ese aprendizaje rara vez se registra.
- **Intención:** crear una clínica de prototipos con liderazgo rotativo y registro de experimentos, donde distintos grupos adapten una misma solución.
- **Conceptos que usarás:** construcción colectiva, contraste, memoria, gobernanza.
- **Producto posible:** un protocolo de funcionamiento, el registro de varias adaptaciones y un análisis comparativo.
- **Condiciones:** respetar las decisiones colectivas sobre publicación; documentar los fracasos además de los éxitos.
- **Preguntas que pueden surgir:** ¿qué aprendizajes surgen al adaptar una solución a otro contexto? ¿Cómo se toman las decisiones cuando hay desacuerdo?

## 8. Trabajar con una IA usando esta unidad

Entrega este documento como contexto y pídele a la IA que actúe como interlocutor, no como solucionador. Por ejemplo:

> Usa el documento adjunto como fundamento. Quiero trabajar el reto A con un proyecto de mi comunidad. No hagas el mapa por mí: ayúdame a identificar lo que sé, lo que no sé y mis supuestos, hazme una pregunta a la vez y dame pistas graduales si me estanco.

Durante el trabajo, aplica a tu propio uso de la IA lo que plantea esta unidad:

- ¿Dónde quedará lo que construya con la IA? ¿Podrán encontrarlo otras personas del grupo?
- ¿Estoy creando una nueva dependencia crítica al usar este servicio?
- ¿Qué decisiones de esta conversación debería discutir con el grupo antes de aplicarlas?
- ¿Cómo continuaríamos si este servicio de IA dejara de estar disponible?

## 9. ¿Cómo sé que mi construcción es correcta?

- [ ] Otra persona pudo reproducir un artefacto usando solo la documentación disponible.
- [ ] Revisaste permisos, licencias y procedencia antes de publicar.
- [ ] Comprobaste que las copias de respaldo se pueden recuperar y que el material puede trasladarse a otra plataforma.
- [ ] Evaluaste la distribución de voz y la capacidad de modificación, además del número de participantes.
- [ ] Simulaste la ausencia de cada persona y de cada servicio clave.
- [ ] No atribuiste causalidad a indicadores descriptivos.

## 10. Reflexión y transferencia

Vuelve a las conjeturas que escribiste al inicio.

- ¿Cambió tu respuesta sobre si la comunidad se había apropiado de la tecnología?
- ¿Quién definió el problema en tu proyecto? ¿Quién puede modificar lo construido?
- ¿Qué conocimiento debe permanecer bajo control local?
- ¿Cómo continuarían si desapareciera el servicio de IA que usan?
- La pregunta “¿qué pasaría si esto desapareciera?” sirve para revisar un equipo de trabajo, una familia o un sistema informático. ¿Dónde más la aplicarías?

## 11. Para docentes: una sesión posible de 60 minutos

| Tiempo | Actividad |
|---|---|
| 5 min | Presentar la situación del espacio *maker*; pedir conjeturas individuales. |
| 10 min | Discutir en grupo la diferencia entre acceso y apropiación a partir de la situación. |
| 10 min | Calcular a mano el indicador de continuidad del ejemplo resuelto. |
| 20 min | Cada grupo aplica el experimento a un proyecto real del curso y simula la salida de cada integrante. |
| 10 min | Comparar mapas de dependencias y proponer un intercambio de saberes. |
| 5 min | Reflexión individual sobre qué conocimiento debería documentarse primero. |

**Evidencias del proceso:** conjeturas, mapa de dependencias, cálculo de continuidad con su interpretación, plan de intercambio de saberes y reflexión final. La rúbrica general está en la [guía de pedagogía heurística](../guia_pedagogia_heuristica.md#10-cómo-evaluar-el-aprendizaje).

## Conexiones con otras unidades

- [Modelos multimodales](../05.%20%20Agentes%20y%20sistemas%20inteligentes/modelos-multimodales.md): consentimiento y gobernanza de imágenes y datos de sensores.
- [Generación, búsqueda y razonamiento](../05.%20%20Agentes%20y%20sistemas%20inteligentes/generacion-busqueda-razonamiento.md): cómo un repositorio documentado puede servir de base a un sistema de preguntas y respuestas.
- [Alucinaciones, verificación y evaluación de respuestas](alucinaciones-verificacion-evaluacion.md): validar la documentación generada con IA antes de incorporarla.
- [La IA como herramienta cognitiva](ia-herramienta-cognitiva.md): la autonomía a escala individual.

## Referencias

- Ostrom, E. (1990). [Governing the Commons: The Evolution of Institutions for Collective Action](https://doi.org/10.1017/CBO9780511807763). Cambridge University Press.
- UNESCO (2021). [Recommendation on Open Science](https://unesdoc.unesco.org/ark:/48223/pf0000379949).

*Esta unidad puede ampliarse con contribuciones que documenten su procedencia, las condiciones para reproducirlas y la evidencia de validación. Consulta la sección de contribuciones del [README](../README.md#un-libro-vivo).*
