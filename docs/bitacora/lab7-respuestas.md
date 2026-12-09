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

Las estadísticas decían 100 filas en CARRITO y había 200100 (2001 veces más), con STALE = YES y 200000 inserciones sin recoger. Antes, el plan usaba NESTED LOOPS (E-Rows 100, A-Rows 200K) con 211376 lecturas lógicas y 592 ms. Después de GATHER_TABLE_STATS usa HASH JOIN (E-Rows 200K) con 5923 lecturas, 35,7 veces menos. El tiempo apenas cambia (unos 600 ms); la mejora está en las lecturas.
Fuentes: 20261209T192614Z_C12_entender.txt, 20261209T192618Z_C12_diagnosticar.txt, 20261209T192622Z_C12_solucionar.txt y 20261209T192627Z_C12_validar.txt.

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La tarea "auto optimizer stats collection" está ENABLED, pero solo corre en la ventana de mantenimiento: la siguiente (WEDNESDAY_WINDOW) empieza a las 22:00 y dura 4 h. El informe de primera hora se ejecutaría con estadísticas viejas durante todo el día. STALE_PERCENT es 10 y aquí hubo un 2000 % de cambios.
Debe recoger el proceso que carga, justo al terminar la carga, con GATHER_TABLE_STATS dentro del propio job (runbook RB-2).
Fuente: 20261209T192630Z_C12_observar.txt.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Pendientes: SET_TABLE_PREFS('PUBLISH','FALSE') y GATHER_TABLE_STATS con histograma en ESTADO; se comprueba en DBA_TAB_PENDING_STATS (1000000 filas, 19:27:53) frente a DBA_TAB_STATISTICS (publicadas, 19:27:30).
Probar: optimizer_use_pending_statistics = TRUE en mi sesión y EXPLAIN PLAN; la estimación pasó de 250000 a 185277 (reales 185277), leída en PLAN_TABLE.
Publicar: PUBLISH_PENDING_STATS y PUBLISH vuelve a TRUE; DBA_TAB_STATISTICS muestra STALE = NO.
Restaurar: RESTORE_TABLE_STATS a hace 60 s; DBA_TAB_STATS_HISTORY (retención 31 días) y DBA_TAB_COL_STATISTICS (HISTOGRAM = NONE tras restaurar).
Bloquear: LOCK_TABLE_STATS; DBA_TAB_STATISTICS.STATTYPE_LOCKED = ALL.
Fuentes: 20261209T192750Z_C13_diagnosticar.txt, 20261209T192805Z_C13_solucionar.txt, 20261209T192808Z_C13_validar.txt y 20261209T192824Z_C13_observar.txt.

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

ORA-20005: object statistics are locked (stattype = ALL). Es el comportamiento esperado: protege la tabla de la tarea automática. Si de verdad hace falta recoger, se hace como decisión consciente con GATHER_TABLE_STATS(..., force => TRUE), o se desbloquea con UNLOCK_TABLE_STATS (lo hice al final del caso).
Fuente: 20261209T192824Z_C13_observar.txt.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

Antes: 5266 lecturas lógicas y 67,8 ms por apertura (TABLE ACCESS FULL, para mostrar 2056 de 1000000 pedidos). Después: 118 lecturas y 2,05 ms, 44,6 veces menos lecturas y 33 veces menos tiempo.
Creé IX_T6_C14_PEND (estado, canal, fecha_pedido) con INVISIBLE ONLINE. EXPLAIN PLAN seguía mostrando el full scan. En mi sesión activé optimizer_use_invisible_indexes = TRUE y la consulta real usó INDEX RANGE SCAN con 116 lecturas. Después lo hice VISIBLE.
Fuentes: 20261209T192938Z_C14_provocar.txt, 20261209T192956Z_C14_solucionar.txt y 20261209T192959Z_C14_validar.txt.

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

