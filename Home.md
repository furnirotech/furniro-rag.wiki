# Furniro · Asistente de atención al cliente (RAG)

Wiki de **Furnirotech**, el departamento de I+D de Furniro. Aquí está todo lo necesario para arrancar, entender, mejorar y medir el chatbot de atención al cliente que responde sobre el catálogo y las políticas de la tienda.

El asistente se sirve como **API** (`POST /api/query`). Su primer cliente es la tienda del equipo de FullStack, pero la misma API podría venderse a otras tiendas en el futuro, cada una con su catálogo.

## Qué hace hoy

- Indexa en **ChromaDB** los 80 productos del `seed.sql` de FullStack y las políticas de `data/politicas/`.
- Usa **embeddings de la API de Gemini** (`gemini-embedding-001`, multilingüe): no ocupan memoria en el servidor y la API cabe en los 512 MB de Render.
- Funciona como un **agente con herramientas**: el modelo decide cuándo llamar a `search_products` (con filtros de categoría y precio) y a `search_policies`, hasta 2 rondas por pregunta.
- Admite **cualquier proveedor compatible con la API de OpenAI** (Gemini por defecto; Claude, Hugging Face, Ollama, Groq…) cambiando solo el `.env`.
- Expone una **API FastAPI** con API key opcional (`X-API-Key`), CORS configurable y sesiones de conversación.
- Incluye una **demo web** en `http://localhost:8000` y Swagger en `/docs`.
- Mide el retrieval con **hit@K y MRR** (`eval/eval_retrieval.py`).
- Tiene **tests offline** con pytest: el modelo y los embeddings se simulan, así que no gastan cuota.

## Qué responde mal todavía

Preguntas como «¿cabe en un hueco de 2 metros?» o «¿de qué material es?» no tienen respuesta porque **los datos no existen**: las descripciones tienen unas 7 palabras y no hay medidas, materiales ni colores. Enriquecer el catálogo y medir la mejora es el núcleo del proyecto. Ver [Hoja de ruta](Hoja-de-ruta).

## Índice

| Página | Para qué |
|---|---|
| [Conceptos básicos](Conceptos-basicos) | Qué es un chatbot, un LLM, un embedding, un RAG o un agente, aplicado a Furniro |
| [Puesta en marcha](Puesta-en-marcha) | Instalar, configurar el `.env` y arrancar en local |
| [Arquitectura](Arquitectura) | Cómo fluye una pregunta y qué hace cada módulo |
| [API e integración con FullStack](API-e-integracion) | Endpoints, ejemplos con `curl` y cómo integrarlo en la tienda |
| [Datos y políticas](Datos-y-politicas) | El catálogo, lo que le falta, el enriquecimiento y cómo escribir políticas |
| [Evaluación](Evaluacion) | Set de preguntas, métricas y cómo comparar experimentos |
| [Modelos y embeddings](Modelos-y-embeddings) | Cambiar de LLM o de embeddings y qué tener en cuenta |
| [Despliegue en Render](Despliegue-en-Render) | Producción, seguridad y entrega a Ciberseguridad |
| [Desarrollo y flujo de trabajo](Desarrollo-y-flujo-de-trabajo) | Tests, formato, Git, ramas y PRs |
| [Hoja de ruta](Hoja-de-ruta) | Niveles del proyecto, `TODO (students)` y experimentos |
| [Preguntas frecuentes](FAQ) | Errores típicos y cómo resolverlos |
| [Glosario](Glosario) | Definiciones breves de todos los términos |

¿Nuevo en esto? Empieza por [Conceptos básicos](Conceptos-basicos).

## Reglas que el asistente no se salta

1. **No inventar.** Responde solo con lo que devuelven sus herramientas. Si le falta un dato (una medida, un plazo, un precio), lo dice.
2. **Precios con IVA**, como en la tienda. FullStack guarda el precio sin IVA.
3. **Descatalogados y agotados** se identifican como tales.
4. **Derivación a una persona** para pedidos concretos, reclamaciones o lo que no pueda resolver. Las preguntas ajenas a la tienda se rechazan con amabilidad.
