# 6. Versiones y despliegue (CD)

El sistema está desplegado en la nube con dos servicios que funcionan juntos.

| Servicio | Plataforma | Dirección |
|---|---|---|
| Frontend | Vercel | https://practimentor-web.vercel.app |
| API core | Render | https://practimentor-api-core.onrender.com |
| Imagen de la API core | GitHub Container Registry | `ghcr.io/practimentor/practimentor-api-core` |

## Publicar una versión de la API (imagen en GHCR)

El workflow `cd.yml` de `practimentor-api-core` se activa al crear un tag que empieza con `v`. Construye la imagen con el Dockerfile y la publica en GHCR con las etiquetas de versión y `latest`, sin credenciales guardadas (usa el `GITHUB_TOKEN` de cada ejecución).

```bash
git checkout main
git pull
git tag v0.4.0
git push origin v0.4.0
```

Luego, en **Actions → CD imagen de la API core** se sigue la ejecución, y la imagen aparece en **Packages** de la organización. Para descargarla (el paquete es privado):

```bash
docker login ghcr.io
docker pull ghcr.io/practimentor/practimentor-api-core:latest
```

## Desplegar el frontend (Vercel)

El proyecto de Vercel está conectado al **fork** `jarerot7-spec/practimentor-web`, no al repositorio de la organización:

- Cada push a `main` del fork despliega a producción.
- Cada push a otra rama genera un despliegue de vista previa.

Después de fusionar un PR en `practimentor/practimentor-web`, hay que **sincronizar el fork**: en GitHub, en el fork, **Sync fork → Update branch**. Ese cambio en `main` del fork dispara el despliegue de producción.

La dirección de la API se entrega al frontend con la variable `NEXT_PUBLIC_API_URL` (valor: la URL de Render, sin barra final; tipo Config; entornos Production y Preview). Vercel la lee solo al compilar: si cambia, hay que volver a desplegar.

## Desplegar la API (Render)

El servicio se creó con la opción *Public Git Repository* y se construye con el Dockerfile del repositorio. Con esa opción Render **no** despliega automáticamente. Después de fusionar un cambio en `practimentor-api-core`:

1. Entrar al panel de Render y abrir el servicio `practimentor-api-core`.
2. Pulsar **Manual Deploy → Deploy latest commit**.
3. Esperar el estado **Live** y comprobar el commit desplegado.

El health check apunta a `/health`.

## Verificar el despliegue

1. Abrir https://practimentor-api-core.onrender.com/health: debe responder `{"status":"ok"}`.
2. Abrir https://practimentor-web.vercel.app, iniciar sesión con la cuenta de prueba y comprobar que el panel muestra **«API: en línea»**.

> La instancia gratuita de Render se suspende tras 15 minutos sin uso. La primera consulta puede tardar hasta unos 50 segundos; si el indicador sale como no disponible, abrir `/health`, esperar la respuesta y recargar el panel.

## Mejoras pendientes

- Conectar Vercel directamente al repositorio de la organización y Render a GitHub como proveedor Git, para que cada fusión a `main` despliegue sin pasos manuales.
- Agregar Dockerfile, CI con pruebas y despliegue al servicio de IA.
