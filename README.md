# CI/CD with GitHub Actions

Pipeline de ejemplo para una API Python pequeña. Cada push ejecuta calidad y tests; cada cambio a `main` construye una imagen Docker y la publica en GitHub Container Registry.

## Flujo

```text
Push/PR -> lint + tests -> build Docker -> publish GHCR (solo main)
```

## Ejecutar localmente

```powershell
python -m pip install -r requirements.txt
pytest
uvicorn app:app --reload
```

La API responde en `http://localhost:8000/health`.

## Qué revisar en GitHub

- `GITHUB_TOKEN` usa permisos mínimos (`packages: write` solo en el job de publicación).
- El pipeline bloquea el merge si fallan tests o lint.
- La imagen se etiqueta con el SHA del commit.
- No se guardan secretos en el código.
