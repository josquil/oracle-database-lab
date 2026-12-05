# Respuestas Lab 6 · Oracle DBA Operations (E020)

1. En `01-turno.script.log` aparecieron `4` errores `ORA-` en las últimas 24 horas, correspondientes al ruido de arranque del contenedor (como `ORA-00800: soft external error, arguments: [Set Priority Failed], [LGWR]`, visto también en `02-estados-pdb.script.log`). Ese número no es una alarma por sí solo porque sin línea base un recuento aislado no distingue el ruido habitual de un fallo nuevo; lo relevante es detectar desviaciones respecto a la referencia.

2. En `01-automatizacion.spool.log`, `WEDNESDAY_WINDOW` empieza a las `22:00` (`freq=daily;byday=WED;byhour=22;byminute=0;bysecond=0`) y dura `4` horas (`ENABLED = TRUE`). En ella corren las tres tareas de AutoTask en estado `ENABLED`: `auto optimizer stats collection`, `auto space advisor` y `sql tuning advisor`.

3. En `02-parametros.script.log`, tras ejecutar `ALTER SYSTEM SET db_files = 250 SCOPE = SPFILE`, `V$SPPARAMETER` mostraba `250` (`ISSPECIFIED = TRUE`) mientras `V$PARAMETER` seguía mostrando `200` (valor activo en memoria). Sin el `RESET`, en el siguiente arranque la instancia habría cargado `db_files = 250`.

4. `RESET` fue la vuelta atrás correcta para `db_files` porque antes del cambio no estaba fijado en el SPFILE (`ISSPECIFIED = FALSE` en `02-parametros.script.log`). En cambio, `processes` sí está configurado explícitamente en `20261205T104208Z_02-init_desde_spfile.ora` con la línea `*.processes=200`; hacer `RESET` habría eliminado esa configuración en lugar de restaurarla.

5. En `02-estados-pdb.script.log`, tras el reinicio sin estado guardado, `C##OPS_RO` recibió `ORA-01109: database not open` al conectar a `freepdb1` porque la PDB quedó en estado `MOUNTED`. La instancia mostraba «Database opened» porque el contenedor raíz `CDB$ROOT` sí estaba abierto, pero las PDB no se abren solas sin `SAVE STATE`.

6. En `03-sesiones.script.log`, la sesión de la aplicación tenía `SID = 63` (`SERIAL# = 46662`), `SPID = 2656` y evento `PL/SQL lock timer`. `MODULE` (`matriculas`), `ACTION` (`cierre-periodo`) y `CLIENT_IDENTIFIER` (`ana.garcia@ucam`) identifican la pantalla, la operación y el usuario final real, algo que `USERNAME` (`APP_ACADEMIA`) no aporta porque todas las sesiones de la aplicación comparten la misma cuenta técnica.

7. En `03-sesiones.script.log`, tras `CANCEL SQL '63,46662'` la aplicación seguía teniendo `1` transacción abierta (`TRANSACCIONES_ABIERTAS_DE_LA_APP = 1`, solo se canceló el `SLEEP` con `ORA-01013` y la sesión siguió viva). Tras `KILL SESSION '63,46662' IMMEDIATE` quedaron `0` sesiones vivas (`0` transacciones abiertas) y la fila `101` quedó en estado `ACTIVO` porque Oracle deshizo (`ROLLBACK`) el `UPDATE` sin confirmar.

8. El parámetro `common_user_prefix` tiene el valor `C##`. Implica que cualquier usuario común creado en `CDB$ROOT` (como `C##OPS_RO`) debe llevar obligatoriamente el prefijo `C##`.

9. Cifras de `04-tres-miradas.script.log`:

| Vista | `C##OPS_RO` (`CDB$ROOT`) | `C##OPS_RO` (`FREEPDB1`) | `APP_ACADEMIA` (`FREEPDB1`) |
|---|---|---|---|
| `ALL_TABLES` de `ADMIN_ACADEMIA` | 0 | 0 | 1 |
| `DBA_USERS` | 37 | 47 | ORA-00942 |
| `CDB_USERS` | 37 (`CON_ID 1`) / 47 (`CON_ID 3`) | 47 (`CON_ID 3`) | ORA-00942 |
| `V$DATAFILE` | 17 | 10 | ORA-00942 |

