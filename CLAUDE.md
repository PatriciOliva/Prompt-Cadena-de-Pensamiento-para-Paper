# Sistema editorial Q1 WoS — Sociología

Este repositorio contiene un sistema de edición académica compuesto por un
agente coordinador (`.claude/agents/editor-jefe-wos.md`) y 20 skills
especializadas (`.claude/skills/`).

## Regla de activación

Cuando el usuario suba, pegue o referencie un **borrador de artículo
académico** (en cualquier formato: md, docx, pdf, txt, o texto pegado en el
chat), lanza inmediatamente el agente `editor-jefe-wos` con la herramienta
Agent, pasándole la ubicación del borrador. No edites el manuscrito
directamente desde la conversación principal: el agente coordina el pipeline
completo de 20 skills y devuelve la versión publicable más el dictamen.

Si el usuario solo hace preguntas sobre el sistema (sin subir borrador),
responde directamente sin lanzar el agente.

## Convenciones del repositorio

- Los manuscritos en proceso viven en `manuscritos/<slug>/` con:
  `00-original.md` (intocable), `manuscrito.md` (versión de trabajo),
  `informes/` (un informe por skill) y `DICTAMEN-EDITORIAL.md`.
- Ninguna skill puede inventar datos, citas, DOIs ni resultados. Los vacíos
  se marcan `[PENDIENTE AUTOR: ...]` en el texto.
- Idioma de trabajo: el del borrador (español o inglés). Traducción solo si
  el usuario la pide.
- El orden del pipeline y las reglas de coordinación están definidos en el
  agente `editor-jefe-wos`; las skills no se invocan sueltas salvo petición
  explícita del usuario (p. ej., "revísame solo la metodología").
