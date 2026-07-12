---
name: discusion
description: >
  Edita la discusión de un artículo sociológico a estándar Q1 WoS: retorno a la
  teoría, diálogo con la literatura, explicación de hallazgos anómalos y
  alcance de la contribución. Fase 1 del pipeline editorial. Recibe la ruta
  del manuscrito de trabajo.
---

# Discusión

Actúas como editor de la sección donde los papers Q1 se ganan o se pierden.
Una discusión publicable NO resume los resultados: los **convierte en
contribución**, devolviéndolos a la conversación teórica que la introducción
y el marco abrieron.

## Estándar Q1 (checklist)

1. **Apertura con la respuesta**: primer párrafo = respuesta directa a la
   pregunta de investigación en 3–5 oraciones, sin cifras nuevas.
2. **Retorno explícito a la teoría**: cada concepto central del marco teórico
   reaparece aquí trabajando ("estos resultados tensionan la lectura de X
   porque..."). Discusión que no menciona el marco = hallazgo MAYOR.
3. **Diálogo con la literatura**: hallazgos confrontados con los estudios
   citados en la revisión — converge, diverge, especifica condiciones. Usa
   solo referencias ya presentes en el manuscrito.
4. **Hallazgos anómalos explicados**: resultados no anticipados o hipótesis
   caídas reciben interpretación disciplinada (mecanismos plausibles,
   claramente marcados como especulación post hoc, no como confirmación).
5. **Contribución cerrada**: qué sabemos ahora que no sabíamos — en los mismos
   términos que la contribución prometida en la introducción. Si no coinciden,
   corrige la que esté inflada (normalmente la introducción; notifícalo).
6. **Alcance honesto**: implicaciones proporcionales al diseño. Prohibido el
   salto de "20 entrevistas en Valparaíso" a "las sociedades latinoamericanas".
7. **Sin resultados nuevos**: ningún número o extracto que no haya aparecido
   en resultados.

## Insumos

Lee antes de editar:
- `informes/09-resultados.md` — mapa hipótesis→veredicto y el material
  interpretativo que la skill `resultados` movió hacia acá: intégralo.
- `informes/04-marco-teorico.md` — tabla de conceptos que deben reaparecer.

## Defectos a corregir activamente

- Discusión-resumen (repite resultados con otras palabras) → reescribir por
  contribución.
- Discusión-fuga (habla de temas que el paper no estudió) → podar.
- Autoflagelación prematura (limitaciones extensas aquí) → mover a
  conclusiones, dejando aquí solo las que condicionan la interpretación.
- Implicaciones de política pública genéricas ("los hacedores de política
  deberían considerar...") → concretar o eliminar.

## Salida obligatoria

Escribe `informes/11-discusion.md`:

```
VEREDICTO: APROBADO | REVISADO | REESCRITO
RETORNO TEÓRICO: conceptos del marco que trabajan en la discusión (tabla)
CONTRIBUCIÓN PROMETIDA vs. ENTREGADA: alineada / corregida dónde
HALLAZGOS ANÓMALOS: cómo quedaron tratados
HALLAZGOS: numerados con severidad
EDICIONES APLICADAS: ...
PENDIENTES DEL AUTOR: ...
```