Diferencia: entrando por el servicio `freepdb1`, incluso `CDB_USERS` solo devuelve los usuarios de `CON_ID = 3` (`47`), mientras que desde `CDB$ROOT` con `CONTAINER_DATA = ALL` ve tanto la raíz (`37`) como la PDB (`47`); por su parte, `APP_ACADEMIA` solo ve la tabla sobre la que tiene privilegio (`1`) y carece de permisos sobre las vistas del catálogo (`ORA-00942`).

10. En `04-deltas.script.log`, la carga realizó `5367` lecturas lógicas por recorrido (`53671` en 10 recorridos) y costó `0.98` segundos de `DB time` frente a `0.8` segundos de `DB CPU` (en `0.94` s de reloj). Que `DB time` y `DB CPU` sean tan próximos (~82 % CPU) indica que la carga estuvo limitada principalmente por CPU y casi no sufrió esperas de disco o bloqueos porque los bloques estaban en memoria.

11. En `05-almacenamiento.script.log`, antes de la carga `TBS_ACADEMIA_HIST` tenía `10 MB` asignados, `3.9 MB` libres dentro de lo asignado y `40 MB` de máximo alcanzable (`15.16 %` usado sobre el máximo). Para alertar usaría el porcentaje sobre el máximo alcanzable (`DBA_TABLESPACE_USAGE_METRICS`), porque alertar solo sobre lo asignado genera falsos avisos cuando el datafile todavía puede autoextenderse.

12. En `05-almacenamiento.script.log`, el `INSERT` que provocó `ORA-01950` lo ejecutó `SYS`, pero la cuota la paga siempre el dueño del segmento (`CARGA_HIST`), que no tenía cuota en `TBS_ACADEMIA_HIST`. Ampliar el tablespace no habría resuelto el `ORA-01536` posterior porque el límite alcanzado era la cuota del usuario (`2 MB` = `2097152` bytes), no el tamaño del tablespace (`40 MB`).

13. En `05-resumable.script.log`, la carga estuvo suspendida unos `14` segundos (inicio `11:16:12`, fin `11:16:26`, suspendida desde `11:16:11` por `ORA-01536` hasta ampliar la cuota a `30 MB`). En el alert log quedaron registradas las líneas `FREEPDB1(3):statement in resumable session 'carga-historico' was suspended due to` y `FREEPDB1(3):statement in resumable session 'carga-historico' was resumed`.

14. En `05-hwm-shrink.script.log`: antes del `DELETE` había `20000` filas, `2944` bloques y `23 MB`; tras borrar 18000 filas quedaron `2000` filas pero los mismos `2944` bloques y `23 MB`; tras `ALTER TABLE ... SHRINK SPACE` quedaron `2000` filas, `304` bloques y `2.4 MB` (cuota usada `2.4 MB`). Un `DELETE` vacía espacio dentro de los bloques pero no baja la marca de agua alta (HWM), por lo que no devuelve espacio al tablespace ni reduce la cuota consumida hasta compactar con `SHRINK SPACE`.

15. En `06-gobierno-acceso.script.log`, el perfil `DEFAULT` tenía `FAILED_LOGIN_ATTEMPTS = 10`, `INACTIVE_ACCOUNT_TIME = 365`, `PASSWORD_GRACE_TIME = 7`, `PASSWORD_LIFE_TIME = 180`, `PASSWORD_LOCK_TIME = 1`, `PASSWORD_REUSE_MAX = UNLIMITED`, `PASSWORD_REUSE_TIME = UNLIMITED`, `PASSWORD_ROLLOVER_TIME = 0` y `PASSWORD_VERIFY_FUNCTION = NULL`. Para una persona de secretaría en `PRF_PERSONAS` se justifican `FAILED_LOGIN_ATTEMPTS = 3` (frena intentos por fuerza bruta bloqueando en `LOCKED(TIMED)`) y `PASSWORD_VERIFY_FUNCTION` (impide contraseñas débiles, rechazadas con `ORA-28003`).

16. En `06-probar-acceso.script.log`, `ANA_GARCIA` pudo leer `ACA_MATRICULAS` (`60000` filas) gracias al privilegio de esquema `SELECT ANY TABLE ON SCHEMA ADMIN_ACADEMIA` concedido a `ROL_LECTURA_ACADEMIA`, heredado a través de `ROL_SECRETARIA_ACADEMIA`. Al intentar cambiar `nombres` de un estudiante recibió `ORA-41900: missing UPDATE privilege on "ADMIN_ACADEMIA"."ACA_ESTUDIANTES"` porque su permiso de `UPDATE` está restringido a la columna `ESTADO`.

