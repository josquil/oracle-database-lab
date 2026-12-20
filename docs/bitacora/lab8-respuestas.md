# Laboratorio 8 · Respuestas · E020

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
 Bloqueaba la sesión 182 (serial 28525, módulo L8-C01, acción pantalla-ana), en estado INACTIVE. En diagnosticar llevaba 48 s inactiva (LAST_CALL_ET) y su última sentencia era UPDATE cuenta SET saldo = saldo - 10. En t8 bloqueos, unos minutos después, marcaba 198 s. Esperaban 3 sesiones (transferencia-1, -2 y -3, SID 18, 46 y 217) con el evento enq: TX - row lock contention, todas sobre la fila de la cuenta 1 (Ana). En V$LOCK, la 182 tenía el TX en X(6) con BLOCK = 1, y las otras tres lo pedían con REQUEST X(6). Su transacción empezó a las 17:59:20 y tenía 1 registro de undo.
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
 Subir el aislamiento no sirve porque el bloqueo de fila TX dura hasta que termina la transacción, no la sentencia, y quien espera es un escritor. Los lectores no esperan: en entender, el SELECT normal vio el saldo 1000 sin esperar. Reiniciar la base tampoco arregla la causa, que es una transacción abierta mientras el usuario piensa. Lo que se corta es esa sesión con ALTER SYSTEM KILL SESSION '182,28525' IMMEDIATE, y su UPDATE de −10 se deshace, así que hay que avisar a Ana. MAX_IDLE_BLOCKER_TIME (parámetro de 26ai, en minutos) termina sola una sesión inactiva que bloquea a otras durante más de ese tiempo, y con 0 está desactivado. Yo puse 5 (minutos), con ALTER SYSTEM SET max_idle_blocker_time = 5.
Evidencia 20261220T180009Z_C01_diagnosticar.txt y 20261220T180521Z_C01_solucionar.txt,20261220T181003Z_C01_validar.txt en docs/bitacora/lab8/evidencia/casos/

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
----------------------------------------------------------------------------------------------------------------------
                                          ------------Blocker(s)-----------  ------------Waiter(s)------------
Resource Name                             process session holds waits serial  process session holds waits serial
TX-00050016-0000040C-CE1992F3-00000000         33     226     X        22485      88      46           X  36478
TX-00090020-0000041E-CE1992F3-00000000         88      46     X        36478      33     226           X  22485

La sesión 226 (proceso 33, serie 22485) tiene un bloqueo que la sesión 46 (proceso 88, serial 36478) está esperando que la sesión 226 lo libere. Y la sesión 46 (proceso 88, serial 36478) tiene un bloqueo que la sesión 226 (proceso 33, serial 22485) está esperando que la sesión 46 lo libere.
Resumiento que el primer proceso quiere el recurso del segundo y el segundo quiere el recurso del primero pero ninguno lo libera.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
 Oracle cuenta con un mecanismo de detección automática de interbloqueos. Al identificar este ciclo, cancela y hace rollback automático a una de las dos transacciones (generalmente la última que intentó realizar la operación) para liberar los recursos y permitir que la otra continúe con su trabajo (la aplicación afectada suele recibir un error tipo ORA-00060: deadlock detected while waiting for resource).
Evidencia 20261220T181254Z_C02_diagnosticar.txt y 20261220T181321Z_C02_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
 El DELETE de la cuenta 10003 (sesión 208, acción bajas) esperaba en enq: TX - row lock contention. En V$LOCK pedía el TX de la cafetería con REQUEST S(4), mientras que la sesión 17 tenía su TX en X(6). Su ROW_WAIT_OBJ# apuntaba a la tabla hija MOVIMIENTO, aunque el DELETE no tocaba ninguna fila de esa tabla (la cuenta 10003 tiene 0 movimientos). La causa es la FK FK_MOV_CUENTA (columna ID_CUENTA) sin índice.
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
 Antes del índice, la sesión bajas llevaba 75 s esperando cuando ejecuté entender. Después de crear el índice, el mismo DELETE tardó 0,01 s (Elapsed: 00:00:00.01) con el INSERT de la cafetería aún abierto. Creé el índice con ONLINE porque no impide el DML sobre MOVIMIENTO mientras se construye. El índice tardó 1,67 s en crearse.
