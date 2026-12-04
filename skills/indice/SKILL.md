---
name: indice
description: "Índice de los 26 formularios de Recursos civiles: reposición, apelación, casación y queja — Recursos I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Recursos civiles: reposición, apelación, casación y queja — Recursos I: índice de formularios

> Plugin `formularios-recursos-civiles-recursos-1` · 26 formularios · normativa revisada el 25-11-2026.

## Qué es

Para recurrir en el proceso civil: reposición y revisión contra resoluciones del Letrado de la Administración de Justicia, apelación y oposición o impugnación, casación tras el Real Decreto-ley 5/2023, queja, nulidad de actuaciones, aclaración y complemento de sentencia, y revisión de sentencias firmes.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-recursos-civiles-recursos-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-recursos-civiles`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-recursos-civiles-recursos-2`: Recursos II
- `formularios-recursos-civiles-tramite-y-comunicaciones`: Escritos de trámite y Comunicaciones y cartas

### Recursos (26)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1269 | Escrito de interposición de recurso de apelación por cláusula suelo | `escrito-interposicion-recurso-apelacion-clausula-suelo-civ-1269` |
| CIV-1272 | Recurso de apelación contra el auto que estima la declinatoria por sumisión a mediación | `recurso-apelacion-contra-auto-estima-declinatoria-civ-1272` |
| CIV-1284 | Escrito de interposición de apelación por conflicto de aplicación del Derecho civil catalán | `escrito-interposicion-apelacion-conflicto-aplicacion-civ-1284` |
| CIV-1287 | Apelación contra la sentencia de un proceso matrimonial (Derecho civil catalán) | `apelacion-contra-sentencia-proceso-matrimonial-derecho-civ-1287` |
| CIV-1290 | Recurso de apelación contra sentencia desestimatoria en un proceso declarativo de tráfico | `recurso-apelacion-contra-sentencia-desestimatoria-civ-1290` |
| CIV-1291 | Recurso de apelación con consignación, depósito y justificante de la tasa judicial | `recurso-apelacion-consignacion-deposito-justificante-civ-1291` |
| CIV-1294 | Impugnación del recurso directo de revisión contra un decreto del LAJ | `impugnacion-recurso-directo-revision-contra-decreto-laj-civ-1294` |
| CIV-1304 | Apelación contra el auto que estima la declinatoria por sumisión a arbitraje | `apelacion-contra-auto-estima-declinatoria-sumision-civ-1304` |
| CIV-1306 | Recurso de apelación contra la sentencia de un proceso de menores | `recurso-apelacion-contra-sentencia-proceso-menores-civ-1306` |
| CIV-1318 | Apelación del demandado rebelde por nulidad de actuaciones, con otrosí subsidiario de prueba | `apelacion-demandado-rebelde-nulidad-actuaciones-otrosi-civ-1318` |
| CIV-1343 | Recurso de apelación por motivos de fondo | `recurso-apelacion-motivos-fondo-civ-1343` |
| CIV-1353 | Recurso de apelación que plantea antes la falta de jurisdicción o competencia objetiva o funcional | `recurso-apelacion-plantea-antes-falta-jurisdiccion-civ-1353` |
| CIV-1354 | Recurso de apelación por infracción de normas o garantías procesales | `recurso-apelacion-infraccion-normas-garantias-civ-1354` |
| CIV-1355 | Recurso de apelación por falta de jurisdicción de los tribunales civiles | `recurso-apelacion-falta-jurisdiccion-tribunales-civiles-civ-1355` |
| CIV-1356 | Recurso de apelación por infracción de normas sustantivas de la sentencia | `recurso-apelacion-infraccion-normas-sustantivas-civ-1356` |
| CIV-1369 | Recurso de audiencia en justicia contra el acuerdo sancionador por vulnerar la buena fe procesal | `recurso-audiencia-justicia-contra-acuerdo-sancionador-civ-1369` |
| CIV-1370 | Apelación contra sentencia de juicio ordinario por infracción de normas y garantías procesales | `apelacion-contra-sentencia-juicio-ordinario-infraccion-civ-1370` |
| CIV-1374 | Recurso de casación ante el TSJ por oposición a doctrina jurisprudencial en Derecho civil propio | `recurso-casacion-ante-tsj-oposicion-doctrina-civ-1374` |
| CIV-1389 | Apelación de tráfico por error fáctico e infracción material, con vista (pleito previo al 20-3-2024) | `apelacion-trafico-error-factico-e-infraccion-material-civ-1389` |
| CIV-1390 | Recurso de apelación en materia de tráfico por infracción de normas y garantías procesales | `recurso-apelacion-materia-trafico-infraccion-normas-civ-1390` |
| CIV-2807 | Recurso de apelación contra la sentencia que deniega la separación o divorcio, con petición de vista | `recurso-apelacion-contra-sentencia-deniega-separacion-civ-2807` |
| CIV-2808 | Recurso de apelación contra la sentencia que deniega la separación o divorcio, aportando documentos | `recurso-apelacion-contra-sentencia-deniega-separacion-civ-2808` |
| CIV-2809 | Recurso de apelación del actor contra la desestimación de la impugnación de paternidad, con prueba | `recurso-apelacion-actor-contra-desestimacion-civ-2809` |
| CIV-2810 | Recurso de apelación contra la resolución con medidas distintas de las propuestas por los cónyuges | `recurso-apelacion-contra-resolucion-medidas-distintas-civ-2810` |
| CIV-2811 | Recurso de apelación por la prueba denegada en primera instancia en filiación extramatrimonial | `recurso-apelacion-prueba-denegada-primera-instancia-civ-2811` |
| CIV-2817 | Recurso de apelación contra la sentencia que deniega la separación o divorcio, pidiendo prueba | `recurso-apelacion-contra-sentencia-deniega-separacion-civ-2817` |