17. En `07-objetos.script.log`: al añadir una columna nueva no se invalidó ningún objeto (`F_TOTAL_ACTIVOS_LAB6`, `V_ACTIVOS_LAB6` y `V_CONTACTO_LAB6` siguieron `VALID`) porque Oracle usa dependencias de grano fino y ningún objeto referenciaba esa columna nueva. Al ampliar `email_institucional` se invalidó únicamente `V_CONTACTO_LAB6`. Al ampliar `nombres` se invalidaron `V_ACTIVOS_LAB6` y, en cascada, `F_TOTAL_ACTIVOS_LAB6` (`V_CONTACTO_LAB6` continuaba `INVALID`).

18. En `07-memoria.script.log`, según `V$SGA_TARGET_ADVICE`, duplicar la SGA de `1536 MB` (factor `1`) a `3072 MB` (factor `2`) mantiene `ESTD_DB_TIME_FACTOR = 1` y `ESTD_PHYSICAL_READS = 36755`, así que no mejoraría el `DB time`. Según `V$PGA_TARGET_ADVICE`, por debajo de `384 MB` (en `256 MB` y `128 MB`) la PGA tendría sobreasignaciones (`OVERALLOC = 6` y `HIT_PCT` caería al `75 %`).

19. En `07-adr-trazas.script.log`, la consulta necesitó `247` lecturas lógicas (`query = 247`, `current = 0`, `disk = 0`). Lo muestra la línea de la traza en bruto `FETCH #135567269407360:c=2911,e=4601,p=0,cr=247,cu=0,mis=0,r=1,dep=0,og=1,plh=3163684005,tim=11625982746` y en `tkprof` la línea `Fetch        2      0.00       0.00          0        247          0           1`.

20. Resumen de los incidentes de la guardia (`08-*`):
- **INC-601:** `ANA_GARCIA` (`SID=48`) en `enq: TX - row lock contention` bloqueada por `SID=178, SERIAL#=348` (`08-inc1-diag.script.log`) -> `ALTER SYSTEM KILL SESSION '178,348' IMMEDIATE;` -> `0` sesiones bloqueadas (`08-inc1-val.script.log`) y alumno `101` en `ACTIVO`.
- **INC-602:** `academia_app` con `ARRANCADO = NO` en `CDB_SERVICES` (`08-inc2-diag.script.log`) -> `DBMS_SERVICE.START_SERVICE('academia_app')` y `SAVE STATE` -> `academia_app = SI` (`08-inc2-val.script.log`) y `READY` en `lsnrctl status`.
- **INC-603:** `APP_ACADEMIA` en estado `LOCKED` (`08-inc3-diag.script.log`) -> `ALTER USER app_academia ACCOUNT UNLOCK;` -> sección 7 vacía sin cuentas bloqueadas (`08-inc3-val.script.log`).

---

## Simulacro de examen 1Z0-182 (§10)

| Pregunta | Respuesta | Parte donde se comprobó |
|---|---|---|
| S1 | B (`MMON`) | Parte B (B.2) |
| S2 | C | Parte C (C.1) |
| S3 | B (`CREATE PFILE FROM MEMORY;`) | Parte C (C.1) |
| S4 | B, C | Parte C (C.2) |
| S5 | C (`DBA_PDB_SAVED_STATES`) | Parte C (C.2) |
| S6 | B (`ORA-01035`) | Parte C (C.2) |
| S7 | A (`DBMS_SERVICE`) | Parte D (D.1) |
| S8 | B (`PADDR = ADDR`) | Parte D (D.3) |
| S9 | C | Parte D (D.3) |
| S10 | C (`PUBLIC`) | Parte D (D.3) |
| S11 | B (`V$CON_SYSMETRIC`) | Parte E (E.3) |
| S12 | A, C | Parte E (E.3) |
| S13 | B (`HR`, dueño del segmento) | Parte F (F.1) |
| S14 | A, C (Undo y Temporal) | Parte F (F.1) |
| S15 | A, C | Parte F (F.2) |
| S16 | B (`ENABLE ROW MOVEMENT` y ASSM) | Parte F (F.3) |
| S17 | B (`LOCKED(TIMED)`) | Parte G (G.1) |
| S18 | B (lo conserva) | Parte G (G.3) |
| S19 | A, B | Parte H (H.1) |
| S20 | B (`DBMS_MONITOR.SESSION_TRACE_ENABLE`) | Parte H (H.4) |
| S21 | C (`DIAGNOSTIC_DEST`) | Parte H (H.4) |
| S22 | C | Parte I (I.2) |