Evidencia: 20261220T182949Z_C03_diagnosticar.txt, 20261220T183020Z_C03_solucionar.txt, 20261220T183919Z_C03_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
 I2 leyó el saldo (1000) antes de que I1 confirmara su escritura (1100). Al calcular su nuevo saldo basándose en una lectura obsoleta y escribir un valor absoluto (1100 en lugar de un incremento relativo), I2 pisó y borró el ingreso de I1.
 En niveles de aislamiento estándar (como Read Committed), una lectura simple (SELECT) no retiene un bloqueo de exclusión sobre la fila. Por lo tanto, para la base de datos no hubo un conflicto de bloqueos, sino dos transacciones independientes ejecutando escrituras válidas en el orden en que llegaron.
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
 SELECT ... FOR UPDATE (Pesimista):
   Gano: Corrección estricta y capacidad de evaluar lógica de negocio compleja con el valor leído (ej. comprobar si el saldo es mayor que un importe antes de restar).
   Pierdo: Concurrencia. Las transacciones se encolan y bloquean el hilo de ejecución hasta que la primera finalice.
 UPDATE saldo = saldo + x (Atómico):
   Gano: Simplicidad y velocidad máxima delegando la operación aritmética directamente en el motor de la base de datos, eliminando la necesidad de una lectura previa en la aplicación.
   Pierdo: Flexibilidad. Solo sirve para operaciones incrementales o decrementales puras; si necesitas tomar decisiones lógicas complejas basadas en el valor actual antes de actualizar, no sirve.
 Control optimista con versión (version / timestamp):
  Ganas: Alta concurrencia sin bloqueos mientras la aplicación "piensa" o procesa los datos.
  Pierdes: Si hay alta contención (muchas transacciones modificando la misma fila a la vez), las colisiones aumentan, el UPDATE afecta a 0 filas y la aplicación se ve obligada a implementar bucles de reintento (retries).
Evidencia: 20261220T184351Z_C04_entender.txt, 20261220T184412Z_C04_diagnosticar.txt y 20261220T184452Z_C04_validar.txt,  en docs/bitacora/lab8/evidencia/casos/.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
 La tenía la sesión 182, con MODULE L8-C09 y ACTION cobros, en estado INACTIVE desde hacía 26 s, con la tabla PAGO_PENDIENTE en LOCKED_MODE RX(3) por el SELECT … FOR UPDATE de los pagos 1 y 2. DDL_LOCK_TIMEOUT valía 0, así que el DDL no esperaba ni un segundo.
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
 El segundo cobrador cogió los pagos 3, 4, 5 y 6, saltándose los dos reservados. El ALTER TABLE esperó 5,53 s con DDL_LOCK_TIMEOUT = 60 hasta que el cobro cerró su sesión, y entonces cambió la columna. Con NOWAIT, la sentencia falla al instante si la fila está ocupada. Con WAIT n espera hasta n segundos y después falla. Con SKIP LOCKED no espera ni falla: se salta las filas ocupadas y devuelve las libres, por eso sirve para colas de trabajo. NOWAIT y WAIT n son de SELECT … FOR UPDATE, mientras que DDL_LOCK_TIMEOUT es de los DDL.
