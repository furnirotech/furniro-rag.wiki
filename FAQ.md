# Preguntas frecuentes

### `run.sh` dice «Falta el fichero .env»

Copia la plantilla y pon tu clave de Gemini: `cp .env.example .env`. Ver [Puesta en marcha](Puesta-en-marcha).

### Error 429 o «quota exceeded»

Se ha agotado la capa gratuita de Gemini. Los límites van **por proyecto**, no por clave, y los comparten el modelo y los embeddings. Comprueba que cada persona usa su propio proyecto de Google AI Studio y espera un minuto. Los embeddings ya reintentan solos unas cuantas veces.

### Error 400 con Gemini al usar herramientas

Falta la `thought_signature` de Gemini 3+. Si has tocado `ai_generator.py`, asegúrate de reenviar el mensaje del asistente completo, con `model_dump()` (ver [Arquitectura](Arquitectura#detalle-importante-gemini-3-y-thought_signature)).

### Error 404 o «model not found»

El nombre de `LLM_MODEL` no existe o ha cambiado. Cópialo exacto desde la consola del proveedor.

### He cambiado datos o políticas y el bot no se entera

El índice no se reconstruye solo al cambiar los datos (solo si está vacío o cambian los embeddings). Ejecuta:

```bash
uv run python backend/ingest.py
```

### `eval_retrieval.py` dice que el índice está vacío

Construye el índice antes: `uv run python backend/ingest.py`.

### `401 API key inválida o ausente`

Hay `API_KEY` en el `.env` y la petición no envía la misma en la cabecera `X-API-Key`. En local puedes dejar `API_KEY` vacía.

### La tienda no puede llamar a la API (error de CORS en el navegador)

Añade la URL exacta de la tienda (con protocolo y puerto) a `CORS_ORIGINS`, separada por comas, y reinicia.

### La primera petición en Render tarda mucho

El plan gratuito apaga el servicio sin uso y, al despertar, reconstruye el índice. Haz una petición a `/health` antes de la demo.

### `EMBEDDING_PROVIDER=sentence-transformers needs PyTorch`

Instala el extra: `uv sync --extra local-embeddings`. Solo para experimentos en local, no en Render.

### El bot dice que no sabe las medidas de un producto

Es lo correcto mientras no exista el enriquecimiento: no debe inventar. Ver [Datos y políticas](Datos-y-politicas#enriquecimiento-del-catálogo).

### ¿Por qué el precio y el stock no están en el embedding?

Porque cambian a menudo. Van en los metadatos y, idealmente, deberían consultarse en vivo en la API de FullStack.

### ¿Cómo sé qué productos o políticas ha usado para responder?

En el campo `sources` de la respuesta de `/api/query`. En los logs del servidor también aparece cada llamada a herramienta con sus argumentos.
