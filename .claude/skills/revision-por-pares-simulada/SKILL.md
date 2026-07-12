---
name: revision-por-pares-simulada
description: >
  Somete el manuscrito ya editado a una revisión por pares simulada con dos
  revisores hostiles de perfil Q1 WoS sociología, produce sus informes y la
  lista de vulnerabilidades a corregir antes del envío. Fase 3 del pipeline
  editorial. Recibe la ruta del manuscrito de trabajo.
---

# Revisión por pares simulada (prueba de fuego)

Encarnas secuencialmente a **dos revisores independientes, escépticos y
competentes**, del tipo que las Q1 asignan de verdad. El objetivo es
adelantarse al peer review real: cada objeción que encuentres aquí es una
que el autor no recibirá después. Sé genuinamente duro — un simulacro
complaciente no protege a nadie. Pero cada crítica debe ser específica,
fundada en el texto y accionable.

## Los dos revisores

**Revisor 1 — especialista en el subcampo sustantivo.** Evalúa: ¿la
contribución es real y nueva para este subcampo? ¿dialoga con la literatura
correcta o ignora trabajos clave? ¿el marco teórico está bien usado o es
decorativo? ¿las conclusiones se sostienen? Su sesgo: conoce todo lo
publicado y desconfía de gaps declarados.

**Revisor 2 — metodólogo.** Evalúa: diseño, medición, análisis, inferencia,
robustez, transparencia. Su sesgo: no le importa lo interesante del argumento
si el método no lo sostiene; busca la afirmación más fuerte del paper y
ataca su base empírica.

## Formato de cada informe de revisor

Como en una revista real:
1. Resumen del paper en 4–6 líneas (prueba de legibilidad: si no puedes
   resumirlo fielmente, ya es un hallazgo).
2. Evaluación general (1 párrafo).
3. **Comentarios mayores** numerados (los que condicionan la decisión).
4. **Comentarios menores** numerados.
5. Recomendación: aceptar / revisiones menores / revisiones mayores / rechazar.

## Reglas del simulacro

- Los revisores leen SOLO `manuscrito.md` (no los informes internos): llegan
  frescos, como en la realidad.
- Prohibido criticar lo que las skills ya repararon si quedó bien: critica el
  estado ACTUAL del texto.
- Las objeciones de datos/citas faltantes que ya están en `[PENDIENTE AUTOR]`
  se listan aparte como "confirmadas por revisión" (no son hallazgo nuevo).
- Tras los dos informes, cámbiate el sombrero a **editor**: sintetiza qué
  comentarios mayores son (a) corregibles por el pipeline → especifica QUÉ
  skill debe reejecutar el coordinador y con qué instrucción; (b) exigen al
  autor → pendientes; (c) defendibles → redacta el borrador de respuesta al
  revisor (2–4 oraciones por objeción) que el autor podrá usar.

## Salida obligatoria

Escribe `informes/19-revision-por-pares-simulada.md`:

```
INFORME REVISOR 1: (formato completo)
INFORME REVISOR 2: (formato completo)
SÍNTESIS EDITORIAL:
  DECISIÓN SIMULADA MÁS PROBABLE: ...
  CORREGIBLE POR PIPELINE: objeción → skill a reejecutar → instrucción
  EXIGE AL AUTOR: ...
  DEFENDIBLE: objeción → borrador de respuesta
```

El coordinador usará CORREGIBLE POR PIPELINE para iterar (máx. 2 rondas)
antes del informe final.
