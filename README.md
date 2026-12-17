# EcoVecino

EcoVecino es un proyecto intermodular de 2.º DAW para la gestión de comunidades de vecinos. Este repositorio reúne el backend, el frontend y la documentación del proyecto.

## Equipo y tecnologías

| Responsable | Área | Tecnologías y herramientas |
|---|---|---|
| Carlos | Backend y DevOps | NestJS, TypeScript, TypeORM, PostgreSQL, Docker y Render |
| Jordi | Frontend | Angular, TypeScript y Bootstrap 5 |
| Pablo | Diseño UI/UX y accesibilidad | Figma y WCAG 2.2 AA |

## Estructura

| Ruta | Contenido |
|---|---|
| `backend/` | API y servicios del servidor; incluye `.env.example` como plantilla de configuración local. |
| `frontend/` | Aplicación web de Angular. |
| `docs/reglas/` | Protocolo de ramas, normas de Git y flujo de trabajo del equipo. |
| `docs/memoria/` | Memoria y documentación académica del proyecto. |
| `docs/design/` | Wireframes, mockups y recursos visuales. |
| `docs/api/` | Diagramas entidad-relación y contratos de la API. |
| `.github/` | Plantillas de colaboración, incluida la plantilla de pull request. |

## Puesta en marcha

1. Clona el repositorio y entra en `backend/` o `frontend/` según el módulo en el que vayas a trabajar.
2. Cuando se incorpore el código de cada aplicación, sigue las instrucciones de instalación y ejecución que se documenten en su directorio.
3. Para configurar el backend localmente, copia `backend/.env.example` a `backend/.env` y sustituye los valores de ejemplo. No subas archivos `.env` ni secretos al repositorio.

> Los directorios de backend y frontend contienen por ahora solo archivos de estructura; todavía no incluyen aplicaciones ejecutables.

## Colaboración

Usa la plantilla de `.github/PULL_REQUEST_TEMPLATE.md` para describir los cambios y facilitar su revisión antes de fusionarlos. El protocolo detallado de ramas y el flujo de trabajo del equipo se incorporarán en `docs/reglas/`.

Los cambios de interfaz deben tener en cuenta la accesibilidad WCAG 2.2 AA. No incluyas credenciales, datos personales ni secretos en el código, la documentación o los pull requests.