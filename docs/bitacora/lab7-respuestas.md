# Laboratorio 7 · Respuestas · E064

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
1. Rendimiento y tamaño del pool. Con 1 sesión medí 7,9 llamadas/s y un p95 de 126,0 ms. Con 2 sesiones, 16,8 llamadas/s y 127 ms. Con 8 sesiones, 18,9 llamadas/s y 942,5 ms. Para esta carga elegiría 2 sesiones: conservan cerca del 89 % del rendimiento de la tanda de 8 y reducen el p95 alrededor del 87 %.
Evidencias 20261207T213116Z_C01_entender.txt y 20261207T213320Z_C01_validar.txt.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
2. Evento dominante. Con 8 sesiones dominó resmgr:cpu quantum, con 260 de 359 muestras ASH (72,4 %). La instancia tenía 2 CPU y la carga media de sesiones activas (AAS) llegó a 8,7. El gestor de recursos hacía esperar a las sesiones su turno de CPU.
Evidencia 20261207T213141Z_C01_diagnosticar.txt.
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
3. Ley de Little. Multipliqué las llamadas por segundo por la latencia media en segundos. Con 1 sesión, 7,9 × 0,1244 ≈ 1,0. Con 2, 16,8 × 0,1182 ≈ 2,0. Con 8, 18,9 × 0,4132 ≈ 7,8. Los resultados se acercan a las 1, 2 y 8 sesiones de cada tanda.
Evidencia 20261207T213340Z_C01_observar.txt.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
1. Análisis completos y tiempo. Para las mismas 5000 fichas, con literales medí 5030 análisis completos y 2500 ms. Con variables de enlace, 28 análisis y 120 ms. Con CURSOR_SHARING = FORCE, 31 análisis y 160 ms. Las variables de enlace dieron el menor tiempo en mi prueba.
Evidencia 20261207T213806Z_C03_observar.txt.
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
2. Por qué FORCE es un puente. Con FORCE, Oracle sustituyó el literal por :"SYS_B_0" y reutilizó un cursor en las 5000 ejecuciones. El ajuste es temporal porque la aplicación sigue concatenando literales y la sustitución puede cambiar las estimaciones de selectividad del optimizador. La corrección en la aplicación es usar variables de enlace. En V$SQL, los 5000 SQL_ID distintos de la tanda con literales tenían la misma FORCE_MATCHING_SIGNATURE, 14573098645096361820.
Evidencias 20261207T213711Z_C03_diagnosticar.txt y 20261207T213806Z_C03_observar.txt.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
1. Uso de TEMP, tipo de pasada y tiempo. El informe completo ordenó 1 000 000 de pedidos en 1550 ms. Escribió y leyó 5456 bloques en TEMP y la ordenación fue 1 PASS. Al iniciar sesión, el disparador T6.C04_LEGADO activaba WORKAREA_SIZE_POLICY = MANUAL y limitaba SORT_AREA_SIZE a 1 MiB. Tras eliminarlo, el mismo informe con política AUTO tardó 550 ms, usó 0 bloques de TEMP y la ordenación salió OPTIMAL.
Evidencias 20261207T213957Z_C04_diagnosticar.txt y 20261207T214121Z_C04_observar.txt.
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
2. Por qué el TOP 100 cabe en memoria. Para devolver las 100 primeras filas, Oracle solo necesita conservar los 100 mejores candidatos mientras examina los pedidos. Eso requiere menos memoria que ordenar el millón de filas del informe completo. En mi prueba, el TOP 100 tardó 70 ms, utilizó 0 bloques de TEMP y salió OPTIMAL. El informe completo también cupo en memoria al pasar a AUTO.
Evidencia 20261207T214121Z_C04_observar.txt.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
1. El plan real de V1 mostró filter(TO_NUMBER("CODIGO_POSTAL")=:B1). La aplicación pasó :B1 como NUMBER y CODIGO_POSTAL era una columna de texto. Oracle convirtió la columna para hacer la comparación, así que el plan recorrió PEDIDO entera con TABLE ACCESS FULL.
Evidencia 20261207T214415Z_C07_diagnosticar.txt.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
2. V1 hizo 5227 lecturas lógicas por búsqueda con un p95 de 44,9 ms. V2 hizo 95 lecturas con un p95 de 0,6 ms. En esta prueba, EXPLAIN PLAN trató la variable como texto y predijo un acceso por índice. El cursor real de V1 recibió un número. Al pasar la variable como texto en V2, el plan real usó IX_T6_PED_CP.
Evidencias 20261207T214356Z_C07_entender.txt, 20261207T214415Z_C07_diagnosticar.txt y 20261207T214613Z_C07_validar.txt.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
1. Leyendo el plan de dentro hacia fuera, en el Id 4 hay una diferencia pequeña (50 estimadas y 56 reales). La primera desviación importante aparece en el Id 3, al aplicar el filtro de comunidad sobre CLIENTE: 3 estimadas frente a 56 reales. Tras crear el grupo de columnas, el Id 3 pasó a 50 estimadas frente a 56 reales.
Evidencias 20261207T214848Z_C08_diagnosticar.txt y 20261207T214910Z_C08_solucionar.txt.
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
2. Oracle estimó los filtros por separado y los combinó como si CIUDAD y COMUNIDAD fueran independientes. En mis datos, cada ciudad pertenece a una sola comunidad. Filtrar Ciudad0042 ya deja 56 clientes y añadir COM09 conserva esos mismos 56. Las estadísticas del grupo permiten estimar los dos filtros juntos.
Evidencias 20261207T214828Z_C08_entender.txt y 20261207T215013Z_C08_observar.txt.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
1. Antes de recoger estadísticas, CARRITO figuraba con 100 filas, aunque tenía 200 100. El informe usó NESTED LOOPS e hizo 212 170 lecturas lógicas. Después de actualizar las estadísticas, Oracle registró 200 100 filas, pasó a HASH JOIN y redujo las lecturas a 5907.
Evidencias 20261207T215434Z_C12_entender.txt, 20261207T215642Z_C12_diagnosticar.txt y 20261207T215721Z_C12_validar.txt.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
2. La tarea automática estaba habilitada y su ventana empezaba a las 22:00 y duraba 4 horas. Una carga que terminara después de esa ventana podía dejar al informe de primera hora con las estadísticas antiguas. El propio proceso de carga debe ejecutar DBMS_STATS.GATHER_TABLE_STATS sobre T6.CARRITO al terminar la carga, después del COMMIT y antes del informe.
Evidencia 20261207T215737Z_C12_observar.txt.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
1. Puse PUBLISH = FALSE y comprobé la recogida en DBA_TAB_PENDING_STATS. Activé OPTIMIZER_USE_PENDING_STATISTICS solo en mi sesión y vi en PLAN_TABLE que la estimación para el estado E bajó de 250 000 a 185 277, igual al recuento real. Tras publicar, DBA_TAB_STATISTICS mostró STALE = NO. Consulté DBA_TAB_STATS_HISTORY, restauré las estadísticas anteriores y comprobé HISTOGRAM = NONE en DBA_TAB_COL_STATISTICS. Al bloquearlas, DBA_TAB_STATISTICS mostró STATTYPE_LOCKED = ALL.
Evidencias 20261207T215817Z_C13_entender.txt, 20261207T215849Z_C13_solucionar.txt y 20261207T215943Z_C13_observar.txt.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
2. La recogida devolvió ORA-20005: object statistics are locked (stattype = ALL). Si hace falta recogerlas manteniendo el bloqueo, se puede ejecutar DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', force => TRUE). En la prueba, el script desbloqueó las estadísticas al terminar.
Evidencia 20261207T215943Z_C13_observar.txt.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
1. El panel pasó de 5266 a 118 lecturas lógicas por apertura. Creé IX_T6_C14_PEND como INVISIBLE, activé OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE solo en la sesión de prueba y comprobé con DISPLAY_CURSOR que el plan real usaba INDEX RANGE SCAN. Tras la prueba, desactivé el ajuste de sesión e hice visible el índice.
Evidencias 20261207T220231Z_C14_solucionar.txt y 20261207T220413Z_C14_validar.txt.
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
2. Al cambiar el canal de 20 000 pedidos, se generaron 9007 KB de redo sin mantener el índice, 10 403 KB con el índice invisible y 10 403 KB con el visible. El coste de escritura fue igual en ambos estados, porque Oracle mantiene el índice durante el UPDATE. La visibilidad controla si el optimizador lo considera para las consultas.
Evidencia 20261207T220432Z_C14_observar.txt.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
1. El SLI fue la latencia p95 de la búsqueda y el SLO exigía menos de 20 ms. Con 3 sesiones durante 120 s, el p95 bajó de 51,4 ms en V1 a 1,01 ms en V2. Las lecturas lógicas por ejecución bajaron de 4853 a 93. La tanda V1 quedó entre las instantáneas AWR 189 y 190.
Evidencias 20261207T222504Z_C17_entender.txt, 20261207T222804Z_C17_validar.txt y 20261207T222821Z_C17_observar.txt.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
2. ASH señaló al SQL 0dbx7196jdajy con 284 muestras ON CPU. AWR midió 6024 ejecuciones y 283,2 s acumulados en el intervalo. ADDM destacó las sentencias de mayor impacto y la limitación de CPU. La conversión implícita se identificó al revisar el plan real, que mostraba TO_NUMBER("CODIGO_POSTAL"). El único cambio fue pasar el código postal como VARCHAR2, lo que permitió usar el índice IX_T6_PED_CP.
Evidencias 20261207T222527Z_C17_diagnosticar.txt y 20261207T222545Z_C17_solucionar.txt.

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
1. El lunes, el informe usó el plan 1767728868 con 194 lecturas lógicas por ejecución. El martes, tras la recogida sin histograma, pasó al plan 2571571058 con 5227 lecturas. Al cargar desde AWR la línea base SPM, el informe volvió a usar el plan 1767728868 y bajó a 189 lecturas por ejecución, con las estadísticas del martes.
Evidencias 20261207T223823Z_C18_provocar.txt y 20261207T224002Z_C18_validar.txt.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
2. La evolución comparó el plan del recorrido completo con la línea base y mantuvo el plan nuevo con ACCEPTED = NO porque no superó el criterio de beneficio. El plan cargado desde AWR siguió aceptado. Queda corregir la preferencia METHOD_OPT, ya que SIZE 1 recoge ESTADO sin histograma. El cambio de estadísticas se puede probar con estadísticas pendientes antes de publicarlo, como en C13.
Evidencia 20261207T224016Z_C18_observar.txt.

## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):** La búsqueda por código postal volvió a ir lenta aunque seguía en producción BUSCAR_CP_V2. La avería se reprodujo en modo UNUSABLE.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-2 y RB-3. Con t6 indices PEDIDO, que consulta DBA_INDEXES, vi que IX_T6_PED_CP estaba UNUSABLE aunque era VISIBLE.
Causa raíz. El índice de CODIGO_POSTAL estaba inutilizable, así que V2 no podía usarlo para resolver la búsqueda.
- **Causa raíz:** El índice de CODIGO_POSTAL estaba inutilizable, así que V2 no podía usarlo para resolver la búsqueda.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Ejecuté ALTER INDEX t6.ix_t6_ped_cp REBUILD ONLINE; en FREEPDB1. Reconstruí el índice afectado y comprobé que quedó VALID y VISIBLE.
- **Verificación (archivo de evidencia con todo OK):** incidente INC-606 verificar dio todos los controles en OK. V2 volvió a usar el índice y registró 133 lecturas por búsqueda. Evidencia 20261207T224305Z_INC-606_verificar.txt.
- **Prevención (qué evitaría que se repita):** Comprobar STATUS y VISIBILITY de los índices después del mantenimiento y repetir una búsqueda con la aplicación para verificar el plan y las lecturas.

