# Instrucciones para la IA

Este repositorio es un plugin de Claude con una skill para empezar aplicaciones. La guía y las recetas son sus archivos de apoyo.

- **Para empezar una aplicación,** sigue [`SKILL.md`](skills/empezar-aplicacion/SKILL.md).
- **Para editar este repositorio,** sigue las reglas de abajo.

## Al editar este repositorio

- Cada cosa va en un solo sitio: el proceso y las reglas de uso en `SKILL.md`, las fases y opciones en `guia.md`, y el montaje de cada stack en `recetas/`. Enlaza en vez de copiar.
- No copies en las recetas comandos que ya están en la documentación oficial: enlaza la página.
- Un problema conocido lleva versión, fecha y qué hacer. Bórralo cuando deje de ocurrir.
- El repositorio es público. No añadas claves ni datos personales, de una empresa ni de un proyecto concreto.
- No pongas `version` en `plugin.json` ni en `marketplace.json`. Sin ella, [cada commit llega como versión nueva](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version) a quien actualice.
- Antes de abrir un PR, [valida el plugin](https://code.claude.com/docs/en/plugins/create-marketplace#validate-and-test) y pruébalo instalado.
