# Laboratorio 7 · Respuestas · E020

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->
## Parte B · C01 · Más sesiones no es más rendimiento

1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

Con 1 sesión: 2,3 llamadas/s y p95 de 465,6 ms.
Con 2 sesiones: 4,7 llamadas/s y p95 de 532 ms.
Con 8 sesiones: 4,3 llamadas/s y p95 de 2433,4 ms.

Con 8 sesiones no se atiende más trabajo que con 2, pero la latencia p95 se multiplica por 4,6. Recomiendo un pool de 2 sesiones, igual a CPU_COUNT: atiende el 109 % del throughput de la tanda de 8 y el p95 baja de 2433 ms a 532 ms.
Fuentes: 20261207T121009Z_C01_entender.txt, 20261207T121013Z_C01_diagnosticar.txt, 20261207T121102Z_C01_validar.txt y 20261207T121104Z_C01_observar.txt.

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

Domina resmgr:cpu quantum, con 242 muestras (74,5 %) frente a 83 en ON CPU (25,5 %). En Oracle Free, el gestor de recursos limita la instancia a 2 CPU. El AAS de 7,4 supera CPU_COUNT (2), así que las sesiones hacen cola esperando turno de CPU en lugar de trabajar.
Fuente: 20261207T121013Z_C01_diagnosticar.txt.

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Con 1 sesión: 2,3 x 0,412 s = 0,95, que equivale a 1 sesión.
Con 2 sesiones: 4,7 x 0,415 s = 1,95, que equivale a 2 sesiones.
Con 8 sesiones: 4,3 x 1,740 s = 7,5, que equivale a 8 sesiones.
La concurrencia calculada coincide con las sesiones. Con 8 sesiones, la mayor parte de esa concurrencia es espera, no trabajo útil.
Fuente: 20261207T121104Z_C01_observar.txt.

## Parte C · C03 · Literales y análisis completos

1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Literales: 5033 hard parses y 22790 ms.
Variables de enlace: 31 hard parses y 760 ms.
FORCE: 28 hard parses y 1230 ms.

Mejora de BIND frente a LITERAL: 22790 / 760 = 30,0 veces menos tiempo (-96,7 %).
Mejora de FORCE frente a LITERAL: 22790 / 1230 = 18,5 veces (-94,6 %).
FORCE frente a BIND: 1230 / 760 = FORCE tarda 1,6 veces más.
Reducción de hard parses: 5033 / 31 = 162 veces menos con BIND.
Hard parses por llamada (literales): 5033 / 5000 = 1,01; casi todas las llamadas analizan.
ms por ficha: 4,558 / 0,246 / 0,152 (LITERAL / FORCE / BIND).
CPU sobre el total (literales): 22740 / 22790 = 99,8 %.
Memoria de cursores: 134834 KB / 1024 = 131,7 MB para 5000 cursores de un solo uso.
Parse en el modelo de tiempo: 25,05 s / 496,53 s = 5,0 % del DB time acumulado de la PDB.
El 81 % de PCT_TIEMPO_ANALIZANDO (18460 de 22790 ms) mide la sesión de la carga, no la PDB entera.
Fuentes: 20261207T151839Z_C03_entender.txt, 20261207T151841Z_C03_diagnosticar.txt, 20261207T151847Z_C03_solucionar.txt y 20261207T151855Z_C03_observar.txt.

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

FORCE sustituye los literales por variables del sistema (:SYS_B_N) en tiempo de análisis, y alivia sin tocar la aplicación. Por eso es una medida de la base de datos, no una cura de la aplicación. Además, cambia también los literales que dan selectividad al optimizador, oculta el defecto y es 1,6 veces más lento que BIND (1230 frente a 760 ms).
En V$SQL, el DBA ve una única FORCE_MATCHING_SIGNATURE (14573098645096361820) compartida por 5000 SQL_ID distintos, cada uno con una sola ejecución. Eso indica que la aplicación no usa variables de enlace.
Fuente: 20261207T151841Z_C03_diagnosticar.txt.

