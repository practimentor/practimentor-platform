# Manual de GitHub de PractiMentor

Guía para gestionar el proyecto en GitHub, desde que una actividad se registra hasta que su cambio queda desplegado. Está escrita para que cualquier integrante nuevo del equipo pueda seguirla sin explicaciones verbales.

## Ruta de gestión

| Paso | Dónde | Archivo |
|---|---|---|
| 1 | Organización y repositorios | [01-organizacion-y-repositorios.md](01-organizacion-y-repositorios.md) |
| 2 | Tablero y issues | [02-tablero-y-issues.md](02-tablero-y-issues.md) |
| 3 | Ramas y commits | [03-ramas-y-commits.md](03-ramas-y-commits.md) |
| 4 | Pull Requests y revisión | [04-pull-requests.md](04-pull-requests.md) |
| 5 | Integración continua (CI) | [05-ci-github-actions.md](05-ci-github-actions.md) |
| 6 | Versiones y despliegue (CD) | [06-cd-y-versiones.md](06-cd-y-versiones.md) |

## Resumen del flujo

1. Se registra la actividad como **issue** y se ubica en el **tablero**.
2. Se crea una **rama de vida corta** desde `main`.
3. Se hacen **commits** con el formato `tipo(alcance): descripción`.
4. Se abre un **Pull Request** hacia `main`.
5. **GitHub Actions** ejecuta el CI. Si falla, se corrige en la misma rama.
6. **Otro integrante** revisa y aprueba. La rama `main` no admite fusiones sin revisión ni CI en verde.
7. Se fusiona a `main` y se elimina la rama.
8. Se publica: tag `v*` para la imagen de la API, sincronización del fork para el frontend y despliegue manual de la API en Render.

## Reglas del equipo

- Nadie hace push directo a `main`: todo cambio entra por Pull Request con revisión.
- El autor de un Pull Request no lo aprueba.
- Las claves, contraseñas y tokens no se suben al repositorio. Se usan variables de entorno, GitHub Secrets y archivos `.env.example` como plantilla.
- Los issues y sus checklists se actualizan al terminar cada actividad, para que el tablero refleje el estado real.
- Las ramas se eliminan después de fusionarse.
