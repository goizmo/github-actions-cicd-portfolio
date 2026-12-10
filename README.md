# CI/CD with GitHub Actions

Laboratorio de integración continua y publicación de una imagen Docker para una API pequeña en Python. El [workflow](.github/workflows/ci-cd.yml) separa la validación del código de la publicación en GitHub Container Registry (GHCR).

## Flujo

| Cuándo | Qué hace el workflow |
| --- | --- |
| Push o pull request a `main` | Comprueba que el código compila con `compileall` y ejecuta `pytest`. |
| Push a `main`, si pasa la validación | Construye la imagen Docker y la publica en GHCR. |

El permiso `packages: write` se reserva para el trabajo de publicación. La imagen se etiqueta con el SHA del commit. El repositorio no documenta un linter ni una regla de protección que bloquee la fusión.

## Verificación

- **GitHub Actions:** la [ejecución del commit `c297f82`](https://github.com/goizmo/github-actions-cicd-portfolio/actions/runs/34059219048) completó los trabajos de validación y publicación.
- **Imagen pública:** [paquete en GitHub Container Registry](https://github.com/goizmo/github-actions-cicd-portfolio/pkgs/container/github-actions-cicd-portfolio) con etiqueta `c297f8234166b5cfd5b14603aebc76b6c1ea406c`.
- **Prueba local (10 de diciembre de 2026):** `pytest -q` devolvió `1 passed` para el commit `0b7f140`. Esta comprobación local no volvió a publicar la imagen.

1. En [Actions](../../actions), abre una ejecución y comprueba el resultado de ambos pasos de validación.
2. En un `push` a `main`, comprueba el resultado del trabajo de publicación y que la etiqueta de la imagen corresponda al commit.

## Ejecutar localmente

```powershell
python -m pip install -r requirements.txt
python -m compileall .
pytest
uvicorn app:app --reload
```

Con la API en marcha, consulta `http://localhost:8000/health`.
