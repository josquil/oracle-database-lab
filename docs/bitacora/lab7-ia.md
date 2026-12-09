He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E020

## Entrada 1
- **Herramienta:** Perplexity (asistente de IA conversacional).
- **Prompt (literal, copiado tal cual):**

```text
Me sale un fallo, como lo soluciono?== Top 5 sentencias por gets (filtro: t6_cp) ==
-- Siguiente paso: «t6 plan SQL_ID» para ver el plan real de la que más pesa.
== 1 · Hijos del cursor SQL_ID ==
== 2 · Plan real (ALLSTATS LAST) con predicados y variables de enlace observadas ==

PLAN_TABLE_OUTPUT

SQL_ID: SQL_ID cannot be found

== 3 · Historia del plan en AWR (si la sentencia llegó a una instantánea) ==
-- ¿Dos plan_hash distintos para el mismo SQL_ID? El plan ha cambiado: playbook PB-3.
== 1 · Índices de T6.PEDIDO ==

INDEX_NAME           COLUMNAS                       STATUS     VISIBLE   LEAF_BLOCKS DISTINCT_KEYS CLUSTERING_FACTOR CF PARECE

-------------------- ------------------------------ ---------- --------- ----------- ------------- ----------------- ------------

IX_T6_C14_PEND       ESTADO, CANAL, FECHA_PEDIDO    VALID      VISIBLE          3304       1000000             26665 INTERMEDIO
IX_T6_PED_CLIENTE    ID_CLIENTE                     VALID      VISIBLE          2216        100816            999041 A FILAS
IX_T6_PED_CP         CODIGO_POSTAL                  UNUSABLE   VISIBLE          2370         11000            991398 A FILAS
IX_T6_PED_ESTADO     ESTADO                         VALID      VISIBLE          1814             4             10065 A BLOQUES
IX_T6_PED_FECHA      FECHA_PEDIDO                   VALID      VISIBLE          2653        998528              5220 A BLOQUES
PK_T6_PEDIDO         ID_PEDIDO                      VALID      VISIBLE          2088       1000000              5220 A BLOQUES
== 2 · Redundancia: índices cuyas columnas son el principio de otro índice ==

REDUNDANTE           COLUMNAS                       CUBIERTO_POR

-------------------- ------------------------------ --------------------

IX_T6_PED_ESTADO     ESTADO                         IX_T6_C14_PEND
== 3 · Uso registrado (DBA_INDEX_USAGE) ==

INDEX_NAME              ACCESOS EJECUCIONES LAST_USED

-------------------- ---------- ----------- -------------------

IX_T6_PED_CP              31091       31075 2026-12-09 19:47:53
PK_T6_PEDIDO                431         431 2026-12-07 12:12:19
== 4 · Selectividad de cada columna (1/distintos) ==

COLUMN_NAME      NUM_DISTINCT PCT_POR_VALOR HISTOGRAM

---------------- ------------ ------------- ---------------

ID_PEDIDO             1000000         .0001 NONE
FECHA_PEDIDO           998528         .0001 NONE
ID_CLIENTE             100816          .001 NONE
IMPORTE                 49908          .002 NONE
CODIGO_POSTAL           11000         .0091 NONE
ESTADO                      4            25 NONE
CANAL                       3       33.3333 NONE
```

- **Código recibido (el fragmento, o la ruta del archivo donde está):**

```sql
sqlplus T6_APP@FREEPDB1
EXEC t6.app.buscar_cp_v2('30038');
EXIT
```

- **Dónde lo usé (parte, script o pregunta):** Parte G · INC-606 (el incidente con el índice IX_T6_PED_CP en estado UNUSABLE).
- **Propósito (para qué lo necesitaba):** Las herramientas `t6 top` y `t6 plan` no encontraban ninguna sentencia (SQL_ID cannot be found), así que necesitaba un cursor en la memoria compartida para poder ver su plan.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera línea abre una sesión de sqlplus con el usuario T6_APP en FREEPDB1. La segunda ejecuta el procedimiento buscar_cp_v2 del paquete app con el código postal '30038', lo que crea el cursor de la búsqueda. La tercera cierra sqlplus. Con ese cursor ya creado pude ejecutar `t6 plan` y ver el plan real.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261209T200117Z_INC-606_verificar.txt

## Entrada 2
- **Herramienta:** Perplexity (asistente de IA conversacional).
- **Prompt (literal, copiado tal cual):**

