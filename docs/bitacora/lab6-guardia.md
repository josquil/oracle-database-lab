# Guardia nocturna · Lab 6 (E020)

## INC-601 · Pantalla de secretaría colgada al guardar ficha del alumno 101
- Detección: 2026-12-05 11:37 UTC · Secretaría (Ana García) mediante ticket INC-601.
- Impacto: Ana García no pudo guardar la ficha del alumno 101 durante unos 2 minutos (11:37 a 11:39 UTC).
- Diagnóstico: En `08-inc1-diag.script.log` (secciones 1 a 4), `ANA_GARCIA` (`SID=48, SERIAL#=45177`, módulo `secretaria`, acción `ficha-alumno`) esperaba en `enq: TX - row lock contention` sobre `ACA_ESTUDIANTES` (archivo 1024, bloque 780, fila 5), bloqueada por `SID=178, SERIAL#=348` (`APP_ACADEMIA`, módulo `matriculas`, acción `cierre-periodo`), que retenía el bloqueo `TX` (`LMODE=6, BLOCK=1`) con 1 bloque y 1 registro de undo (`START_TIME 12/05/26 11:37:26`).
- Causa raíz: Una sesión de `APP_ACADEMIA` dejó una transacción abierta con un bloqueo de fila sin confirmar (`COMMIT`) ni deshacer (`ROLLBACK`).
- Intervención: `ALTER SYSTEM KILL SESSION '178,348' IMMEDIATE;` (`scripts/lab6/08-inc1-fix.sql`). Era la intervención mínima porque termina solo la sesión bloqueadora deshaciendo 1 registro de undo sin afectar al resto de usuarios.
- Validación: En `08-inc1-val.script.log` quedan 0 sesiones bloqueadas y la consulta sobre `ADMIN_ACADEMIA.ACA_ESTUDIANTES` confirma que `ESTUDIANTE_ID = 101` quedó en estado `ACTIVO`.
- Acción preventiva: Alertar cuando una sesión lleve más de 60 segundos con `BLOCKING_SESSION IS NOT NULL` y fijar un timeout de inactividad para procesos de aplicación.

## INC-602 · La aplicación no conecta: ORA-12514
- Detección: 2026-12-05 11:40 UTC · Equipo de matrículas mediante ticket INC-602 (`ORA-12514`).
- Impacto: Ninguna instancia de la aplicación pudo conectar al servicio `academia_app` durante unos 2 minutos (11:40 a 11:42 UTC).
- Diagnóstico: En `08-inc2-diag.script.log` (sección 6), `FREEPDB1` aparecía `ARRANCADO = SI` (la base seguía abierta), pero `academia_app` figuraba en `CDB_SERVICES` con `ARRANCADO = NO`, motivo por el que el listener devolvía `ORA-12514`.
- Causa raíz: El servicio `academia_app` estaba detenido y dejó de anunciarse en el listener.
- Intervención: `EXEC DBMS_SERVICE.START_SERVICE('academia_app');` y `ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;` (`scripts/lab6/08-inc2-fix.sql`). Arranca únicamente el servicio caído y guarda el estado para que vuelva arrancado tras futuros reinicios.
- Validación: En `08-inc2-val.script.log`, sección 6 muestra `academia_app` en `SI` y `lsnrctl status` anuncia `Service "academia_app"` con la instancia `FREE` en estado `READY`.
- Acción preventiva: Ejecutar `SAVE STATE` tras cada alta o cambio de servicio y pasar `scripts/ops/validar-arranque.sql` después de cualquier reinicio o mantenimiento.

## INC-603 · La aplicación no entra: ORA-28000
- Detección: 2026-12-05 11:44 UTC · Equipo de matrículas mediante ticket INC-603 (`ORA-28000`).
- Impacto: La aplicación `APP_ACADEMIA` no pudo iniciar sesión tras el despliegue durante unos 2 minutos.
- Diagnóstico: En `08-inc3-diag.script.log` (sección 7), `APP_ACADEMIA` aparecía en estado `LOCKED` (fecha de bloqueo `2026-12-05 11:44`), con perfil `DEFAULT` (`FAILED_LOGIN_ATTEMPTS = 10`). Al ser `LOCKED` y no `LOCKED(TIMED)`, se trató de un bloqueo explícito, no por contraseñas erróneas.
- Causa raíz: El script trimestral de bajas no distingue entre cuentas nominales de personas (`PRF_PERSONAS`) y cuentas técnicas de aplicación (`APP_ACADEMIA`), por lo que bloqueó una cuenta de servicio.
- Intervención: `ALTER USER app_academia ACCOUNT UNLOCK;` (`scripts/lab6/08-inc3-fix.sql`). Desbloquea únicamente la cuenta afectada sin tocar su contraseña ni sus privilegios.
- Validación: En `08-inc3-val.script.log`, la sección 7 sale vacía (0 cuentas bloqueadas), confirmando que `APP_ACADEMIA` volvió a estado `OPEN`.
- Acción preventiva: Modificar el script de bajas para actuar solo sobre cuentas con perfil `PRF_PERSONAS` (excluyendo cuentas de aplicación) y añadir una comprobación previa en modo lectura antes de aplicar bloqueos.
