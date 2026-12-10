# Hoja de ruta

El alcance se divide en cinco niveles acumulativos. **El nivel 3 es el mínimo, el 4 es lo esperado y el 5 suma como extra.** Un nivel está cerrado cuando se cumple su «hecho cuando» y está mergeado en `main`. Si el tiempo aprieta, se recorta por arriba sin dejar nada a medias.

## Nivel 1 · Línea base (día 1)

*Hecho cuando:* el starter funciona en el equipo de cada persona y la línea base está medida y guardada.

- [ ] Repositorio del equipo con `develop` y `main`
- [ ] Cada persona con su proyecto y API key de Gemini, y el starter arrancado en local
- [ ] Primeras 30 preguntas de evaluación, etiquetadas por tipo
- [ ] Línea base: `eval_retrieval.py` y una revisión a mano de las respuestas, en `eval/resultados/`

## Nivel 2 · En producción (día 2)

*Hecho cuando:* FullStack puede llamar a la API en Render con su clave y recibe respuestas.

- [ ] API en Render con `API_KEY` y `CORS_ORIGINS`
- [ ] Rate limit por clave y errores 500 genéricos
- [ ] Al menos 4 políticas nuevas: devoluciones, garantía, plazos de entrega y montaje
- [ ] Reunión con FullStack: URLs de su API, API keys y dónde va el chat

## Nivel 3 · Catálogo enriquecido y medido (días 3 y 4)

*Hecho cuando:* hay una tabla antes/después del enriquecimiento con el set de evaluación cerrado.

- [ ] Medidas (ancho, fondo y alto en cm), material y color de todo el catálogo activo, con origen documentado y una muestra validada a mano
- [ ] Herramienta de productos con filtros por medidas, precio y material *(precio: hecho)*
- [ ] Set de 50+ preguntas, cerrado al acabar el día 3
- [ ] Evaluación de respuestas con un LLM como juez (o Ragas) y una muestra revisada a mano
- [ ] Experimento: antes y después del enriquecimiento

## Nivel 4 · Integrado (día 5)

*Hecho cuando:* el chat funciona en la tienda de FullStack (o con `curl` contra producción) y Ciberseguridad tiene su paquete.

- [ ] Precio y stock en vivo desde la API de FullStack
- [ ] Integración en la tienda, o demo con `curl`
- [ ] Paquete de entrega a Ciberseguridad
- [ ] Experimento: catálogo en el prompt frente a RAG

## Nivel 5 · Extras

- [ ] Experimentos opcionales (ver [Evaluación](Evaluacion#experimentos-previstos))
- [ ] Herramienta de estado de pedido con el token del cliente (`GET /orders/mine`)
- [ ] Multi-tenant: una segunda tienda de prueba con su catálogo y su clave

## Puntos de extensión en el código

Buscad `TODO (students)`:

| Dónde | Qué |
|---|---|
| `backend/models.py` · `Product.to_document()` | Añadir los atributos enriquecidos al texto del embedding |
| `backend/vector_store.py` · `VectorStore` | Filtros por medidas, material y color con `$lte`, `$gte` y `$and` |
| `backend/search_tools.py` · `ProductSearchTool` | Nuevos parámetros de filtro para el modelo (`max_width_cm`, `material`…) |
| `backend/search_tools.py` · `_format_results` | Precio y stock en vivo desde la API de FullStack |
| `backend/catalog.py` | Leer el catálogo de la API de FullStack en lugar del seed |
| `backend/catalog.py` · `load_policy_chunks` | Comparar estrategias de chunking |
| `eval/eval_retrieval.py` | Evaluar las respuestas generadas (fidelidad, corrección, derivación) |

## Entregables

1. Repositorio en GitHub, reproducible, con `.env.example`, `.gitignore` y README del equipo.
2. Datos enriquecidos y documentados.
3. Asistente como API protegida con API key, integrado o integrable en la tienda.
4. Set de 50+ preguntas con evaluación de retrieval y de respuestas.
5. Informe en `entregables/informe.md`: hipótesis, experimentos, fallos conocidos y recomendación para negocio.
6. Presentación de unos 20 minutos con demo en vivo: una pregunta de medidas, una de política, un descatalogado y una derivación.
