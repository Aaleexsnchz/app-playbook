# Guía para empezar una aplicación

Contesta primero las siete preguntas, sigue las fases en orden y consulta las tablas de opciones solo cuando llegues a cada decisión. Los enlaces respaldan datos; la columna «Por defecto» es una recomendación y se puede cambiar.

**Los comandos, siempre de la documentación oficial.** Cambian con cada versión, así que no se escriben de memoria ni se copian de una guía, tampoco de esta. Vale para ti y para cualquier IA que la use. Las [recetas](recetas/) indican el orden, las comprobaciones y la página oficial de cada paso.

## Preguntas que se contestan primero

| Pregunta | Qué cambia según la respuesta |
| --- | --- |
| ¿Es comercial o de una empresa? | Varios planes gratuitos dejan de servir. El de Vercel es [solo para uso personal o no comercial](https://vercel.com/legal/terms). Reserva presupuesto desde el principio. |
| ¿Guarda datos personales de otras personas? | Hay que aplicar el RGPD antes del primer usuario. Empieza por las [herramientas de la AEPD](https://www.aepd.es/en/guides-and-tools/tools). |
| ¿Necesita salir en buscadores? | Conviene generar las páginas en el servidor: Next.js o Astro en lugar de una web solo de React. |
| ¿Quién la mantendrá? | Una persona necesita pocas piezas. Un equipo necesita revisiones obligatorias y `main` protegida. |
| ¿Hay tareas largas o procesos siempre encendidos? | Descarta las funciones sin servidor para esa parte y busca un servidor o contenedor. |
| ¿Cuánto puede costar al mes? | Fija un máximo antes de elegir base de datos y alojamiento. |
| ¿Qué daño haría un fallo? | Con dinero, salud o permisos, los tests y las copias van antes que las pantallas. |

## Qué configurar y cuándo

Cada fase termina con una comprobación. Lo que no aparece en una fase puede esperar.

### 1. Antes de programar

- Problema, usuario principal y qué queda fuera de la primera versión
- Alternativas del mercado: si una ya lo resuelve, quizá no haga falta la aplicación
- Tipo de aplicación, stack, base de datos, inicio de sesión y alojamiento
- Coste máximo al mes y qué se hará si un plan gratuito deja de servir
- Boceto de las pantallas principales
- Una prueba corta de la parte más incierta, como una conexión externa

**Terminada cuando** las decisiones caras de cambiar están escritas, con sus alternativas y su motivo.

### 2. Repositorio

- Nombre, visibilidad, README, `.gitignore` y, si será público, licencia
- Idioma del código, de la documentación y de la interfaz
- Ramas, commits, issues y forma de fusionar, en `CONTRIBUTING.md`
- Ajustes de GitHub: solo squash, borrado automático de ramas y avisos de Dependabot
- `AGENTS.md` con los comandos y las reglas que debe seguir una IA

**Terminada cuando** otra persona puede saber qué es el proyecto y cómo se trabaja en él.

### 3. Base técnica

- Backend y frontend creados con los comandos de la documentación oficial; hay una [receta para FastAPI y React](recetas/fastapi-react.md)
- Espera mínima para versiones nuevas, **antes de añadir dependencias**
- Lint, formato, tipos y un primer test en cada parte
- Variables de entorno, con un `.env.example` sin valores
- Base de datos conectada y primera migración
- Tipos de la API generados para el frontend
- Comprobación de claves antes de cada commit
- Las mismas comprobaciones en cada PR

**Terminada cuando** un cambio que rompe un test o incluye una clave queda bloqueado o marcado en rojo.

### 4. Primer despliegue

- Despliegue automático desde `main` y una versión de prueba por PR
- Claves guardadas en el alojamiento, distintas en desarrollo y producción
- Ruta de salud, como `/api/health`
- Región de la base de datos y de la API, cercanas entre sí y en la UE si hay datos personales

**Terminada cuando** una página mínima funciona en internet. Conviene hacerlo antes de programar funciones.

### 5. Antes de guardar datos reales

- Inicio de sesión, y permisos comprobados en el servidor con tests
- Copia de seguridad programada y **restaurada una vez**
- Registros y avisos de errores sin datos personales ni claves
- Con datos de otras personas: RGPD, contratos con los proveedores y forma de borrar o exportar una cuenta

**Terminada cuando** puedes recuperar los datos y un usuario no puede ver los de otro.

### 6. Uso real

- Registro de errores y aviso si la aplicación deja de responder
- Tests de dos o tres recorridos completos, cuando las pantallas sean estables
- Actualización mensual de dependencias
- Límite o aviso de gasto en cada servicio de pago
- Accesibilidad básica: teclado, contraste y etiquetas

**Terminada cuando** te enteras de un fallo antes de que te lo cuente un usuario.

### 7. Publicar el código, comercializar o crecer

- **Código público:** revisar todo el historial en busca de claves, y activar CodeQL, detección de claves y protección de `main`
- **Comercial:** planes de pago, condiciones, privacidad, facturación y soporte
- **Crecer:** entorno de pruebas separado, colas de tareas y métricas, solo si hay un problema que lo justifique

**Terminada cuando** ningún servicio incumple sus condiciones por el nuevo uso.

## Opciones: tipo de aplicación y stack

Comprobado: 1-ene-2027.

| Decisión | Por defecto | Cuándo elegir otra cosa |
| --- | --- | --- |
| Tipo | Web; instalable (PWA) si se usa en el móvil | **Expo / React Native** si necesitas widgets, biometría o integración profunda con el móvil. **Escritorio** si los datos no deben salir del ordenador. |
| Backend | Python con [FastAPI](https://fastapi.tiangolo.com/) | **Django** si aprovechas su panel de administración y sus usuarios. **NestJS** para un equipo solo de TypeScript. **Go** para servicios pequeños con mucho tráfico. |
| Frontend | React, Vite y TypeScript | **Next.js** si importan los buscadores y quieres un solo lenguaje. **Astro** para webs de contenido. |
| Estructura | Un repositorio con `backend/` y `frontend/` | Dos repositorios si hay equipos o calendarios de publicación distintos. |
| Servir la web | FastAPI sirve React compilado con [`app.frontend()`](https://fastapi.tiangolo.com/tutorial/frontend/) | Dos despliegues si cada parte crece o se publica por separado. |
| Estilos | Tailwind y [shadcn/ui](https://ui.shadcn.com/docs/installation/vite) | La librería de la empresa, si ya existe un sistema de diseño. |
| Datos y rutas | TanStack Query y Router | Solo Query si hay una o dos pantallas. Form y Table, cuando hagan falta. |
| Tipos de la API | Orval, desde el esquema OpenAPI | Nada que generar si todo está en TypeScript con un framework completo. |
| Acceso a datos | SQLAlchemy 2 y Alembic | **SQLModel** es más corto, pero sigue en [versión 0.0.x](https://pypi.org/project/sqlmodel/). Con Django, su propio ORM. |

**Ojo con TypeScript 7.** La versión 7.0 [salió sin API para otras herramientas](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), y el anuncio avisa de que Vue, Svelte y Astro seguirían un tiempo con la 6. Con React y Vite ha compilado bien en la prueba de esta guía. Con otro framework, compruébalo antes.

**Versiones de partida:** la última LTS de Node es [la 26](https://nodejs.org/en/about/previous-releases). En Python, elige una versión que admitan todas tus dependencias y el alojamiento.

## Opciones: datos, inicio de sesión y alojamiento

Comprobado: 1-ene-2027. Precios de lista al mes, en dólares y sin impuestos.

### Base de datos

Por defecto, Postgres: sirve para casi todo y se puede mover de proveedor.

| Opción | Gratis | De pago | Encaja si |
| --- | --- | --- | --- |
| [Supabase](https://supabase.com/pricing) | 500 MB, 2 proyectos; se pausa tras una semana sin uso y no hace copias | Desde 25 $, con copias diarias de 7 días | Quieres base de datos e inicio de sesión juntos |
| [Neon](https://neon.com/docs/introduction/plans) | 1 GB por proyecto; 6 horas de historial | Por uso, sin mínimo; hasta 7 días de historial | Hay poco uso o quieres pagar solo lo que gastas |
| [Render](https://render.com/pricing) | Solo para pruebas: [caduca a los 30 días](https://render.com/docs/free) | Desde 6 $ | La API ya está en Render |
| La nube de la empresa | Según contrato | Según contrato | Hay requisitos de seguridad, red o facturación |
| Postgres en tu servidor | Incluido en el servidor | Tu tiempo | Aceptas encargarte de copias y parches |

**Supabase con funciones sin servidor:** usa el [pooler en modo transacción](https://supabase.com/docs/guides/database/connecting-to-postgres), desactiva las sentencias preparadas y lanza las migraciones por otra conexión. Si todo pasa por tu API, [apaga la API de datos](https://supabase.com/docs/guides/api/securing-your-api).

### Inicio de sesión

Por defecto, un servicio ya hecho. Es la pieza más difícil de cambiar después, así que aíslala en un módulo.

| Opción | Coste de partida | Encaja si |
| --- | --- | --- |
| [Supabase Auth](https://supabase.com/pricing) | Gratis hasta 50.000 usuarios activos | La base de datos ya está en Supabase |
| [Neon Auth](https://neon.com/docs/introduction/plans) | Gratis hasta 60.000 usuarios activos | La base de datos ya está en Neon |
| [Clerk](https://clerk.com/articles/clerk-pricing-explained) | Gratis hasta 50.000 usuarios recurrentes, sin doble factor; 25 $ con él | Quieres pantallas y gestión de usuarios hechas |
| [Better Auth](https://github.com/better-auth/better-auth) | Código abierto | El servidor es de TypeScript; con Python añade otra pieza |
| El de la empresa (Entra ID, Google, Okta) | Ya pagado | Es una herramienta interna |
| [Keycloak](https://www.keycloak.org/high-availability/multi-cluster/concepts-memory-and-cpu-sizing) | El servidor: unos 1,25 GB de memoria | Varias aplicaciones comparten usuarios y alguien lo mantiene |

No empezaría con [FastAPI Users](https://github.com/fastapi-users/fastapi-users): está en mantenimiento, sin funciones nuevas.

### Alojamiento

| Opción | Uso personal | Uso comercial | Encaja si |
| --- | --- | --- | --- |
| [Vercel](https://vercel.com/docs/plans/hobby) | 0 $ | 20 $ por desarrollador, más uso | La web es lo principal; funciones de hasta 5 minutos en el plan gratuito |
| [FastAPI Cloud](https://fastapicloud.com/pricing/) | 0 $, hasta 3 aplicaciones | 20 $ por equipo, más uso | Solo hay FastAPI y quieres desplegar con un comando |
| [Render](https://render.com/pricing) | 0 $ con [pausas por inactividad](https://render.com/docs/free) | Desde 7 $ por servicio; espacio de equipo, 25 $ | Necesitas un proceso siempre encendido |
| [Railway](https://docs.railway.com/pricing/plans) | 0 $ con límites; 5 $ con más uso | Desde 20 $ | Quieres la web y la base de datos juntas |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/pricing/) | 0 $ | Plan de pago desde 5 $ | La web es estática o el backend es de TypeScript |
| La nube de la empresa o un servidor propio | El servidor | Según contrato | Hay requisitos propios o varias aplicaciones |

**Vercel gratis con repositorios privados:** [solo despliega commits del dueño de la cuenta](https://vercel.com/docs/git#using-hobby-teams), y no admite repositorios privados de una organización. Los commits hechos por una IA pueden quedar bloqueados.

**Para buscar otros servicios con plan gratuito:** [free-for-dev](https://github.com/ripienaar/free-for-dev) los ordena por tipo. La mantiene la comunidad, y estar en la lista no garantiza calidad ni seguridad. Confirma los límites, y si piden tarjeta, en la web oficial de cada servicio. No añadas uno solo porque sea gratis: es otra cuenta y otro sitio con datos.

**Para no quedar atado:** configuración en variables de entorno, Postgres estándar y lo propio de cada proveedor solo en sus archivos de configuración. Añade Docker cuando haya que mover la aplicación o igualar entornos.

## Opciones: repositorio, forma de trabajo y calidad

Comprobado: 1-ene-2027.

### Forma de trabajo

| Decisión | Por defecto | Cuándo elegir otra cosa |
| --- | --- | --- |
| Ramas | Cortas, desde `main`: `tipo/issue-nombre` | `develop` o ramas de versión si se mantienen varias versiones a la vez |
| Commits | [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) | La norma que ya tenga el equipo |
| Fusionar | Squash, con el título del PR como mensaje | Commit de fusión si importa conservar cada paso |
| Tareas | Una issue por pieza que se pueda probar y un *milestone* por fase | Tablero si hay varias personas o proyectos |
| Decisiones | Un [ADR corto](https://adr.github.io/madr/) solo para lo caro de cambiar | Nada para elegir un formateador |
| Reglas para la IA | `AGENTS.md`, con menos de 200 líneas. [Claude Code lo lee](https://code.claude.com/docs/en/memory#agents-md) si no hay `CLAUDE.md` | `CLAUDE.md` si solo usas Claude Code |
| Código hecho con IA | Cada PR explica qué hace y qué podría fallar | Reserva a mano las partes que quieras aprender |
| Plantilla | Esta guía y los comandos oficiales | [Copier](https://github.com/copier-org/copier) si dos o más proyectos activos comparten configuración. La [plantilla oficial de FastAPI](https://github.com/fastapi/full-stack-fastapi-template) si aceptas sus decisiones |

### Calidad del código

| Parte | Por defecto | Alternativas |
| --- | --- | --- |
| Python: paquetes y versiones | uv | Poetry, si el equipo ya lo usa |
| Python: lint y formato | Ruff, con las reglas de seguridad `S` | Ninguna necesaria |
| Python: tipos | ty, [estable desde el 1-dic-2026](https://astral.sh/blog/ty-1.0), con la versión fijada en `uv.lock`, y las reglas `ANN` de Ruff | **Pyrefly**, que [esta comparativa](https://pydevtools.com/handbook/explanation/how-do-mypy-pyright-and-ty-compare/) recomienda en proyectos nuevos; **Pyright**, si el equipo ya lo usa; **mypy**, si dependes de sus plugins |
| Web: paquetes | pnpm | npm, si el alojamiento o el equipo lo exige |
| Web: lint y formato | Biome, una sola herramienta | **Oxlint**, que ya viene en la plantilla de Vite y tiene [reglas con tipos estables](https://oxc.rs/blog/2026-07-22-type-aware-linting-stable); **ESLint**, si necesitas un plugin concreto |
| Tests de Python | Pytest; Hypothesis para cálculos |  |
| Tests de la web | Vitest para lógica; Playwright para recorridos |  |
| Antes de cada commit | Lefthook: claves y formato | pre-commit o prek, si el equipo ya los usa |
| En cada PR | GitHub Actions: lint, tipos, tests, compilación y claves | El sistema que use la empresa |

**Al usar ty:** no avisa si faltan anotaciones de tipo, y por eso se activan las reglas `ANN`. Sus [versiones menores](https://docs.astral.sh/ty/reference/versioning/) pueden sacar errores nuevos. Si la aplicación calcula con dinero, usa `ConfigDict(strict=True)` en los modelos de cálculo de Pydantic: por defecto, Pydantic acepta un `float` en un campo `Decimal` y ty no avisa.

**Dependencia que conviene vigilar:** OpenAI anunció en marzo de 2026 [la compra de Astral](https://openai.com/index/openai-to-acquire-astral), autora de uv, Ruff y ty, y dijo que mantendría los proyectos. Su licencia permite [continuarlos por separado](https://simonwillison.net/2026/mar/19/openai-acquiring-astral/) si dejara de hacerlo, así que no cambiaría la elección.

**De entrada no pondría:** un porcentaje obligatorio de cobertura, SonarQube, Codecov, microservicios ni Kubernetes. Añaden trabajo antes de haber un problema que resuelvan.

## Opciones: seguridad, dependencias y uso real

Comprobado: 1-ene-2027.

| Decisión | Por defecto | Alternativas y límites |
| --- | --- | --- |
| Detectar claves | [Betterleaks](https://github.com/betterleaks/betterleaks), antes del commit y en cada PR | El autor de [Gitleaks](https://github.com/gitleaks/gitleaks) solo publicará parches de seguridad. En Betterleaks, no actives la validación (`-v` o `-a`): [envía las claves a su proveedor](https://github.com/betterleaks/betterleaks/blob/main/docs/v2_migration.md) |
| Versiones nuevas | Esperar 7 días en uv y pnpm | pnpm ya [espera 1 día por defecto](https://pnpm.io/supply-chain-security). En uv, un parche urgente necesita una excepción con `exclude-newer-package` |
| Actualizar dependencias | Dependabot, una vez al mes y [con la misma espera](https://docs.astral.sh/uv/guides/integration/dependabot/) | Renovate, con varios repositorios o reglas complejas |
| Avisos de vulnerabilidades | Dependabot | Con pnpm 12 y la versión fijada, [no crea avisos](https://docs.github.com/en/code-security/reference/supply-chain-security/supported-ecosystems-and-repositories): añade `pnpm audit` |
| Análisis del código | Ruff `S`; CodeQL si el repositorio es público | En privado, CodeQL [exige un plan de pago](https://docs.github.com/en/code-security/getting-started/github-security-features) |
| Proteger `main` | Exigir PR y tests en verde | En repositorios privados [necesita GitHub Pro, Team o Enterprise](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets). Team cuesta [4 $ por usuario](https://github.com/pricing) |
| Actions de terceros | Fijadas a un commit, no a una etiqueta | Revisión puntual con zizmor |
| Errores en uso | [Sentry](https://sentry.io/pricing/): gratis, 1 usuario y 5.000 errores | Team, 29 $. Revisa qué datos envía antes de activarlo |
| Copias | Las del proveedor o una exportación programada, fuera del repositorio | Una copia sin restaurar no está comprobada |
| Tareas programadas | Las del alojamiento | GitHub Actions si son pocas; cola de tareas si fallan o se acumulan |

### Si hay datos de otras personas o uso comercial

- **RGPD:** registro de tratamientos, base legal, plazos de borrado y contrato con cada proveedor que trate datos. La AEPD tiene [herramientas gratuitas](https://www.aepd.es/en/guides-and-tools/tools) para el registro, los riesgos y las brechas.
- **Accesibilidad:** la Ley 11/2023 obliga a ciertos servicios desde el 28-jun-2025. Las microempresas que prestan servicios [están exentas](https://www.fieldfisher.com/es-es/locations/espana/actualidad/accesibilidad-obligatoria-claves-de-la-transposicion-accesibility-act).
- **Sectores regulados:** salud, finanzas o menores tienen normas propias. Consulta a un especialista antes de lanzar.

Esto orienta qué revisar; no sustituye el asesoramiento legal.

## Cómo mantener la guía

Revísala al empezar cada proyecto y, como mucho, cada seis meses. Precios, planes gratuitos y versiones son lo que antes caduca.

1. **Al empezar un proyecto:** vuelve a comprobar solo las tablas que vayas a usar y cambia su fecha.
2. **Durante el proyecto:** apunta en el registro lo que te haya sorprendido o hecho perder tiempo.
3. **Al terminar la base:** añade a la receta los problemas nuevos, con versión y fecha, borra los que ya no ocurran y corrige los enlaces rotos.

**Para añadir una tecnología,** escribe una fila con cuándo elegirla, su límite principal, el coste y un enlace oficial. Pasa a ser la opción por defecto cuando la hayas usado en un proyecto. Si cambia el lenguaje o el framework, añade otra receta en la carpeta [`recetas/`](recetas/).

**Los cambios se hacen en el repositorio [app-playbook](https://github.com/Aaleexsnchz/app-playbook),** nunca en una copia instalada, que se sustituye al actualizar.

### Registro de cambios

| Fecha | Cambio |
| --- | --- |
| 1-ene-2027 | Primera versión, con receta para FastAPI y React |
| 1-ene-2027 | ty sustituye a Pyright como opción por defecto, tras comparar ambos y Pyrefly; la receta del backend se ha vuelto a probar con ty |
| 1-ene-2027 | La guía pasa a este repositorio, que es la versión que se mantiene |
| 1-ene-2027 | Las recetas dejan de copiar comandos: enlazan la documentación oficial y guardan el orden, las comprobaciones y los problemas conocidos |
| 1-ene-2027 | La guía y las recetas pasan a ser los archivos de apoyo de la skill `empezar-aplicacion`, que se instala como plugin |
| 2-ene-2027 | Se enlaza free-for-dev para buscar servicios con plan gratuito |