Cambiar el canal de 20000 pedidos generó 9008 KB de redo sin mantener el índice, 10403 KB con el índice INVISIBLE y 10402 KB con VISIBLE: 1395 KB más (+15,5 %) en ambos casos. Demuestra que invisible no significa gratis: el optimizador no lo usa, pero cada DML lo mantiene. Por eso un índice que se quiere borrar no se deja invisible indefinidamente.
Fuente: 20261209T193007Z_C14_observar.txt.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

SLI: p95 de la búsqueda por código postal. SLO: p95 < 20 ms.
Antes (V1): p95 de 520,4 ms (p50 159,4 ms) y 1547 llamadas en 120 s, es decir, INCUMPLE. Después (V2, misma carga): p95 de 1,11 ms y 31335 búsquedas (20,3 veces más). Lecturas por ejecución: 103 frente a 5290.
Instantáneas AWR de la V1: 45 (19:33:46) a 46 (19:35:51). La línea base ANTES se registró a las 19:35:53 (SQL_ID 0dbx7196jdajy, plan 2571571058).
Fuentes: 20261209T193553Z_C17_provocar.txt, 20261209T193555Z_C17_entender.txt y 20261209T193816Z_C17_validar.txt.

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

ASH: la web (acción C17_V1) pasó sus muestras sobre 0dbx7196jdajy en ON CPU (258) y resmgr:cpu quantum (66). AWR (intervalo 45 a 46): ese SQL tuvo 1526 ejecuciones, 330,1 s y 5290 lecturas por ejecución. ADDM: 366 s de DB time, AAS 2,84; el hallazgo 1 (Top SQL, 83,87 %) recomienda SQL Tuning Advisor y el hallazgo 2 es la limitación de CPU del Resource Manager (26,25 %).
Ninguno de los tres decía por qué es lento. Eso lo dio el plan real: filter(TO_NUMBER("CODIGO_POSTAL")=:B1), porque la V1 pasa un NUMBER contra una columna VARCHAR2 y el índice IX_T6_PED_CP no se puede usar.
Único cambio: la web pasa a llamar a APP.BUSCAR_CP_V2 con TO_CHAR(:cp) (parámetro VARCHAR2). No se creó ningún índice ni se tocó el optimizador.
Fuentes: 20261209T193603Z_C17_diagnosticar.txt, 20261209T193607Z_C17_solucionar.txt y 20261209T193819Z_C17_observar.txt.

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

Lunes: plan 1767728868 (INDEX RANGE SCAN por IX_T6_PED_ESTADO), 194 lecturas por ejecución y 14 ms.
Martes: plan 2571571058 (TABLE ACCESS FULL), 5227 lecturas y 54,3 ms, 27 veces más lecturas con el mismo SQL_ID 8hn59jfgw00y7.
Con la línea base SQL_PLAN_0a27u7nan424ba00b9863: plan 1767728868 otra vez, 189 lecturas y 29,8 ms, con las estadísticas del martes intactas (ESTADO sigue con HISTOGRAM = NONE).
Fuentes: 20261209T194059Z_C18_provocar.txt, 20261209T194102Z_C18_entender.txt, 20261209T194112Z_C18_solucionar.txt y 20261209T194115Z_C18_validar.txt.

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

El plan nuevo (SQL_PLAN_0a27u7nan424b95a18d93, recorrido completo) entró como AUTO-CAPTURE y no aceptado. La evolución (SPM EVOLVE, TASK_158) lo ejecutó y lo comparó con la línea base: no pasó el criterio de beneficio porque su rendimiento verificado era 0,13281 veces peor que el de la línea base, así que sigue ACC = NO.
Pendiente: la causa sigue ahí. La preferencia METHOD_OPT de PEDIDO es FOR ALL COLUMNS SIZE 1, y cada recogida nocturna borra el histograma de ESTADO. Hay que corregir la preferencia para que conserve el histograma de ESTADO (SIZE 254) y volver a recoger con el ciclo de C13 (runbook RB-2). SPM solo da tiempo.
Fuentes: 20261209T194105Z_C18_diagnosticar.txt y 20261209T194120Z_C18_observar.txt.

## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):** la búsqueda por código postal (buscar_cp_v2, SQL_ID 53mx77snb43uw) iba lenta sin ningún despliegue: 5276 lecturas por ejecución y 82,3 ms, frente a 103 lecturas y 0,8 ms que AWR guardaba en la instantánea 48 (plan 2982358210). El cursor actual tenía plan 2571571058 (TABLE ACCESS FULL, coste 1447).
- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 (una consulta va lenta). `t6 top 5 gets t6_cp` (sin cursores hasta ejecutar la V2), `caso C17 solucionar` para generar el cursor, `t6 plan 53mx77snb43uw` (plan real, bind VARCHAR2 '30038', predicado sin TO_NUMBER, historia en AWR con otro plan_hash) y `t6 indices PEDIDO`, que mostraba IX_T6_PED_CP en estado UNUSABLE y VISIBLE.
- **Causa raíz:** el índice IX_T6_PED_CP estaba UNUSABLE. El optimizador ignora los índices inutilizables y recorre la tabla entera. No era la conversión de tipos de C07: la V2 pasa el tipo correcto.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SESSION SET CONTAINER = FREEPDB1;` y `ALTER INDEX t6.ix_t6_ped_cp REBUILD ONLINE;` (RB-3). Es el cambio mínimo: reconstruye solo el índice afectado, sin tocar la aplicación ni las estadísticas, y ONLINE permite DML durante la operación. Después, `dba_indexes` mostró VALID y VISIBLE.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261209T200117Z_INC-606_verificar.txt: índice VALID y VISIBLE, la V2 vuelve a usar IX_T6_PED_CP y 95 lecturas por búsqueda (frente a 5276).
- **Prevención (qué evitaría que se repita):** vigilar DBA_INDEXES.STATUS y alertar si aparece UNUSABLE; si hay operaciones de mantenimiento sobre PEDIDO, usar UPDATE INDEXES o reconstruir los índices al terminar; registrar una línea base de la V2 (lecturas por ejecución) y comparar con ella cuando el ticket diga «va lenta y nadie ha desplegado nada».

## Parte G · Incidente 2 · INC-608
- **Síntoma (con números):** el informe de pedidos por estado (estado = 'P') leía la tabla entera tras el mantenimiento nocturno. El optimizador estimaba 250000 filas y había 20000 (12,5 veces más), con ESTADO sin histograma (NONE) y METHOD_OPT = FOR ALL COLUMNS SIZE 1.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 (el plan cambió) y RB-2. `incidente INC-608 verificar` (estimación frente a reales), `t6 estad PEDIDO` (histogramas en DBA_TAB_COL_STATISTICS, preferencias, historial, STALE y LOCKED en DBA_TAB_STATISTICS). Descarté la obsolescencia: STALE = NO, sin bloqueo y sin pendientes.
- **Causa raíz:** la preferencia METHOD_OPT de PEDIDO era FOR ALL COLUMNS SIZE 1, que borra el histograma de ESTADO en cada recogida, incluida la nocturna. Sin histograma, ESTADO = 'P' se estima como 1/4 de la tabla y el optimizador prefiere el recorrido completo.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SESSION SET CONTAINER = FREEPDB1;` `EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','METHOD_OPT','FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254');` `EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','FALSE');` `EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','PEDIDO');` Probé las pendientes en mi sesión con optimizer_use_pending_statistics = TRUE: estimación de 20000 y plan con INDEX RANGE SCAN. Después `EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6','PEDIDO');` y `EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','TRUE');`. Corrijo la preferencia y no solo la estadística de hoy, y publico con red (RB-2) para no cambiar planes de toda la aplicación a ciegas.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261209T200913Z_INC-608_verificar.txt: estimación 20000 (reales 20000), histograma FREQUENCY y METHOD_OPT con ESTADO SIZE 254.
- **Prevención (qué evitaría que se repita):** fijar METHOD_OPT con la columna sesgada a nivel de tabla, no de recogida; comparar E-Rows y A-Rows de los informes críticos tras cada mantenimiento; registrar una línea base y, si hace falta, un plan SPM como red (C18).

