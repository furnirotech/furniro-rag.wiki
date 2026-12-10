# Datos y políticas

| Ruta | Qué es |
|---|---|
| `data/seed.sql` | Copia del seed de FullStack ([`furniro-bootcamp-fullstack/database/seed.sql`](https://github.com/migueldonaire/furniro-bootcamp-fullstack/tree/main/database), licencia MIT). De aquí salen los productos y sus categorías. |
| `data/politicas/` | Políticas y FAQs de la tienda en markdown. Cada `## ` es una sección y se indexa como un fragmento. |

## El catálogo

- **80 productos**: 74 a la venta y 6 descatalogados (`status = INACTIVE`).
- **6 categorías**: Sillas, Mesas, Sofás, Lámparas, Dormitorio y Decoración.
- Cada producto tiene nombre, una descripción corta (unas 7 palabras), SKU (`FUR-XXX-NNN`), precio **sin IVA** (`base_price`), IVA (`tax_rate`), stock y estado.
- **No hay medidas, materiales, colores, peso ni montaje.** Eso hay que añadirlo (enriquecimiento).
- Las fotos están en el repo de FullStack (`database/images/`) y sus URLs, en la tabla `product_images` del seed.

### Precio que ve el cliente

FullStack guarda el precio sin IVA. El cliente ve:

```
precio_con_iva = base_price × (1 + tax_rate / 100)
```

`Product.price_with_vat` lo calcula y es lo que se guarda en el metadato `price_eur`. El asistente da siempre precios con IVA.

### Una foto fija

El seed es una **foto fija** del catálogo. Si FullStack lo cambia, hay que volver a copiarlo o, mejor, leerlo de su API (`TODO (students)` en `catalog.py`). El precio y el stock en vivo deberían venir de su API en el momento de la pregunta (`TODO (students)` en `search_tools.py`).

## Enriquecimiento del catálogo

Es la primera tarea de Data Science del proyecto: sin estos datos, preguntas como «¿cabe en un hueco de 2 metros?» no se pueden responder.

`Product` ya tiene los campos preparados:

| Campo | Tipo | Notas |
|---|---|---|
| `width_cm`, `depth_cm`, `height_cm` | float | Ancho, fondo y alto en cm |
| `weight_kg` | float | Peso |
| `materials` | lista | El primero es el principal |
| `colors` | lista | El primero es el predominante |

Y `VectorStore` ya guarda estos valores como metadatos filtrables cuando existen (`material` y `color` guardan solo el primero, porque Chroma no admite listas ni `None`).

**Lo que falta:**

1. Crear `data/enriquecimiento.csv` (una fila por SKU) y cargarlo en `catalog.py` al construir los `Product`.
2. Añadir los atributos al texto de `Product.to_document()` para que entren en el embedding.
3. Añadir filtros por medidas y material a `search_products` y a `VectorStore.search_products` (operadores `$lte`, `$gte` y `$and` de Chroma). Los filtros de precio (`min_price`, `max_price`) ya están.
4. Reconstruir el índice: `uv run python backend/ingest.py`.
5. Medir antes y después con el mismo set de evaluación (ver [Evaluación](Evaluacion)).

**Documentad el origen de cada dato** (de dónde sale, con qué criterio se estimó) y **validad a mano una muestra**. Ambas cosas cuentan en la nota.

## Políticas

Políticas actuales:

| Fichero | Contenido |
|---|---|
| `pedidos-y-envios.md` | Coste del envío, precios e IVA, estados de un pedido, cancelación, devoluciones y garantía |
| `entrega-y-montajes.md` | Plazos de entrega, retrasos, agotados, dónde se entrega, montaje y herramientas |

Datos de la tienda que **no** se pueden contradecir:

- Envío fijo de **8 €** con IVA, por pedido, sin depender del tamaño ni del número de productos.
- Precios con IVA (21 %).
- Estados de un pedido: Pendiente → Enviado → Entregado.

### Cómo escribir una política nueva

```markdown
# Título del documento

## Una pregunta o tema por sección

Texto autocontenido: que se entienda sin leer el resto del documento.
Repite el dato clave (8 €, plazos...) si hace falta.
```

- Un fichero `.md` por tema dentro de `data/politicas/`. Los `README.md` se ignoran.
- La primera línea `# ` es el título; cada `## ` es un fragmento del índice.
- Titula las secciones como las preguntaría un cliente («Cuánto tarda en llegar un sofá»): ayuda al retrieval.
- Secciones de menos de 800 caracteres (`POLICY_CHUNK_SIZE`); si son más largas se parten por párrafos.
- Pendientes de escribir o ampliar: devoluciones, garantía, pagos, cuidado de materiales…
- Tras añadir o cambiar una política: `uv run python backend/ingest.py` y añade preguntas al set de evaluación.
