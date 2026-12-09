# 5. Integración continua (CI) con GitHub Actions

Cada servicio tiene su propio workflow de CI en `.github/workflows/ci.yml`. Se ejecuta en cada Pull Request hacia `main` y en cada push a `main`, en un runner `ubuntu-latest` con un entorno limpio. Si cualquier paso falla, el workflow termina en rojo y el cambio no se puede fusionar.

## Workflows por servicio

| Servicio | Job | Qué verifica |
|---|---|---|
| `practimentor-web` | `lint-y-build` | `npm ci`, ESLint (`npm run lint`), build de Next.js (`npm run build`) y pruebas con Vitest (`npm test`). |
| `practimentor-api-core` | `compilar-y-probar` | `dotnet restore`, compilación con advertencias como error (`-warnaserror`) y pruebas (`dotnet test`). |
| `practimentor-ai` | `pruebas` | `uv sync --locked`, revisión de estilo con Ruff y pruebas con pytest. |

## Cómo ver el resultado

1. En el Pull Request, abrir **Conversation** y bajar hasta el recuadro de estado: **All checks have passed** significa CI en verde.
2. Para ver el detalle, pulsar **Details** o abrir la pestaña **Actions** del repositorio y elegir la ejecución. Cada paso aparece con ✓ o ✗.

## Si el CI falla

1. Abrir **Details** y leer el paso que falló.
2. Reproducir el error en local (comandos abajo).
3. Corregir en la misma rama y hacer push: el CI corre de nuevo.

## Reproducir el CI en local

Frontend:

```bash
npm ci
npm run lint
npm run build
npm test
```

API core:

```bash
dotnet restore tests/Academic.Api.Tests
dotnet build Academic.Api.csproj --no-restore -warnaserror
dotnet test tests/Academic.Api.Tests
```

Servicio de IA:

```bash
uv sync --locked
uv run ruff check .
uv run pytest -q
```
