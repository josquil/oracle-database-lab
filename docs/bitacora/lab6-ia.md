He leído la política de uso de IA de la asignatura.

## Entrada 1
- **Herramienta:** Perplexity Computer
- **Prompt (literal, copiado tal cual):**
```text
Realiza estos cálculos a partir de mis salidas del laboratorio:

1. Parte E (04-deltas):
Tiempo de reloj (s): .94 | DB time (s): .98 | DB CPU (s): .8 | Lecturas lógicas: 53671 | Lecturas lógicas por recorrido: 5367.
Calcula la proporción entre DB CPU y DB time.

2. Parte F (05-almacenamiento, 05-resumable y 05-hwm-shrink):
TBS_ACADEMIA_HIST: ASIGNADO_MB=10, LIBRE_MB=3.9, MAX_MB=40, PCT_SOBRE_MAX=15.16.
Resumable: SUSPEND_TIME=11:16:11, INICIO=11:16:12, FIN=11:16:26. Calcula el tiempo de pausa.
SHRINK: antes del DELETE 20000 filas / 2944 bloques / 23 MB; tras DELETE 2000 filas / 2944 bloques / 23 MB; tras SHRINK SPACE 2000 filas / 304 bloques / 2.4 MB. Calcula la reducción de bloques y MB.

3. Parte H (07-memoria y 07-adr-trazas):
SGA advice: 1536 MB (factor 1) ESTD_DB_TIME_FACTOR=1 ESTD_PHYSICAL_READS=36755; 3072 MB (factor 2) ESTD_DB_TIME_FACTOR=1 ESTD_PHYSICAL_READS=36755.
PGA advice: 128 MB OVERALLOC=6 HIT_PCT=75; 256 MB OVERALLOC=6 HIT_PCT=75; 384 MB OVERALLOC=0 HIT_PCT=94; 512 MB OVERALLOC=0 HIT_PCT=100.
Traza tkprof: Fetch count=2 disk=0 query=247 current=0 rows=1. Calcula las lecturas lógicas totales.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
no aplica
```
- **Dónde lo usé (parte, script o pregunta):** Partes E, F y H (preguntas 10, 11, 13, 14, 18 y 19 de docs/bitacora/lab6-respuestas.md)
- **Propósito (para qué lo necesitaba):** Comprobar los cálculos numéricos derivados de mis salidas antes de redactar las respuestas de comprobación.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Le pido que realice los cálculos para las preguntas que los pide.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** no aplica
 (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** no aplica