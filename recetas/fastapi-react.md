# Receta: FastAPI y React

**Los comandos se toman siempre de la documentación oficial, no de memoria ni de este archivo.** Aquí está lo que cambia despacio: el orden, qué ajustar, qué comprobar y dónde está la página oficial de cada paso. Si la documentación contradice esta receta, manda la documentación.

Para cada paso: abre la página, comprueba que es la de tu versión, usa su comando y haz la comprobación antes de seguir.

## 1. Backend

| Orden | Qué hacer | Documentación oficial |
| --- | --- | --- |
| 1 | Crear el proyecto en `backend/` con uv | [Proyectos en uv](https://docs.astral.sh/uv/guides/projects/) |
| 2 | Fijar una espera de 7 días para versiones nuevas (`exclude-newer`), **antes de añadir dependencias** | [Ajustes de uv](https://docs.astral.sh/uv/reference/settings/) |
| 3 | Añadir FastAPI y la lectura de variables de entorno | [FastAPI](https://fastapi.tiangolo.com/tutorial/), [ajustes y variables de entorno](https://fastapi.tiangolo.com/advanced/settings/) |
| 4 | Añadir Ruff, ty y Pytest como dependencias de desarrollo | [Ruff](https://docs.astral.sh/ruff/tutorial/), [ty](https://docs.astral.sh/ty/installation/), [Pytest](https://docs.pytest.org/en/stable/getting-started.html) |
| 5 | Activar en Ruff las reglas `S` (seguridad) y `ANN` (anotaciones), y permitir `assert` en los tests (`S101`) | [Configurar Ruff](https://docs.astral.sh/ruff/configuration/) |
| 6 | Tratar en ty como error `possibly-unresolved-reference` | [Reglas de ty](https://docs.astral.sh/ty/rules/) |
| 7 | Escribir la ruta `/api/health` y su test | [Tests en FastAPI](https://fastapi.tiangolo.com/tutorial/testing/) |

**Comprobación:** pasan el lint, el formato, los tipos y el test.

## 2. Base de datos

| Orden | Qué hacer | Documentación oficial |
| --- | --- | --- |
| 1 | Añadir SQLAlchemy, psycopg 3 y Alembic | [SQLAlchemy](https://docs.sqlalchemy.org/en/21/intro.html), [psycopg](https://www.psycopg.org/psycopg3/docs/basic/install.html), [Alembic](https://alembic.sqlalchemy.org/en/latest/front.html) |
| 2 | Crear la carpeta de migraciones con la plantilla que usa `pyproject.toml` | [Tutorial de Alembic](https://alembic.sqlalchemy.org/en/latest/tutorial.html) |
| 3 | Pasar Ruff a los archivos que genera Alembic | [Ruff](https://docs.astral.sh/ruff/tutorial/) |

**Comprobación:** la primera migración se aplica y se deshace en una base de datos de desarrollo, y el lint sigue pasando.

## 3. Frontend

| Orden | Qué hacer | Documentación oficial |
| --- | --- | --- |
| 1 | Crear el proyecto en `frontend/` con la plantilla de React y TypeScript | [Vite](https://vite.dev/guide/) |
| 2 | Fijar la misma espera de 7 días, **antes de instalar**. pnpm la mide en minutos: `minimumReleaseAge: 10080` | [Seguridad en pnpm](https://pnpm.io/supply-chain-security) |
| 3 | Permitir solo los scripts de instalación necesarios (`allowBuilds`) | [Scripts en pnpm](https://pnpm.io/settings/build) |
| 4 | Añadir rutas y datos | [TanStack Router con Vite](https://tanstack.com/router/latest/docs/installation/with-vite), [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/installation) |
| 5 | Añadir estilos | [Tailwind con Vite](https://tailwindcss.com/docs/installation/using-vite), [shadcn/ui con Vite](https://ui.shadcn.com/docs/installation/vite) |
| 6 | Dejar una sola herramienta de lint y formato: Biome | [Biome](https://biomejs.dev/guides/getting-started/) |
| 7 | Añadir los tests | [Vitest](https://vitest.dev/guide/) |

**Comprobación:** pasan el lint, los tipos, un test y la compilación.

## 4. Tipos de la API

| Orden | Qué hacer | Documentación oficial |
| --- | --- | --- |
| 1 | Guardar el esquema OpenAPI que genera FastAPI en un archivo, sin arrancar el servidor | [OpenAPI en FastAPI](https://fastapi.tiangolo.com/how-to/extending-openapi/) |
| 2 | Generar el cliente de React Query con Orval | [Orval](https://orval.dev/docs/quick-start/) |

**Comprobación:** al cambiar un campo en el backend y volver a generar, la compilación del frontend falla donde se usaba.

## 5. Antes de cada commit

| Orden | Qué hacer | Documentación oficial |
| --- | --- | --- |
| 1 | Instalar Betterleaks y Lefthook | [Betterleaks](https://github.com/betterleaks/betterleaks#installation), [Lefthook](https://lefthook.dev/install/) |
| 2 | Revisar solo los cambios preparados, ocultando las claves en la salida y **sin validarlas**: validar las envía a su proveedor | [Cambios preparados en Betterleaks](https://github.com/betterleaks/betterleaks/blob/main/docs/scanning.md#caller-supplied-patches) |
| 3 | Dar formato a los archivos de cada parte y volver a prepararlos | [`stage_fixed` en Lefthook](https://lefthook.dev/configuration/stage_fixed/) |
| 4 | Activar los hooks en Git | [Activar Lefthook](https://lefthook.dev/usage/commands/install/) |

**Comprobación:** un commit normal pasa y otro con una clave inventada queda bloqueado.

## Problemas conocidos

Son observaciones de una versión concreta, no reglas. Comprueba si siguen ocurriendo antes de aplicarlas.

| Visto en | Fecha | Qué pasa | Qué hacer |
| --- | --- | --- | --- |
| uv 0.14.0 | 1-ene-2027 | Si la espera se pone después de añadir dependencias, puede rechazar lo ya instalado por ser demasiado nuevo | Ponerla antes |
| pnpm 12.31.0 y Orval 8.55.0 | 1-ene-2027 | La instalación da error si no se decide sobre el script de esbuild | Permitir `esbuild` en `allowBuilds` |
| Plantilla de Vite 8.4 | 1-ene-2027 | Trae Oxlint, que se solapa con Biome | Quitar el paquete, su archivo de configuración y su script `lint` |
| Biome 2.6 con la plantilla de Vite 8.4 | 1-ene-2027 | Marca errores en la página de ejemplo | Desaparecen al sustituirla |
| Betterleaks 2.0.3 | 1-ene-2027 | No reconoce `git --staged`, que era de la versión 1. En la 2, `-v` ya no muestra más detalle: valida las claves | Seguir su [guía de migración](https://github.com/betterleaks/betterleaks/blob/main/docs/v2_migration.md) |

## Qué se ha probado

El 1-ene-2027, en Linux y en un proyecto de usar y tirar, pasaron los tests, los tipos y la compilación con uv 0.14.0, FastAPI 0.168.4, Ruff 0.17.8, ty 1.5.0, Pytest 9.2.0, Node 22.24, pnpm 12.31.0, Vite 8.4, React 19.3, TypeScript 7.1, Biome 2.6, Orval 8.55.0, Lefthook 2.3.3 y Betterleaks 2.0.3. Son una referencia de qué funcionó junto, no las versiones que hay que instalar.

**Sin probar:** shadcn/ui, conexión real a Postgres y migraciones, despliegue, GitHub Actions y Dependabot con estas versiones de uv y pnpm.
