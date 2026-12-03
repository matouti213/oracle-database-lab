# Laboratorio 8 · Respuestas · E064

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
1. La sesión pantalla-ana del usuario U8 (SID 214, SERIAL# 20460) llevaba 64 segundos en estado INACTIVE. Había dejado abierta una transacción sobre la cuenta 1 de Ana. Tres sesiones (SID 62, 215 y 216) esperaban por el evento enq: TX - row lock contention, y las tres señalaban a 214 como bloqueador.
Evidencia: 20261202T194505Z_C01_diagnosticar.txt.
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
2. Subir el aislamiento no libera el bloqueo que mantiene la transacción abierta. Reiniciar interrumpiría todas las sesiones y el problema podría repetirse si la aplicación vuelve a dejar un UPDATE sin COMMIT ni ROLLBACK. En la práctica se configuró MAX_IDLE_BLOCKER_TIME = 5 minutos para que Oracle termine una sesión que permanece inactiva mientras bloquea a otras. La fase observar lo devolvió a 0 para los siguientes casos.
Evidencias: 20261202T194549Z_C01_validar.txt y 20261202T194605Z_C01_observar.txt.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
1. TX-00080015-000004FA-CE1992F3-00000000         72      46     X        49672      82      65           X  41652
TX-0002000B-0000058D-CE1992F3-00000000         82      65     X        41652      72      46           X  49672
En la primera fila, la sesión 46 tenía el primer recurso TX en modo exclusivo (X) y la 65 lo pedía. En la segunda fila ocurre al revés: la 65 tenía el segundo recurso en modo X y la 46 lo pedía. Cada sesión esperaba a que la otra liberase su recurso, formando un ciclo.
Evidencia: 20261202T194931Z_C02_diagnosticar.txt.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
2. que recibió ORA-00060. El primer UPDATE seguía pendiente hasta que el manejador de errores de L1 ejecutó ROLLBACK y deshizo también ese cargo. Con ORDER BY id_cuenta FOR UPDATE, ambas transferencias intentan bloquear primero la cuenta 201 y después la 202. La sesión que espera por la 201 todavía no posee la 202, así que la otra puede terminar. La validación registró 2 transferencias correctas y 0 interbloqueos.
Evidencias: 20261202T194845Z_C02_provocar.txt, 20261202T195020Z_C02_solucionar.txt y 20261202T195042Z_C02_validar.txt.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
1. El DELETE de la cuenta 10003 (SID 46) esperaba con el evento enq: TX - row lock contention. Pedía el bloqueo de la transacción de cafeteria (SID 220) en modo compartido, REQUEST = S(4). ROW_WAIT_OBJ# apuntaba a la tabla hija MOVIMIENTO, aunque el DELETE se ejecutaba sobre CUENTA.
Evidencia: 20261202T195417Z_C03_diagnosticar.txt.
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
2. Antes de crear el índice, el DELETE seguía bloqueado cuando llevaba 32 s de espera. Con IX_MOV_CUENTA sobre MOVIMIENTO(ID_CUENTA), SQL*Plus midió 0,00 s y la baja terminó con el INSERT de la cafetería todavía abierto. Se usó ONLINE para permitir operaciones de escritura en MOVIMIENTO durante la construcción del índice.
Evidencias: 20261202T195402Z_C03_entender.txt, 20261202T195443Z_C03_solucionar.txt y 20261203T141433Z_C03_validar.txt.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
1. La cuenta 400 partía de 1000 €. Tras tres ingresos de 100 €, el saldo esperado era 1300 €, pero quedó en 1100 €.
Lecturas: I1 lee 1000 → I2 lee 1000 → I3 lee 1000.
Escrituras: I1 guarda 1100 y confirma → I2 guarda 1100 y confirma → I3 guarda 1100 y confirma.
Cada sesión sumó 100 € al mismo saldo inicial. Las dos últimas escrituras sobrescribieron la anterior y se perdieron dos incrementos, 200 € en total.
Evidencia: 20261203T141641Z_C04_entender.txt
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
2. 
- SELECT ... FOR UPDATE (control pesimista). Bloquea la fila al leer el saldo y la conserva bloqueada durante las comprobaciones hasta el COMMIT. Es la solución que probaste: los tres ingresos tardaron 4 s y dejaron la cuenta 400 en 1300 €.
- UPDATE ... SET saldo = saldo + :importe (actualización atómica). Oracle suma el importe al saldo actual en una sola sentencia. Para un ingreso que solo requiere sumar, elegiría esta opción porque evita leer el saldo por separado y acorta el tiempo de bloqueo.
- Control optimista con VERSION. Se lee la versión junto con el saldo. El UPDATE incluye WHERE version = :version_leida e incrementa la versión. Si actualiza 0 filas, otra sesión cambió la cuenta y hay que releer el saldo antes de reintentar. Es útil cuando los conflictos son poco frecuentes.
Evidencias: 20261203T142401Z_C04_solucionar.txt, 20261203T142456Z_C04_validar.txt y 20261203T142515Z_C04_observar.txt.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
1. La sesión 206, con MODULE = L8-C09 y ACTION = cobros, mantenía PAGO_PENDIENTE bloqueada en modo RX(3) (ROW EXCLUSIVE). Llevaba 45 segundos en estado INACTIVE con la transacción abierta. Como DDL_LOCK_TIMEOUT valía 0, el ALTER TABLE falló inmediatamente con ORA-00054.
Evidencias: 20261203T143503Z_C09_diagnosticar.txt y 20261203T143439Z_C09_entender.txt.
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
2. Con FOR UPDATE SKIP LOCKED, el segundo cobrador saltó los pagos 1 y 2, ya reservados, y tomó los pagos 3, 4, 5 y 6. En la sesión de mantenimiento se fijó DDL_LOCK_TIMEOUT = 60 segundos. El ALTER TABLE tardó 5,11 segundos y terminó cuando la sesión de cobros liberó la tabla.
Evidencia: 20261203T143547Z_C09_solucionar.txt.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
1. Antes del arreglo, las cuentas 501, 502 y 503 quedaron en 1000 €, 1000 € y 0 €. Al fallar el cobro de la comisión, el procedimiento ejecutó un ROLLBACK completo y deshizo también el pago. Después del arreglo quedaron en 900 €, 1100 € y 0 €, con una comisión pendiente de 2 €. El SAVEPOINT se colocó después del pago y antes de la comisión. ROLLBACK TO deshizo solo los cambios posteriores a ese punto y dejó la transacción abierta. El COMMIT posterior confirmó el pago.
Evidencias: 20261202T193542Z_C13_entender.txt y 20261202T193702Z_C13_validar.txt.
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
2. S2 ya estaba esperando a que terminara la transacción de S1 cuando S1 ejecutó ROLLBACK TO. Aunque se liberó la fila 502, S2 siguió esperando hasta el ROLLBACK final de S1. S3 llegó después de liberarse la fila y pudo reservarla al instante con FOR UPDATE NOWAIT. En la prueba de tabla, el UPDATE mantenía un bloqueo TM en modo RX(3) (ROW EXCLUSIVE). SHARE es incompatible con RX, por eso SHARE NOWAIT devolvió ORA-00054. ROW SHARE sí es compatible y se concedió.
Evidencia: 20261202T193619Z_C13_diagnosticar.txt.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
1. Con READ COMMITTED, la diferencia fue de 500 € porque cada SELECT vio los datos confirmados al inicio de esa consulta. Entre las dos sumas, la sesión W confirmó un ingreso de 500 €. Con SERIALIZABLE, la diferencia fue de 0 € porque ambas sumas usaron la misma vista de los datos durante toda la transacción. Con READ ONLY también se esperan 0 € por ese mismo motivo. En esta fase queda pendiente medir ese último valor.
Evidencias: 20261203T144508Z_C14_entender.txt y 20261203T144534Z_C14_diagnosticar.txt.
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
2. El UPDATE devolvió ORA-01456 porque READ ONLY impide modificar filas, incluso con SET saldo = saldo. Si el informe dura mucho y otras sesiones modifican los datos, Oracle necesita versiones anteriores para mantener la lectura consistente. La PDB usa UNDOTBS1 con UNDO_RETENTION = 900 segundos. Si se reutiliza el undo que el informe todavía necesita, la consulta puede fallar con ORA-01555.
Evidencia: 20261203T144534Z_C14_diagnosticar.txt.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
1. El tablespace UNDO_L8 tenía 10 MB, con AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 segundos. El informe falló con ORA-01555 a los 20,25 s, tras leer una fila. En la franja de 14:55 a 15:02, V$UNDOSTAT mostró SSOLDERRCNT = 1, que registra un error de este tipo. MAXQUERYLEN mide la duración de la consulta más larga registrada en la franja y en esta captura salió 0. Los 20,25 s se midieron con Elapsed en SQL*Plus.

Evidencias: 20261203T150146Z_C05_entender.txt y 20261203T150220Z_C05_diagnosticar.txt.
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
2. El error lo sufre el informe cuando intenta reconstruir la versión de los datos que vio al abrir el cursor. Los lotes de escritura generan undo con sus actualizaciones y, al confirmar, ese espacio puede acabar reutilizándose si el tablespace se queda corto. RETENTION GUARANTEE protege el undo durante el periodo de retención. Si falta espacio y el tablespace no puede crecer, las escrituras pueden fallar con ORA-30036.

Evidencias: 20261203T150146Z_C05_entender.txt y 20261203T150355Z_C05_validar.txt.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
1. En la validación, la transacción usó 5651 bloques de undo (USED_UBLK), equivalentes a 44,1 MB. Con los 10 MB fijos del inicio, el UPDATE falló con ORA-30036. Tras ampliar UNDO_L8 a 200 MB y activar la autoextensión, la carga completó las 200 000 actualizaciones.
Evidencias 20261203T150523Z_C06_entender.txt, 20261203T150601Z_C06_solucionar.txt y 20261203T150615Z_C06_validar.txt.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
2. La atomicidad pasa a ser por lote. Si falla el tercer lote, los dos primeros ya confirmados quedan aplicados y solo se puede deshacer el trabajo pendiente del tercero. Dividir la carga reduce el undo activo necesario en cada transacción, pero un fallo puede dejar la carga aplicada a medias.

Ahora ejecuta la última fase de C06:

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
1. Saldos después de la recuperación. La cuenta 1 conservó 1111 € porque el cambio se confirmó con COMMIT antes de la caída. La cuenta 2 volvió a 1000 € porque el cambio a 2222 € estaba pendiente y Oracle lo deshizo. Los saldos constan en 20261203T150924Z_C12_validar.txt. Copia también estas líneas del alert log de 20261203T150910Z_C12_solucionar.txt
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
2. En el roll forward, Oracle reaplicó los cambios registrados en el redo, incluidos cambios de transacciones que aún estaban abiertas. En el rollback, usó el undo para deshacer los cambios de las transacciones sin confirmar, como el de la cuenta 2. El SHUTDOWN ABORT paró la instancia y los ficheros de datos seguían disponibles. Con esos ficheros y el redo en línea, Oracle pudo recuperarse automáticamente al arrancar.
Evidencia 20261203T150910Z_C12_solucionar.txt.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
1. En el SCN 9784811, la cuenta 77 tenía 20 movimientos. Después de confirmar el DELETE, el recuento bajó a 0. La consulta AS OF SCN devolvió las 20 filas anteriores al borrado. Las reinserté con INSERT ... SELECT ... AS OF SCN y, tras el COMMIT, la validación confirmó que la cuenta volvía a tener 20 movimientos.
Evidencias: 20261203T151151Z_C15_diagnosticar.txt, 20261203T151302Z_C15_solucionar.txt y 20261203T151323Z_C15_validar.txt.
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
2. Undo temporal. Al insertar 20 000 filas en U8.L8_TMP, se generaron 124 776 bytes de redo con TEMP_UNDO_ENABLED = FALSE y 280 bytes con TRUE. Con TRUE, el undo de la tabla temporal se guarda en TEMP. En la prueba de cambio de tablespace, UNDO_L8B quedó con 10 segmentos ONLINE y UNDOTBS1 con 10 OFFLINE. Al terminar la prueba, el kit volvió a UNDOTBS1.

## Parte D · Incidente 1 · INC-806
- **Síntoma (con números):**La cuenta 464 partía de 1000 €. Tras tres ingresos simultáneos de 100 €, quedó en 1100 € en vez de 1300 €. Faltaban 200 €. El fallo quedó registrado en 20261203T151658Z_INC-806_verificar.txt.
- **Pasos del PB-8 seguidos (herramientas y vistas):**Clasifiqué el incidente como resultado incorrecto sin error. Reproduje el fallo con incidente8 INC-806 verificar y consulté DBA_SOURCE para revisar U8.INGRESAR.
- **Causa raíz:**El procedimiento leía el saldo en v_saldo, hacía una pausa y escribía v_saldo + p_importe. Las tres sesiones partieron de 1000 € y escribieron 1100 €, por lo que se perdieron dos incrementos.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**Ejecuté CREATE OR REPLACE PROCEDURE u8.ingresar y cambié la escritura a UPDATE u8.cuenta SET saldo = saldo + p_importe WHERE id_cuenta = p_cuenta;. Conservé la pausa previa y el COMMIT. Así cada ingreso suma sobre el saldo actual en una sola sentencia.
- **Verificación (archivo de evidencia con todo OK):**incidente8 INC-806 verificar dio OK con un saldo de 1300 €. Evidencia docs/bitacora/lab8/evidencia/incidentes/20261203T151754Z_INC-806_verificar.txt.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**Usar incrementos atómicos y probar ingresos simultáneos sobre la misma cuenta. Acepto que los UPDATE sobre esa fila se ejecuten por turnos para conservar todos los incrementos.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):**El informe falló con ORA-01555 a los 19,5 s, tras leer una fila. Los informes de cierre pueden durar hasta 24 min. Evidencia inicial 20261203T152010Z_INC-804_verificar.txt.
- **Pasos del PB-8 seguidos (herramientas y vistas):**Reproduje el fallo con incidente8 INC-804 verificar. Usé t8 undo y t8 parametros para revisar el tablespace activo, su tamaño, la autoextensión y la retención. En V$UNDOSTAT, la franja de 15:19 a 15:20 mostró SSOLDERRCNT = 1.
- **Causa raíz:**UNDO_L8 tenía 10 MB fijos y una retención de 300 s. Los lotes generaron undo y se reutilizó el que el informe todavía necesitaba para reconstruir su lectura.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**En FREEPDB1, amplié el fichero de UNDO_L8 con RESIZE 200M, habilité AUTOEXTEND ON NEXT 50M MAXSIZE 2G y ejecuté ALTER SYSTEM SET undo_retention = 1800. Los 30 min de retención dejan 6 min de margen sobre la duración máxima indicada en el ticket.
- **Verificación (archivo de evidencia con todo OK):**incidente8 INC-804 verificar dio INFORME OK, con 200 000 filas leídas, retención suficiente y autoextensión activa. Evidencia docs/bitacora/lab8/evidencia/incidentes/20261203T152240Z_INC-804_verificar.txt.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**Dimensionar el undo con mediciones de los lotes y la duración de los informes, y vigilar SSOLDERRCNT y el espacio disponible. Acepto reservar más espacio en disco, con un límite de 2 GB para el fichero.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
