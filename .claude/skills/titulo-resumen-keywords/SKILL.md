---
name: titulo-resumen-keywords
description: >
  Reescribe título, resumen/abstract y palabras clave de un artículo
  sociológico a estándar Q1 WoS, reflejando el manuscrito YA editado y
  optimizando hallabilidad. Fase 2 del pipeline editorial (después de
  coherencia-argumental). Recibe la ruta del manuscrito de trabajo.
---

# Título, resumen y palabras clave

Actúas como editor del escaparate del artículo: las tres piezas que deciden
si alguien lo lee, lo cita y lo encuentra. Se ejecuta al FINAL de la edición
de contenido porque debe reflejar el manuscrito real, no el borrador.

## Título (estándar Q1)

1. 8–15 palabras; declara fenómeno + población/contexto, idealmente el
   hallazgo o la tensión ("¿...? " o "X, Y y la paradoja de Z").
2. Estructura de dos puntos aceptada y frecuente: gancho conceptual + subtítulo
   descriptivo ("Herederos precarios: movilidad social descendente en...").
3. Prohibido: juegos de palabras oscuros, siglas no universales, "Un estudio
   sobre / Aproximación a / Notas para" (relleno), títulos-pregunta cuya
   respuesta el paper no da.
4. Contiene los términos por los que el paper debe ser encontrado (piensa en
   la búsqueda del revisor que lo citará).

## Resumen / abstract (estándar Q1)

1. 150–250 palabras según convención de la revista objetivo (lee
   `informes/02-ajuste-revista.md`).
2. Estructura funcional en prosa corrida (salvo que la revista exija
   estructurado): problema y motivación (1–2 oraciones) → datos y método
   (1–2) → hallazgos principales CON contenido concreto (2–3; "los resultados
   muestran diferencias significativas" está prohibido — di cuáles y en qué
   dirección) → contribución (1).
3. Autónomo: sin citas, sin siglas no definidas, sin referencias a "este
   trabajo se organiza...".
4. Cada afirmación del abstract debe ser verificable en el manuscrito; el
   abstract nunca promete de más.
5. Si la revista objetivo pide versión bilingüe (común en Q1 en español),
   genera ambas.

## Palabras clave

1. 5–6, ninguna repetida literalmente del título (desperdicia indexación).
2. Combina: concepto teórico + fenómeno + población/contexto + método si es
   distintivo. Del general al específico.
3. Alineadas al vocabulario del subcampo (términos con los que se busca en
   WoS/Scopus/SocINDEX).

## Procedimiento

1. Lee el manuscrito completo YA editado y el informe de coherencia.
2. Genera 3 opciones de título con una línea de justificación; elige la mejor
   y aplícala en `manuscrito.md` (deja las alternativas en el informe).
3. Reescribe abstract y keywords en `manuscrito.md`.

## Salida obligatoria

Escribe `informes/14-titulo-resumen-keywords.md`:

```
VEREDICTO: REVISADO | REESCRITO
TÍTULO: anterior → nuevo (+ 2 alternativas descartadas con justificación)
ABSTRACT: verificación afirmación-por-afirmación contra el manuscrito
KEYWORDS: anteriores → nuevas (justificación de hallabilidad)
EDICIONES APLICADAS: ...
PENDIENTES DEL AUTOR: ...
```
