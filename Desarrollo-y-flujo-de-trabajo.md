# Desarrollo y flujo de trabajo

## Convenciones

- **Siempre `uv`**, nunca `pip`: `uv sync` para instalar y `uv add <paquete>` para añadir dependencias.
- Documentación, prompts y textos para el usuario, **en español**. Código y comentarios, **en inglés**.
- Toda la configuración se lee del `.env` en `backend/config.py`; nada de valores escritos a mano en el código.
- Nada de PyTorch ni modelos locales en las dependencias principales: producción tiene 512 MB.

## Tests

```bash
uv sync --group dev
uv run pytest
```

- Están en `backend/tests/` y **no usan red ni API key**.
- `conftest.py` sustituye `embeddings.make_embedding_function` por una función falsa y determinista y aporta `FakeLLM`, que devuelve respuestas guionizadas en formato OpenAI.
- Cubren la API, el generador, el catálogo, los embeddings, los modelos, las herramientas y el almacén vectorial.
- Hay que mantenerlos en verde y añadir los vuestros para cada cambio. Que sigan siendo offline.

## Formato y calidad

```bash
./scripts/format.sh   # modifica ficheros: isort + black, y después flake8 + mypy
./scripts/lint.sh     # solo comprueba, sin tocar nada (útil antes de una PR)
```

Longitud de línea: 88 (black).

## Git y equipo

- Ramas `feature/…` desde `develop`. Las PRs van a `develop`.
- `main` estable: la persona de integración del día mergea `develop` en `main` solo cuando todo funciona.
- **Cada PR la revisa alguien de otro grupo.** Como mínimo, una PR revisada y mergeada por persona.
- **Trabajo en pareja:** quien escribe hace el commit y añade a su pareja al final del mensaje:

  ```
  Co-authored-by: Nombre Apellido <correo@ejemplo.com>
  ```

- Nunca en el repositorio: `.env`, `.venv/`, `backend/chroma_db/` ni ninguna clave.

## Organización

| Grupo | Personas | Se encarga de |
|---|---|---|
| Datos | 3 | Enriquecimiento del catálogo, políticas nuevas y su validación a mano |
| Evaluación | 3 | Set de preguntas, métricas, juez de respuestas y tablas de resultados |
| Asistente | 2 | Herramientas, filtros, prompt de sistema y consultas en vivo a la API de FullStack |
| Plataforma | 2 | Render, seguridad de la API, integración con FullStack y paquete para Ciberseguridad |

- **Rotación:** al cerrar cada nivel, una persona de cada grupo cambia a otro.
- **Reunión diaria de 15 minutos:** qué se cerró, qué bloquea y qué nivel se persigue hoy.
- **Cierre de nivel:** demo corta al profesor.
