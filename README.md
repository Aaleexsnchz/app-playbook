# app-playbook

Plugin de Claude para empezar una aplicación: qué decidir, qué configurar y en qué momento, con opciones comparadas y enlaces a las fuentes. Lleva una skill que dirige el proceso y la guía en la que se apoya.

| Archivo | Contenido |
| --- | --- |
| [`SKILL.md`](skills/empezar-aplicacion/SKILL.md) | Los pasos que sigue Claude |
| [`guia.md`](skills/empezar-aplicacion/guia.md) | Preguntas iniciales, siete fases y tablas de opciones |
| [`recetas/fastapi-react.md`](skills/empezar-aplicacion/recetas/fastapi-react.md) | Orden, comprobaciones, documentación oficial y problemas conocidos para FastAPI y React |
| [`AGENTS.md`](AGENTS.md) | Reglas para una IA que edite este repositorio |

## Instalarlo

Elige una de las dos formas. Mientras el repositorio sea privado, las dos necesitan acceso a él en GitHub.

### En tu cuenta de Claude

Sirve para la nube y para la terminal, si entras con esa cuenta. En [Plugins](https://claude.ai/customize/plugins), elige **Add > Add marketplace**, escribe `Aaleexsnchz/app-playbook` y añade el plugin `app-playbook`. [Documentación](https://claude.com/docs/plugins/overview#find-and-add-a-plugin).

### En un solo ordenador

Sirve también con otra cuenta de Claude, por ejemplo la del trabajo. Git debe poder leer el repositorio sin pedir la contraseña: con una clave SSH, o con `gh auth login` y después `gh auth setup-git`. [Documentación](https://code.claude.com/docs/en/plugins/install#add-a-private-marketplace).

```bash
claude plugin marketplace add Aaleexsnchz/app-playbook
claude plugin install app-playbook@aaleexsnchz
```

## Usarlo

Escribe `/app-playbook:empezar-aplicacion` o di «quiero empezar una app nueva». Claude lee la guía, respeta lo que el proyecto ya tenga decidido y pide permiso antes de crear issues o instalar algo.

Tus proyectos no guardan una copia de la guía, solo sus propias decisiones.

## Actualizarlo

Los cambios se hacen solo en este repositorio.

- **Cuenta de Claude:** se actualiza desde [tus plugins](https://claude.ai/customize/plugins/yours), con **Check for updates** o **Sync automatically**.
- **Un solo ordenador:** en `/plugin`, pestaña **Marketplaces**, elige `aaleexsnchz` y activa la actualización automática. Para hacerlo a mano desde la terminal, usa los dos comandos: el segundo no encuentra los cambios sin el primero (comprobado con Claude Code 2.1.358, 1-ene-2027).

```bash
claude plugin marketplace update aaleexsnchz
claude plugin update app-playbook@aaleexsnchz
```

Los precios, los planes gratuitos y las versiones caducan: cada tabla indica cuándo se comprobó. La guía explica [cómo mantenerla](skills/empezar-aplicacion/guia.md#cómo-mantener-la-guía).
