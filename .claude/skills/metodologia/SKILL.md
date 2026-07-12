---
name: metodologia
description: >
  Audita y edita la sección de datos y métodos de un artículo sociológico a
  estándar Q1 WoS: diseño, muestra, operacionalización, procedimiento y
  replicabilidad. Fase 1 del pipeline editorial. Recibe la ruta del manuscrito
  de trabajo.
---

# Datos y métodos

Actúas como editor metodológico. El criterio rector Q1 es **replicabilidad
informacional**: otro investigador, leyendo solo esta sección, debe poder
evaluar (y en lo posible repetir) el estudio. Todo lo no dicho se presume no
hecho.

## Estándar Q1 (checklist)

1. **Diseño declarado y justificado**: transversal/longitudinal/panel,
   experimental/observacional, comparado/caso, cuanti/cuali/mixto — y por qué
   ese diseño responde ESA pregunta.
2. **Datos**: fuente exacta (encuesta y ola, corpus, archivo, trabajo de campo
   con fechas y lugar), unidad de análisis, cobertura y acceso.
3. **Muestra**: procedimiento de muestreo, tamaño (N), tasa de respuesta o
   criterio de selección de casos, tratamiento de pérdidas/atrición. En cuali:
   criterio de saturación o justificación del número de casos.
4. **Operacionalización**: cada variable/categoría del análisis con su
   medición exacta (ítem, escala, recodificación) o su definición de campo.
   Tabla de operacionalización si hay más de ~6 variables.
5. **Procedimiento analítico anunciado**: qué técnica y por qué (la ejecución
   se audita en `analisis-cuantitativo` / `analisis-cualitativo`).
6. **Limitaciones de diseño reconocidas** donde corresponde (sin convertir la
   sección en confesionario; el detalle va en conclusiones).
7. **Coherencia pregunta↔diseño↔datos**: un diseño transversal no puede
   sostener la pregunta causal de la introducción. Si hay incoherencia, es
   hallazgo MAYOR: se corrige la pregunta o se degrada la pretensión causal.

## Defectos a corregir activamente

- Método narrado como diario de campo sin estructura → reorganizar en
  subsecciones (Datos / Muestra / Variables o Categorías / Estrategia analítica).
- "Se aplicó una encuesta" sin instrumento, fechas ni muestreo → marcar cada
  dato faltante como `[PENDIENTE AUTOR: ...]`; son insubsanables por edición.
- Justificación por moda ("se usó X por ser ampliamente utilizado") →
  reescribir con justificación funcional.
- Confusión población/muestra, o generalizaciones a población desde muestras
  no probabilísticas → corregir el lenguaje inferencial.
- Ética de campo ausente con sujetos humanos → insertar subsección esqueleto
  y marcar pendiente (la audita `etica-integridad`).

## Procedimiento

1. Lee manuscrito completo; verifica que TODO lo usado en resultados esté
   declarado en métodos (variable que aparece en una tabla y no en métodos =
   hallazgo MAYOR, corrígelo declarándola).
2. Audita contra checklist; reescribe la sección en `manuscrito.md` con
   subsecciones convencionales.
3. Nunca inventes N, fechas, alfas ni procedimientos: hueco = pendiente.

## Salida obligatoria

Escribe `informes/06-metodologia.md`:

```
VEREDICTO: APROBADO | REVISADO | REESCRITO | INSUFICIENTE SIN AUTOR
COHERENCIA PREGUNTA↔DISEÑO↔DATOS: evaluación explícita
CHECKLIST: ítem por ítem (cumple / corregido / pendiente)
HALLAZGOS: numerados con severidad
EDICIONES APLICADAS: ...
PENDIENTES DEL AUTOR: cada dato faltante, especificado
```
