# AGENTS.md — ia-skills

Contrato operativo para agentes de código en `ia-skills` (`c:\Proyectos\ia-skills`).

## Propósito del repositorio
Catálogo portable de `skills/` y `rules/` para agentes de IA (Antigravity/Gemini, Claude Code, Codex, Cursor). No contiene una aplicación ejecutable ni backend.

## Estructura
- `skills/`: flujos reutilizables en Markdown (actualmente `skills/skill_map.md`).
- `rules/`: reglas permanentes `always_on` (actualmente `rules/model-routing.md`).
- `README.md`: instrucciones de instalación por proyecto o global.

## Convenciones
- Mantener skills y reglas autocontenidas en Markdown claro y verificable.
- Al instalar en entornos que exigen `<nombre>/SKILL.md`, mapear `skills/<nombre>.md` -> `<ruta_skills>/<nombre>/SKILL.md`.
