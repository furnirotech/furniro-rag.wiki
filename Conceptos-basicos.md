# Conceptos básicos

Explicaciones cortas, en orden, de las piezas que forman el asistente. Cada una termina con lo que significa **en Furniro**. Para un término suelto, mira el [Glosario](Glosario).

```mermaid
flowchart LR
    U[Pregunta del cliente] --> A[Agente con LLM]
    A -->|decide buscar| R[Retrieval en la base vectorial]
    R -->|fragmentos relevantes| A
    A --> Resp[Respuesta basada en esos datos]
```

---

## ¿Qué es un chatbot?

Un programa que conversa con personas en lenguaje natural. Los antiguos seguían reglas y menús fijos («pulse 1 para envíos»). Los actuales usan un modelo de lenguaje y entienden preguntas escritas de cualquier forma, con faltas incluidas.

Un chatbot de atención al cliente tiene que hacer tres cosas: **responder bien** lo que sabe, **no inventar** lo que no sabe y **derivar a una persona** lo que no puede resolver.

**En Furniro:** la hipótesis del proyecto es que un chatbot que consulta el catálogo y las políticas puede resolver buena parte de las consultas repetitivas (medidas, materiales, precios, envíos, cancelaciones) sin intervención humana.

---

## ¿Qué es un LLM?

Un **modelo de lenguaje grande** (*Large Language Model*): una red neuronal entrenada con enormes cantidades de texto para predecir la siguiente palabra (más exactamente, el siguiente *token*). De esa tarea tan simple surge la capacidad de redactar, resumir, traducir, razonar o seguir instrucciones. Ejemplos: Gemini, Claude, GPT, Llama o Qwen.

Sus límites son los que justifican el resto del proyecto:

- **Solo sabe lo que vio al entrenarse.** No conoce nuestro catálogo, nuestros precios ni nuestras políticas.
- **Puede «alucinar».** Si no sabe algo, a veces lo inventa con total seguridad: una medida, un plazo, un precio.
- **Tiene una ventana de contexto limitada** y cada token cuesta dinero y tiempo.

**En Furniro:** el LLM es Gemini por defecto, configurable en el `.env` (`LLM_MODEL`). Ver [Modelos y embeddings](Modelos-y-embeddings).

---

## ¿Qué es un prompt y un prompt de sistema?

El **prompt** es el texto que se le da al modelo. El **prompt de sistema** es la parte fija que define su papel y sus reglas antes de cada conversación: quién es, qué puede hacer y qué no.

**En Furniro:** está en `AIGenerator.SYSTEM_PROMPT` (`backend/ai_generator.py`). Le dice que es el asistente de Furniro, que responda solo con lo que devuelven las herramientas, que dé precios con IVA, que avise de descatalogados y que derive a atención al cliente cuando toque.

---

## ¿Qué es un embedding?

Una forma de convertir un texto en una lista de números (un **vector**) que captura su significado. Textos con significado parecido dan vectores cercanos, aunque no compartan palabras: «sofá de tres plazas» y «sillón grande para el salón» quedan próximos.

La cercanía se mide normalmente con la **similitud coseno** (el ángulo entre vectores).

**En Furniro:** usamos `gemini-embedding-001`, que es multilingüe (los clientes escriben en español). Lo que se convierte en embedding de cada producto lo decide `Product.to_document()`.

---

## ¿Qué es una base de datos vectorial?

Una base de datos que guarda vectores y permite buscar rápidamente **los más parecidos** a uno dado. Es lo que hace posible la **búsqueda semántica**: buscar por significado, no por palabras exactas.

Además del vector, cada elemento guarda **metadatos** (precio, categoría, stock…) que sirven para filtrar: «parecidos a esto, pero solo de menos de 500 €».

**En Furniro:** usamos ChromaDB con dos colecciones, `products` y `policies`. Ver [Arquitectura](Arquitectura#el-índice-vectorial).

---

## ¿Qué es un RAG?

**Retrieval-Augmented Generation**, «generación aumentada con recuperación». En lugar de fiarse de lo que el LLM «recuerda», en cada pregunta:

1. **Recuperar** (*retrieval*): se buscan en nuestra base los fragmentos relevantes para la pregunta.
2. **Aumentar**: esos fragmentos se añaden al prompt.
3. **Generar**: el LLM redacta la respuesta usando ese contexto.

Ventajas: el modelo responde con **nuestros datos**, actualizados, sin reentrenarlo, se puede citar la **fuente** y se reducen las alucinaciones. La contrapartida es que la respuesta solo es tan buena como lo recuperado: **si el dato no existe o no se encuentra, no hay buena respuesta**.

**En Furniro:** por eso el asistente no sabe si un sofá «cabe en 2 metros»: las medidas no existen todavía en el catálogo. El enriquecimiento ataca justo eso. Ver [Datos y políticas](Datos-y-politicas).

---

## ¿Qué es el chunking?

Partir documentos largos en **fragmentos** (*chunks*) antes de indexarlos. Si son demasiado grandes, mezclan temas y la búsqueda pierde precisión; si son demasiado pequeños, pierden el contexto. Hay varias estrategias: por secciones, por tamaño fijo, con solapamiento entre fragmentos…

**En Furniro:** cada sección `## ` de una política es un fragmento (y se parte por párrafos si pasa de 800 caracteres). Cada producto es un documento. Comparar estrategias es uno de los experimentos.

---

## ¿Qué es un agente con herramientas?

Un LLM al que se le describen unas **herramientas** (funciones) y que **decide por sí mismo** cuándo usarlas y con qué argumentos (*function calling*). El programa ejecuta la herramienta, le devuelve el resultado y el modelo sigue: puede llamar a otra o responder.

Frente a un RAG «fijo», que busca siempre de la misma forma, el agente puede elegir **dónde** buscar y **cómo filtrar**: «sofás por menos de 600 €» → `search_products(query="sofá", category="Sofás", max_price=600)`.

**En Furniro:** hay dos herramientas, `search_products` y `search_policies`, y hasta 2 rondas por pregunta. Ver [Arquitectura](Arquitectura#las-herramientas).

---

## ¿Por qué RAG si el catálogo cabe en el prompt?

Con 80 productos, todo el catálogo cabría en el contexto del modelo, sin buscar nada. Es una alternativa real: más sencilla, pero cada pregunta envía muchos más tokens (más **coste** y **latencia**) y no escala a catálogos grandes ni a varias tiendas.

**En Furniro:** compararlo con datos es el experimento del nivel 4. Ver [Evaluación](Evaluacion#experimentos-previstos).

---

## ¿Cómo se evalúa un RAG?

Por partes, porque puede fallar en dos sitios:

- **Retrieval:** ¿encontró los documentos correctos? Se mide con **hit@K** (¿aparece lo esperado entre los K primeros?) y **MRR** (¿en qué posición?).
- **Generación:** ¿la respuesta es fiel a lo recuperado, correcta y cumple las reglas? Se mide con un **LLM como juez** o con herramientas como **Ragas**, revisando a mano una muestra.

Sin un **set de evaluación** fijo no se puede saber si un cambio mejora o empeora: por eso se congela al acabar el día 3.

**En Furniro:** ver [Evaluación](Evaluacion).

---

## ¿Qué es una API?

Una **interfaz** para que un programa use los servicios de otro mediante peticiones bien definidas. Nuestro asistente no es una web: es un servicio que recibe una pregunta en `POST /api/query` y devuelve la respuesta en JSON, para que cualquier tienda lo integre.

**En Furniro:** la tienda de FullStack es el primer cliente. Ver [API e integración](API-e-integracion).