## Parte G · Incidente 3 · INC-610
- **Síntoma (con números):** varias pantallas de la web iban lentas a la vez. La búsqueda por código postal (V2, SQL_ID 53mx77snb43uw) pasó del plan 2982358210 (INDEX RANGE SCAN, 103 lecturas y 0,8 ms en AWR, instantánea 48) al plan 2571571058 (TABLE ACCESS FULL, coste 1447): 5888 lecturas por ejecución y 83,9 ms en la línea base ANTES.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 (el plan cambió) y RB-1. `t6 base registrar ANTES 53mx77snb43uw I610`, V$SYSTEM_PARAMETER (columnas ISDEFAULT e ISMODIFIED) filtrando los parámetros `optimizer%`, `t6 plan 53mx77snb43uw` (plan real, predicado sin conversiones, bind VARCHAR2 y la historia del plan en AWR). El índice IX_T6_PED_CP estaba VALID, así que la causa era común y no el índice.
- **Causa raíz:** el parámetro optimizer_index_cost_adj valía 6000 en FREEPDB1 (por defecto, 100). Multiplica por 60 el coste de cualquier acceso por índice, y el optimizador elige recorridos completos aunque el índice exista. V$SYSTEM_PARAMETER lo marcaba con ISMODIFIED = MODIFIED; la columna ISDEFAULT no lo reflejaba.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SESSION SET CONTAINER = FREEPDB1;` `ALTER SYSTEM RESET optimizer_index_cost_adj;` (quita el valor del SPFILE de la PDB) y `ALTER SYSTEM SET optimizer_index_cost_adj = 100 SCOPE=MEMORY;` (devuelve el valor por defecto a la instancia en ejecución). El cambio es a nivel de la PDB, no de mi sesión: el RESET solo quitó la entrada del SPFILE y hizo falta aplicar el valor también en memoria. Un solo cambio, y revierte la causa común en lugar de forzar hints o índices.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261209T201708Z_INC-610_verificar.txt: valor 100 en FREEPDB1, sin valor en SPFILE y la V2 vuelve a usar IX_T6_PED_CP. Línea base DESPUES: plan 2982358210 con <lecturas por ejecución del hijo nuevo> frente a 5888.
- **Prevención (qué evitaría que se repita):** revisar V$SYSTEM_PARAMETER (ISMODIFIED) tras cualquier «afinado» y registrar los parámetros del optimizador como configuración con un propietario; control de cambios para los parámetros de la PDB; guardar una línea base de las consultas críticas (t6 base) y, si hace falta, un plan SPM como red; alertar si el plan_hash de una consulta crítica cambia.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

El cambio de tipo en la aplicación (C07, y su repetición en C17): la V2 llama a la búsqueda con TO_CHAR(:cp), de modo que el predicado compara texto con texto y vuelve a usar el índice. Bajó las lecturas de 5227 a 95 por búsqueda (55 veces) y el p95 de 234,4 ms a 4,1 ms (57 veces); en C17, el p95 pasó de 520,4 a 1,11 ms y la capacidad de 1547 a 31335 búsquedas con la misma carga. Es un cambio de una línea en la aplicación, sin índices nuevos, sin tocar estadísticas y sin riesgo para el resto de la base. Frente a él, el índice de C14 mejoró 44,6 veces las lecturas (5266 a 118) pero cuesta un 15,5 % más de redo en cada escritura, y CURSOR_SHARING = FORCE (C03) es un puente más lento que las variables de enlace (1230 frente a 760 ms).
Fuentes: 20261209T191355Z_C07_validar.txt, 20261209T193816Z_C17_validar.txt y 20261209T193007Z_C14_observar.txt.

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
No he hecho ningún caso no evaluable.