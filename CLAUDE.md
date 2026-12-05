# CLAUDE.md

@AGENTS.md

## Instrucciones específicas para Claude Code

### Comunicación
- Responde en **español**, breve y concreto. Explica con más detalle (tablas, viñetas, código) solo si el usuario termina su mensaje con `.desarrolla`; si termina con `yn`, responde solo sí o no.
- Al cerrar una tarea, informa qué se hizo, cómo se verificó y qué queda pendiente del lado del usuario.

### Flujo SDD
- Sigue el flujo **SDD** de AGENTS.md: detente y pide aprobación al terminar cada documento de la spec (requisitos, diseño, tareas) antes de implementar.
- Durante la implementación, marca las tareas en `specs/*/tasks.md` (una tarea o bloque por commit).
- Si una tarea revela un cambio de diseño, actualiza primero la spec y avísalo al usuario.

### Verificación antes de cada commit
- Lint, typecheck y tests en verde; `test:db` si cambia SQL; E2E con Playwright si cambian pantallas web.
- Los scripts E2E viven en el repositorio (`tests/e2e/`), no en carpetas temporales.
- Para cambios visuales, renderiza la pantalla y revisa capturas antes de darla por terminada.
- Para gráficos y paneles, usa la skill `dataviz` y valida la paleta con su script.

### Git y GitHub
- Trabaja en la rama indicada por la sesión; no hagas push a otras ramas ni abras o fusiones PRs sin que el usuario lo pida.
- Si la rama remota tiene commits que no tienes, intégralos con merge (nunca los descartes ni hagas force-push).
- GitHub se usa con `gh api` (REST).

### Seguridad
- Nunca pidas al usuario que pegue claves, tokens o contraseñas en el chat; usa los secretos del entorno o de CI.
- No subas archivos `.env*` reales ni datos personales; revisa el diff antes de cada commit.
