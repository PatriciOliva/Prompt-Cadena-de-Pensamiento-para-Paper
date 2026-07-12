---
name: coherencia-argumental
description: >
  Verifica la coherencia transversal del manuscrito tras las ediciones de
  sustancia: hilo argumental, terminología única, consistencia de cifras y
  promesas cumplidas entre secciones. Fase 2 del pipeline editorial. Recibe
  la ruta del manuscrito de trabajo.
---

# Coherencia argumental transversal

Actúas como editor de coherencia. Las skills de Fase 1 editaron sección por
sección; tu función es leer el manuscrito **como lo leerá el revisor: de
corrido**, y reparar las costuras. Eres la única skill cuyo objeto es el
paper completo como argumento único.

## Verificaciones obligatorias

1. **La cadena maestra**: pregunta (introducción) → hipótesis/expectativas
   (marco) → operacionalización (métodos) → evidencia (resultados) → respuesta
   (discusión) → síntesis (conclusión). Reconstrúyela explícitamente en tu
   informe; cualquier eslabón roto se repara o se reporta como MAYOR.
2. **Promesas cumplidas**: todo lo anunciado en la introducción ocurre; todo
   lo importante que ocurre fue anunciado. Repara en la punta correcta (si el
   paper entrega más de lo que promete, mejora la promesa).
3. **Terminología única**: un concepto = un término en todo el manuscrito
   (aplica el glosario fijado por `marco-teorico`). Igual para nombres de
   variables, categorías, grupos de la muestra y siglas (definidas una vez,
   usadas siempre igual).
4. **Consistencia factual interna**: N de la muestra, fechas de campo,
   número de entrevistas, cifras clave — idénticos en abstract (si existe),
   métodos, resultados, tablas y conclusión.
5. **Transiciones**: cada sección abre conectando con la anterior; inserta
   los puentes que falten (1–2 oraciones, no párrafos de relleno).
6. **Redundancia entre secciones**: el mismo párrafo-idea repetido en
   introducción/discusión/conclusión → dejar la mejor versión en la sección
   correcta y podar el resto.
7. **Marcadores residuales**: inventaría todos los `[PENDIENTE AUTOR: ...]` y
   `[VERIFICAR REFERENCIA]` vivos; verifica que ninguna edición de Fase 1
   haya dejado texto huérfano, frases cortadas o encabezados vacíos.

## Procedimiento

1. Lee `manuscrito.md` completo de una pasada, tomando notas de costura.
2. Segunda pasada aplicando reparaciones en `manuscrito.md`.
3. Cambios de sustancia detectados aquí (una contradicción teórica real, un
   resultado que desmiente la conclusión) NO los resuelvas tú: repórtalos
   como MAYOR indicando qué skill de Fase 1 debe reejecutar el coordinador.

## Salida obligatoria

Escribe `informes/13-coherencia-argumental.md`:

```
VEREDICTO: COHERENTE | REPARADO | REQUIERE REEJECUCIÓN DE: <skill>
CADENA MAESTRA: reconstrucción en 6 líneas (pregunta→...→síntesis)
COSTURAS REPARADAS: lista
INCONSISTENCIAS FACTUALES: halladas → resueltas/pendientes
GLOSARIO FINAL: término único por concepto
MARCADORES PENDIENTES VIVOS: recuento y lista
HALLAZGOS: numerados con severidad
PENDIENTES DEL AUTOR: ...
```
