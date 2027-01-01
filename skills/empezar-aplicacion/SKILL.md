---
name: empezar-aplicacion
description: "Empezar una aplicación o repositorio nuevo, o montar la base de uno recién creado: preguntas iniciales, stack, decisiones, issues y configuración, siguiendo la guía incluida. No para cambios en aplicaciones ya montadas."
---

# Empezar una aplicación

Esta skill dirige el proceso. El conocimiento está en los archivos que la acompañan:

- [`guia.md`](guia.md): preguntas iniciales, fases y opciones. Léela entera antes de empezar.
- [`recetas/`](recetas/): orden, comprobaciones y problemas conocidos de cada stack. Mira qué recetas hay y lee la que corresponda cuando se conozca el stack.

Si no puedes leer la guía, para y dilo. No la reconstruyas de memoria.

Habla en el idioma del usuario.

## La documentación oficial va primero

Antes de dar o ejecutar un comando de instalación, creación o configuración:

1. Abre la página oficial de la herramienta. Cada receta enlaza las suyas. No uses comandos de memoria ni de blogs.
2. Comprueba que la página corresponde a la versión que se va a instalar.
3. Usa el comando oficial tal cual siempre que sea posible. Si hay que apartarse de él, explica por qué.
4. Si no puedes abrir la página, dilo y pide permiso o el contenido. `--help` de la versión instalada sirve de apoyo. No rellenes el hueco de memoria.

Si la documentación contradice la guía, manda la documentación: avisa y propón la corrección.

## 1. Mirar lo que ya está decidido

Antes de preguntar nada, revisa el repositorio del proyecto si existe: `README.md`, `AGENTS.md` o `CLAUDE.md`, `CONTRIBUTING.md`, las decisiones de arquitectura (ADR), las issues y los pull requests abiertos, y el código.

- Lo decidido se respeta. No vuelvas a preguntarlo ni propongas cambiarlo porque la guía tenga otra opción por defecto.
- Si una decisión choca con un problema comprobado, avisa una vez, con la fuente, y deja que decida el usuario.
- Si ya hay issues para la base, trabaja con ellas en vez de crear otras.
- Resume en pocas líneas qué está decidido, en qué fase está y qué falta. Después salta al paso que corresponda.

## 2. Hacer las preguntas iniciales

Haz las preguntas de la guía que sigan sin respuesta, juntas y en un solo mensaje. Añade qué problema resuelve la aplicación, para quién y qué queda fuera de la primera versión, si no se sabe.

No des nada por supuesto. Si el usuario no sabe una respuesta, explica qué cambia según cuál sea y busca información.

Si es un proyecto de empresa, pregunta qué herramientas, proveedores y normas son obligatorios. Mandan sobre la guía.

## 3. Proponer las decisiones

Para cada decisión pendiente, presenta la opción recomendada, las alternativas que de verdad encajen, el motivo, el coste y el límite principal.

- Comprueba en la fuente oficial los precios, límites, versiones y compatibilidades que vayas a usar, aunque estén en la guía. Enlaza cada fuente.
- Separa los datos de tu opinión. Si algo no se puede confirmar, dilo.
- Las decisiones las toma el usuario. Espera su respuesta antes de seguir.

Deja por escrito las decisiones caras de cambiar en el repositorio del proyecto, donde ya las guarde o donde indique la guía. No copies la guía en el proyecto.

## 4. Preparar las issues

Propón las issues de la primera fase pendiente; las demás fases, solo como lista breve. Cada issue lleva:

- Qué se consigue y qué queda fuera.
- La comprobación que la da por terminada.
- Los enlaces a la documentación oficial, no los comandos copiados.
- De qué otra issue depende, si depende de alguna.

Enséñalas antes y créalas cuando el usuario dé el visto bueno. Sigue el idioma y el formato de `CONTRIBUTING.md` si existe.

## 5. Montar la base

Solo cuando el usuario lo pida, una issue cada vez. No instales nada ni crees servicios sin su visto bueno.

- Sigue el orden de la receta y haz su comprobación antes de pasar a lo siguiente. Si no hay receta para ese stack, dilo y guíate por las fases y la documentación oficial.
- No pongas claves ni datos reales en Git.

Al terminar cada issue, indica qué documentación y comandos has usado, qué versiones se han instalado, qué has comprobado y qué queda sin probar.

## 6. Devolver lo aprendido a la guía

Si algo de la guía estaba anticuado, faltaba o dio problemas, propón el cambio para https://github.com/Aaleexsnchz/app-playbook, con versión y fecha. No edites la copia instalada: se pierde al actualizar. No incluyas datos personales, de la empresa ni del proyecto.
