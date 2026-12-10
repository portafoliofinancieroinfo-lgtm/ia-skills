# ADR 001: Catálogo portable en Markdown plano

## Estado
Aceptado

## Contexto
Cada agente de IA (Antigravity, Claude Code, Codex, Cursor) usa rutas ligeramente distintas para descubrir skills y reglas.

## Decisión
Almacenar cada skill como `skills/<nombre>.md` y cada regla como `rules/<nombre>.md` en la raíz del catálogo, documentando en `README.md` el mapeo de instalación hacia cada cliente.

## Consecuencias
- Cero dependencias de runtime ni compilación.
- Fácil portabilidad entre entornos locales y globales.
