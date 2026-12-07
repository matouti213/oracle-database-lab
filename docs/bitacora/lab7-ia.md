He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E064

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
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
- **Herramienta:** ChatGPT
- **Prompt (literal, copiado tal cual):**
```text
venga empezamos dime que hago
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
cd ~/oracle-database-lab
git status --short --branch
git log -1 --oneline --decorate main
git tag --list lab6-final
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
find /mnt/c/Users/Amine/Downloads "$HOME" -maxdepth 2 -type f \
  -iname '*Lab7*Estudiante*.zip' -print 2>/dev/null
```
- **Dónde lo usé (parte, script o pregunta):** Parte A del Lab 7, en la terminal de Ubuntu.
- **Propósito (para qué lo necesitaba):** Comprobar si tenía listo el entorno antes de instalar el kit.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Comprueba la rama actual, el último commit de `main`, la etiqueta `lab6-final` y el estado del contenedor. También busca el ZIP de la práctica.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** La salida quedó en mi terminal y la compartí en el chat. Mostró `lab6-final`, el contenedor `oralab-26ai` en estado `unhealthy` y el ZIP en Descargas. No guardé esa salida en un archivo.
