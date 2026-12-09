# 4. Pull Requests y revisión

Todo cambio llega a `main` mediante un Pull Request (PR) con revisión.

## Protección de `main`

La rama `main` está protegida con el ruleset **«Proteccion main»** (Settings → Rules → Rulesets), en estado *Active*. Exige:

- **Require a pull request before merging**: sin PR no se fusiona; el PR necesita al menos 1 aprobación.
- **Require status checks to pass**: el CI debe estar en verde.
- **Block force pushes**: no se reescribe el historial.
- **Restrict deletions**: no se puede borrar la rama.

La única excepción es el rol de administrador del repositorio, limitada a Pull Requests (aparece la casilla *Merge without waiting for requirements to be met*). **No se usa** salvo emergencia acordada por el equipo.

## Abrir un Pull Request

1. Subir la rama: `git push -u origin feature/nombre-corto`.
2. En GitHub, pulsar **Compare & pull request**.
3. Base: `main`. Escribir un título con el formato de commit y una descripción breve.
4. Enlazar el issue con `Closes #N`.
5. Solicitar la revisión de otro integrante (**Reviewers**).
6. Esperar el resultado del CI (ver [05-ci-github-actions.md](05-ci-github-actions.md)).

## Revisar un Pull Request

El revisor **no** es el autor. Pasos:

1. Abrir la pestaña **Files changed** y leer el diff.
2. Comprobar en **Conversation** que el check de CI esté en verde.
3. Si el PR tiene vista previa (Vercel), abrirla con **Visit Preview** y probar el cambio.
4. Pulsar **Submit review** y elegir:
   - **Approve**: el cambio está bien.
   - **Request changes**: hay que corregir algo antes de fusionar. Explicar qué y por qué.
   - **Comment**: observaciones sin aprobar ni bloquear.

### Qué se revisa

- Que el cambio haga lo que dice el PR y no más (diff limpio, sin ruido).
- Que no haya claves ni datos sensibles.
- Que las decisiones de seguridad sean razonables (por ejemplo, orígenes permitidos en CORS).
- Que existan pruebas cuando corresponde.

### Ciclo de revisión

Si se pidieron cambios: el autor corrige en la misma rama y hace push, el CI se ejecuta de nuevo y el revisor vuelve a entrar para pulsar **Approve**. La revisión de *Request changes* no se quita sola.

Ejemplo: en el PR #6 de `practimentor-api-core` (CORS para el frontend) se pidió restringir los orígenes permitidos y validar el encabezado Origin con `Uri.TryCreate`; el autor lo corrigió y el cambio se aprobó.

## Fusionar

1. Con el PR aprobado y el CI en verde, el botón **Merge pull request** se habilita.
2. Fusionar con ese botón (sin marcar el bypass).
3. Pulsar **Delete branch**.
4. Comprobar que el issue vinculado pasó a **Done**.
