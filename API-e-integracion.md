# API e integración con FullStack

**FullStack es nuestro primer cliente, y se le trata como tal.** No compartimos base de datos: ellos exponen su catálogo por su API y nosotros exponemos el asistente por la nuestra.

La documentación interactiva está siempre en `/docs` (Swagger).

## Endpoints

| Método | Ruta | API key | Qué hace |
|---|---|---|---|
| `POST` | `/api/query` | Sí, si hay `API_KEY` | Responde una pregunta y mantiene la conversación |
| `GET` | `/api/catalog` | No | Número de productos, fragmentos de política y categorías indexadas |
| `POST` | `/api/clear-session` | No | Borra el historial de una sesión |
| `GET` | `/health` | No | Comprobación de vida: `{"status": "ok"}` |
| `GET` | `/` | No | Demo web |

### `POST /api/query`

Petición:

```json
{
  "query": "¿Tenéis sofás de lino?",
  "session_id": null
}
```

- `query`: entre 1 y 1.000 caracteres.
- `session_id`: `null` en la primera pregunta. Para seguir la conversación, se reenvía el que devolvió la respuesta anterior.

Respuesta:

```json
{
  "answer": "Sí, tenemos el Sofá Asgaard...",
  "sources": ["Sofá Asgaard (FUR-SOF-011)"],
  "session_id": "3f2a..."
}
```

`sources` lista los productos (`Nombre (SKU)`) o las secciones de política (`Título › Sección`) consultados.

Errores:

| Código | Cuándo |
|---|---|
| `401` | Falta la cabecera `X-API-Key` o no coincide |
| `422` | `query` vacía, de más de 1.000 caracteres o cuerpo mal formado |
| `500` | Fallo al generar la respuesta (por ejemplo, el proveedor del modelo no responde) |

> ⚠️ Ahora mismo el `500` incluye el texto de la excepción. Antes de desplegar hay que cambiarlo por un mensaje genérico (ver [Despliegue en Render](Despliegue-en-Render)).

### Ejemplo con `curl`

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <API_KEY del .env>" \
  -d '{"query": "¿Tenéis sofás de lino?", "session_id": null}'
```

Seguir la conversación:

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <API_KEY>" \
  -d '{"query": "¿Y cuánto cuesta?", "session_id": "<session_id anterior>"}'
```

Borrar la conversación:

```bash
curl -X POST http://localhost:8000/api/clear-session \
  -H "Content-Type: application/json" \
  -d '{"session_id": "<session_id>"}'
```

### Ejemplo en JavaScript (para la tienda)

```js
let sessionId = null;

async function preguntar(texto) {
  const res = await fetch(`${ASSISTANT_URL}/api/query`, {
    method: "POST",
    headers: { "Content-Type": "application/json", "X-API-Key": ASSISTANT_KEY },
    body: JSON.stringify({ query: texto, session_id: sessionId }),
  });
  if (!res.ok) throw new Error(`Asistente: ${res.status}`);
  const data = await res.json();
  sessionId = data.session_id;
  return data; // { answer, sources, session_id }
}
```

## Checklist antes de dársela a FullStack

- [ ] `API_KEY` configurada (una por entorno; otra distinta para Ciberseguridad).
- [ ] `CORS_ORIGINS` con las URLs de su tienda (staging y producción), separadas por comas, en lugar de `*`.
- [ ] Rate limit por clave.
- [ ] Errores 500 con un mensaje genérico.
- [ ] URL de producción en Render y una petición de calentamiento antes de cada demo.

## Lo que hay que acordar con FullStack

- Dónde va el chat en la tienda y quién lo maqueta.
- La API key de cada entorno.
- Las URLs de su tienda para `CORS_ORIGINS`.
- Las URLs de staging y producción de **su** API.

**No hay que esperar a FullStack:** se trabaja con el `seed.sql` del repo. Si su API no está lista a tiempo, la integración se demuestra con la demo web y una llamada con `curl`.

## La API de FullStack (para precio y stock en vivo)

| Endpoint | Devuelve |
|---|---|
| `GET /api/v1/products?page=1` | Productos a la venta, de 16 en 16: `id`, nombre, descripción, precio, stock e imagen principal. Sin SKU ni categoría. |
| `GET /api/v1/products/:id` | Detalle de un producto a la venta, con `sku` y categoría. |
| `GET /api/v1/categories` | Las categorías. |

Comprobad la forma exacta de las respuestas en su Swagger antes de programar contra ella. El `product_id` de nuestros metadatos coincide con el `id` de su API.