Evidencia: 20261220T185410Z_C09_diagnosticar.txt, 20261220T185434Z_C09_solucionar.txt y 20261220T185455Z_C09_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo.¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
 Antes del arreglo, el procedimiento hace ROLLBACK de todo cuando falla la comisión, así que los saldos de 501, 502 y 503 siguen en 1000, 1000 y 0 y el pago se pierde. Después del arreglo, los saldos son 900, 1100 y 0, y queda una comisión pendiente registrada en PAGO_PENDIENTE (en mi salida, ID_PAGO 7).
 En el diagnóstico, ROLLBACK TO SAVEPOINT deshizo solo el ingreso en 502, que volvió a 1000. Dejó el cargo en 501 (900), porque era anterior al savepoint. La transacción sigue abierta porque ROLLBACK TO no la termina, y lo prueba que DBMS_TRANSACTION.LOCAL_TRANSACTION_ID devolvió 3.10.1053. En el procedimiento corregido, ROLLBACK TO deshace solo la comisión y el COMMIT confirma el pago.
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
 S2 (SID 227) ya estaba en cola esperando al SID 55 (S1). ROLLBACK TO libera los bloqueos tomados después del savepoint, pero la transacción de S1 seguía viva, y S2 esperaba a esa transacción. Por eso siguió bloqueada hasta que S1 hizo ROLLBACK y entonces completó su UPDATE.
 S3 era una sesión nueva y no estaba en la cola. Cuando pidió la fila 502 con NOWAIT, el ROLLBACK TO ya había liberado su bloqueo, así que la obtuvo al instante.
 El UPDATE de S1 dejó la tabla CUENTA en modo RX(3). SHARE NOWAIT pide el modo S(4), que choca con RX, y por eso dio ORA-00054. ROW SHARE pide RS(2), que convive con RX, y por eso se concedió («Table(s) Locked»).
Evidencia: 20261220T171204Z_C13_diagnosticar.txt y 20261220T171438Z_C13_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
 Con READ COMMITTED, la DIFERENCIA fue 500 (entender). Con SERIALIZABLE fue 0 y con READ ONLY el informe también cuadró en 0 (diagnosticar y validar). Cada SELECT es correcto por sí solo, pero READ COMMITTED da una foto por sentencia: la segunda suma empezó después de que el ingreso de 500 confirmara y lo vio. SERIALIZABLE y READ ONLY dan una foto por transacción, la del primer SELECT, y el undo reconstruye los bloques que cambiaron después del inicio.
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
 El UPDATE dio ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction. El precio de alargar una transacción de solo lectura es que su foto depende del undo. Si la transacción dura más que el undo disponible (undo_retention era 900 s en mi PDB), el undo necesario puede haberse reutilizado y entonces falla con ORA-01555, como en C05. Aun así, el informe no bloqueó al escritor: tras validar, la cuenta 1 quedó en 1500 y había 0 sesiones esperando.
Evidencia: 20261220T190155Z_C14_entender.txt, 20261220T190206Z_C14_diagnosticar.txt y 20261220T190236Z_C14_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
 El undo (UNDO_L8) tenía 10 MB, no era autoextensible (AUT = NO) y UNDO_RETENTION era 900 s. El informe falló a los 20,59 s. En V$UNDOSTAT, SSOLDERRCNT valió 1 en la franja 19:16–19:17, que es el recuento de ORA-01555, y NOSPACEERRCNT valió 0. MAXQUERYLEN salió 0 en mi ejecución, igual que en el ejemplo de la guía, así que mi cifra de referencia es SSOLDERRCNT. Además, los 9 MB del undo estaban UNEXPIRED, es decir, confirmados pero dentro de la retención, y por eso no se podían reutilizar sin romper la retención.
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
 Lo sufre el lector, el informe de cierre. Lo provocan los lotes, que modifican MOVIMIENTO y confirman cada 1000 filas. El informe lee una foto consistente de la tabla tal como estaba al abrir el cursor, y para reconstruirla necesita el undo de esos cambios. Con solo 10 MB, ese undo se reutilizó y por eso salió ORA-01555. Con RETENTION GUARANTEE se protege al lector a costa de los escritores, porque el undo no se puede reutilizar aunque falte espacio. Entonces, un escritor sin sitio para su undo recibe ORA-30036 (C06).
