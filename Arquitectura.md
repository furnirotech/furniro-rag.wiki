# Arquitectura

La base viene del proyecto final del curso *Claude Code: A Highly Agentic Coding Assistant* de DeepLearning.AI, adaptada a Furniro. La evaluación y la seguridad de la API vienen del curso Experto en AI Engineering de The Bridge.

## Visión general

```mermaid
flowchart LR
    C[Cliente: tienda FullStack o demo web] -->|POST /api/query + X-API-Key| API[FastAPI · app.py]
    API --> RAG[RAGSystem · rag_system.py]
    RAG --> S[SessionManager · historial]
    RAG --> G[AIGenerator · ai_generator.py]
    G <-->|chat + tools| LLM[(LLM compatible OpenAI · Gemini por defecto)]
    G -->|tool calls| T[ToolManager · search_tools.py]
    T --> P[search_products]
    T --> Q[search_policies]
    P --> V[(ChromaDB · products)]
    Q --> W[(ChromaDB · policies)]
    V & W <-->|embeddings| E[(API de embeddings · gemini-embedding-001)]
```

## Recorrido de una pregunta

1. La tienda (o la demo) envía `POST /api/query` con `query` y, opcionalmente, `session_id`.
2. `security.py` comprueba la cabecera `X-API-Key` si hay `API_KEY` en el `.env`.
3. `RAGSystem.query()` recupera el historial de la sesión (los últimos `MAX_HISTORY` pares).
4. `AIGenerator` llama al modelo con el prompt de sistema, el historial y las definiciones de las herramientas.
5. Si el modelo pide herramientas, `ToolManager` las ejecuta (búsqueda semántica en ChromaDB) y devuelve el texto al modelo. Esto se repite hasta `MAX_TOOL_ROUNDS` veces (2 por defecto).
6. Agotadas las rondas, se hace una última llamada **sin herramientas** para obligar al modelo a responder.
7. Se devuelven `answer`, `sources` (los productos o secciones de política usados) y `session_id`.

## Módulos (`backend/`)

| Fichero | Responsabilidad |
|---|---|
| `app.py` | API FastAPI: `/api/query`, `/api/catalog`, `/api/clear-session`, `/health`. Indexa al arrancar si el índice está vacío y sirve `frontend/` en `/`. |
| `rag_system.py` | Orquestador: crea el índice, registra herramientas, llama al modelo y guarda el historial. |
| `ai_generator.py` | Cliente de chat compatible con OpenAI, prompt de sistema y bucle de herramientas. |
| `search_tools.py` | Herramientas en formato *function calling* de OpenAI y `ToolManager`, que recoge las fuentes. |
| `vector_store.py` | ChromaDB con dos colecciones (`products` y `policies`), distancia coseno y filtros por metadatos. |
| `embeddings.py` | Función de embeddings: API compatible con OpenAI (por defecto) o sentence-transformers en local. |
| `catalog.py` | Lee el `seed.sql` de FullStack y trocea las políticas en markdown. |
| `models.py` | `Product` y `PolicyChunk`. `Product.to_document()` decide qué texto se convierte en embedding. |
| `session_manager.py` | Historial por sesión, en memoria, con identificadores aleatorios (`uuid4`). |
| `security.py` | Comprobación de la API key con `secrets.compare_digest`. |
| `config.py` | Toda la configuración, leída del `.env`. |
| `ingest.py` | Reconstruye el índice desde cero. |

## Las herramientas

### `search_products`

Búsqueda semántica en el catálogo.

| Parámetro | Tipo | Descripción |
|---|---|---|
| `query` | string (obligatorio) | Qué busca el cliente, en lenguaje natural |
| `category` | enum | Una de las categorías del índice (Sillas, Mesas, Sofás, Lámparas, Dormitorio, Decoración) |
| `min_price` | number | Precio mínimo en euros, IVA incluido |
| `max_price` | number | Precio máximo en euros, IVA incluido |

Por cada resultado devuelve nombre, SKU, categoría, precio con IVA y disponibilidad: «en stock (N uds.)», «agotado» o «DESCATALOGADO (ya no se vende)».

### `search_policies`

Búsqueda semántica en las políticas y FAQs. Solo recibe `query` y devuelve los fragmentos con su etiqueta `Título › Sección`.

## El índice vectorial

**Colección `products`:** un documento por producto, con el SKU como id.

- Texto con embedding: `Product.to_document()` → `«{nombre}. Categoría: {categoría}. {descripción}»`.
- Metadatos: `sku`, `product_id`, `name`, `category`, `price_eur` (con IVA), `stock`, `status` y, si existen, `width_cm`, `depth_cm`, `height_cm`, `weight_kg`, `material` y `color`.
- El precio y el stock van en metadatos y **no** en el embedding porque cambian a menudo.

**Colección `policies`:** un fragmento por sección `## ` de cada markdown. Si una sección pasa de `POLICY_CHUNK_SIZE` caracteres, se parte por párrafos. Cada fragmento empieza por `Título — Sección` para que tenga sentido por sí solo. El id es `fichero.md#n`.

**Firma de embeddings:** cada colección guarda `provider:model` en sus metadatos. Si cambias de modelo de embeddings, la colección se borra y el índice se reconstruye solo al arrancar.

## El prompt de sistema

Está en `AIGenerator.SYSTEM_PROMPT`. Resume las reglas del proyecto: usar solo lo que devuelven las herramientas, dar precios con IVA, avisar de descatalogados y agotados, derivar a atención al cliente, rechazar lo que no tenga que ver con la tienda y responder en español, de forma breve y sin mencionar las herramientas.

## Detalle importante: Gemini 3 y `thought_signature`

Con Gemini 3 o posterior, cada llamada a herramienta trae una «firma de razonamiento» (`tool_calls[].extra_content.google.thought_signature`) que hay que reenviar tal cual en la siguiente petición; si no, la API responde con un **error 400**. `AIGenerator._assistant_message()` lo hace reenviando el mensaje con `model_dump()`. Si reescribís el bucle, no lo perdáis.