```text
La salida: == INC-608 · verificar · alumno E020 · semilla 20

Session altered.

OK    Incidente INC-608 roto para E020 (semilla 20) el 2026-12-09 20:03 · informe por estado = P
FALLO Estimación para estado = 'P': 250000 filas (reales 20000)
FALLO ESTADO tiene histograma: NONE
FALLO La próxima recogida conservará el histograma: METHOD_OPT = FOR ALL COLUMNS SIZE 1
   evidencia: docs/bitacora/lab7/evidencia/incidentes/20261209T200402Z_INC-608_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook
== 1 · Estadísticas de la tabla T6.PEDIDO ==

TABLE_NAME           NUM_ROWS     BLOCKS AVG_ROW_LEN LAST_ANALYZED       STALE LOCKED
------------------ ---------- ---------- ----------- ------------------- ----- ------
PEDIDO                1000000       5312          32 2026-12-09 20:03:13 NO
== 2 · Cambios desde la última recogida (DBA_TAB_MODIFICATIONS; obsoleta si pasan del 10%) ==
== 3 · Columnas: lo que sabe el optimizador de cada una ==

COLUMN_NAME                    NUM_DISTINCT  NUM_NULLS   DENSITY    BUCKETS HISTOGRAM       LAST_ANALYZED
------------------------------ ------------ ---------- --------- ---------- --------------- -------------------
CANAL                                     3          0  0.333333          1 NONE            2026-12-09 20:03:13
CODIGO_POSTAL                         11000          0  0.000091          1 NONE            2026-12-09 20:03:13
ESTADO                                    4          0  0.250000          1 NONE            2026-12-09 20:03:13
FECHA_PEDIDO                         998528          0  0.000001          1 NONE            2026-12-09 20:03:13
ID_CLIENTE                           100816          0  0.000010          1 NONE            2026-12-09 20:03:13
ID_PEDIDO                           1000000          0  0.000001          1 NONE            2026-12-09 20:03:13
IMPORTE                               49908          0  0.000020          1 NONE            2026-12-09 20:03:13
== 4 · Extensiones (grupos de columnas y expresiones) ==
== 5 · Estadísticas PENDIENTES (recogidas con PUBLISH = FALSE, aún sin publicar) ==
== 6 · Historial: versiones anteriores que se pueden restaurar ==
== 7 · Preferencias que usará la próxima recogida ==

PUBLISH     TRUE
METHOD_OPT  FOR ALL COLUMNS SIZE 1
STALE_PERCENT  10

Que me dio fallo y necesité entrar en sqlplus.
```

- **Código recibido (el fragmento, o la ruta del archivo donde está):**

```sql
EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','METHOD_OPT','FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','PEDIDO');
SELECT DBMS_STATS.GET_PREFS('METHOD_OPT','T6','PEDIDO') AS metodo, DBMS_STATS.GET_PREFS('PUBLISH','T6','PEDIDO') AS publish FROM dual;
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','PEDIDO');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','TRUE');
```

- **Dónde lo usé (parte, script o pregunta):** Parte G · INC-608 (el informe por estado = 'P' estimaba 250000 filas cuando en realidad eran 20000).
- **Propósito (para qué lo necesitaba):** `incidente INC-608 verificar` daba FALLO porque ESTADO no tenía histograma y la preferencia METHOD_OPT (FOR ALL COLUMNS SIZE 1) hacía que la siguiente recogida tampoco lo creara. Necesitaba que el optimizador conociera la distribución real de ESTADO.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera orden cambia la preferencia de T6.PEDIDO para que, en las próximas recogidas, todas las columnas lleven un solo bucket y ESTADO tenga un histograma de hasta 254 buckets. La segunda pone PUBLISH a FALSE, de modo que las estadísticas nuevas queden pendientes y no se apliquen todavía. La tercera recoge las estadísticas de la tabla con esa preferencia. La consulta SELECT lee METHOD_OPT y PUBLISH para comprobar que la preferencia quedó bien. La cuarta orden repite la recogida y la última devuelve PUBLISH a TRUE, para que las estadísticas se publiquen y el optimizador las use. Con eso ESTADO pasó a tener histograma FREQUENCY y la estimación para 'P' bajó de 250000 a 20000.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261209T200913Z_INC-608_verificar.txt

## Entrada 3
- **Herramienta:** Perplexity (asistente de IA conversacional).
- **Prompt (literal, copiado tal cual):**

