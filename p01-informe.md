# Práctica de Laboratorio N° 1: Onboarding y Shell Survival Kit

> **Cátedra:** Administración de Servicios en Linux — UTN FRM  
> **Unidad Temática:** U1 — Shell y Scripting  
> **Entorno:** Debian 12 (Bookworm) sobre VirtualBox  
> **Topología:** `cli1` (`192.168.100.100`) ──[ Red Interna: `lan-empresa` ]── `srv1` (`192.168.100.10`)

---

## 📌 Índice de Contenidos
1. [Conectividad y Acceso Remoto por SSH](#1-conectividad-y-acceso-remoto-por-ssh)
2. [Reconocimiento del Sistema (Shell Survival Kit)](#2-reconocimiento-del-sistema-shell-survival-kit)
   - [Pregunta 1: Sistema Operativo y Datos del Host (`hostnamectl`)](#pregunta-1-sistema-operativo-y-datos-del-host-hostnamectl)
   - [Pregunta 2: Direcciones e Interfaces de Red (`ip -h address`)](#pregunta-2-direcciones-e-interfaces-de-red-ip--h-address)
   - [Pregunta 3: Espacio y Uso de Disco (`df -h`)](#pregunta-3-espacio-y-uso-de-disco-df--h)
   - [Pregunta 4: Memoria RAM y Swap (`free -h`)](#pregunta-4-memoria-ram-y-swap-free--h)
   - [Pregunta 5: Servicios Activos del Sistema (`systemctl`)](#pregunta-5-servicios-activos-del-sistema-systemctl)
   - [Pregunta 6: Historial de Accesos al Sistema (`last`)](#pregunta-6-historial-de-accesos-al-sistema-last)
3. [Preguntas de Navegación e Inspección](#3-preguntas-de-navegación-e-inspección)
   - [Pregunta 7: Verificación de `sshd_config` y Modificación Reciente en `/etc`](#pregunta-7-verificación-de-sshd_config-y-modificación-reciente-en-etc)
   - [Pregunta 8: Análisis de Eventos del Demonio SSH (`journalctl`)](#pregunta-8-análisis-de-eventos-del-demonio-ssh-journalctl)
4. [Respaldo de Configuración de Cierre (`/etc`)](#4-respaldo-de-configuración-de-cierre-etc)
5. [Escalera de Diagnóstico SSH (Troubleshooting)](#5-escalera-de-diagnóstico-ssh-troubleshooting)
6. [Respuestas a las Preguntas Teóricas de Cierre](#6-respuestas-a-las-preguntas-teóricas-de-cierre)

---

## 1. Conectividad y Acceso Remoto por SSH

En un entorno real de servidores, los equipos se alojan en centros de cómputos o en la nube sin periféricos físicos (modo *headless*). La administración se realiza **exclusivamente por terminal remota a través de SSH**.

### 1.1 Conexión desde el Host físico hacia la estación de trabajo (`cli1`)
Para acceder a la máquina virtual `cli1` desde la PC anfitriona, se utiliza un reenvío de puertos (*Port Forwarding*) configurado en el Adaptador 1 (NAT) de VirtualBox:
* **Puerto local del Host:** `2223` ➔ **Puerto destino en la VM:** `22` (SSH)

```bash
➜  adm_servicios  ssh -p 2223 sysadmin@127.0.0.1
```

* **Desglose de opciones:**
  * `ssh`: Cliente OpenSSH (*Secure Shell*).
  * `-p 2223`: Especifica el puerto TCP al cual conectarse en la máquina destino (por defecto SSH usa el puerto 22).
  * `sysadmin@127.0.0.1`: Inicia sesión con el usuario `sysadmin` conectándose a la interfaz de loopback local de la máquina física.

```text
sysadmin@127.0.0.1's password: 
Linux cli1 6.1.0-52-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.180-1 (2026-08-03) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Aug 26 19:59:46 2026 from 10.0.2.2
sysadmin@cli1:~$ 
```

---

### 1.2 Conexión desde `cli1` hacia el Servidor (`srv1`)
Una vez situados en `cli1`, se establece una conexión SSH interna hacia la IP estática de `srv1` a través del Adaptador 2 conectado a la Red Interna `lan-empresa` (`192.168.100.0/24`).

```bash
sysadmin@cli1:~$ ssh sysadmin@192.168.100.10
```

* **Desglose de opciones:**
  * `sysadmin`: Usuario de administración en el servidor destino.
  * `192.168.100.10`: Dirección IPv4 fija asignada al servidor `srv1`.

```text
sysadmin@192.168.100.10's password: 
Linux srv1 6.1.0-52-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.180-1 (2026-08-03) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Aug 26 19:52:39 2026 from 192.168.100.100
sysadmin@srv1:~$ 
```

> [!TIP]
> **Comprobación de Sesión Remota Real (Criterio de Aceptación):**  
> Para certificar que no se está operando sobre la consola gráfica de VirtualBox sino dentro de una sesión remota SSH activa, se evalúa la variable de entorno `$SSH_CONNECTION`:
> ```bash
> sysadmin@srv1:~$ test -n "$SSH_CONNECTION" && hostname
> srv1
> ```
> El comando `test -n` devuelve verdadero solo si la variable contiene una cadena no vacía (los datos de IP/puerto de la conexión SSH), imprimiendo inmediatamente el `hostname` del servidor.

---

## 2. Reconocimiento del Sistema (Shell Survival Kit)

El objetivo de esta sección es relevar la información inicial de hardware, red, almacenamiento y servicios del servidor recién comisionado.

---

### Pregunta 1: Sistema Operativo y Datos del Host (`hostnamectl`)
* **Consigna:** *¿Qué máquina es esta y qué sistema operativo corre?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ hostnamectl
  ```

* **¿Qué hace el comando?:**  
  `hostnamectl` consulta al servicio `systemd-hostnamed` y al kernel para obtener la identidad de red del equipo, los datos de virtualización y la versión exacta de la distribución.

* **Salida obtenida:**
  ```text
   Static hostname: srv1
         Icon name: computer-vm
           Chassis: vm 🖴
        Machine ID: 26fed71f47834da285fc2d5b176ff80f
           Boot ID: c476006bd9204fb8a247be49238b0d73
    Virtualization: oracle
  Operating System: Debian GNU/Linux 12 (bookworm)  
            Kernel: Linux 6.1.0-52-amd64
      Architecture: x86-64
   Hardware Vendor: innotek GmbH
    Hardware Model: VirtualBox
  Firmware Version: VirtualBox
  ```

* **Explicación de los campos clave:**
  | Campo | Valor | Significado |
  | :--- | :--- | :--- |
  | `Static hostname` | `srv1` | Nombre estático del nodo definido en `/etc/hostname`. |
  | `Chassis` / `Virtualization` | `vm` / `oracle` | Indica que corre virtualizado sobre hipervisor Oracle VirtualBox. |
  | `Operating System` | `Debian GNU/Linux 12 (bookworm)` | Distribución Linux instalada y nombre código de versión. |
  | `Kernel` | `Linux 6.1.0-52-amd64` | Versión del núcleo Linux en ejecución con soporte para 64 bits. |
  | `Architecture` | `x86-64` | Arquitectura de CPU de 64 bits (AMD64 / Intel 64). |

---

### Pregunta 2: Direcciones e Interfaces de Red (`ip -h address`)
* **Consigna:** *¿Qué direcciones de red tiene?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ ip -h address
  ```

* **¿Qué hace el comando?:**  
  Muestra todas las interfaces de red de Capa 2 y Capa 3 del equipo mediante el subsistema `netlink`.
  * `ip`: Utilidad moderna de manipulación y enrutamiento de red (reemplazo de `ifconfig`).
  * `-h` (*human-readable*): Formatea duraciones de concesiones y valores numéricos en unidades comprensibles.
  * `address` (abreviado `a`): Gestiona direcciones IP asociadas a las interfaces.

* **Salida obtenida:**
  ```text
  1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
      link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
      inet 127.0.0.1/8 scope host lo
         valid_lft forever preferred_lft forever
      inet6 ::1/128 scope host noprefixroute 
         valid_lft forever preferred_lft forever
  2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
      link/ether 08:00:27:56:5b:5c brd ff:ff:ff:ff:ff:ff
      inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
         valid_lft 81858sec preferred_lft 81858sec
      inet6 fd17:625c:f037:2:a00:27ff:fe56:5b5c/64 scope global dynamic mngtmpaddr 
         valid_lft 86098sec preferred_lft 14098sec
      inet6 fe80::a00:27ff:fe56:5b5c/64 scope link 
         valid_lft forever preferred_lft forever
  3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
      link/ether 08:00:27:c3:33:9e brd ff:ff:ff:ff:ff:ff
      inet 192.168.100.10/24 brd 192.168.100.255 scope global enp0s8
         valid_lft forever preferred_lft forever
      inet6 fe80::a00:27ff:fec3:339e/64 scope link 
         valid_lft forever preferred_lft forever
  ```

* **Desglose de interfaces:**
  1. **`lo` (Loopback):** Interfaz virtual interna con IPv4 `127.0.0.1/8` e IPv6 `::1/128`. Usada para comunicación entre procesos del propio host.
  2. **`enp0s3` (Adaptador 1 en modo NAT):** Recibe por DHCP la dirección IPv4 `10.0.2.15/24`. Proporciona salida a internet a través del hipervisor para actualizar paquetes con `apt`.
  3. **`enp0s8` (Adaptador 2 en modo Red Interna):** Posee la dirección IPv4 estática **`192.168.100.10/24`**. Conecta a la red de producción `lan-empresa` para brindar servicios a los clientes como `cli1`.

---

### Pregunta 3: Espacio y Uso de Disco (`df -h`)
* **Consigna:** *¿Cuánto disco hay y cuánto queda libre?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ df -h
  ```

* **¿Qué hace el comando?:**  
  `df` (*disk free*) reporta la cantidad de espacio disponible y utilizado en todos los sistemas de archivos montados en el árbol de Linux.
  * `-h` (*human-readable*): Imprime tamaños con sufijos legibles (`G` para Gigabytes, `M` para Megabytes) usando múltiplos de 1024.

* **Salida obtenida:**
  ```text
  S.ficheros     Tamaño Usados  Disp Uso% Montado en
  udev             965M      0  965M   0% /dev
  tmpfs            197M   572K  197M   1% /run
  /dev/sda1         19G   1,8G   16G  11% /
  tmpfs            984M      0  984M   0% /dev/shm
  tmpfs            5,0M      0  5,0M   0% /run/lock
  tmpfs            197M      0  197M   0% /run/user/1000
  ```

* **Análisis de la información:**
  * La partición de almacenamiento principal en disco es **/dev/sda1**, montada en la raíz del sistema (`/`).
  * **Tamaño total:** **19 GB**.
  * **Espacio ocupado:** **1.8 GB** (11% de utilización).
  * **Espacio libre disponible:** **16 GB** (el kernel reserva un 5% de seguridad para el usuario `root`).
  * Las entradas `udev` y `tmpfs` corresponden a sistemas de archivos temporales residentes en memoria RAM.

---

### Pregunta 4: Memoria RAM y Swap (`free -h`)
* **Consigna:** *¿Cuánta memoria?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ free -h
  ```

* **¿Qué hace el comando?:**  
  Lee la información de `/proc/meminfo` para presentar el uso actual de la memoria física y del espacio de paginación o intercambio (*Swap*).
  * `-h` (*human-readable*): Convierte automáticamente los valores a mebibytes (MiB) o gibibytes (GiB).

* **Salida obtenida:**
  ```text
                 total       usado       libre  compartido   búf/caché   disponible
  Mem:           1,9Gi       220Mi       1,7Gi       572Ki        93Mi       1,7Gi
  Inter:         974Mi          0B       974Mi
  ```

* **Desglose de métricas:**
  * **`total` (1.9 GiB):** Cantidad total de memoria física utilizable por el sistema operativo.
  * **`usado` (220 MiB):** Memoria consumida por procesos en ejecución y el kernel.
  * **`libre` (1.7 GiB):** Memoria física no asignada a ninguna tarea.
  * **`compartido` (572 KiB):** Memoria compartida utilizada primordialmente por `tmpfs`.
  * **`búf/caché` (93 MiB):** Caché de disco en RAM y buffers I/O. Linux la reclama automáticamente cuando una aplicación demanda memoria.
  * **`disponible` (1.7 GiB):** Estimación realista de la memoria que se puede entregar a nuevas aplicaciones sin requerir paginado a Swap.
  * **`Inter` (Swap - 974 MiB):** Espacio de intercambio en disco disponible; se encuentra con **0 B** de uso, lo cual indica que el sistema opera desahogado.

---

### Pregunta 5: Servicios Activos del Sistema (`systemctl`)
* **Consigna:** *¿Qué servicios están corriendo?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ systemctl --type=service --state=running
  ```

* **¿Qué hace el comando y sus flags?:**  
  `systemctl` es la herramienta de administración de `systemd`.
  * `--type=service`: Filtra para mostrar únicamente unidades de tipo **servicio** (excluyendo puntos de montaje `.mount`, dispositivos `.device`, sockets `.socket`, etc.).
  * `--state=running`: Filtra para mostrar únicamente los servicios que se encuentran activos y en ejecución continua en este instante.

* **Salida obtenida:**
  ```text
    UNIT                      LOAD   ACTIVE SUB     DESCRIPTION                                   
    cron.service              loaded active running Regular background program processing daemon
    dbus.service              loaded active running D-Bus System Message Bus
    getty@tty1.service        loaded active running Getty on tty1
    ssh.service               loaded active running OpenBSD Secure Shell server
    systemd-journald.service  loaded active running Journal Service
    systemd-logind.service    loaded active running User Login Management
    systemd-timesyncd.service loaded active running Network Time Synchronization
    systemd-udevd.service     loaded active running Rule-based Manager for Device Events and Files
    user@1000.service         loaded active running User Manager for UID 1000
    wpa_supplicant.service    loaded active running WPA supplicant
  ```

* **Explicación de los servicios detectados:**
  1. **`ssh.service`:** Servidor OpenSSH. Demonio central de administración remota; escucha peticiones en el puerto 22.
  2. **`cron.service`:** Demonio de ejecución periódica de scripts y tareas programadas en segundo plano.
  3. **`dbus.service`:** Bus de mensajería para comunicación entre procesos del sistema operativo.
  4. **`systemd-journald.service`:** Recolecta e indexa mensajes de log del kernel y servicios del sistema.
  5. **`systemd-logind.service`:** Gestiona sesiones de inicio de sesión de usuarios y asientos de terminal.
  6. **`systemd-timesyncd.service`:** Cliente ligero de sincronización de reloj por red (protocolo SNTP).
  7. **`systemd-udevd.service`:** Gestor de eventos dinámicos del kernel para dispositivos de hardware.
  8. **`getty@tty1.service`:** Provee el prompt de login en la terminal virtual física 1 de VirtualBox.
  9. **`user@1000.service`:** Administrador de servicios por usuario para el UID 1000 (`sysadmin`).

---

### Pregunta 6: Historial de Accesos al Sistema (`last`)
* **Consigna:** *¿Quién entró últimamente?*
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ last
  ```

* **¿Qué hace el comando?:**  
  Examina el registro histórico binario `/var/log/wtmp` y lista los últimos accesos, cierres de sesión y reinicios del equipo en orden cronológico inverso.

* **Salida obtenida:**
  ```text
  sysadmin pts/0        192.168.100.100  Sat Sep  5 16:25   still logged in
  reboot   system boot  6.1.0-52-amd64   Sat Sep  5 16:11   still running
  sysadmin pts/0        192.168.100.100  Thu Sep  3 21:29 - 21:42  (00:13)
  sysadmin pts/0        10.0.2.2         Thu Sep  3 21:25 - 21:27  (00:02)
  reboot   system boot  6.1.0-52-amd64   Thu Sep  3 21:25 - 21:42  (00:16)
  sysadmin pts/1        192.168.100.100  Thu Aug 27 19:19 - 21:47  (02:27)
  sysadmin pts/1        192.168.100.100  Wed Aug 26 20:08 - 20:20  (00:11)
  sysadmin pts/0        192.168.100.100  Wed Aug 26 19:52 - crash (8+01:32)
  sysadmin pts/0        192.168.100.100  Wed Aug 26 19:28 - 19:51  (00:23)
  sysadmin tty1                          Wed Aug 26 19:26 - crash (8+01:59)
  reboot   system boot  6.1.0-52-amd64   Wed Aug 26 19:26 - 21:42 (8+02:16)
  sysadmin pts/0        192.168.100.100  Sat Aug 22 21:52 - 21:53  (00:00)
  sysadmin pts/0        10.0.2.2         Sat Aug 22 21:43 - 21:50  (00:06)
  sysadmin tty1                          Sat Aug 22 21:43 - down   (00:10)
  reboot   system boot  6.1.0-52-amd64   Sat Aug 22 21:43 - 21:53  (00:10)
  sysadmin tty1                          Sat Aug 22 21:22 - down   (00:09)
  reboot   system boot  6.1.0-52-amd64   Sat Aug 22 21:22 - 21:31  (00:09)

  wtmp empieza Sat Aug 22 21:22:10 2026
  ```

* **Interpretación de los estados y terminales:**
  * `sysadmin pts/0 ... 192.168.100.100 ... still logged in`: Sesión activa actual iniciada por SSH desde `cli1`.
  * `pts/N` (*Pseudo Terminal Slave*): Terminal virtual creada para conexiones de red (SSH).
  * `tty1`: Consola de terminal física de la máquina virtual.
  * `reboot system boot`: Registro de inicio del sistema tras un reinicio.
  * `still logged in` / `still running`: La sesión o el sistema continúa activo en este momento.
  * `crash`: La sesión finalizó abruptamente sin un cierre ordenado (por ejemplo, al apagar o reiniciar la VM directamente).
  * `down`: El sistema se detuvo de forma ordenada mediante comando de apagado.

---

## 3. Preguntas de Navegación e Inspección

---

### Pregunta 7: Verificación de `sshd_config` y Modificación Reciente en `/etc`
* **Consigna:** *¿Existe `/etc/ssh/sshd_config`? Y de las entradas que están directamente dentro de `/etc` (sin entrar en subdirectorios), ¿cuál se modificó más recientemente?*

#### 1. Verificación del archivo `sshd_config`
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ ls -l /etc/ssh/sshd_config
  ```
* **Salida:**
  ```text
  -rw-r--r-- 1 root root 3223 may  5 07:26 /etc/ssh/sshd_config
  ```
* **Respuesta:** **Sí, existe.** Es un archivo regular perteneciente al usuario `root` y grupo `root`, con permisos `644` (`-rw-r--r--`) y un tamaño de 3223 bytes.

#### 2. Determinación de la entrada más recientemente modificada en `/etc`
* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ ls -lt /etc | head -n 5
  ```

* **¿Qué hace el comando y sus flags?:**
  * `ls`: Lista el contenido de un directorio. Al no usar `-R`, **no desciende recursivamente en subdirectorios**, cumpliendo con la consigna.
  * `-l`: Formato largo de listado (permisos, propietario, tamaño, fecha y hora).
  * `-t`: Ordena los elementos por fecha de última modificación de contenido (**mtime**), colocando el más reciente arriba.
  * `| head -n 5`: Filtra la salida para mostrar únicamente las primeras 5 líneas (el encabezado `total` y las 4 entradas más recientes).

* **Salida obtenida:**
  ```text
  total 724
  -rw-r--r-- 1 root root      20 sep  5 16:11 resolv.conf
  -rw-r--r-- 1 root root     184 ago 22 21:47 hosts
  -rw-r--r-- 1 root root       5 ago 22 21:43 hostname
  -rw-r--r-- 1 root root    3530 ago 22 21:24 mailcap
  ```

* **Respuesta:**  
  La entrada directamente dentro de `/etc` modificada más recientemente es **`resolv.conf`** (con fecha de modificación `sep 5 16:11`).  
  *Explicación técnica:* Cada vez que la interfaz de red NAT levanta y obtiene concesión por DHCP, el cliente de red actualiza automáticamente `/etc/resolv.conf` con los servidores de nombres (DNS) provistos por el hipervisor.

---

### Pregunta 8: Análisis de Eventos del Demonio SSH (`journalctl`)
* **Consigna:** *¿Qué registró el sistema sobre los últimos accesos por SSH? Mostrá los últimos diez eventos del servicio y explicá qué dice cada tipo de línea.*

* **Comando ejecutado:**
  ```bash
  sysadmin@srv1:~$ sudo journalctl -u ssh -n 10
  ```

* **¿Qué hace el comando y sus flags?:**
  * `sudo`: Eleva privilegios para leer el journal del sistema sin restricciones de permisos.
  * `journalctl`: Herramienta para consultar los registros estructurados de `systemd-journald`.
  * `-u ssh`: Filtra los eventos generados exclusivamente por la unidad `ssh.service`.
  * `-n 10`: Muestra únicamente las últimas 10 líneas registradas en el log.

* **Salida obtenida:**
  ```text
  sep 05 16:11:33 srv1 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
  sep 05 16:11:34 srv1 sshd[573]: Server listening on 0.0.0.0 port 22.
  sep 05 16:11:34 srv1 sshd[573]: Server listening on :: port 22.
  sep 05 16:11:34 srv1 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
  sep 05 16:25:14 srv1 sshd[601]: Accepted password for sysadmin from 192.168.100.100 port 58258 ssh2
  sep 05 16:25:14 srv1 sshd[601]: pam_unix(sshd:session): session opened for user sysadmin(uid=1000) by (uid=0)
  sep 05 16:25:14 srv1 sshd[601]: pam_env(sshd:session): deprecated reading of user environment enabled
  sep 05 16:29:32 srv1 sshd[820]: Accepted password for sysadmin from 192.168.100.100 port 57422 ssh2
  sep 05 16:29:32 srv1 sshd[820]: pam_unix(sshd:session): session opened for user sysadmin(uid=1000) by (uid=0)
  sep 05 16:29:32 srv1 sshd[820]: pam_env(sshd:session): deprecated reading of user environment enabled
  ```

* **Explicación detallada por tipo de mensaje:**

  1. **Arranque del servicio por systemd:**
     * `systemd[1]: Starting ssh.service ...` / `Started ssh.service ...`  
       El gestor de inicio `systemd` (proceso raíz PID 1) inicializó y cargó exitosamente el demonio del servidor OpenSSH durante el arranque del sistema operativo.
  
  2. **Apertura de sockets de escucha:**
     * `sshd[573]: Server listening on 0.0.0.0 port 22.`  
     * `sshd[573]: Server listening on :: port 22.`  
       El proceso maestro `sshd` abrió sockets TCP en el puerto 22 a la escucha de conexiones entrantes en todas las interfaces de red IPv4 (`0.0.0.0`) e IPv6 (`::`).

  3. **Autenticación exitosa:**
     * `sshd[601]: Accepted password for sysadmin from 192.168.100.100 port 58258 ssh2`  
       El servidor validó la contraseña provista para el usuario `sysadmin`, proveniente de la estación cliente `cli1` (`192.168.100.100`) a través de un puerto efímero de origen (`58258`) utilizando el protocolo seguro SSH versión 2.

  4. **Apertura de sesión del subsistema PAM:**
     * `pam_unix(sshd:session): session opened for user sysadmin(uid=1000) by (uid=0)`  
       El módulo de autenticación conectable PAM (*Pluggable Authentication Modules*) inicializó la sesión de usuario en el sistema operativo para el usuario `sysadmin` (`UID 1000`), ejecutado con privilegios de root (`UID 0`).

  5. **Carga de entorno de usuario:**
     * `pam_env(sshd:session): deprecated reading of user environment enabled`  
       Mensaje informativo de PAM señalando que está habilitada la lectura de variables de entorno de usuario desde archivos de configuración estándar.

---

## 4. Respaldo de Configuración de Cierre (`/etc`)

De acuerdo con las convenciones de la cátedra (§5), cada práctica que modifique configuraciones del sistema finaliza con la creación de un respaldo empaquetado y comprimido de `/etc`.

### 4.1 Creación del Respaldo
```bash
# 1. Crear el directorio de respaldos en el home
sysadmin@srv1:~$ mkdir -p ~/respaldos

# 2. Generar el archivo tar comprimido con gzip
sysadmin@srv1:~$ tar -czf ~/respaldos/etc-p01.tar.gz -C / etc
```

* **Explicación de las opciones de `tar`:**
  * `-c` (*create*): Crea un nuevo archivo tarball.
  * `-z` (*gzip*): Comprime el archivo resultante usando el algoritmo gzip.
  * `-f` (*file*): Especifica la ruta del archivo destino (`~/respaldos/etc-p01.tar.gz`).
  * `-C / etc`: Cambia al directorio raíz `/` antes de empaquetar `etc`. **Esto asegura que las rutas internas comiencen como `etc/archivo` y no como `./archivo` o `/etc/archivo`**, cumpliendo estrictamente con el criterio de evaluación de la cátedra.

---

### 4.2 Criterio de Verificación de la Cátedra
Para verificar que el respaldo es íntegro, que no contiene rutas relativas incorrectas y que pertenece fehacientemente a este servidor:

```bash
# Comprobación de rutas internas:
sysadmin@srv1:~$ tar -tzf ~/respaldos/etc-p01.tar.gz | head -n 5
etc/
etc/hosts
etc/hostname
etc/issue
etc/fstab

# Comprobación de identidad de máquina:
sysadmin@srv1:~$ tar -xzOf /home/sysadmin/respaldos/etc-p01.tar.gz etc/hostname
srv1
sysadmin@srv1:~$ hostname
srv1
```

* **Desglose de opciones:**
  * `-t` (*list*): Lista el contenido del archivo comprimido sin extraerlo en disco.
  * `-x` (*extract*): Extrae archivos del archivo comprimido.
  * `-O` (*to stdout*): Extrae el archivo solicitado (`etc/hostname`) directamente a la salida estándar en terminal sin escribirlo en el disco.
  * Al coincidir ambas salidas (`srv1`), queda comprobada la autenticidad del backup.

---

## 5. Escalera de Diagnóstico SSH (Troubleshooting)

Ante cualquier falla de conectividad o acceso remoto, no se prueba al azar: se desciende metódicamente escalón por escalón.

```mermaid
flowchart TD
    E1["1. ¿Hay red entre las puntas?<br><code>ping 192.168.100.10</code>"] -->|OK| E2["2. ¿Alguien escucha en el puerto?<br><code>ss -tlnp | grep :22</code>"]
    E2 -->|OK| E3["3. ¿El servicio está vivo?<br><code>systemctl status ssh</code>"]
    E3 -->|OK| E4["4. ¿Qué dice el log del servicio?<br><code>sudo journalctl -u ssh -n 20</code>"]
    E4 -->|OK| E5["5. ¿La configuración dice lo que creo?<br><code>sudo sshd -T | grep -Ei 'allowusers|port' && sudo sshd -t</code>"]
    E5 -->|OK| E6["6. ¿Hay un filtro en el medio?<br><code>sudo nft list ruleset</code>"]
```

| Escalón | Pregunta de Diagnóstico | Comando | Dónde se ejecuta |
| :---: | :--- | :--- | :---: |
| **1** | ¿Hay conectividad de red entre las puntas? | `ping 192.168.100.10` | En `cli1` |
| **2** | ¿Alguien está escuchando en el puerto 22? | `ss -tlnp \| grep :22` | En `srv1` |
| **3** | ¿El servicio de SSH está activo y corriendo? | `systemctl status ssh` | En `srv1` |
| **4** | ¿Qué errores reporta el log del servicio? | `sudo journalctl -u ssh -n 20` | En `srv1` |
| **5** | ¿La configuración del servidor es sintácticamente válida? | `sudo sshd -T` y `sudo sshd -t` | En `srv1` |
| **6** | ¿Hay reglas de firewall o filtrado bloqueando el tráfico? | `sudo nft list ruleset` | En `srv1` |

---

## 6. Respuestas a las Preguntas Teóricas de Cierre

### 1. ¿Por qué el curso prohíbe trabajar en la consola gráfica de VirtualBox si “es lo mismo”? ¿Qué situación real simula esa regla?
En el mundo profesional, los servidores de infraestructura se encuentran en centros de datos remotos o en proveedores en la nube (AWS, Google Cloud, Azure, racks físicos en otra sede). **No cuentan con pantallas, teclados ni interfaces gráficas locales conectadas**. 

La única vía de administración es la conexión remota por terminal mediante SSH. Trabajar a través de SSH entrena al administrador en los flujos reales de trabajo: operar sin asistencia gráfica, copiar archivos vía terminal, diagnosticar caídas de red y automatizar tareas por scripts. La consola de VirtualBox representa el "acceso físico de consola de emergencia", reservado únicamente para cuando la red remota o SSH colapsan.

---

### 2. De los servicios que encontraste corriendo, elegí dos: ¿qué hacen y qué pasaría si los detenés?
* **`ssh.service` (OpenSSH Daemon):**  
  * **Qué hace:** Escucha conexiones entrantes en el puerto TCP 22, negocia llaves criptográficas, autentica a los usuarios y provee shells remotas seguras.  
  * **Qué pasaría si se detiene (`systemctl stop ssh`):** Las sesiones que ya estén abiertas permanecerán activas hasta que se cierren, pero **se rechazará cualquier nuevo intento de conexión remota**. Si el administrador cierra su terminal, el servidor quedará inaccesible remotamente hasta que alguien interactúe con la consola física.

* **`cron.service` (Cron Daemon):**  
  * **Qué hace:** Es el programador de tareas en segundo plano del sistema operativo. Lee periódicamente `/etc/crontab`, `/etc/cron.*` y las tablas de usuario para ejecutar scripts en horarios prefijados.  
  * **Qué pasaría si se detiene (`systemctl stop cron`):** El sistema operativo continuará respondiendo a comandos interactivos normalmente, pero **dejarán de ejecutarse todas las tareas automatizadas**: respaldos programados nocturnos, rotación de archivos de registro (*logrotate*), sincronizaciones automáticas y limpieza de archivos temporales.

---

### 3. En la falla inyectada: ¿en qué escalón de la escalera apareció la evidencia decisiva?
*(Estructura de referencia para completar con la rotura aplicada en clase)*

* **Síntoma:** `ssh: connect to host 192.168.100.10 port 22: Connection refused` al intentar conectar desde `cli1`.
* **Escalón decisivo:** **Escalón 2 / Escalón 3** de la escalera de diagnóstico.
* **Comando y Salida:**
  ```bash
  sysadmin@srv1:~$ systemctl status ssh
  ○ ssh.service - OpenBSD Secure Shell server
       Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
       Active: inactive (dead)
  ```
* **Causa:** El servicio SSH había sido detenido intencionalmente por la cátedra.
* **Arreglo:** Se reinició el servicio y se verificó su reactivación:
  ```bash
  sysadmin@srv1:~$ sudo systemctl start ssh
  sysadmin@srv1:~$ sudo systemctl status ssh
  ```

---

### 4. ¿Qué dato del informe inicial le importa más al gerente y cuál al próximo sysadmin que herede el servidor? ¿Por qué no son el mismo?
* **Al Gerente de la PyME:**  
  Le interesan primordialmente las métricas de **recursos y capacidad del hardware**: cuánto disco se adquirió y cuánto queda libre (`df -h`), y cuánta memoria RAM tiene disponible el equipo (`free -h`). Al gerente le preocupa si la inversión en hardware alcanza para abastecer a los 30 empleados de la empresa o si se requerirán nuevas compras y ampliaciones de infraestructura a corto plazo.

* **Al próximo Sysadmin:**  
  Le interesa la **configuración de red, servicios e integridad del sistema**: las direcciones IP y esquema de adaptadores (`ip -h address`), qué demonios se encuentran en ejecución (`systemctl`), versiones exactas de Kernel y SO (`hostnamectl`), y la política de autenticación en `/etc/ssh/sshd_config`. El sysadmin necesita saber cómo interactuar con el servidor, qué servicios críticos dependen de él, cómo mantenerlo seguro y dónde inspeccionar logs ante un incidente.
