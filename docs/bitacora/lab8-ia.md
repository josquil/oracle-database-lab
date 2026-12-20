He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E020

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->


## Entrada 1
- **Herramienta:*Perplexity* 
- **Prompt (literal, copiado tal cual):**
```
Porque en esta salida el saldo obtenido no coincide con 1100?
administrator@elitehp:~/oracle-database-lab$ caso8 C04 diagnosticar
== Caso C04 ★ · Tres ingresos de 100 y el saldo solo sube 100 (actualización perdida)
>> 8.3/C04_actualizacion-perdida/diagnosticar.sql  ->  salidas/C04_diagnosticar.txt

SYS@FREE> ALTER SESSION SET CONTAINER = FREEPDB1;

Session altered.

SYS@FREE> SET LINESIZE 130
SYS@FREE> COLUMN text FORMAT A100
SYS@FREE> COLUMN cambiado FORMAT A23
SYS@FREE> -- 1) ninguna espera por bloqueo ni ningún error registrado: las vistas de diagnóstico no lo ven
SYS@FREE> SELECT COUNT(*) AS esperando_tx FROM v$session WHERE username = 'U8' AND event LIKE 'enq: TX%';

ESPERANDO_TX
------------
           0

1 row selected.

SYS@FREE> SELECT COUNT(*) AS errores_alert_10min FROM v$diag_alert_ext
  2  WHERE  originating_timestamp > SYSTIMESTAMP - INTERVAL '10' MINUTE AND message_text LIKE '%ORA-%';

ERRORES_ALERT_10MIN
-------------------
                  1

1 row selected.

SYS@FREE> -- 2) el patrón: leer (SELECT sin FOR UPDATE), calcular fuera y escribir un valor ABSOLUTO
SYS@FREE> SELECT line, RTRIM(text, CHR(10)) AS text FROM dba_source WHERE owner = 'U8' AND name = 'L8_INGRESAR' ORDER BY line;

      LINE TEXT
---------- ----------------------------------------------------------------------------------------------------
         1 PROCEDURE    l8_ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
         2   v_saldo NUMBER;
         3 BEGIN
         4   SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta; -- 1) leer
         5   DBMS_SESSION.SLEEP(1); -- 2) antifraude
         6   UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta; -- 3) escribir
         7   COMMIT;
         8 END;

8 rows selected.

SYS@FREE> -- 3) ORA_ROWSCN: el último cambio confirmado de la fila (el ingreso que «ganó»)
SYS@FREE> SELECT id_cuenta, saldo, ORA_ROWSCN, SCN_TO_TIMESTAMP(ORA_ROWSCN) AS cambiado FROM u8.cuenta WHERE id_cuenta = 400;

 ID_CUENTA      SALDO ORA_ROWSCN CAMBIADO
---------- ---------- ---------- -----------------------
       400       1200   14921327 2026-12-20 18:43:49.000

1 row selected.

SYS@FREE> Disconnected from Oracle AI Database 26ai Free Release 23.26.3.0.0 - Develop, Learn, and Run for Free
   evidencia: docs/bitacora/lab8/evidencia/casos/20261220T184412Z_C04_diagnosticar.txt

```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```
La guía muestra 1100 porque en su ejecución las tres lecturas coincidieron. En la tuya, el ingreso 3 empezó a las 2,3 s, después de que el ingreso 1 confirmara (a las 2,0 s). Así que leyó 1100 y escribió 1200. El ingreso 2 había leído 1000 al empezar y escribió 1100, pisando el cambio del ingreso 1. Resultado: se perdió un ingreso de 100, no dos.

```
- **Dónde lo usé (parte, script o pregunta):*Entender la diferencia con el powerpoint del profesor.* 
- **Propósito (para qué lo necesitaba):*Comprender donde había fallado.* 
- **Qué hace (con mis palabras; línea a línea si es SQL corto):*Al tardar unos segundos de más, el saldo fue inferior.* 
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):*20261220T184412Z_C04_diagnosticar.txt* 
