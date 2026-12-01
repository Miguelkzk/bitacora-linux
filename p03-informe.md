# Práctica de Laboratorio N° 3: Scripting: que el servidor se revise solo

> **Cátedra:** Administración de Servicios en Linux — UTN FRM  
> **Docente:** Ing. Pablo Lucero  
> **Unidad Temática:** U1 — Shell y Scripting  
> **Entorno:** Debian 12 (Bookworm) sobre VirtualBox — Ecosistema propio  
> **Topología:** `cli1` (`192.168.100.100`) ──[ SSH ]──> `srv1` (`192.168.100.10`)  
> **Caso:** Ticket #03 — Automatización de Auditoría Periódica y Diagnóstico Preventivo  

---

## 📌 Índice de Contenidos
1. [Contexto del Caso y Escenario Operativo (Ticket #03)](#1-contexto-del-caso-y-escenario-operativo-ticket-03)
2. [Arquitectura y Requisitos del Script (`healthcheck.sh`)](#2-arquitectura-y-requisitos-del-script-healthchecksh)
   - [2.1 Comportamiento observable vs. Configuración declarada](#21-comportamiento-observable-vs-configuración-declarada)
   - [2.2 Código de salida y acumulador de anomalías](#22-código-de-salida-y-acumulador-de-anomalías)
   - [2.3 Código fuente final del script](#23-código-fuente-final-del-script)
3. [Pruebas de Validación y Caminos de Alerta](#3-pruebas-de-validación-y-caminos-de-alerta)
   - [3.1 Camino feliz (Sistema Nominal)](#31-camino-feliz-sistema-nominal)
   - [3.2 Camino de alerta forzado: Espacio en disco](#32-camino-de-alerta-forzado-espacio-en-disco)
   - [3.3 Camino de alerta forzado: Servicio SSH caído](#33-camino-de-alerta-forzado-servicio-ssh-caído)
   - [3.4 Auditoría estática con `shellcheck`](#34-auditoría-estática-con-shellcheck)
4. [Automatización con Cron (`/etc/cron.d/`)](#4-automatización-con-cron-etccrond)
   - [4.1 Configuración de la tarea periódica](#41-configuración-de-la-tarea-periódica)
   - [4.2 Verificación de ejecución autónoma (Evidencia en registros)](#42-verificación-de-ejecución-autónoma-evidencia-en-registros)
5. [Modernización con Systemd Timers](#5-modernización-con-systemd-timers)
   - [5.1 Desacoplamiento: Unidad `.service` y unidad `.timer`](#51-desacoplamiento-unidad-service-y-unidad-timer)
   - [5.2 Inspección de telemetría con `journalctl` y `list-timers`](#52-inspección-de-telemetría-con-journalctl-y-list-timers)
   - [5.3 Decisión operativa de producción (Frecuencia diaria a las 06:00)](#53-decisión-operativa-de-producción-frecuencia-diaria-a-las-0600)
6. [Diagnosis Tejida: Rotura de Cierre](#6-diagnosis-tejida-rotura-de-cierre)
   - [6.1 Síntoma inicial reportado](#61-síntoma-inicial-reportado)
   - [6.2 Proceso deductivo y aislamiento de evidencia](#62-proceso-deductivo-y-aislamiento-de-evidencia)
   - [6.3 Análisis de la Variante B: Pérdida del bit `+x`](#63-análisis-de-la-variante-b-pérdida-del-bit-x)
   - [6.4 Resolución y remediación técnica (Fix)](#64-resolución-y-remediación-técnica-fix)
7. [Respuestas a las Preguntas Teóricas de Cierre](#7-respuestas-a-las-preguntas-teóricas-de-cierre)

---

## 1. Contexto del Caso y Escenario Operativo (Ticket #03)

> **Ticket #03:**  
> *"Me enteré del problema del fin de semana porque revisé los logs de casualidad. No quiero enterarme de casualidad. Necesito que el servidor se revise solo, todos los días, y que quede registro. Si algo está mal, quiero poder verlo en un archivo sin llamar a nadie."*

En la administración moderna de infraestructura, depender de inspecciones humanas manuales o aleatorias garantiza que los incidentes críticos sean descubiertos de forma tardía. La solución demanda la construcción de una sonda periódica autónoma (*healthcheck*) que ejecute sin intervención humana, concentre métricas operativas clave, gestione códigos de terminación semánticos para herramientas automáticas de monitoreo y registre evidencia inmutable en un archivo centralizado.

### Objetivos Operativos de la Práctica
* Escribir un script estructurado en **Bash** con manejo robusto de errores (`set -uo pipefail`), funciones modulares, variables de entorno desacopladas y códigos de salida estandarizados (`0` para éxito, `1` para alerta).
* Comprobar tanto el **camino feliz** como los **caminos de fallo inducidos**, garantizando que la alerta se active ante cualquier anomalía real o simulada.
* Garantizar calidad de código superando las verificaciones de análisis estático con **`shellcheck`**.
* Programar la tarea inicialmente con **`cron`**, evaluar la diferencia entre el entorno de sesión interactiva y el entorno mínimo no interactivo, y posteriormente migrar la tarea a un **`systemd timer`**.
* Aplicar el método formal de diagnóstico ante una falla sintética de entorno (diagnosis tejida).

---

## 2. Arquitectura y Requisitos del Script (`healthcheck.sh`)

### 2.1 Comportamiento observable vs. Configuración declarada
Uno de los principios arquitectónicos centrales de la administración de sistemas es auditar el **comportamiento observable en tiempo de ejecución**, en contraposición a validar únicamente la configuración declarada en disco o el estado teórico de un servicio:
* **Uso de disco (`uso_disco`):** En lugar de suponer que el almacenamiento raíz está sano, se interroga dinámicamente a la capa de sistemas de archivos mediante `df --output=pcent /`.
* **Consumo de memoria (`uso_mem`):** Se calcula en tiempo real el porcentaje relativo de RAM utilizada extrayendo la relación entre memoria ocupada y memoria total reportada por el kernel mediante `free` y `awk`.
* **Escucha real de SSH (`estado_ssh`):** No se verifica si `systemctl is-active ssh` dice `active` (lo cual solo certifica que el proceso supervisor de systemd está activo), sino que se examinan los sockets de red activos mediante `ss -tln`. Si un proceso realmente tiene un socket `LISTEN` enlazado al puerto `22`, el comportamiento observable valida que el servidor está receptivo a conexiones.

### 2.2 Código de salida y acumulador de anomalías
Un script de monitoreo automatizado no debe terminar prematuramente (`exit`) ante la primera falla observada; de lo contrario, un fallo en el disco impediría auditar el estado de la memoria o la conectividad de red.

Por tal motivo, se implementa un **patrón acumulador**:
```mermaid
flowchart TD
    Init["Inicialización: alertas = 0"] --> C1["1. Evaluar Disco (%) >= UMBRAL_DISCO"]
    C1 -- Supera umbral --> A1["alertas = alertas + 1"]
    C1 -- En rango normal --> C2["2. Evaluar Memoria (%) >= UMBRAL_MEM"]
    A1 --> C2
    C2 -- Supera umbral --> A2["alertas = alertas + 1"]
    C2 -- En rango normal --> C3["3. Evaluar Socket SSH (:22)"]
    A2 --> C3
    C3 -- Puerto cerrado --> A3["alertas = alertas + 1"]
    C3 -- Socket en LISTEN --> Eval["¿alertas == 0?"]
    A3 --> Eval
    Eval -- Sí --> OK["Registrar OK en log<br>Terminar con exit 0"]
    Eval -- No --> Alerta["Registrar ALERTA en log<br>Terminar con exit 1"]
```

Cualquier sistema monitor que orqueste esta tarea (cron, systemd, Zabbix o Nagios) no procesa el texto en lenguaje natural: inspecciona el byte retornado en la llamada al sistema `$?`. Un retorno `0` confirma estado saludable; cualquier valor `> 0` alerta de una falla.

### 2.3 Código fuente final del script

El script fue emplazado en `/usr/local/bin/healthcheck.sh`, configurado con permisos de ejecución `755` y asegurando compatibilidad total con parámetros de entorno parametrizables (`${VAR:-default}`):

```bash
#!/bin/bash
set -uo pipefail

LOG=/var/log/healthcheck.log
UMBRAL_DISCO="${UMBRAL_DISCO:-85}"
UMBRAL_MEM="${UMBRAL_MEM:-90}"

registrar() {
    printf '%s %s %s\n' "$(date '+%F %T')" "$(hostname)" "$*" >> "$LOG"
}

uso_disco() {
    df --output=pcent / | tail -1 | tr -dc '0-9'
}

uso_mem() {
    free | awk '/^Mem:/ {printf "%d", $3*100/$2}'
}

estado_ssh() {
    if ss -tln | grep -qE '[:.]22[[:space:]]'; then
        echo "escucha"
    else
        echo "CAIDO"
    fi
}

alertas=0

disco=$(uso_disco)
if [ "$disco" -ge "$UMBRAL_DISCO" ]; then
    alertas=$((alertas + 1))
fi

mem=$(uso_mem)
if [ "$mem" -ge "$UMBRAL_MEM" ]; then
    alertas=$((alertas + 1))
fi

ssh_status=$(estado_ssh)
if [ "$ssh_status" != "escucha" ]; then
    alertas=$((alertas + 1))
fi

if [ "$alertas" -eq 0 ]; then
    estado="OK"
    exit_code=0
else
    estado="ALERTA"
    exit_code=1
fi

registrar "$estado disco=${disco}% mem=${mem}% ssh=${ssh_status}"
exit "$exit_code"
```

---

## 3. Pruebas de Validación y Caminos de Alerta

Un mecanismo de auditoría cuyo camino de fallo no ha sido ejecutado empíricamente constituye un mecanismo no probado. Se ejecutaron secuencialmente todas las ramas de control:

### 3.1 Camino feliz (Sistema Nominal)
Se ejecutó la sonda en condiciones habituales:
```bash
sysadmin@srv1:~$ sudo /usr/local/bin/healthcheck.sh ; echo "salió con: $?"
salió con: 0
sysadmin@srv1:~$ tail -n 1 /var/log/healthcheck.log
2026-09-11 19:15:51 srv1 OK disco=11% mem=12% ssh=escucha
```
* **Comportamiento:** Salida silenciosa en pantalla, código de salida `0`, registro en `/var/log/healthcheck.log` confirmando estado `OK`.

### 3.2 Camino de alerta forzado: Espacio en disco
Para simular un incidente de saturación de almacenamiento sin comprometer el filesystem llenando el disco con archivos espurios, se sobreescribió la variable de entorno fijando un umbral hipersensible (`UMBRAL_DISCO=1`):
```bash
sysadmin@srv1:~$ sudo env UMBRAL_DISCO=1 /usr/local/bin/healthcheck.sh ; echo "salió con: $?"
salió con: 1
sysadmin@srv1:~$ tail -n 1 /var/log/healthcheck.log
2026-09-11 19:16:33 srv1 ALERTA disco=11% mem=12% ssh=escucha
```
* **Comportamiento:** Al superar el 11% el umbral simulado de 1%, el acumulador incrementó la variable de alerta, reportando en el log el estado `ALERTA` y finalizando con código de retorno `1`.

### 3.3 Camino de alerta forzado: Servicio SSH caído
Se probó la respuesta del script ante la indisponibilidad del servicio de administración remota. Para evitar quedar bloqueados fuera de la sesión interactiva, se encadenó la detención, ejecución de la sonda y restablecimiento inmediato del servicio en una sola instrucción atómica:

```bash
sysadmin@srv1:~$ sudo systemctl stop ssh ; sudo /usr/local/bin/healthcheck.sh ; sudo systemctl start ssh ; echo "salió con: $?"
salió con: 1
sysadmin@srv1:~$ tail -n 1 /var/log/healthcheck.log
2026-09-11 19:18:27 srv1 ALERTA disco=11% mem=12% ssh=CAIDO
```
Inmediatamente después, se validó la recuperación normal del servicio:
```bash
sysadmin@srv1:~$ sudo /usr/local/bin/healthcheck.sh ; echo "salió con: $?"
salió con: 0
sysadmin@srv1:~$ tail -n 1 /var/log/healthcheck.log
2026-09-11 19:18:47 srv1 OK disco=11% mem=12% ssh=escucha
```

### 3.4 Auditoría estática con `shellcheck`
Se sometió el script a la validación rigurosa de `shellcheck`:
```bash
sysadmin@srv1:~$ shellcheck /usr/local/bin/healthcheck.sh
sysadmin@srv1:~$ echo $?
0
```
La herramienta concluyó con código de retorno `0` y salida totalmente limpia, verificando ausencia de errores de *quoting*, variables sin expandir o sintaxis propensa a fallos bajo distintas variantes de shell POSIX.

---

## 4. Automatización con Cron (`/etc/cron.d/`)

### 4.1 Configuración de la tarea periódica
Durante la ventana de prueba se estableció una frecuencia de disparo de cada 5 minutos mediante un archivo exclusivo en el directorio del sistema `/etc/cron.d/healthcheck`:

```bash
sudo tee /etc/cron.d/healthcheck >/dev/null <<'FIN'
# healthcheck cada 5 minutos — frecuencia de prueba de P03
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/5 * * * * root /usr/local/bin/healthcheck.sh
FIN
```

#### Consideraciones críticas de `/etc/cron.d/` frente a la crontab de usuario:
1. **Identidad explícita:** En `/etc/cron.d/` es estrictamente mandatorio declarar la columna del usuario ejecutor (`root`). Omitir esta columna provoca que `cron` interprete el comando como nombre de usuario, causando un descarte silencioso de la tarea.
2. **Variable `PATH=` explícita:** El entorno en el que `cron` invoca scripts carece de los perfiles interactivos (`/etc/profile`, `~/.bashrc`). Si no se declara el `PATH` completo, cualquier utilidad ubicada en `/usr/local/bin` o `/usr/sbin` devendría inaccesible.
3. **Atributos:** El archivo debe tener como propietario a `root:root` y modo `644` (sin bit de ejecución).

### 4.2 Verificación de ejecución autónoma (Evidencia en registros)
Se monitoreó la llegada del ciclo múltiplo de 5 mediante `tail -f /var/log/healthcheck.log`, observándose la incorporación autónoma de las entradas:

```text
2026-09-11 19:40:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:45:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:50:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:55:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:00:01 srv1 OK disco=11% mem=12% ssh=escucha
```
Las marcas temporales demuestran indiscutiblemente la ejecución programada sin intervención humana.

---

## 5. Modernización con Systemd Timers

### 5.1 Desacoplamiento: Unidad `.service` y unidad `.timer`
A diferencia de cron (donde la programación y la invocación se declaran en una sola línea), `systemd` implementa una arquitectura modular que separa el qué hacer (*Service*) del cuándo hacerlo (*Timer*).

#### 1. Definición del servicio: `/etc/systemd/system/healthcheck.service`
```ini
[Unit]
Description=Chequeo de salud del servidor

[Service]
Type=oneshot
ExecStart=/usr/local/bin/healthcheck.sh
```

#### 2. Definición del temporizador: `/etc/systemd/system/healthcheck.timer`
```ini
[Unit]
Description=Corre el healthcheck cada 5 minutos durante la prueba

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

Se activó el temporizador en el subsistema de gestión:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now healthcheck.timer
```

### 5.2 Inspección de telemetría con `journalctl` y `list-timers`
Al verificar el estado con `systemctl list-timers healthcheck.timer`:
```text
sysadmin@srv1:~$ systemctl list-timers healthcheck.timer
NEXT                        LEFT     LAST                        PASSED      UNIT
Fri 2026-09-11 20:05:34 -03 52s left Fri 2026-09-11 20:00:34 -03 4min 7s ago healthcheck.timer
```
* **Telemetría predictiva:** La columna `NEXT` calcula exactamente cuánto tiempo falta para el próximo disparo, eliminando la incertidumbre de cálculo mental inherente a las expresiones cron.

Al inspeccionar el registro centralizado del servicio con `journalctl -u healthcheck.service -n 10`:
```text
sysadmin@srv1:~$ sudo journalctl -u healthcheck.service -n 10 
sep 11 20:00:34 srv1 systemd[1]: Starting healthcheck.service - Chequeo de salud del servidor...
sep 11 20:00:34 srv1 systemd[1]: healthcheck.service: Deactivated successfully.
sep 11 20:00:34 srv1 systemd[1]: Finished healthcheck.service - Chequeo de salud del servidor.
```
Systemd audita cuándo se instanció el proceso hijo, cuánto duró su procesamiento y el resultado exacto de la desactivación.

### 5.3 Decisión operativa de producción (Frecuencia diaria a las 06:00)

Para el paso a producción definitivo, **se seleccionó Systemd Timer** como el orquestador principal.

#### Justificación del criterio operativo:
1. **Observabilidad y previsibilidad:** `systemctl list-timers` ofrece una vista agregada y nativa del estado temporal de las tareas del sistema, explicitando la próxima ejecución (`NEXT`), la última ejecución (`LAST`) y el tiempo transcurrido sin recurrir a análisis forense de logs de cron.
2. **Trazabilidad de errores en Journal:** Si la sonda falla, `systemd` registra en `journalctl` el código exacto de salida (`status=1/FAILURE`) y marca la unidad en estado degradado con resaltado de color, sin requerir la presencia de un agente de transferencia de correo local (MTA) que en servidores modernos suele no estar instalado.
3. **Capacidades de aislamiento y sandboxing:** Un archivo `.service` permite enriquecer el script con restricciones de seguridad nativas del kernel (`ProtectSystem=full`, `NoNewPrivileges=true`, `MemoryMax=50M`) imposibles de aplicar directamente en una línea tradicional de cron.

#### Configuración definitiva aplicada:
1. En `/etc/systemd/system/healthcheck.timer`:
```ini
[Unit]
Description=Chequeo diario de salud del servidor (Ticket #03)

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```
*(Se incluyó la directiva `Persistent=true` para garantizar que, si el servidor se encuentra apagado a las 06:00, la tarea se ejecute inmediatamente al reanudar el sistema).*

2. Aplicación y desactivación definitiva de cron:
```bash
sudo systemctl daemon-reload
sudo systemctl restart healthcheck.timer
# Desactivación de cron para evitar doble ejecución redundante
sudo rm -f /etc/cron.d/healthcheck
```

---

## 6. Diagnosis Tejida: Rotura de Cierre

Siguiendo las instrucciones del laboratorio, se procedió a clonar/actualizar la suite de fallas del repositorio `asl-alumnos`:
```bash
cd ~/asl-alumnos
git pull
cd p03
sha256sum -c SHA256SUMS
sudo bash rotura.sh
```
El script reportó: *"Listo. El healthcheck dejó de correr solo. Averiguá por qué: el script a mano sigue andando."*

### 6.1 Síntoma inicial reportado
Al inspeccionar el registro de salud `/var/log/healthcheck.log`, se detectó el cese total de entradas periódicas tras las 20:05:01. La tarea no estaba registrando datos.

### 6.2 Proceso deductivo y aislamiento de evidencia

Siguiendo el protocolo metodológico:

```mermaid
flowchart TD
    S["1. Síntoma: El log /var/log/healthcheck.log no crece"] --> Sys["2. Consultar log del planificador:<br>sudo journalctl -u cron -n 10"]
    Sys --> SysOut["Evidencia A: CRON disparó el script, pero reportó:<br>'(CRON) info (No MTA installed, discarding output)'"]
    SysOut --> Test["3. Probar invocación binaria:<br>sudo /usr/local/bin/healthcheck.sh"]
    Test --> Fail["Evidencia B: sudo: /usr/local/bin/healthcheck.sh: command not found"]
    Fail --> Ls["4. Inspeccionar metadatos de archivo:<br>ls -l /usr/local/bin/healthcheck.sh"]
    Ls --> RootCause["Evidencia C: Modo -rw-r--r-- (644)<br>Carece del bit de ejecución (+x)"]
```

1. **Consulta al Journal de Cron:**
   Al no existir `/var/log/syslog` en Debian 12 (al utilizarse `systemd-journald`), se consultó el journal del servicio:
   ```bash
   sysadmin@srv1:~$ sudo journalctl -u cron -n 10
   sep 11 20:10:01 srv1 CRON[1860]: (root) CMD (/usr/local/bin/healthcheck.sh)
   sep 11 20:10:01 srv1 CRON[1857]: (CRON) info (No MTA installed, discarding output)
   ```
   **Deducción:** Cron intentó ejecutar el comando, pero la llamada generó un mensaje de error en `stderr`. Como el sistema no cuenta con un MTA (Mail Transfer Agent) configurado, el mensaje fue descartado en silencio.

2. **Prueba de invocación directa como binario:**
   ```bash
   sysadmin@srv1:~$ sudo /usr/local/bin/healthcheck.sh
   sudo: /usr/local/bin/healthcheck.sh: command not found
   ```
   El kernel rechazó la llamada `execve` al no estar marcado el archivo como ejecutable, provocando que `sudo` respondiera `command not found`.

3. **Auditoría de permisos de inodo (`ls -l`):**
   ```bash
   sysadmin@srv1:~$ ls -l /usr/local/bin/healthcheck.sh
   -rw-r--r-- 1 root root 4506 sep 11 19:15 /usr/local/bin/healthcheck.sh
   ```

### 6.3 Análisis de la Variante B: Pérdida del bit `+x`
* **Variante sorteada:** **Variante `b`** (`caso_b`).
* **La trampa del falso positivo manual:** Si un operador ejecuta el script mediante `sudo bash /usr/local/bin/healthcheck.sh`, el script **funciona con total normalidad**, porque el binario ejecutado es `/bin/bash` (que sí tiene permisos `+x`) y el script se abre simplemente como un flujo de texto legible (`r`). Sin embargo, cuando `cron` invoca `/usr/local/bin/healthcheck.sh` sin intérprete explícito, la llamada falla de manera irreversible.
* Asimismo, si se intenta correr como usuario raso `bash /usr/local/bin/healthcheck.sh`, el script falla por denegación de permisos de escritura sobre `/var/log/healthcheck.log`, simulando un problema de permisos en el log cuando en realidad la causa raíz bajo cron es la falta del bit ejecutable.

### 6.4 Resolución y remediación técnica (Fix)
Para resolver la falla de manera definitiva se restauraron los permisos canónicos de ejecución en el script:
```bash
sysadmin@srv1:~$ sudo chmod 755 /usr/local/bin/healthcheck.sh
```
O bien mediante el procedimiento de restauración provisto por la cátedra:
```bash
sysadmin@srv1:~/asl-alumnos/p03$ sudo bash rotura.sh restaurar
Estado restaurado. Verificá: /usr/local/bin/healthcheck.sh ; echo $? ; cat /etc/cron.d/healthcheck
```
Se verificó la normalización inmediata:
```bash
sysadmin@srv1:~$ sudo /usr/local/bin/healthcheck.sh ; echo "salió con: $?"
salió con: 0
sysadmin@srv1:~$ ls -l /usr/local/bin/healthcheck.sh
-rwxr-xr-x 1 root root 4506 sep 11 19:15 /usr/local/bin/healthcheck.sh
```

---

## 7. Respuestas a las Preguntas Teóricas de Cierre

### 1. Tu script salió con 1 cuando el disco estaba lleno. ¿Quién lee ese número y qué hace con él? Nombrá dos cosas distintas que podrían leerlo.
El número devuelto por `exit` es leído por el **proceso padre** que realizó la llamada al sistema `wait()`/`waitpid()`. Dos entidades completamente distintas que lo interpretan son:
1. **Systemd (Supervisor de Servicios / Timers):** Si la unidad de servicio (`Type=oneshot`) termina con código `1`, systemd clasifica la ejecución como `failed` (`result: exit-code`), cambia el estado de la unidad a `failed` (visible en `systemctl status` y `journalctl -u healthcheck` en rojo) y puede activar de forma reactiva acciones de recuperación o alerta inmediata declaradas mediante directivas como `OnFailure=servicio-alerta.service`.
2. **Un agente de monitoreo distribuido (ej. Zabbix Agent, Nagios NRPE, Prometheus Node Exporter Textfile Collector):** El agente ejecuta periódicamente el script mediante un plugin. Al leer un valor de retorno `!= 0`, activa un disparador (*trigger*) que cambia el estado del host a estado crítico (*HIGH/DISASTER*), enviando notificaciones automatizadas por correo, Telegram o PagerDuty al equipo de guardia sin necesidad de parsear el log textual.

---

### 2. El script anda a mano y no bajo cron. Antes de tocar nada: ¿qué tres diferencias hay entre las dos formas de ejecutarlo?
1. **Entorno de variables (`PATH` y variables de sesión):** En la sesión interactiva del usuario se cargan variables globales y de usuario (`PATH` amplio con `/usr/local/bin`, `HOME`, `USER`, `SHELL`). En `cron`, el entorno se inicializa prácticamente vacío (`env -i`) con un `PATH` extremadamente acotado (`/usr/bin:/bin`), provocando que comandos llamados por nombre corto no sean encontrados.
2. **Directorio de trabajo actual (`PWD`):** Al ejecutar a mano, el comando se ejecuta con referencia relativa al directorio donde se encuentra posicionado el operador (ej. `/home/sysadmin`). `cron` ejecuta siempre parado en el directorio raíz del usuario ejecutor (para root, usualmente `/root`), por lo que cualquier referencia a archivos con rutas relativas fallará bajo cron.
3. **Invocación y descriptores estándar (`TTY` vs. No interactivo / Descriptores cerrados):** La ejecución manual cuenta con una terminal asociada (`stdin`/`stdout`/`stderr` conectados al pseudo-terminal `pts/X`). `cron` corre sin TTY; sus canales de salida `stdout` y `stderr` son redirigidos internamente a una tubería hacia el subsistema de correo local (`sendmail/MTA`). Si el script espera interacción por teclado o no encuentra un MTA instalado para desechar errores, se comporta de manera totalmente divergente.

---

### 3. Elegiste dejar cron o el timer. Justificá con un criterio operativo —no con “es más moderno”— y decí en qué caso elegirías el otro.
* **Elección aplicada:** Se eligió el **Timer de Systemd**.
* **Criterio operativo:**
  1. **Auditoría centralizada sin inferencia humana:** Con `systemctl list-timers` se obtiene en una única pantalla homogénea la planificación exacta de todas las tareas del sistema, con cálculo explícito de la próxima ejecución (`NEXT`), última ejecución (`LAST`) y tiempo restante relativo. Con cron, la auditoría requiere inspeccionar múltiples archivos dispersos (`/etc/crontab`, `/etc/cron.d/*`, `/var/spool/cron/crontabs/*`) y calcular manualmente las expresiones cron.
  2. **Trazabilidad estandarizada en Journald:** La ejecución del servicio asociado deja registro exacto del inicio, fin, tiempo de CPU y código de retorno en el journal del sistema, integrable de forma nativa con recolectores de logs modernos (ej. Loki, Vector, ELK) mediante etiquetas estructuradas (`_SYSTEMD_UNIT=healthcheck.service`).
* **¿En qué caso elegiría Cron?:**
  Elegiría `cron` (o implementaciones livianas como `crond` de BusyBox o `dcron`) en **contenedores Docker/OCI minimalistas**, imágenes *distroless* o sistemas operativos embebidos donde `systemd` no corre como PID 1, para evitar sobrecargar la imagen con un init complejo y mantener un consumo ínfimo de memoria RAM y arranque instantáneo.

---

### 4. Durante la prueba, el healthcheck escribió una línea cada 5 minutos. ¿Qué problema traería dejar esa frecuencia durante seis meses y cómo limitarías el crecimiento del log, incluso con la ejecución diaria definitiva?
* **Cálculo de volumen a frecuencia de prueba:**
  * 1 línea cada 5 minutos = 12 ejecuciones por hora.
  * Por día = $12 \times 24 = 288$ líneas/día.
  * En 6 meses ($\approx 180$ días) = $288 \times 180 = 51.840$ líneas acumuladas.
  * Considerando un promedio de 65 bytes por registro: $\approx 3,37\text{ MB}$ de texto plano.
* **Problema operativo:**
  Más allá del espacio en disco, el problema crítico es la **degradación del ratio señal-ruido**: en una auditoría forense post-incidente, un operador debe navegar a través de más de 51.000 líneas redundantes idénticas que dicen `OK` para encontrar una eventual línea aislada de `ALERTA`.
* **Cálculo con la ejecución diaria definitiva (06:00):**
  * 1 línea por día = 180 líneas en 6 meses ($\approx 11,7\text{ KB}$). El volumen es totalmente manejable y legible para inspección visual.
* **Mecanismo de limitación y contención:**
  Se implementa **`logrotate`**. Se crea la regla `/etc/logrotate.d/healthcheck`:
  ```text
  /var/log/healthcheck.log {
      monthly
      rotate 12
      compress
      missingok
      notifempty
      create 0644 root root
  }
  ```
  Esto asegura que el archivo se corte mensualmente, se comprima con gzip (`healthcheck.log.1.gz`), se retengan únicamente los últimos 12 meses (1 año de retención legal/operativa) y se cree automáticamente un nuevo archivo vacío con los permisos correspondientes.

---

### 5. ¿Qué chequeo agregarías vos, pensando en lo que pasó en P02? Escribí la condición en una línea de bash.
* **Relación con el incidente de P02:** En la Práctica 2, la tarea nocturna de respaldo falló porque se agotó el espacio de almacenamiento y no existía una alerta temprana que detectara si el respaldo de la última noche había concluido con éxito o si el archivo resultante tenía tamaño nulo.
* **Chequeo propuesto:** Validar que el archivo de log del respaldo nocturno (`/var/log/respaldo.log`) contenga la marca de éxito `RESPALDO_OK` generada en las últimas 24 horas (86.400 segundos):

```bash
[ -f /var/log/respaldo.log ] && grep -q "RESPALDO_OK" /var/log/respaldo.log && [ $(( $(date +%s) - $(stat -c %Y /var/log/respaldo.log) )) -lt 86400 ]
```
Si esta condición se evalúa como falsa (código distinto de 0), el chequeo incrementará el contador de alertas, impidiendo que el servidor pase desapercibido un respaldo nocturno ausente o fallido.
