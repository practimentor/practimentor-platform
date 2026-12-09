# 1. Organización y repositorios

El proyecto vive en la organización de GitHub **practimentor** (`https://github.com/practimentor`). Cada servicio tiene su propio repositorio, de acuerdo con la arquitectura de microservicios.

## Repositorios

| Repositorio | Contenido |
|---|---|
| `practimentor-platform` | Coordinación del equipo: documentación, decisiones de arquitectura e infraestructura. |
| `practimentor-web` | Frontend en Next.js, TypeScript y Tailwind CSS. |
| `practimentor-api-core` | API core en C# con ASP.NET Core (.NET 10). |
| `practimentor-ai` | Servicio de IA en Python: procesamiento de CV, interfaz de proveedor de modelos y motor de emparejamiento. |
| `practimentor-gateway` | API Gateway (en desarrollo; fuera del alcance de esta entrega). |

Cada repositorio incluye:

- `README.md`: qué hace el servicio y cómo ejecutarlo.
- `CONTRIBUTING.md`: guía para contribuir.
- `.env.example`: plantilla de variables de entorno. Los valores reales **no** se versionan.
- `.github/workflows/`: workflows de GitHub Actions del servicio.

## Cómo acceder

1. Entrar a `https://github.com/practimentor`.
2. Abrir el repositorio del servicio donde se va a trabajar.
3. Clonarlo en el equipo:

```bash
git clone https://github.com/practimentor/practimentor-web.git
cd practimentor-web
```

## Permisos

Los integrantes de la organización colaboran sobre los repositorios mediante Pull Requests. La rama `main` está protegida (ver [04-pull-requests.md](04-pull-requests.md)).
