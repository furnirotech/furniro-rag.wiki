# Glosario

Definiciones breves. Las explicaciones más completas están en [Conceptos básicos](Conceptos-basicos).

| Término | Definición |
|---|---|
| **Agente** | LLM que decide qué herramientas usar y con qué argumentos para resolver una tarea. [Más](Conceptos-basicos#qué-es-un-agente-con-herramientas) |
| **Alucinación** | Respuesta inventada por el modelo que suena convincente pero no está respaldada por datos. El error más grave del proyecto. |
| **API** | Interfaz para que un programa use los servicios de otro. La nuestra es `POST /api/query`. [Más](API-e-integracion) |
| **API key** | Clave secreta que identifica a quien llama a una API. Nosotros la pedimos en la cabecera `X-API-Key`. |
| **BM25** | Algoritmo clásico de búsqueda por palabras clave. Útil para nombres exactos y SKU. |
| **Búsqueda híbrida** | Combinar búsqueda semántica (embeddings) y por palabras clave (BM25). |
| **Búsqueda semántica** | Búsqueda por significado, comparando embeddings, en lugar de por palabras exactas. |
| **ChromaDB** | La base de datos vectorial que usamos. Guarda el índice en `backend/chroma_db/`. |
| **Chunk / fragmento** | Trozo de un documento que se indexa por separado. [Más](Conceptos-basicos#qué-es-el-chunking) |
| **Chunking** | Estrategia para partir documentos en fragmentos. |
| **Contexto / ventana de contexto** | Todo el texto que el modelo recibe en una llamada y su tamaño máximo en tokens. |
| **CORS** | Mecanismo del navegador que decide qué webs pueden llamar a una API. Se configura con `CORS_ORIGINS`. |
| **Derivación** | Pasar el caso a una persona de atención al cliente cuando el bot no puede resolverlo. |
| **Descatalogado** | Producto con `status = INACTIVE`: ya no se vende y el bot debe decirlo. |
| **Distancia / similitud coseno** | Medida de cercanía entre dos vectores según el ángulo que forman. |
| **Embedding** | Vector numérico que representa el significado de un texto. [Más](Conceptos-basicos#qué-es-un-embedding) |
| **Enriquecimiento** | Añadir al catálogo los datos que le faltan: medidas, materiales, colores… [Más](Datos-y-politicas#enriquecimiento-del-catálogo) |
| **Experimento** | Cambio con hipótesis, medición antes y después con el mismo set y una conclusión. |
| **Fidelidad (*faithfulness*)** | Grado en que la respuesta se apoya solo en la información recuperada. |
| **Filtro por metadatos** | Restricción exacta sobre los metadatos de una búsqueda (precio ≤ 600, categoría = Sofás). |
| **Function calling / tool calling** | Capacidad del LLM de pedir que se ejecute una función con argumentos concretos. |
| **Hit@K** | Proporción de preguntas en las que algún resultado esperado aparece entre los K primeros. |
| **Índice** | Conjunto de documentos ya convertidos en embeddings y guardados en la base vectorial. Se reconstruye con `backend/ingest.py`. |
| **Ingesta** | Proceso de cargar los datos, trocearlos, calcular los embeddings e indexarlos. |
| **IVA** | Impuesto del 21 %. FullStack guarda precios sin IVA; el bot siempre los da con IVA. |
| **Latencia** | Tiempo que tarda en llegar la respuesta. |
| **LLM** | Modelo de lenguaje grande (Gemini, Claude, GPT…). [Más](Conceptos-basicos#qué-es-un-llm) |
| **LLM como juez** | Usar un LLM para puntuar respuestas de otro según unos criterios. |
| **Metadatos** | Datos estructurados que acompañan a cada documento del índice (SKU, precio, stock, estado…). |
| **MRR** | *Mean Reciprocal Rank*: media de 1/posición del primer resultado correcto. 1 = siempre el primero. |
| **Multi-tenant** | Una misma API sirviendo a varias tiendas, cada una con sus datos y su clave. |
| **Prompt** | Texto de entrada que recibe el modelo. |
| **Prompt de sistema** | Instrucciones fijas que definen el papel y las reglas del asistente. [Más](Conceptos-basicos#qué-es-un-prompt-y-un-prompt-de-sistema) |
| **Prompt injection** | Ataque que intenta que el modelo ignore sus reglas mediante texto malicioso en la pregunta. |
| **RAG** | *Retrieval-Augmented Generation*: buscar información relevante y dársela al modelo para que responda con ella. [Más](Conceptos-basicos#qué-es-un-rag) |
| **Ragas** | Librería para evaluar sistemas RAG (fidelidad, relevancia…). |
| **Rate limit** | Límite de peticiones por unidad de tiempo, para evitar abusos y gasto excesivo. |
| **Retrieval** | Fase de recuperación: buscar los documentos relevantes para una pregunta. |
| **Seed** | `data/seed.sql`: copia fija de los datos de ejemplo de la base de datos de FullStack. |
| **Sesión** | Conversación identificada por un `session_id`, que permite recordar preguntas anteriores. |
| **SKU** | Código único de producto, con el formato `FUR-XXX-NNN`. |
| **Swagger** | Documentación interactiva de la API, disponible en `/docs`. |
| **Temperatura** | Parámetro que controla la aleatoriedad del modelo. Usamos 0 para respuestas estables. |
| **thought_signature** | Firma que Gemini 3+ añade a las llamadas a herramientas y que hay que reenviar tal cual. |
| **Token** | Unidad de texto que procesa el modelo (aproximadamente, un trozo de palabra). Se paga por token. |
| **Top K** | Los K resultados más parecidos de una búsqueda. Por defecto, `MAX_RESULTS = 5`. |
| **Vector** | Lista de números. Un embedding es un vector. |
