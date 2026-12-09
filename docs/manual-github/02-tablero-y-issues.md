# 2. Tablero y issues

Cada actividad del proyecto se registra como un **issue** y se sigue en el tablero **PractiMentor - Tablero de Control** (GitHub Projects de la organización).

## Columnas del tablero (Kanban)

| Columna | Significado |
|---|---|
| Backlog | Actividades pendientes que aún no están listas para comenzar. |
| To Do | Actividades priorizadas y listas para empezar en su sprint. |
| In Progress | Actividades que un integrante está desarrollando. |
| Code Review | Cambios implementados que esperan la revisión de su Pull Request. |
| Done | Actividades completadas y verificadas; si incluyen código, ya están integradas en `main`. |

## Vistas

- **Board**: las actividades organizadas por estado.
- **Table**: responsables, tipo, prioridad, sprint, fecha de inicio, duración y fin.
- **Roadmap**: la programación según los campos Inicio y Fin.

## Cómo registrar una actividad

1. En el repositorio de coordinación, ir a **Issues → New issue**.
2. Completar el issue:
   - **Título**: nombre corto que empieza con un verbo en infinitivo (Implementar, Crear, Configurar).
   - **Descripción**: qué se debe hacer y el resultado esperado, con un checklist de acciones.
   - **Assignee**: la persona responsable.
   - **Labels** y **Milestone**: el sprint correspondiente.
3. Abrir el tablero y completar los campos: **Tipo** (Feature, Bug, Tarea o Documentación), **Prioridad** (Alta, Media o Baja), **Sprint**, **Inicio** y **Duración**.
4. Mover la tarjeta entre columnas a medida que avanza el trabajo.

## Reglas

- Al abrir un Pull Request se enlaza con el issue escribiendo `Closes #N` en la descripción.
- Al fusionar el Pull Request, el issue se cierra y pasa a **Done**.
- El checklist del issue se actualiza al terminar cada punto.
