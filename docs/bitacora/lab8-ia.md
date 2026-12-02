He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E064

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
- **Herramienta:**Chatgpt 
- **Prompt (literal, copiado tal cual):**
```text
que hago
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
bash
cd ~/oracle-database-lab
git log -8 --oneline --decorate
ls -d scripts/t6 docs/bitacora/lab7*
```
- **Dónde lo usé (parte, script o pregunta):** Al inicio de la parte A, en la terminal de Ubuntu, después de arrancar el contenedor de Oracle.
- **Propósito (para qué lo necesitaba):** Quería saber si Oracle ya había terminado de arrancar y cómo continuar con la práctica.
- **Qué hace (con mis palabras):** En la captura vi que Oracle ya estaba listo. Con Ctrl+C salí del registro y volví a la terminal. Después entré en mi repositorio, consulté los últimos ocho commits y comprobé si estaban las carpetas del Lab 7.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** En la captura vi que Oracle ya estaba listo. Con Ctrl+C salí del registro y volví a la terminal. Después entré en mi repositorio, consulté los últimos ocho commits y comprobé si estaban las carpetas del Lab 7.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** La salida quedó en mi terminal de Ubuntu. El último commit era a67b997, con la etiqueta lab6-final, y ls indicó que las dos rutas consultadas no existían. No guardé esa salida en un archivo de evidencia.
