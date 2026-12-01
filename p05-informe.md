# Bitácora P05 — "No me digas que tenés backup. Mostrame."

## Punto 1: Darle espacio al servidor
- Se agregó un disco duro virtual de 4 GB (`/dev/sdb`) a la máquina `srv1`.
- Se configuró LVM creando:
  - Volumen físico (PV) sobre `/dev/sdb`.
  - Grupo de volúmenes (VG) llamado `datos`.
  - Volumen lógico (LV) llamado `respaldos`.
- Se formateó el volumen lógico con sistema de archivos `ext4` y se montó en `/backup`.
- Se hizo persistente el montaje configurando `/etc/fstab` utilizando el **UUID** del volumen lógico para que sobreviva a los reinicios independientemente del orden en que el kernel detecte los discos.

## Punto 2: Qué hay que respaldar
El servicio de chequeo automático (`healthcheck`) se compone de tres partes:
1. `/usr/local/bin/healthcheck.sh` (el script ejecutable).
2. `/etc/cron.d/healthcheck` (la tarea programada).
3. `/var/log/healthcheck.log` (el historial de ejecuciones).

**¿Por qué cada una y qué pasa si solo recuperamos el log?**
Son necesarias las tres para tener el chequeo completo del servidor. El script es necesario porque es quien recolecta los datos del sistema; el `cron` es necesario porque es quien dispara el script periódicamente; y el log guarda el historial de cómo estuvo el servidor en cada corrida. Si solo se recupera el log, se conserva el pasado (el historial), pero se pierde la capacidad de que el sistema se siga monitoreando automáticamente a futuro.

## Punto 3: El respaldo, y sacarlo de la máquina
Se generó un archivo comprimido `.tar.gz` conteniendo las tres partes fundamentales del servicio con sus rutas y permisos, y se transfirió una copia fuera del servidor mediante `scp` hacia la máquina cliente `cli1`.

**¿De qué te protege la copia en `cli1` que no te protegía la de `/backup`?**
La copia en `/backup` (el disco LVM nuevo dentro de `srv1`) protege contra el llenado del disco principal de `srv1` y permite recuperar archivos borrados por error. Sin embargo, la copia remota en `cli1` protege contra la pérdida total de la máquina `srv1` (corrupción del sistema operativo, borrado completo de la VM, fallo de discos virtuales o compromiso de seguridad del servidor). Al estar en otra máquina, el respaldo sobrevive a la caída total del servidor original.

## Punto 4: La intervención (El incidente)
- **Hora de la intervención:** `21:11:10`.
- El script de intervención simuló un incidente borrando el contenido del directorio `/backup` local y eliminando componentes críticos del servicio.

## Punto 5: Recuperar
- **Diagnóstico previo a restaurar:** Al inspeccionar los tres archivos esenciales en `srv1`, se comprobó que **faltaba el ejecutable `/usr/local/bin/healthcheck.sh`**. El archivo de `cron` y el log seguían existiendo.
- **Restauración:** Se recuperó el archivo `.tar.gz` desde `cli1` mediante `scp` y se extrajo restaurando el servicio completo.

## Punto 6: La prueba que importa
- **Hora de la nueva línea automática en `/var/log/healthcheck.log`:** `21:15:01` (verificado a las `21:16:36`).
- **Salida verificada:**
  ```text
  2026-10-07 21:15:01 srv1 OK disco=11% mem=12% ssh=escucha
  ```
- **Tiempo total de recuperación (RTO observado):** Aproximadamente **5 minutos** (desde la caída a las `21:11:10` hasta la validación automática).
- Se demostró por comportamiento observable que el servicio volvió a operar de forma autónoma sin ejecutar scripts a mano, ya que el `cron` volvió a disparar la tarea correctamente.

## Preguntas de cierre

**1. Tu respaldo quedó en `cli1`. Las dos VMs viven en la misma notebook física. ¿De qué te protege esa copia y de qué no?**
Me protege de que se rompa, corrompa o borre completamente la VM `srv1`: al tener el archivo en `cli1` puedo restaurarla correctamente. Pero **no** me protege de un desastre físico a nivel anfitrión: si se rompe el disco rígido de la notebook o se pierde/roba el equipo, se pierden ambas VMs y el respaldo simultáneamente.

**2. El disco nuevo resolvió el problema del respaldo que fallaba por falta de espacio. ¿Habría servido de algo contra la intervención del punto 4?**
No, no habría servido de nada porque el script de intervención ataca otra cosa (borra archivos y el propio directorio `/backup`). Un disco extra solo mitiga el problema de falta de espacio, no protege contra borrados accidentales o malintencionados.

**3. Restauraste el registro (`.log`). ¿Qué pasó con lo que el chequeo escribió entre el momento del respaldo y el de la intervención? ¿Cómo harías para perder menos?**
Todo ese registro intermedio se perdió porque al extraer el respaldo se sobrescribió el archivo con la versión capturada al momento del backup. Para perder menos datos (reducir el RPO), se debe aumentar la frecuencia de respaldos (por ejemplo, automatizándolos periódicamente con `cron`) o centralizar los logs en un servidor externo en tiempo real.

**4. ¿Por qué LVM y no una partición común? Nombrá una cosa concreta que vas a poder hacer dentro de seis meses y que con una partición no podrías.**
LVM agrega una capa de abstracción entre el hardware físico y el sistema de archivos. Dentro de seis meses, si `/backup` vuelve a quedarse sin espacio, se puede agregar un disco físico nuevo al servidor, sumarlo al Volume Group (`vgextend`) y agrandar el Logical Volume (`lvextend`) y el sistema de archivos en caliente, sin apagar la máquina ni migrar datos ni modificar la configuración de las aplicaciones.

**5. Si el chequeo hubiera estado escribiendo en el registro en el instante exacto en que corriste el `tar`, ¿qué podría haber quedado mal en el respaldo?**
El archivo de logs podría haber quedado con entradas truncadas (a la mitad) o en un estado inconsistente dentro del `.tar.gz`, ya que `tar` habría leído el archivo mientras otro proceso lo estaba modificando simultáneamente.
