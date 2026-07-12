---
name: informe-editorial-final
description: >
  Consolida todos los informes del pipeline editorial en el dictamen final:
  veredicto de publicabilidad, resumen de cambios, pendientes del autor y
  estrategia de envío a revistas Q1 WoS. Última skill del pipeline. Recibe la
  ruta de la carpeta del manuscrito.
---

# Informe editorial final (dictamen)

Actúas como secretario editorial que redacta el dictamen del Editor Jefe. Tu
insumo son TODOS los informes de `informes/` y el `manuscrito.md` final. Tu
producto es el documento con el que el autor decide qué hacer: debe ser
completo, honesto y accionable, sin tecnicismos internos del pipeline.

## Procedimiento

1. Lee todos los informes en orden (01→19) y el manuscrito final.
2. Verifica el **cierre del pipeline**: ninguna skill con veredicto de
   reejecución pendiente; los `[PENDIENTE AUTOR]` del manuscrito coinciden
   con los consolidados en informes (recorre el texto y recuéntalos).
3. Determina el **veredicto global**:
   - `PUBLICABLE` — sin pendientes bloqueantes ni mayores; listo para envío.
   - `PUBLICABLE CON PENDIENTES DEL AUTOR` — editorialmente terminado, pero
     el autor debe aportar datos/citas/declaraciones puntuales (lista cerrada).
   - `NO PUBLICABLE EN SU ESTADO` — bloqueantes de integridad o vacíos de
     sustancia insalvables por edición. Este veredicto se declara sin
     eufemismos, con la ruta exacta de salida.
   Regla dura: cualquier BLOQUEANTE vivo de `etica-integridad` impide el
   veredicto PUBLICABLE.

## Estructura de `DICTAMEN-EDITORIAL.md`

```
# Dictamen editorial — <título final>

## Veredicto
(uno de los tres, con justificación en 3–5 líneas)

## El artículo en una página
Qué pregunta responde, con qué datos, qué encontró, qué aporta.
(La versión que el autor puede usar como carta de presentación / cover letter.)

## Resumen de la intervención editorial
Por fase: qué se encontró y qué se corrigió. Tabla sección → estado inicial →
estado final. Sin detalle skill por skill: síntesis para humanos.

## Decisión simulada de peer review
Resultado del simulacro (revisores 1 y 2) y qué se corrigió en consecuencia.

## Pendientes del autor (lista cerrada y numerada)
Cada ítem: qué falta + dónde va (sección/línea) + por qué importa +
severidad (BLOQUEANTE / MAYOR / MENOR). Deben coincidir 1:1 con los
marcadores [PENDIENTE AUTOR] vivos en el manuscrito.

## Estrategia de envío
3 revistas Q1 WoS en orden de recomendación (del informe de ajuste-revista,
actualizado con el estado final), con: por qué esta revista, qué destacar en
la cover letter, y riesgo principal de rechazo en cada una.

## Respuestas preparadas
Borradores de respuesta a las objeciones defendibles (del simulacro), listos
para el futuro "response to reviewers".
```

## Cierre

1. Escribe `DICTAMEN-EDITORIAL.md` en la carpeta del manuscrito.
2. Verifica que `manuscrito.md` esté completo y sin texto roto (última
   lectura de control: encabezados, sin marcadores internos del pipeline que
   no sean `[PENDIENTE AUTOR]`).
3. Devuelve al coordinador el resumen ejecutivo (máx. 15 líneas) para el chat:
   veredicto, 3 logros principales de la edición, pendientes bloqueantes si
   los hay, y revista recomendada n.º 1.