```text
Me sale el siguiente fallo: == Caso C17 ★ · INC-604 de principio a fin: AWR, ASH, ADDM y un solo cambio

6.5/C17_inc604-awr/solucionar.sql  ->  salidas/C17_solucionar.txt

SYS@FREE> ALTER SESSION SET CONTAINER = FREEPDB1;

Session altered.

SYS@FREE> SET LINESIZE 160 SERVEROUTPUT OFF
SYS@FREE> COLUMN argumento FORMAT A20
SYS@FREE> COLUMN tipo FORMAT A10
SYS@FREE> COLUMN procedimiento FORMAT A22
SYS@FREE> SELECT subprogram_id, package_name || '.' || object_name AS procedimiento, argument_name AS argumento, data_type AS tipo
2    FROM dba_arguments WHERE owner = 'T6' AND package_name = 'APP' AND object_name LIKE 'BUSCAR_CP%' ORDER BY 1;

SUBPROGRAM_ID PROCEDIMIENTO          ARGUMENTO            TIPO

------------- ---------------------- -------------------- ----------

            5 APP.BUSCAR_CP_V1       P_CP                 NUMBER
6 APP.BUSCAR_CP_V2       P_CP                 VARCHAR2

2 rows selected.

SYS@FREE> PROMPT == Prueba de humo de la V2 antes de la carga: 20 búsquedas y su plan ==
== Prueba de humo de la V2 antes de la carga: 20 búsquedas y su plan ==
SYS@FREE> SET ECHO OFF

PL/SQL procedure successfully completed.

PLAN_TABLE_OUTPUT

EXPLAINED SQL STATEMENT:

SELECT /+ t6_cp_v2 / COUNT(*), SUM(IMPORTE) FROM T6.PEDIDO WHERE
CODIGO_POSTAL = :B1

Plan hash value: 2571571058

| Id  | Operation          | Name   |

|   0 | SELECT STATEMENT   |        |

|   1 |  SORT AGGREGATE    |        |

|*  2 |   TABLE ACCESS FULL| PEDIDO |

Predicate Information (identified by operation id):

   2 - filter("CODIGO_POSTAL"=:B1)

20 rows selected.

-- El despliegue: la web llama a buscar_cp_v2(TO_CHAR(:cp)). La fase validar repite LA MISMA carga con la V2.
evidencia: docs/bitacora/lab7/evidencia/casos/20261209T201514Z_C17_solucionar.txt
== Líneas base registradas (T6.LINEA_BASE) ==

HORA     CASO ETIQUETA             SQL_ID         PLAN_HASH       EJEC     MS_EJEC  GETS_EJEC FILAS_EJEC MEJORA

-------- ---- -------------------- ------------- ---------- ---------- ----------- ---------- ---------- ----------

20:12:22 I610 ANTES                53mx77snb43uw 2571571058         20       83.90       5888          1 x1.0
20:15:16 I610 DESPUES              53mx77snb43uw 2571571058         40       73.09       5557          1 x1.1
== Líneas base registradas (T6.LINEA_BASE) ==

HORA     CASO ETIQUETA             SQL_ID         PLAN_HASH       EJEC     MS_EJEC  GETS_EJEC FILAS_EJEC MEJORA

-------- ---- -------------------- ------------- ---------- ---------- ----------- ---------- ---------- ----------

20:12:22 I610 ANTES                53mx77snb43uw 2571571058         20       83.90       5888          1 x1.0
20:15:16 I610 DESPUES              53mx77snb43uw 2571571058         40       73.09       5557          1 x1.1
== INC-610 · verificar · alumno E020 · semilla 20
OK    Incidente INC-610 roto para E020 (semilla 20) el 2026-12-09 20:10 · optimizer_index_cost_adj = 6000 en FREEPDB1
FALLO optimizer_index_cost_adj de FREEPDB1 = 6000 (por defecto, 100)
OK    No queda el valor guardado en el SPFILE de la PDB (se quitó con RESET)
FALLO La V2 de la búsqueda vuelve a usar IX_T6_PED_CP
evidencia: docs/bitacora/lab7/evidencia/incidentes/20261209T201525Z_INC-610_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook
```

- **Código recibido (el fragmento, o la ruta del archivo donde está):**

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER SYSTEM SET optimizer_index_cost_adj = 100 SCOPE=MEMORY;
SELECT name, value, ismodified FROM v$system_parameter WHERE name = 'optimizer_index_cost_adj';
```

```text
caso C17 solucionar
t6 base registrar DESPUES 53mx77snb43uw I610
t6 base ver I610
incidente INC-610 verificar
```

- **Dónde lo usé (parte, script o pregunta):** Parte G · INC-610 (varias pantallas lentas por optimizer_index_cost_adj = 6000).
- **Propósito (para qué lo necesitaba):** Tras el RESET, el valor seguía en 6000 en memoria y `verificar` daba FALLO, así que necesitaba aplicar el valor por defecto a la instancia en ejecución.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera línea entra en FREEPDB1. La segunda pone optimizer_index_cost_adj a 100 solo en memoria, sin escribirlo en el SPFILE. La tercera consulta V$SYSTEM_PARAMETER para comprobar que el valor activo es 100. Las órdenes de `t6` repiten la carga con la V2, registran la línea DESPUES, la muestran y vuelven a verificar el incidente.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261209T201708Z_INC-610_verificar.txt
