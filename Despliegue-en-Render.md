# Despliegue en Render

Objetivo del nivel 2: que FullStack pueda llamar a nuestra API en Render con su clave y reciba respuestas.

## Configuración del servicio

| Campo | Valor |
|---|---|
| Tipo | Web Service (Python) |
| Build command | `pip install uv && uv sync --frozen` |
| Start command | `cd backend && uv run uvicorn app:app --host 0.0.0.0 --port $PORT` |
| Plan | Free o Starter (512 MB) |

Variables de entorno: las mismas del `.env` (ver [Puesta en marcha](Puesta-en-marcha#configurar-el-env)). En producción, como mínimo:

- `LLM_API_KEY` y `EMBEDDING_API_KEY` de un **proyecto de Gemini solo para producción**, con límite de gasto o en la capa gratuita.
- `API_KEY`: obligatoria en producción.
- `CORS_ORIGINS`: las URLs de la tienda de FullStack, no `*`.

**Nunca** subáis el `.env` al repositorio.

## La base vectorial va dentro del servicio

ChromaDB guarda el índice en `backend/chroma_db/`, en el mismo servicio que la API; no se publica aparte. En el plan gratuito el disco no es persistente, así que **el índice se reconstruye solo al arrancar** a partir del `seed.sql` y de las políticas del repo, en unos segundos.

Como el servicio se apaga tras un rato sin uso, la primera petición tarda más. **Haced una petición de calentamiento** antes de la demo y de las pruebas de Ciberseguridad:

```bash
curl https://<vuestro-servicio>.onrender.com/health
```

Una base vectorial externa (Chroma Cloud o Supabase con pgvector) solo haría falta con un catálogo mucho mayor o un multi-tenant real.

## Antes de desplegar

- [ ] `API_KEY` y `CORS_ORIGINS` configurados.
- [ ] **Rate limit por clave.** El starter no limita la frecuencia de peticiones (el sprint 15 del curso Experto en AI Engineering trae un ejemplo).
- [ ] **Errores 500 genéricos.** Ahora `app.py` devuelve `f"Error al generar la respuesta: {e}"`: hay que quitar el texto de la excepción y dejarlo solo en los logs.
- [ ] Tests en verde (`uv run pytest`).
- [ ] Ninguna dependencia pesada (PyTorch) en las dependencias principales.

## Entrega a Ciberseguridad (nivel 4)

Sin este paquete no pueden empezar:

| Qué | Detalle |
|---|---|
| URL de producción | La API en Render, accesible desde fuera. `localhost` no vale. |
| Documentación | URL de `/docs` y un ejemplo con `curl`. |
| API key de pruebas | Solo para ellos, distinta de la de FullStack, revocable. |
| Alcance | Dentro: `/api/query`, `/api/catalog`, `/api/clear-session` y `/health`. Fuera: la API de FullStack, el proveedor del modelo y nuestros equipos. |
| Límite de coste | Proyecto de Gemini solo para producción y el rate limit configurado. |
| Controles existentes | API key en `X-API-Key`, CORS restringido, preguntas de 1 a 1.000 caracteres, sesiones con id aleatorio, ningún dato personal en el índice. |
| Ventana y contacto | Fechas, persona de contacto y dónde reportar hallazgos. |
| Cómo restaurar | `uv run python backend/ingest.py` (o reiniciar el servicio). |

Riesgos en los que pedirles que se centren:

- **Prompt injection:** que ignore sus reglas, revele el prompt de sistema, invente precios o hable de temas ajenos.
- **Abuso de coste:** ráfagas que agoten la cuota del modelo.
- **Acceso y cabeceras:** sin clave, con clave falsa u orígenes no permitidos.
- **Entradas extremas:** vacías, muy largas, con caracteres raros o en otro idioma.
- **Fugas en los errores:** texto de excepciones en las respuestas.