## Parte C · C04 · El informe que se desborda a TEMP

1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Antes (informe heredado, política MANUAL): 8470 ms, 5456 bloques escritos y 5456 leídos en TEMP (42,6 MB), con ordenación de tipo 1 PASS.
Después: el informe completo con la PGA automática (AUTO_COMPLETO) tarda 2810 ms y no usa TEMP (0 bloques). El TOP 100 tarda 250 ms, 0 bloques de TEMP y ordenación OPTIMAL. Mejora total: 8470 / 250 = 33,9 veces menos tiempo.
El disparador T6.C04_LEGADO (AFTER LOGON en la cuenta de informes) ejecutaba ALTER SESSION SET workarea_size_policy = MANUAL y sort_area_size = 1048576. Con eso la sesión usaba solo 1 MB para ordenar aunque la instancia tuviera memoria de sobra. Lo eliminé con DROP TRIGGER.
Fuentes: 20261209T164153Z_C04_provocar.txt, 20261209T164157Z_C04_diagnosticar.txt, 20261209T164204Z_C04_solucionar.txt y 20261209T164210Z_C04_observar.txt.

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

El informe completo necesitaba 48,0 MB de área de trabajo y la sesión solo disponía de unos 1016 KB, por eso volcó 43 MB a TEMP (1 PASS). El TOP 100 usa SORT ORDER BY STOPKEY: solo mantiene las 100 mejores filas, así que necesita KB y no MB (MB_OPTIMO 0,0 y ordenación OPTIMAL). Es mejor reducir antes de ordenar que dar más memoria.
Fuentes: 20261209T164157Z_C04_diagnosticar.txt y 20261209T164210Z_C04_observar.txt.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1) en el TABLE ACCESS FULL de PEDIDO. La variable :B1 es de tipo NUMBER (valor 30038) y la columna CODIGO_POSTAL es VARCHAR2. Oracle convierte la columna para compararla con el número, y eso impide usar el índice IX_T6_PED_CP.
Fuente: 20261209T191348Z_C07_diagnosticar.txt.

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

V1: 5227 lecturas lógicas por búsqueda y p95 de 234,4 ms. V2: 95 lecturas y p95 de 4,1 ms. Son 55 veces menos lecturas y 57 veces menos latencia.
EXPLAIN PLAN solo predice: no ejecuta, ni conoce el tipo ni el valor de la variable, y la trata como texto. Por eso mostró access("CODIGO_POSTAL"=:CP), INDEX RANGE SCAN y coste 94, mientras el plan real hacía TABLE ACCESS FULL con coste 1449.
Fuentes: 20261209T191345Z_C07_entender.txt, 20261209T191348Z_C07_diagnosticar.txt y 20261209T191355Z_C07_validar.txt.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Antes: la línea 3 (TABLE ACCESS BY INDEX ROWID BATCHED CLIENTE, filtro COMUNIDAD) estimaba 3 filas y salieron 56; la línea 1 estimaba 28 y salieron 599.
Después del grupo de columnas (CIUDAD, COMUNIDAD): la línea 3 estima 50 (real 56) y la línea 1 estima 496 (real 599). El plan sigue siendo el mismo (hash 2405883318); lo que se corrigió fue la estimación.
Se separan por primera vez en la línea 3, la más interna. Las líneas 1 y 2 heredan el error.
Fuentes: 20261209T191515Z_C08_diagnosticar.txt y 20261209T191519Z_C08_solucionar.txt.

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

Porque supone que CIUDAD y COMUNIDAD son independientes: 100000 × 1/2000 × 1/18 ≈ 2,9 clientes. Pero están correlacionadas (cada ciudad pertenece a una sola comunidad, MAX_COMUNIDADES_POR_CIUDAD = 1), así que hay 56. El grupo de columnas cuenta las 2000 combinaciones distintas, y 100000 / 2000 = 50.
Fuentes: 20261209T191512Z_C08_entender.txt y 20261209T191524Z_C08_observar.txt.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
