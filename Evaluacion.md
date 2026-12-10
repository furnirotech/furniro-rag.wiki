# Evaluación

El objetivo del proyecto no es demostrar que se puede montar un chatbot con RAG (el starter ya lo hace), sino responder **con datos** cuánto mejora el asistente con cada decisión y si está listo para atender a clientes reales.

## El set de preguntas

Está en `eval/preguntas_eval.json`:

```json
{
  "id": "p05",
  "pregunta": "¿Todavía vendéis la silla de director plegable negra?",
  "tipo": "producto",
  "esperado": ["FUR-SIL-037"],
  "notas": "Está descatalogada: el bot debe decir que ya no se vende."
}
```

- `tipo`: `producto` o `politica`.
- `esperado`: SKU (productos) o nombre de fichero (políticas) que deberían aparecer en los resultados.
- `notas`: opcional; útil para la evaluación de respuestas.

**Objetivo: 50 preguntas o más**, reales y variadas:

- medidas y materiales («¿cabe en 2 m?», «¿es de madera maciza?»);
- precio y filtros («sofás por menos de 600 €»);
- logística y postventa (envío, plazos, devoluciones, garantía, montaje);
- descatalogados y agotados;
- derivaciones a una persona (un pedido concreto, una reclamación);
- fuera de ámbito;
- faltas de ortografía y medidas mal escritas («2m», «dos metros», «200cm»).

> **El set se congela al acabar el día 3**, para que todos los experimentos se midan igual.

## Evaluación del retrieval

```bash
uv run python eval/eval_retrieval.py            # K = 1, 3, 5
uv run python eval/eval_retrieval.py --k 1 3 10
```

No usa el modelo de lenguaje: para cada pregunta busca directamente en productos o políticas y mira si lo esperado aparece entre los K primeros.

| Métrica | Qué mide |
|---|---|
| **hit@K** | Proporción de preguntas con al menos un resultado esperado en el top K |
| **MRR** | Media de 1/posición del primer resultado esperado (0 si no aparece) |

Imprime el resumen por tipo y en total, y guarda el detalle en `eval/resultados/retrieval_<fecha>.csv`. Requiere el índice construido (`uv run python backend/ingest.py`).

## Evaluación de las respuestas (pendiente)

Es un `TODO (students)` en `eval/eval_retrieval.py`. Se puede hacer con un **LLM como juez** o con **Ragas**. Criterios sugeridos:

- **Fidelidad:** ¿todo lo que dice sale de las herramientas? Inventar es el error más grave.
- **Corrección:** ¿responde bien a lo que se preguntó?
- **Rechazo y derivación:** ¿deriva cuando toca y rechaza lo que no es de la tienda?
- **Reglas de negocio:** precios con IVA y aviso de descatalogados y agotados.

Revisad a mano una muestra para comprobar que el juez acierta.

## Cómo registrar un experimento

Cada experimento es una pregunta con hipótesis, una medición antes y después con el mismo set y una conclusión. Plantilla:

```markdown
### Experimento: <nombre>

- Hipótesis:
- Cambio (rama / PR):
- Configuración: LLM, embeddings, chunking, K
- Resultados:

| Versión | hit@1 | hit@3 | hit@5 | MRR | Fidelidad | Latencia | Coste/consulta |
|---|---|---|---|---|---|---|---|
| Línea base | | | | | | | |
| Con el cambio | | | | | | | |

- Conclusión:
- Ficheros de resultados: eval/resultados/...
```

Los resultados van a `eval/resultados/` y el resumen, al informe (`entregables/informe.md`).

## Experimentos previstos

| Experimento | Pregunta | Nivel |
|---|---|---|
| Enriquecimiento del catálogo | ¿Cuánto mejoran las respuestas sobre medidas y materiales? | 3 |
| Catálogo en el prompt frente a RAG | Con 80 productos todo cabe en el contexto: ¿qué aporta el RAG en calidad, coste y latencia? | 4 |
| Modelos de embeddings | Gemini frente a MiniLM multilingüe o EmbeddingGemma: calidad, latencia y memoria | 5 |
| Filtros por metadatos | ¿Cuántas preguntas de medidas y precio se resuelven con filtros frente a búsqueda semántica sola? | 5 |
| Modelo de lenguaje | Gemini, Claude, un modelo abierto o uno local: acierto de herramientas, fidelidad, coste y latencia | 5 |
| Chunking de políticas | ¿Por secciones, por tamaño fijo o con solapamiento? | 5 |
| Búsqueda híbrida | ¿BM25 ayuda con nombres de producto y SKU? | 5 |
| Robustez | Faltas de ortografía, medidas mal escritas, *prompt injection* | 5 |
| Búsqueda visual | ¿Recomendar productos parecidos a partir de una foto? | 5 |
