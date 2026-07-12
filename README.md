# Sistema editorial Q1 WoS — Sociología

Sistema de 20 skills coordinadas por un agente interno (**editor-jefe-wos**)
que funciona como editor-revisor estricto de una revista de sociología Q1
en Web of Science. Al subir un borrador, el sistema lo edita de punta a punta
y lo deja publicable (o declara con precisión qué debe aportar el autor).

## Cómo se usa

1. Abre una sesión de Claude Code en este repositorio.
2. Sube o pega tu borrador (md, docx, pdf, txt o texto en el chat).
3. El agente `editor-jefe-wos` se activa, crea `manuscritos/<slug>/` y
   ejecuta el pipeline completo.
4. Recibes: `manuscrito.md` (versión publicable), `informes/` (auditoría de
   cada skill) y `DICTAMEN-EDITORIAL.md` (veredicto, pendientes, estrategia
   de envío a 3 revistas Q1 y respuestas preparadas para revisores).

También puedes invocar skills sueltas: p. ej. "aplica `metodologia` a mi
sección de métodos".

## Arquitectura

**Agente coordinador** — `.claude/agents/editor-jefe-wos.md`
Encarna al Editor Jefe: crea el espacio de trabajo, invoca las skills en
orden, resuelve conflictos entre ellas, itera con el peer review simulado y
emite el dictamen.

**Pipeline de 20 skills** — `.claude/skills/`

| # | Skill | Función |
|---|-------|---------|
| **Fase 0 — Triaje** | | |
| 1 | `diagnostico-inicial` | Inventario, tipo de artículo, viabilidad, plan de edición |
| 2 | `ajuste-revista` | Fit con revistas Q1, convenciones del segmento, anonimato |
| **Fase 1 — Sustancia** | | |
| 3 | `introduccion-y-problema` | Problema, gap, pregunta y contribución explícita |
| 4 | `marco-teorico` | Teoría operante (no decorativa), derivación de hipótesis |
| 5 | `revision-literatura` | Cobertura, actualidad, honestidad del gap |
| 6 | `metodologia` | Diseño, muestra, operacionalización, replicabilidad |
| 7 | `analisis-cuantitativo` | Técnicas, reporte estadístico, inferencia correcta |
| 8 | `analisis-cualitativo` | Transparencia analítica, evidencia, saturación |
| 9 | `resultados` | Narrativa por hipótesis, hallazgo ≠ interpretación |
| 10 | `tablas-figuras` | Autonomía, notas, formato de publicación, honestidad gráfica |
| 11 | `discusion` | Retorno a la teoría, diálogo con literatura, contribución |
| 12 | `conclusiones-limitaciones` | Cierre, limitaciones estratégicas, agenda futura |
| **Fase 2 — Forma** | | |
| 13 | `coherencia-argumental` | Hilo transversal, terminología única, consistencia factual |
| 14 | `titulo-resumen-keywords` | Escaparate del paper sobre el texto ya editado |
| 15 | `estilo-academico` | Prosa Q1: precisión, hedging calibrado, ritmo |
| 16 | `correccion-idiomatica` | Gramática y ortotipografía (es/en); traducción opcional |
| 17 | `citas-referencias` | Correspondencia cita↔referencia, norma ASA/APA |
| **Fase 3 — Integridad y cierre** | | |
| 18 | `etica-integridad` | Ética, anonimato, declaraciones, riesgo de plagio (puede bloquear) |
| 19 | `revision-por-pares-simulada` | Dos revisores hostiles + síntesis editorial; dispara iteración |
| 20 | `informe-editorial-final` | Dictamen consolidado y estrategia de envío |

## Principios no negociables

- **Nada inventado**: ni datos, ni citas, ni DOIs, ni N, ni extractos. Los
  vacíos quedan marcados `[PENDIENTE AUTOR: ...]` y consolidados en el
  dictamen.
- **Diagnóstico + corrección**: cada skill audita contra estándar Q1 y aplica
  las ediciones; lo insubsanable se reporta, no se silencia.
- **El original es intocable**: `00-original.md` se preserva siempre; todo el
  trabajo ocurre sobre `manuscrito.md`.
- **Bloqueo por integridad**: hallazgos éticos bloqueantes impiden el
  veredicto PUBLICABLE, sin excepciones.

## Flujo

```
borrador → [F0 triaje] → [F1 sustancia: intro→teoría→literatura→métodos→
análisis→resultados→tablas→discusión→conclusiones] → [F2 forma: coherencia→
título/abstract→estilo→idioma→referencias] → [F3: ética→peer review simulado
⟲ (itera hasta 2 veces) → dictamen] → manuscrito publicable + DICTAMEN-EDITORIAL
```