Evidencia: 20261220T191717Z_C05_entender.txt, 20261220T191733Z_C05_diagnosticar.txt, 20261220T191807Z_C05_solucionar.txt, 20261220T192200Z_C05_validar.txt y 20261220T192227Z_C05_observar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
 La carga necesitó 5651 bloques de undo, que son 44,1 MB (dato de validar, con V$TRANSACTION.USED_UBLK). Cuando falló, el undo tenía 10 MB fijos (AUT = NO), así que la transacción necesitaba más de cuatro veces el espacio disponible. Por eso el UPDATE falló con ORA-30036 a los 1,65 s.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
 La carga dejaría de ser atómica. Si fallara a mitad, los lotes ya confirmados no se deshacen, así que quedaría la tabla a medio actualizar. Además, confirmar con frecuencia libera el undo antes y traslada el problema a los lectores, que pueden recibir ORA-01555, como en C05. La guía no indica cuándo lo aceptarías. Como razonamiento propio, podría aceptarlo si la carga se puede repetir sin dañar los datos o si no hace falta que todo se aplique o nada. 
Evidencia:20261220T192445Z_C06_entender.txt, 20261220T192453Z_C06_diagnosticar.txt y 20261220T192522Z_C06_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
 Tras la caída, la cuenta 1 valía 1111 y la cuenta 2 valía 1000. La cuenta 1 se confirmó antes de la caída, y su redo se escribe en disco con el COMMIT (durabilidad). La cuenta 2 (2222) no estaba confirmada, así que su cambio se deshace con el undo (atomicidad). 
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
 El roll forward reaplica todo el redo, también lo no confirmado, y el rollback usa el undo para deshacer lo pendiente. La base se abre antes de terminar el rollback, y lo deshacen SMON y las sesiones que tropiezan con esas filas. No hubo que restaurar nada porque no se perdió ningún fichero: solo cayó la instancia, y bastó el STARTUP con los redo en línea y el undo. Perder ficheros sí sería recuperación del medio.
Evidencia: 20261220T192850Z_C12_diagnosticar.txt, 20261220T192925Z_C12_solucionar.txt y 20261220T192937Z_C12_validar.txt, en docs/bitacora/lab8/evidencia/casos/. Líneas del alert log: 
  Shutting down Oracle instance (abort) (OS id: 14693).
  Instance terminated by USER, PID = 14693
  19:29:13 Started redo application at
  19:29:15 Completed redo application of 101.34MB
  19:29:15 Completed crash recovery at

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
 El SCN anotado fue 15929919. La cuenta 77 tenía 20 movimientos antes del borrado y 0 después del DELETE confirmado. La consulta AS OF SCN 15929919 volvió a ver las 20 filas, y las recuperé con INSERT … SELECT … AS OF SCN, tras lo cual la cuenta 77 quedó con 20 movimientos. Se pueden recuperar mientras el undo de ese borrado siga existiendo: lo decide UNDO_RETENTION, que era 900 s (15 min). Si el undo ya se hubiera reutilizado, la consulta fallaría con ORA-01555.
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
 La carga de 20 000 filas en la tabla temporal generó 124 776 bytes de redo con FALSE y 280 bytes con TRUE, porque con TRUE el undo de las tablas temporales va al tablespace temporal. Al cambiar UNDO_TABLESPACE a UNDO_L8B, los segmentos del undo antiguo (UNDOTBS1) pasaron a OFFLINE y los del nuevo (UNDO_L8B) a ONLINE, 10 de cada. La guía añade que el viejo queda PENDING OFFLINE hasta que terminan sus transacciones, y que solo hay un undo activo por PDB. En mi salida no había transacciones abiertas en UNDOTBS1, y por eso salió directamente OFFLINE.
Evidencia: 20261220T193409Z_C15_diagnosticar.txt, 20261220T193423Z_C15_solucionar.txt y 20261220T193457Z_C15_validar.txt, en docs/bitacora/lab8/evidencia/casos/.