## Parte G · Incidente 2 · INC-607
- **Síntoma (con números):** El historial del cliente 7208 iba lento aunque el índice de ID_CLIENTE estaba VALID y VISIBLE.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-3 y RB-4. Con t6 spm lista inc607 encontré una línea base habilitada, aceptada y fijada (FIXED = YES).
- **Causa raíz:** La línea base fijada favorecía un recorrido completo de PEDIDO. El índice estaba disponible, pero ese plan dirigía la ejecución por otro acceso.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Usé DBMS_SPM.ALTER_SQL_PLAN_BASELINE con attribute_name => 'ENABLED' y attribute_value => 'NO' para deshabilitar solo SQL_PLAN_6jv11k80dz3z995a18d93. Se modificó 1 plan y se conservó su registro para poder revertir el cambio.
- **Verificación (archivo de evidencia con todo OK):** incidente INC-607 verificar confirmó el acceso por índice, 579 lecturas de media y que no quedaba ninguna línea base FIXED activa para el historial. Evidencia 20261207T225502Z_INC-607_verificar.txt.
- **Prevención (qué evitaría que se repita):** Medir las lecturas con la cuenta de la aplicación antes de fijar un plan y revisar las líneas base activas cuando cambie el rendimiento.

## Parte G · Incidente 3 · INC-610
- **Síntoma (con números):** Varias pantallas se ralentizaron a la vez. OPTIMIZER_INDEX_COST_ADJ estaba en 3800 en FREEPDB1, frente al valor por defecto de 100.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí PB-3. Consulté V$SYSTEM_PARAMETER para ver el valor activo y V$SPPARAMETER para comprobar que 3800 estaba guardado para CON_ID = 3.
- **Causa raíz:** El ajuste encarecía el acceso por índice para el optimizador en toda la PDB, por lo que podía cambiar varios planes a la vez.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Ejecuté ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH; dentro de FREEPDB1. Así eliminé el ajuste persistente y la PDB volvió a heredar el valor por defecto.
- **Verificación (archivo de evidencia con todo OK):** incidente INC-610 verificar confirmó el valor 100, la eliminación de la entrada del SPFILE y el uso de IX_T6_PED_CP por V2. Evidencia 20261207T225823Z_INC-610_verificar.txt.
- **Prevención (qué evitaría que se repita):** Registrar los cambios de parámetros de la PDB y probar las consultas principales antes y después de aplicarlos.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
1. Me quedo con el cambio de C17. La búsqueda por código postal iba lenta porque la aplicación enviaba el código como número y Oracle tenía que convertir la columna de texto. Al enviarlo como VARCHAR2, la consulta pudo aprovechar el índice que ya existía. Con la misma carga, el p95 bajó de 51,4 a 1,01 ms y las lecturas lógicas pasaron de 4853 a 93 por ejecución. Me parece un cambio de bajo riesgo porque solo cambiamos el tipo del parámetro y pudimos comprobar la mejora sin tocar los datos ni crear otro índice.

Evidencia: 20261207T222804Z_C17_validar.txt.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
2. 
