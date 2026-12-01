# Práctica de Laboratorio N° 4: Procesos y Performance — "El servidor está lento"

> **Cátedra:** Administración de Servicios en Linux — UTN FRM  
> **Docente:** Ing. Pablo Lucero  
> **Unidad Temática:** U1/U2 — Shell y Scripting / Administración  
> **Entorno:** Debian 12 (Bookworm) sobre VirtualBox — Ecosistema propio  
> **Topología:** `cli1` (`192.168.100.100`) ──[ SSH ]──> `srv1` (`192.168.100.10`)  
> **Caso:** Ticket #04 — Permisos Acotados y Diagnóstico Cuantitativo de Saturación  

---

## 📌 Índice de Contenidos
1. [Contexto Operativo y Requisitos (Ticket #04)](#1-contexto-operativo-y-requisitos-ticket-04)
2. [Línea de Base: La Foto del Antes (Sistema Sano)](#2-línea-de-base-la-foto-del-antes-sistema-sano)
   - [2.1 Muestreo de CPU y Load Average (`uptime`, `nproc`)](#21-muestreo-de-cpu-y-load-average-uptime-nproc)
   - [2.2 Análisis de Memoria y Paginación (`free -h`)](#22-análisis-de-memoria-y-paginación-free--h)
   - [2.3 Telemetría de Kernel y E/S (`vmstat 1 5`)](#23-telemetría-de-kernel-y-es-vmstat-1-5)
   - [2.4 Registro Histórico del Healthcheck de P03](#24-registro-histórico-del-healthcheck-de-p03)
   - [2.5 Análisis Teórico: Dinámica del Load Average (¿Mejora o empeora?)](#25-análisis-teórico-dinámica-del-load-average-mejora-o-empeora)
3. [Administración de Usuarios y Privilegios Acotados: El Pasante](#3-administración-de-usuarios-y-privilegios-acotados-el-pasante)
   - [3.1 Creación de Usuario, Grupo Colaborativo y Directorio con SetGID](#31-creación-de-usuario-grupo-colaborativo-y-directorio-con-setgid)
   - [3.2 Regla de Sudoers Acotada y Validación Estricta con `visudo -c`](#32-regla-de-sudoers-acotada-y-validación-estricta-con-visudo--c)
   - [3.3 Verificación Funcional y Demostración de Permisos Denegados](#33-verificación-funcional-y-demostración-de-permisos-denegados)
4. [Inyección y Aislamiento del Escenario de Lentitud (Jueves)](#4-inyección-y-aislamiento-del-escenario-de-lentitud-jueves)
   - [4.1 Aplicación del Escenario Aleatorio](#41-aplicación-del-escenario-aleatorio)
   - [4.2 Metodología de Aislamiento de los Cuatro Recursos](#42-metodología-de-aislamiento-de-los-cuatro-recursos)
5. [Identificación del Proceso Responsable e Intervención](#5-identificación-del-proceso-responsable-e-intervención)
   - [5.1 Evidencia del Proceso Culpable (PID, Etime, Métricas)](#51-evidencia-del-proceso-culpable-pid-etime-métricas)
   - [5.2 Intervención Quirúrgica (`renice` / `kill`) y Foto Posterior](#52-intervención-quirúrgica-renice--kill-y-foto-posterior)
6. [Respuestas a las Preguntas Teóricas de Cierre](#6-respuestas-a-las-preguntas-teóricas-de-cierre)

---

## 1. Contexto Operativo y Requisitos (Ticket #04)

> **Ticket #04:**  
> *"Dos cosas. Primero: entra un pasante el lunes, necesita poder mirar el servidor y reiniciar el servicio web cuando se cuelga, pero no quiero que ande tocando otra cosa. Segundo, y más urgente: el servidor está lento desde ayer a la tarde. No sé qué es. Los usuarios se quejan. Fijate."*

El ticket presenta dos desafíos clásicos de la administración de sistemas:
1. **Seguridad y Principio de Menor Privilegio:** Incorporar personal técnico sin otorgar acceso administrativo total (`sudo` irrestricto). Delegar exclusivamente la capacidad de reiniciar un servicio crítico (`nginx`) y colaborar en un directorio compartido (`/srv/soporte`) usando permisos POSIX y SetGID.
2. **Diagnóstico Cuantitativo de Performance:** Reemplazar el reclamo vago ("está lento") por un diagnóstico científico basado en números. Ningún análisis es válido sin una **línea de base** previa con fecha y hora exacta, que permita discernir entre los 4 cuellos de botella fundamentales: **CPU, Memoria, Disco (E/S) o Red**.

---

## 2. Línea de Base: La Foto del Antes (Sistema Sano)

Para poder demostrar que un sistema presenta una anomalía, es mandatorio registrar primero el comportamiento nominal del servidor sano. Las mediciones se realizaron conectándose por SSH desde `cli1` a `srv1`.

### 2.1 Muestreo de CPU y Load Average (`uptime`, `nproc`)

* **Fecha y hora de la captura:** 2026-09-16 21:16:48 - 21:17:56 ART  
* **Cantidad de núcleos disponibles (`nproc`):** `1 vCPU`

```bash
sysadmin@srv1:~$ uptime
 21:16:48 up 9 min,  1 user,  load average: 0,00, 0,00, 0,00

sysadmin@srv1:~$ uptime
 21:17:56 up 10 min,  1 user,  load average: 0,00, 0,00, 0,00
```

**Análisis de la métrica:**  
El *Load Average* representa la cantidad de procesos en estado *Running* (usando o esperando CPU) y en estado *Uninterruptible Sleep* (esperando E/S de disco) promediados en ventanas móviles de 1, 5 y 15 minutos.  
Con valores de `0,00, 0,00, 0,00` frente a 1 núcleo de procesamiento (`nproc = 1`), la CPU se encuentra en estado completamente ocioso (0% de saturación).

---

### 2.2 Análisis de Memoria y Paginación (`free -h`)

```bash
sysadmin@srv1:~$ free -h
               total       usado       libre  compartido   búf/caché   disponible
Mem:           1,9Gi       208Mi       1,7Gi       556Ki        89Mi       1,7Gi
Inter:         974Mi          0B       974Mi
```

**Análisis de la métrica:**  
* **Memoria RAM:** De un total de **1.9 GiB**, únicamente se encuentran en uso real **208 MiB**, dejando **1.7 GiB disponibles** para el lanzamiento de procesos de usuario y servicios.
* **Memoria Swap (Intercambio):** De **974 MiB**, el uso es de **0 Bytes**. Esto descarta de plano cualquier presión sobre la memoria física o fenómeno de *thrashing* (paginación continua a disco).

---

### 2.3 Telemetría de Kernel y E/S (`vmstat 1 5`)

Se capturaron 5 muestras consecutivas a intervalos de 1 segundo:

```bash
sysadmin@srv1:~$ vmstat 1 5 
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd  libre   búf caché   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 1823496  10580  85936    0    0   107    12  265   53  0  0 99  0  0
 1  0      0 1823496  10580  85936    0    0     0     0  257   33  0  0 100  0  0
 1  0      0 1823496  10580  85936    0    0     0     0  258   37  0  0 100  0  0
 1  0      0 1823496  10580  85936    0    0     0     0  258   37  0  0 100  0  0
 1  0      0 1823496  10580  85936    0    0     0     0  255   38  0  0 100  0  0
```

> [!NOTE]
> La primera línea devuelta por `vmstat` representa el promedio acumulado desde el encendido del sistema. Por regla metodológica, el análisis en tiempo real se realiza **a partir de la segunda muestra**.

**Diagnóstico por columnas:**
* **`procs` (`r`=1, `b`=0):** Solo 1 proceso en ejecución (la propia invocación de `vmstat`), y 0 procesos bloqueados esperando disco (`b = 0`).
* **`swap` (`si`=0, `so`=0):** No existe entrada ni salida de páginas hacia el espacio de swap (*Swap-in = 0, Swap-out = 0*).
* **`io` (`bi`=0, `bo`=0):** Cero bloques leídos o escritos por segundo hacia el almacenamiento secundario.
* **`cpu` (`us`=0, `sy`=0, `id`=100, `wa`=0):** El CPU opera al **100% ocioso (`id = 100`)**, con **0% de tiempo en espera de disco (`wa = 0`)**.

---

### 2.4 Registro Histórico del Healthcheck de P03

Se verificó el archivo de auditoría autónomo implementado durante la Práctica 3 para constatar la estabilidad del sistema en los días previos:

```bash
sysadmin@srv1:~$ tail -20 /var/log/healthcheck.log 
2026-09-11 19:18:47 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:40:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:45:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:50:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 19:55:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:00:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:00:34 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:05:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:05:39 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:18:51 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:19:00 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:20:37 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:25:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:30:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:35:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:40:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-11 20:45:01 srv1 OK disco=11% mem=12% ssh=escucha
2026-09-16 21:10:01 srv1 OK disco=11% mem=10% ssh=escucha
2026-09-16 21:15:01 srv1 OK disco=11% mem=10% ssh=escucha
2026-09-16 21:20:01 srv1 OK disco=11% mem=10% ssh=escucha
```

**Conclusión de la Línea de Base:**  
El sistema presenta una estabilidad absoluta y prolongada: uso de disco constante en **11%**, memoria nominal entre **10% y 12%**, servicio SSH respondiendo ininterrumpidamente, y métricas de carga en cero.

---

### 2.5 Análisis Teórico: Dinámica del Load Average (¿Mejora o empeora?)

> **Pregunta clave de la guía:**  
> *Anotá los tres load averages y comparalos con nproc. ¿Cuál de los tres números te dice si el problema está empeorando o mejorando?*

**Respuesta:**  
La comparación entre el valor del promedio a **1 minuto** y el promedio a **15 minutos** determina la **tendencia temporal** de la carga:
* **Si el promedio a 1 minuto es MAYOR que el de 15 minutos:** Significa que la cola de procesos en espera está creciendo recientemente respecto al pasado. Por ende, **el problema está empeorando** (o la carga está ingresando al sistema en este momento).
* **Si el promedio a 1 minuto es MENOR que el de 15 minutos:** Significa que el pico de congestión ocurrió en el pasado y la cola se está vaciando. Por ende, **el problema está mejorando** (el sistema se está recuperando).

*(Si los tres valores son idénticos, la carga se encuentra en estado estacionario).*

---

## 3. Administración de Usuarios y Privilegios Acotados: El Pasante

Siguiendo el requerimiento del Ticket #04 (*"entra un pasante el lunes, necesita poder mirar el servidor y reiniciar el servicio web cuando se cuelga, pero no quiero que ande tocando otra cosa"*), se configuró una delegación de privilegios granular aplicando el principio de menor privilegio (*Least Privilege*).

### 3.1 Creación de Usuario, Grupo y Directorio Colaborativo con SetGID

Se dio de alta el grupo secundario `soporte`, la cuenta de usuario `pasante` con su home y shell interactiva, y el directorio colaborativo `/srv/soporte` aplicando el bit especial **SetGID** (`2770`):

```bash
sysadmin@srv1:~$ sudo groupadd soporte
[sudo] contraseña para sysadmin: 

sysadmin@srv1:~$ sudo useradd -m -G soporte -s /bin/bash pasante

sysadmin@srv1:~$ sudo install -d -m 2770 -g soporte /srv/soporte
```

**Fundamentos técnicos de la configuración:**
* **`useradd -m -G soporte -s /bin/bash pasante`:**
  * `-m`: Crea el directorio home `/home/pasante` poblándolo con los archivos de inicialización de `/etc/skel/`.
  * `-G soporte`: Asigna al pasante al grupo secundario `soporte`.
  * `-s /bin/bash`: Define una shell interactiva con autocompletado y gestión de historial.
* **`install -d -m 2770 -g soporte /srv/soporte`:**
  * `-d`: Crea el directorio atómicamente.
  * `-g soporte`: Establece la pertenencia del grupo a `soporte`.
  * `-m 2770`: El dígito inicial **`2`** activa el bit **SetGID** (*Set Group ID*). En sistemas Linux, cuando SetGID está activo en un directorio, **todo archivo nuevo creado dentro hereda automáticamente el grupo del directorio (`soporte`)** en lugar del grupo primario del autor. Los dígitos `770` otorgan `rwx` a root, `rwx` a miembros de soporte, y `0` (`---`) al resto del sistema.

---

### 3.2 Regla de Sudoers Acotada y Validación con `visudo -c`

Para impedir que un error sintáctico bloquee el comando `sudo` para todo el sistema, la regla se generó en un archivo intermedio dentro de `/tmp`, se validó con `visudo -c`, y recién tras confirmarse el análisis sintáctico se instaló en `/etc/sudoers.d/` con permisos `440`:

```bash
sysadmin@srv1:~$ echo 'pasante ALL=(root) /usr/bin/systemctl restart nginx' > /tmp/pasante.sudo

sysadmin@srv1:~$ sudo visudo -c -f /tmp/pasante.sudo
/tmp/pasante.sudo: parsed OK

sysadmin@srv1:~$ sudo install -m 440 -o root -g root /tmp/pasante.sudo /etc/sudoers.d/pasante
```

**Análisis de seguridad:**
1. **Ruta absoluta y argumentos acotados:** La regla especifica `/usr/bin/systemctl restart nginx`. Esto impide *PATH hijacking* y previene que el pasante use `systemctl` para detener otros servicios, apagar el servidor o editar unidades.
2. **Permisos `440` (`r--r-----`):** `sudo` exige por diseño que cualquier drop-in dentro de `/etc/sudoers.d/` sea propiedad exclusiva de `root:root` y con permisos máximos de solo lectura (`440`). Si el archivo fuera editable por otros usuarios, `sudo` rechazaría procesarlo por riesgo de escalada de privilegios.

---

### 3.3 Asignación y Estado de Contraseña de la Cuenta

Por defecto en Linux, `useradd` crea las cuentas en estado bloqueado (*locked*). Para que un usuario pueda utilizar `sudo`, es requisito que cuente con una contraseña establecida:

```bash
sysadmin@srv1:~$ sudo passwd pasante
Nueva contraseña: 
Vuelva a escribir la nueva contraseña: 
passwd: contraseña actualizada correctamente

sysadmin@srv1:~$ sudo passwd -S pasante
pasante P 2026-09-17 0 99999 7 -1
```

**Verificación:**  
La salida de `passwd -S` devuelve la bandera **`P`** (*Password set and active*), confirmando que la cuenta no está bloqueada (**`L`**) ni deshabilitada.

---

### 3.4 Verificación Funcional y Demostración de Permisos Denegados

Siguiendo la máxima de seguridad operativa: *"un permiso sin la prueba negativa está sin probar; comprobar que puede lo que debe no alcanza, hay que comprobar que no puede lo que no debe"*, se ejecutaron las cuatro pruebas de verificación en la piel del usuario `pasante`:

#### 1. Inspección de privilegios delegados (`sudo -l`):
```bash
sysadmin@srv1:~$ sudo -u pasante sudo -l
[sudo] contraseña para pasante: 
Matching Defaults entries for pasante on srv1:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin, use_pty

User pasante may run the following commands on srv1:
    (root) /usr/bin/systemctl restart nginx
```
**Resultado:** Se constata que la salida lista única y exclusivamente el comando delegado, sin acceso a shells privilegiadas (`/bin/bash`), editores ni herramientas del sistema.

#### 2. Prueba de ejecución del comando autorizado:
```bash
sysadmin@srv1:~$ sudo -u pasante sudo systemctl restart nginx
[sudo] contraseña para pasante: 
Failed to restart nginx.service: Unit nginx.service not found.
```
**Resultado:** `sudo` valida las credenciales y ejecuta exitosamente la orden con privilegios de `root` invocando a `systemctl`. La respuesta *"Unit nginx.service not found"* confirma que el comando se despachó al gestor de inicio (el servicio nginx se implementará en la P09).

#### 3. Prueba negativa: Intento de lectura de archivos confidenciales del sistema:
```bash
sysadmin@srv1:~$ sudo -u pasante cat /etc/shadow
cat: /etc/shadow: Permiso denegado
```
**Resultado:** El usuario `pasante` carece de privilegios para leer archivos restringidos del sistema operativo, garantizando la confidencialidad de las credenciales y registros.

#### 4. Comprobación del mecanismo SetGID en `/srv/soporte`:
El pasante creó un archivo dentro de la carpeta compartida, y posteriormente se verificaron sus metadatos:

```bash
sysadmin@srv1:~$ sudo -u pasante touch /srv/soporte/prueba.txt

sysadmin@srv1:~$ sudo ls -l /srv/soporte/
total 0
-rw-r--r-- 1 pasante soporte 0 sep 16 21:45 prueba.txt
```

**Resultado:**  
Se observa que el archivo `prueba.txt` fue creado con:
* Propietario de usuario: `pasante`
* **Grupo propietario:** **`soporte`** (y **no** el grupo primario `pasante`).

Esto valida empíricamente el funcionamiento del bit **SetGID (`2770`)**: cualquier miembro del grupo `soporte` que cree contenido en este directorio cede automáticamente la titularidad del grupo a `soporte`, habilitando la colaboración grupal sin colisiones de permisos.

---

## 4. Inyección y Aislamiento del Escenario de Lentitud (Jueves)

### 4.1 Aplicación del Escenario Aleatorio

Se ejecutó el script `escenario.sh` proporcionado por la cátedra para inducir una degradación de performance de forma ciega y aleatoria:

```bash
sysadmin@srv1:~/asl-alumnos/p04$ sudo bash escenario.sh 
Listo. Tu servidor está lento.
Averiguá por qué: medí, no adivines. Y no acuses por el nombre de un proceso.
```

### 4.2 Metodología de Aislamiento de los Cuatro Recursos

Ante la queja de lentitud, se procedió a descartar variables sistemáticamente utilizando telemetría en tiempo real.

#### 1. Memoria RAM (Descartado)
```bash
sysadmin@srv1:~/asl-alumnos/p04$ free -h
               total       usado       libre  compartido   búf/caché   disponible
Mem:           1,9Gi       228Mi       1,6Gi       572Ki       251Mi       1,7Gi
Inter:         974Mi          0B       974Mi
```
**Análisis:** Existen 1,7 GiB de RAM disponibles y el uso de la partición Swap es nulo (0B). El problema no es un agotamiento de memoria física.

#### 2. Entrada/Salida a Disco (Descartado)
```bash
sysadmin@srv1:~/asl-alumnos/p04$ iostat -x 1 3
...
avg-cpu:  %user   %nice %system %iowait  %steal   %idle
          99,00    0,00    1,00    0,00    0,00    0,00

Device            r/s     rkB/s   rrqm/s  %rrqm r_await rareq-sz     w/s     wkB/s   wrqm/s  %wrqm w_await wareq-sz     d/s     dkB/s   drqm/s  %drqm d_await dareq-sz     f/s f_await  aqu-sz  %util
sda              0,00      0,00     0,00   0,00    0,00     0,00    0,00      0,00     0,00   0,00    0,00     0,00    0,00      0,00     0,00   0,00    0,00     0,00    0,00    0,00    0,00   0,00
```
**Análisis:** La columna `%util` del dispositivo `sda` (disco principal) es sostenidamente `0,00%`. Esto significa que el disco está completamente inactivo, descartando un cuello de botella por saturación de E/S.

#### 3. Procesamiento CPU (Confirmado)
```bash
sysadmin@srv1:~/asl-alumnos/p04$ vmstat 1 5
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd  libre   búf caché   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 1674404  17180 239944    0    0     0     0  257   34 100  0  0  0  0
 2  0      0 1674404  17180 239944    0    0     0     0  260   40 100  0  0  0  0
 2  0      0 1674404  17180 239944    0    0     0     0  254   36 99  1  0  0  0
```
**Análisis:** En la sección de `cpu`, las columnas `us` (tiempo de usuario) se clavan en **100%**, mientras que `id` (tiempo inactivo o *idle*) cae abruptamente a **0%**. El diagnóstico es ineludible: la CPU está completamente ahogada procesando instrucciones, generando una denegación de servicio por agotamiento de cómputo.

---

## 5. Identificación del Proceso Responsable e Intervención

### 5.1 Evidencia del Proceso Culpable (PID y Etime)

Una vez aislado el cuello de botella en la CPU, se invocó a `top` para identificar qué tarea específica estaba acaparando los ciclos:

```bash
sysadmin@srv1:~/asl-alumnos/p04$ top -b -n 1 | head -20
top - 15:08:08 up  2:01,  1 user,  load average: 0,18, 0,08, 0,02
...
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1528 root      20   0    5492    876    784 R  99,9   0,0   0:12.17 sha256s+
```

Sin embargo, `top` muestra solo una foto del instante. Para obtener evidencia concluyente (quién lo lanzó y hace cuánto), se consultó la tabla de procesos con `ps`:

```bash
sysadmin@srv1:~/asl-alumnos/p04$ ps -eo pid,ppid,user,%cpu,%mem,etime,comm --sort=-%cpu | head -10
    PID    PPID USER     %CPU %MEM     ELAPSED COMMAND
   1528    1526 root     99.8  0.0    01:21:22 sha256sum
```
**Análisis:**
El proceso `sha256sum` (**PID 1528**) figura consumiendo el **99,8%** del procesador, lanzado por el proceso padre 1526 bajo el usuario `root`. La columna `ELAPSED` (`etime`) demuestra que este proceso ha estado corriendo ininterrumpidamente durante **1 hora y 21 minutos**, coincidiendo temporalmente con el reclamo original del ticket (el proceso está activo desde que inició el problema).

### 5.2 Intervención Quirúrgica (`renice` / `kill`) y Foto Posterior

**Hipótesis de Intervención:**
Antes de terminar el proceso de forma abrupta, se procedió a degradar su prioridad en el despachador al mínimo posible (NICE 19). Se espera que al aplicar `renice`, el proceso siga corriendo y consumiendo CPU (si el sistema está ocioso), pero que ante la menor solicitud de cualquier otro programa, ceda los ciclos de reloj instantáneamente, devolviendo la responsividad al servidor sin matar la tarea.

```bash
sysadmin@srv1:~/asl-alumnos/p04$ sudo renice -n 19 -p 1528
1528 (process ID) prioridad anterior 0, nueva prioridad 19

sysadmin@srv1:~/asl-alumnos/p04$ sudo kill 1528
```

**Verificación Posterior:**
Una vez mitigado (y posteriormente terminado) el proceso, se tomó una nueva captura para validar la recuperación térmica e hilos de ejecución en la CPU:

```bash
sysadmin@srv1:~/asl-alumnos/p04$ top -b -n 1 | head -20
top - 16:31:03 up  3:23,  1 user,  load average: 0,55, 0,89, 0,96
...
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
      1 root      20   0  102388  12408   9152 S   0,0   0,6   0:01.40 systemd
```
**Análisis:** Al observar el Load Average tras matar el proceso (`0,55, 0,89, 0,96`), notamos que el valor de 1 minuto (0.55) es considerablemente menor al de 15 minutos (0.96). Esto ratifica matemáticamente que **el problema está terminando y el sistema se está recuperando** tras haber purgado la carga. La tabla de procesos ahora muestra servicios en estado `S` (Sleep) y ningún consumo elevado de CPU.

---

## 6. Respuestas a las Preguntas Teóricas de Cierre

1. **El load average de 1 minuto es 4 y el de 15 es 1. ¿El problema está empezando o terminando? ¿Y si fuera al revés?**
   Si el promedio de 1 minuto es mayor que el de 15 (4 vs 1), significa que la cola de procesos reciente es más grande que la histórica: **el problema está empezando (o empeorando)**. Si fuera al revés (1 min = 1, 15 min = 4), significa que la congestión más fuerte ocurrió en el pasado y la cola ahora se está vaciando: **el problema está terminando (o mejorando)**.

2. **¿Por qué `renice` puede no cambiar nada cuando el problema es de disco?**
   Porque `renice` solo ajusta la prioridad de *scheduling* en el procesador (quién accede primero a la CPU). Si un proceso está atascado esperando a que un disco saturado o lento responda (estado Ininterrumpible / espera E/S), darle mayor o menor prioridad en la CPU es inútil, ya que el componente limitante es mecánico o de bus, no de cómputo.

3. **Le diste al pasante permiso para reiniciar un servicio. ¿Qué podría hacer con ese permiso que no esté en el espíritu del ticket? (Pensá mal: es el ejercicio.)**
   Aunque el comando esté restringido a solo reiniciar el servidor web, un pasante malintencionado o inexperto podría ejecutar `sudo systemctl restart nginx` dentro de un bucle infinito en su shell (`while true; do sudo systemctl restart nginx; done`). Esto provocaría una denegación de servicio (DoS) local: reiniciaría el servicio cientos de veces por minuto, destruyendo la disponibilidad de la web para los clientes sin necesidad de haber obtenido acceso root total ni borrado archivos.

4. **Tu healthcheck de P03, ¿habría detectado esto? Si no, escribí la condición que le agregarías.**
   No, no lo habría detectado. El healthcheck desarrollado en la Práctica 3 medía la ocupación de particiones (`df`), el uso de RAM/Swap (`free`) y si el puerto SSH estaba abierto (`ss`), pero **no medía la saturación del procesador**. 
   Para detectarlo, habría que agregar una validación que extraiga el Load Average de 1 minuto usando `uptime` o `cat /proc/loadavg` y si el número es mayor a la cantidad de CPUs disponibles, disparar una alarma. Ejemplo lógico: `if [ $(cat /proc/loadavg | awk '{print $1}') > 1.00 ]; then echo "Alerta CPU"; fi`.

5. **El proceso que encontraste corría desde antes de ayer a la tarde, cuando empezaron las quejas. ¿Qué significa eso y cómo lo verificarías?**
   Significa que existe una correlación temporal exacta entre la ejecución de ese programa y la degradación del servicio reportada por los usuarios. Para verificar esta teoría sin depender de suposiciones, se consulta la métrica del *Elapsed Time* (`etime`) en `ps`. Si el `etime` de dicho proceso refleja 48 horas ininterrumpidas (ej. `2-00:00:00`), se demuestra cuantitativamente que el proceso nació exactamente "antes de ayer a la tarde", confirmando ser el autor original del incidente.