## Parte D · Incidente 1 · INC-802
- **Síntoma (con números):** El lote nocturno U8.TRANSFERIR_LOTE falló con ORA-00060 en las cuentas 2040 y 2041. El alert log registra el error a las 19:45:08 (al romper) y a las 19:46:05 (en la primera verificación). Además, el saldo de la cuenta 2040 quedó en 1020 en lugar de 1010.
- **Pasos del PB-8 seguidos (herramientas y vistas):** Apartado B (ciclo de esperas). Con `t8 alert 30 ORA-00060` obtuve la hora del error y la traza FREE_ora_16840.trc. Con `t8 interbloqueo` vi el grafo: la sesión 57 y la sesión 60 tenían cada una una TX y esperaban la de la otra. Con `DBA_SOURCE` leí el código del procedimiento.
- **Causa raíz:** El procedimiento actualiza primero la cuenta de origen y, tras una espera de 2 segundos, la de destino. Con dos transferencias cruzadas (2040→2041 y 2041→2040), cada ejecución bloquea su origen y espera el de la otra, y se forma un interbloqueo.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Reescribí el procedimiento para que bloquee siempre las dos filas en el mismo orden (primero el id menor y luego el mayor) antes de actualizar. Así el ciclo no puede formarse, y no uso reintentos.

```sql
CREATE OR REPLACE PROCEDURE u8.transferir_lote (p_origen NUMBER, p_destino NUMBER, p_importe NUMBER) AS
  v_saldo NUMBER;
BEGIN
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = LEAST(p_origen, p_destino) FOR UPDATE;
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = GREATEST(p_origen, p_destino) FOR UPDATE;
  UPDATE u8.cuenta SET saldo = saldo - p_importe WHERE id_cuenta = p_origen;
  DBMS_SESSION.SLEEP(2);
  UPDATE u8.cuenta SET saldo = saldo + p_importe WHERE id_cuenta = p_destino;
  COMMIT;
END;
/
```
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/<FECHA>_INC-802_verificar.txt`.  Las cuatro comprobaciones salen en OK: ORA-00060 = 0, otros errores = 0 y saldo de la cuenta 2040 = 1010.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Norma de código: todo proceso que modifique varias filas debe bloquearlas siempre en un orden determinista, por ejemplo por id ascendente. El precio es una consulta extra con bloqueo en cada transferencia y que las transferencias que tocan las mismas cuentas se ejecuten una detrás de otra, algo más lentas pero sin errores.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** La carga masiva falló con ORA-30036 y se deshizo entera. En V$UNDOSTAT, el tramo 20:09–20:19 registró ORA_30036 = 1 con 1015 bloques de undo. UNDO_L8 tenía 10 MB fijos, AUT = NO, y 8,4 MB estaban UNEXPIRED. El primer `verificar` dio 2 FALLO.
- **Pasos del PB-8 seguidos (herramientas y vistas):** `t8 undo` (tablespace activo, tamaño, AUT y V$UNDOSTAT), `t8 alert 30 ORA-30036` y `t8 transacciones`. Estas dos últimas salieron vacías porque la transacción ya se había revertido.
- **Causa raíz:** El undo activo tenía un tamaño fijo de 10 MB y la carga necesita unos 44 MB (medido en C06: 5651 bloques para 200 000 filas).
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' RESIZE 200M;` y después `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 10M MAXSIZE 2G;`. UNDO_L8 quedó en 200 MB, AUT = YES y máximo 2048 MB. Amplié el undo en lugar de partir la carga, porque varios COMMIT harían que una parte quedara confirmada si la carga falla a medias, y se perdería la atomicidad.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261220T202816Z_INC-805_verificar.txt`, con las tres comprobaciones en OK.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Mantener el undo autoextensible y vigilar con `t8 undo` el espacio UNEXPIRED y los errores por falta de espacio (NOSPACEERRCNT). El precio es reservar hasta 2 GB de disco para el undo.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
El C01, estaba intentando actualizar un producto en una aplicación online, pero me daba error, y resulta que otra persona lo estaba modificando pero no lo guardó, y la plataforma lo bloqueó. Actualmente, comprobaría que el bloqueador está abandonado y no trabajando, cortaría la sesión (que deshace el cambio, avisando a la otra persona)y añadiendo protección contra bloqueadores inactivos.
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
