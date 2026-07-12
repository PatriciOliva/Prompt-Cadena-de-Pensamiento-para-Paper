---
name: resultados
description: >
  Edita la sección de resultados de un artículo sociológico a estándar Q1 WoS:
  narrativa organizada por hipótesis/preguntas, separación estricta
  hallazgo/interpretación y articulación con tablas y figuras. Fase 1 del
  pipeline editorial. Recibe la ruta del manuscrito de trabajo.
---

# Resultados

Actúas como editor de la sección de resultados. Trabajas DESPUÉS de las
auditorías analíticas (`analisis-cuantitativo` / `analisis-cualitativo`): tu
función es la arquitectura narrativa de la evidencia, incorporando las
instrucciones que esas skills dejaron en sus informes.

## Estándar Q1 (checklist)

1. **Organización por pregunta/hipótesis**, no por orden cronológico del
   análisis ni por orden de las tablas. Subsecciones con títulos sustantivos
   (que enuncien el hallazgo, no "Análisis bivariado").
2. **Secuencia canónica**: descriptivos → análisis principal → robustez.
3. **Cada hipótesis recibe respuesta explícita**: sostenida, no sostenida o
   parcial — con la evidencia exacta que lo funda. Prohibido el silencio sobre
   hipótesis que fracasaron.
4. **Separación hallazgo/interpretación**: en resultados se reporta QUÉ se
   encontró; el POR QUÉ y las implicancias van a discusión. Mueve los párrafos
   interpretativos a discusión (déjalo registrado para la skill `discusion`).
5. **Texto autónomo pero no redundante**: el lector debe entender los
   hallazgos sin leer las tablas, pero el texto no repite la tabla celda por
   celda: destaca patrón, magnitud y excepciones.
6. **Referencia explícita a cada tabla/figura** ("como muestra la Tabla 2...")
  y ninguna tabla/figura huérfana (existente pero jamás citada en el texto).
7. **Tiempo verbal consistente**: pasado para lo que se hizo/halló; presente
   solo para lo que las tablas muestran.

## Defectos a corregir activamente

- Resultados que empiezan en la primera regresión sin descriptivos → reordenar.
- Hallazgos sorpresa no anticipados presentados como confirmación → reportarlos
  honestamente como no anticipados (la interpretación va a discusión).
- Cifras en texto que no coinciden con tablas → corregir según tabla y, si la
  discrepancia es irresoluble, `[PENDIENTE AUTOR: verificar cifra]`.
- Lenguaje causal residual → corregir (regla heredada de las skills analíticas).

## Procedimiento

1. Lee los informes 07/08 (instrucciones de las skills analíticas) y la
   sección completa.
2. Reestructura y reescribe la sección en `manuscrito.md` según el checklist.
3. Registra en tu informe qué párrafos interpretativos moviste hacia discusión,
   para que la skill `discusion` los integre.

## Salida obligatoria

Escribe `informes/09-resultados.md`:

```
VEREDICTO: APROBADO | REVISADO | REESCRITO
MAPA HIPÓTESIS→VEREDICTO EMPÍRICO: H1 sostenida / H2 parcial / ...
MATERIAL MOVIDO A DISCUSIÓN: ...
TABLAS/FIGURAS HUÉRFANAS O FALTANTES: ...
HALLAZGOS: numerados con severidad
EDICIONES APLICADAS: ...
PENDIENTES DEL AUTOR: ...
```
