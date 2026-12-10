# Modelos y embeddings

## Cambiar de modelo de lenguaje

El cliente usa la API de OpenAI, así que cualquier proveedor compatible vale cambiando solo tres variables del `.env`:

| Proveedor | `LLM_BASE_URL` | `LLM_MODEL` (ejemplo) |
|---|---|---|
| Gemini (por defecto) | `https://generativelanguage.googleapis.com/v1beta/openai/` | `gemini-3.8-flash` |
| Claude | `https://api.anthropic.com/v1/` | `claude-sonnet-...` |
| Hugging Face | `https://router.huggingface.co/v1` | `Qwen/Qwen3-32B` |
| Ollama (local) | `http://localhost:11434/v1` | `qwen3:8b` (`LLM_API_KEY=ollama`) |

Copia el nombre exacto del modelo desde la consola del proveedor: cambian a menudo.

El modelo tiene que soportar **function calling** (herramientas). Si no lo soporta, nunca buscará en el catálogo y responderá sin datos.

**Gemini 3 o posterior:** cada llamada a herramienta devuelve una `thought_signature` que hay que reenviar tal cual o la API responde 400. `ai_generator.py` ya lo hace (ver [Arquitectura](Arquitectura#detalle-importante-gemini-3-y-thought_signature)).

Comparar modelos con el mismo set de evaluación es uno de los experimentos del proyecto: acierto de herramientas, fidelidad, coste por 1.000 consultas y latencia.

## Cambiar de embeddings

### API de Gemini (por defecto)

```dotenv
EMBEDDING_PROVIDER=gemini
EMBEDDING_MODEL=gemini-embedding-001
EMBEDDING_API_KEY=tu-api-key-de-gemini
```

- Multilingüe: los clientes escriben en español.
- No ocupa memoria en el servidor: cabe en Render free y Starter (512 MB).
- Envía lotes de 100 textos y reintenta brevemente si recibe un 429 (límite de la capa gratuita).

Cualquier API de embeddings compatible con OpenAI sirve cambiando también `EMBEDDING_BASE_URL`.

### Modelos locales (solo para experimentos)

```bash
uv sync --extra local-embeddings
```

```dotenv
EMBEDDING_PROVIDER=sentence-transformers
EMBEDDING_MODEL=paraphrase-multilingual-MiniLM-L12-v2   # o EmbeddingGemma
```

Necesitan PyTorch y alrededor de 1 GB de RAM: **no caben en Render free ni Starter**. No los añadáis a las dependencias principales; viven en el extra `local-embeddings`.

### Al cambiar de embeddings

Cada colección guarda la firma `proveedor:modelo`. Si no coincide con la del `.env`, la colección se borra y **el índice se reconstruye solo al arrancar**. Para forzarlo a mano:

```bash
uv run python backend/ingest.py
```

Recuerda que la cuota de la capa gratuita de Gemini es por proyecto y la comparten el modelo y los embeddings: reconstruir el índice muchas veces seguidas gasta cuota.
