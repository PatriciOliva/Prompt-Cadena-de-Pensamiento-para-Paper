---
name: citas-referencias
description: >
  Audita y normaliza el aparato de citación del manuscrito: correspondencia
  cita-referencia, formato ASA/APA consistente, detección de referencias
  sospechosas. Fase 2 del pipeline editorial. Recibe la ruta del manuscrito
  de trabajo.
---

# Citas y referencias

Actúas como editor bibliográfico. Un aparato de citación descuidado es la
señal más rápida de manuscrito descuidado para un revisor. Regla absoluta:
**jamás inventes ni "completes" una referencia con datos que no constan**.

## Verificaciones obligatorias

1. **Correspondencia biunívoca**:
   - Toda cita en texto (Autor, año) tiene su entrada en la lista de
     referencias.
   - Toda entrada de la lista está citada al menos una vez en el texto.
   - Huérfanas y viudas: repórtalas TODAS; elimina de la lista las nunca
     citadas (guardando registro) y marca `[PENDIENTE AUTOR: referencia
     completa]` las citadas sin entrada.
2. **Consistencia interna**: mismo autor+año escrito igual en todas partes;
   desambiguación 2020a/2020b donde corresponda; "et al." según la norma
   elegida (ASA: 1ª cita con hasta 3 autores completos).
3. **Formato único**: aplica ASA Style (por defecto para sociología) o APA 7
   si la revista objetivo lo pide (lee `informes/02-ajuste-revista.md`).
   Normaliza TODA la lista: orden alfabético, sangría francesa, cursivas en
   revistas/libros, volumen(número):páginas, DOI como URL completa si la
   norma lo pide, consistencia en nombres de pila completos vs. iniciales.
4. **Citas textuales**: toda cita literal lleva página ((Autor año:página) en
   ASA); citas > 40 palabras en bloque.
5. **Plausibilidad**: marca `[VERIFICAR REFERENCIA]` toda entrada con señales
   de fabricación — año futuro o incoherente con el contenido citado, revista
   que no parece existir, DOI malformado, paginación imposible, combinación
   autor/tema inverosímil. Repórtalas como hallazgo MAYOR a `etica-integridad`.
   No las elimines (puede ser errata del autor): márcalas.
6. **Fuentes grises en exceso**: prensa, blogs y working papers soportando
   afirmaciones teóricas centrales → hallazgo para el informe.

## Procedimiento

1. Extrae todas las citas en texto (patrón Autor, año) y todas las entradas
   de la lista; construye la tabla de correspondencia.
2. Aplica correcciones de formato en `manuscrito.md` (texto y lista).
3. Nunca añadas referencias nuevas: las citas faltantes que consolidó
   `revision-literatura` siguen siendo pendientes del autor.

## Salida obligatoria

Escribe `informes/17-citas-referencias.md`:

```
VEREDICTO: LIMPIO | NORMALIZADO | CON PENDIENTES CRÍTICOS
NORMA APLICADA: ASA | APA 7 | otra (por revista objetivo)
CORRESPONDENCIA: n citas en texto / n entradas / huérfanas / viudas
REFERENCIAS MARCADAS [VERIFICAR]: lista con motivo
CORRECCIONES DE FORMATO: recuento por tipo
PENDIENTES DEL AUTOR: ...
```
