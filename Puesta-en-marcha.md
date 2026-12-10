# Puesta en marcha

## Requisitos

- **Python 3.12.10.** Si no lo tienes, `uv` lo instala solo (la versión está en `.python-version`).
- **[uv](https://docs.astral.sh/uv/)** para dependencias y entornos. En este proyecto no se usa `pip`.
- Una **API key de Gemini** propia, que se crea en [Google AI Studio](https://aistudio.google.com).

> **Cada persona con su propio proyecto y su propia API key de Gemini.** Los límites de la capa gratuita van por proyecto, no por clave, y los comparten el modelo de lenguaje y los embeddings. Si el equipo usa el mismo proyecto, os quedaréis sin cuota enseguida.

## Instalación

```bash
git clone https://github.com/furnirotech/furniro-rag.git
cd furniro-rag
uv sync                      # instala las dependencias
cp .env.example .env         # y rellena las claves
```

## Configurar el `.env`

Lo mínimo es poner tu clave de Gemini en dos variables:

```dotenv
LLM_API_KEY=tu-api-key-de-gemini
EMBEDDING_API_KEY=tu-api-key-de-gemini
```

Van separadas para que los embeddings sigan funcionando aunque cambies el modelo de lenguaje a otro proveedor. Si `EMBEDDING_API_KEY` está vacía, se usa `LLM_API_KEY`.

Copia el nombre exacto del modelo (`LLM_MODEL`) desde AI Studio, porque los nombres cambian a menudo.

Todas las variables disponibles:

| Variable | Por defecto | Para qué |
|---|---|---|
| `LLM_BASE_URL` | endpoint OpenAI de Gemini | URL del proveedor del modelo |
| `LLM_API_KEY` | — | Clave del proveedor |
| `LLM_MODEL` | `gemini-3.8-flash` | Modelo de lenguaje |
| `LLM_TEMPERATURE` | `0` | Temperatura |
| `LLM_MAX_TOKENS` | `800` | Longitud máxima de la respuesta |
| `LLM_TIMEOUT_SECONDS` | `30` | Tiempo máximo por llamada |
| `MAX_TOOL_ROUNDS` | `2` | Rondas de herramientas por pregunta |
| `EMBEDDING_PROVIDER` | `gemini` | `gemini` o `sentence-transformers` |
| `EMBEDDING_MODEL` | `gemini-embedding-001` | Modelo de embeddings |
| `EMBEDDING_BASE_URL` | endpoint OpenAI de Gemini | URL de la API de embeddings |
| `EMBEDDING_API_KEY` | `LLM_API_KEY` | Clave de embeddings |
| `MAX_RESULTS` | `5` | Resultados por búsqueda |
| `MAX_HISTORY` | `2` | Pares pregunta/respuesta que se recuerdan por sesión |
| `POLICY_CHUNK_SIZE` | `800` | Tamaño máximo (caracteres) de un fragmento de política |
| `SEED_PATH` | `data/seed.sql` | Catálogo |
| `POLICIES_PATH` | `data/politicas` | Carpeta de políticas |
| `CHROMA_PATH` | `backend/chroma_db` | Dónde se guarda el índice |
| `API_KEY` | vacía | Si está vacía, `/api/query` queda abierta |
| `CORS_ORIGINS` | `*` | Orígenes permitidos, separados por comas |

Todo se lee en `backend/config.py`.

## Arrancar

```bash
./run.sh
# o bien
cd backend && uv run uvicorn app:app --reload --port 8000
```

En Windows sin Git Bash: `cd backend` y `uv run uvicorn app:app --reload --port 8000`.

- Demo web: <http://localhost:8000>
- Documentación de la API (Swagger): <http://localhost:8000/docs>
- Salud del servicio: <http://localhost:8000/health>

La primera vez indexa el catálogo y las políticas, con unas pocas llamadas a la API de embeddings. Las siguientes veces reutiliza el índice de `backend/chroma_db/`.

## Primeras pruebas

Prueba en la demo preguntas de distintos tipos:

- «¿Tenéis sofás de lino?» (producto)
- «¿Cuánto cuesta el envío?» (política)
- «¿Todavía vendéis la silla de director plegable negra?» (producto descatalogado)
- «¿Cabe en un hueco de 2 metros?» (aún no lo sabe: falta el enriquecimiento)
- «¿Quién ganó el mundial?» (fuera de ámbito: debe rechazarla con amabilidad)

## Comandos útiles

```bash
uv run python backend/ingest.py          # reconstruye el índice
uv run python eval/eval_retrieval.py     # evalúa el retrieval (K = 1, 3, 5)
uv sync --group dev && uv run pytest     # tests
./scripts/format.sh                      # isort + black + flake8 + mypy
```

Siguiente: [Arquitectura](Arquitectura).
