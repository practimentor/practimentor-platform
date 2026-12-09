# 3. Ramas y commits

El equipo usa **GitHub Flow**: una sola rama permanente, `main`, siempre desplegable, y ramas de vida corta para cada tarea.

## Ramas

- `main`: rama principal, protegida. No se hace push directo.
- Una rama por tarea, creada desde `main` y eliminada después de fusionarse.
- Prefijo según el tipo de cambio:

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `feature/` | Nueva funcionalidad | `feature/estado-api` |
| `fix/` | Corrección de un error | `fix/cors-origen` |
| `ci/` | Cambios en workflows | `ci/despliegue-continuo-imagen` |
| `docs/` | Documentación | `docs/readme-integracion-continua` |

## Crear la rama

```bash
git checkout main
git pull
git checkout -b feature/nombre-corto
```

## Commits

Formato: `tipo(alcance): descripción`

- **tipo**: `feat`, `fix`, `ci`, `docs`, `test`.
- **alcance**: el servicio, por ejemplo `web`, `api` o `ai`.
- **descripción**: en minúsculas y en infinitivo, breve.

Ejemplos:

```
feat(web): agregar indicador de estado de la API y pruebas con Vitest
fix(api): restringir orígenes de CORS y validar el encabezado Origin
ci(api): agregar workflow de integración continua con compilación y pruebas
docs: documentar la integración continua en el README
```

Un commit por cambio lógico. Los commits no incluyen archivos con secretos (`.env`).

```bash
git add .
git commit -m "feat(web): agregar landing page"
git push -u origin feature/nombre-corto
```

## Conflictos de fusión

Si GitHub indica conflictos en el Pull Request:

```bash
git fetch origin
git merge origin/main
# editar las zonas marcadas con <<<<<<<, ======= y >>>>>>>
git add .
git commit
git push
```
