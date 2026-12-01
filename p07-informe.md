# Bitácora P07 — Infraestructura como Código: "Que no dependa de que alguien se acuerde"

## Paso 0: El contrato antes de ver ningún archivo

Para que alguien nuevo en el turno tarde deje el servicio en el estado acordado sin tener que adivinar nada, definimos el siguiente contrato:

| Condición acordada | Comando con el que se comprueba | ¿Qué hay que hacer o qué tiene que valer al final? |
| :--- | :--- | :--- |
| **El directorio existe** (`/opt/asl-p07`) | `test -d /opt/asl-p07 && echo "Existe"` | **Qué tiene que valer al final** (estado del directorio) |
| **El archivo existe en la ruta acordada** (`/opt/asl-p07/healthcheck.sh`) | `test -f /opt/asl-p07/healthcheck.sh && echo "Existe"` | **Qué tiene que valer al final** (estado del archivo) |
| **Dueño y grupo son correctos** (`root:root`) | `stat -c '%U:%G' /opt/asl-p07/healthcheck.sh` (debe devolver `root:root`) | **Qué tiene que valer al final** (pertenencia) |
| **Permisos de lectura y ejecución** (`0755` o `rwxr-xr-x`) | `stat -c '%a' /opt/asl-p07/healthcheck.sh` (debe devolver `755`) | **Qué tiene que valer al final** (modo) |
| **El contenido es el acordado** (script íntegro sin líneas inventadas) | `sha256sum /opt/asl-p07/healthcheck.sh` (debe coincidir con la firma esperada) | **Qué tiene que valer al final** (contenido exacto) |

> **Observación sobre la diferencia clave:**
> Si escribiéramos *"hacer `chmod +x`"*, *"hacer `chown root`"* o *"copiar con `cp`"*, estaríamos describiendo **acciones** (qué hay que hacer). 
> En cambio, la tabla anterior define el **estado final deseado** (qué tiene que valer). Esto es exactamente el concepto central de Ansible: definir el estado final y dejar que la herramienta decida qué acciones ejecutar (o no ejecutar si ya está bien).

## Paso 1: Acceso por clave `cli1` → `srv1` sin contraseña
- **Prueba inicial:** `ssh sysadmin@192.168.100.10 'hostname'` solicitaba contraseña interactiva, lo que impediría la automatización.
- **Generación de claves y copia:**
  - En `cli1`: `ssh-keygen -t ed25519 -C "control-p07"`
  - Envío de clave pública: `ssh-copy-id sysadmin@192.168.100.10`
- **Verificación sin password:** Al volver a ejecutar `ssh sysadmin@192.168.100.10 'hostname'`, devolvió `srv1` de forma inmediata e interactiva sin pedir contraseña.
- **¿Por qué el acceso va de `cli1` hacia `srv1` y qué pasaría si fuera al revés?:**
  `cli1` tiene el rol de nodo de control (orquestador/gestor) y es quien inicia la conexión hacia los servidores para aplicar las configuraciones. Por ende, la clave privada debe residir en `cli1` y la clave pública en los destinos (`srv1`).
  Si se hubiera armado al revés (`srv1` → `cli1`), Ansible seguiría sin poder conectarse a `srv1` sin contraseña (el problema no se resolvería), y además abriría un riesgo innecesario de seguridad al permitir que un servidor gestionado ingrese sin autenticación a la máquina que tiene el control de la infraestructura.

## Paso 2 y 3: Instalación de Ansible e Inventario
- **Versión de `ansible-core` instalada:** `ansible [core 2.14.18]` (Python 3.11.2)
- **Inventario `~/p07/inventario.ini`:**
  ```ini
  [servidores]
  srv1 ansible_host=192.168.100.10
  cli1 ansible_connection=local

  [servidores:vars]
  ansible_user=sysadmin
  ansible_python_interpreter=/usr/bin/python3
  ```
- **Salida de `ansible -i inventario.ini servidores -m ping`:**
  ```text
  cli1 | SUCCESS => {
      "changed": false,
      "ping": "pong"
  }
  srv1 | SUCCESS => {
      "changed": false,
      "ping": "pong"
  }
  ```
  Ambas máquinas responden `pong` correctamente. `cli1` mediante ejecución local y `srv1` por SSH.

## Paso 4: La receta (`contrato.yml`) y la fuente
- **Pregunta 1: ¿En qué línea dice a qué máquinas se aplica?**
  En la línea `hosts: servidores`. No nombra ninguna máquina en concreto (`srv1` ni `cli1`), sino que apunta al grupo `[servidores]` definido en el archivo `inventario.ini`.
- **Pregunta 2: ¿En qué línea dice cómo copiar el archivo?**
  **En ninguna línea.** Esa era la pregunta trampa de la guía: el archivo no dice *cómo* transferir los bytes ni qué comandos de bajo nivel ejecutar (no hay un `scp`, ni un `cat`, ni un `chmod`). Solo declara el *resultado esperado* mediante el módulo `ansible.builtin.copy`, indicando origen (`src`), destino (`dest`) y atributos finales (`mode: "0755"`). La herramienta se encarga de resolver el cómo.
- **Comparación con el contrato del Paso 0:**
  Coincide de forma exacta:
  - Se garantiza el directorio (`state: directory`, `owner: root`, `group: root`, `mode: "0755"`).
  - Se garantiza el archivo, su integridad (origen de la fuente), su ubicación destino y sus permisos de ejecución.
  - La gran diferencia con un script imperativo tradicional es que no hay verbos de acción ("hacer mkdir", "hacer cp", "hacer chmod"), sino declaraciones de estado final.

## Paso 5: Primera corrida de la receta
- **Predicción antes de correr:** 
  Se predicen **2 cambios en `srv1`** y **2 cambios en `cli1`** (`changed=2` en ambas).
  *Justificación:* Ninguna de las dos máquinas tiene el directorio `/opt/asl-p07` creado ni el archivo `healthcheck.sh` en dicha ruta. Por ende, Ansible tendrá que aplicar tanto la tarea de crear el directorio como la tarea de copiar el archivo con sus permisos en ambos destinos.
- **Ejecución (`ansible-playbook -i inventario.ini contrato.yml -K`):**
  ```text
  PLAY [El chequeo queda instalado como lo acordamos] ******************************************

  TASK [Gathering Facts] ***********************************************************************
  ok: [cli1]
  ok: [srv1]

  TASK [El directorio existe] ******************************************************************
  changed: [cli1]
  changed: [srv1]

  TASK [El programa es el acordado, con sus permisos] ******************************************
  changed: [cli1]
  changed: [srv1]

  PLAY RECAP ***********************************************************************************
  cli1                       : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  srv1                       : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  ```
- **Resumen obtenido vs Predicción:**
  La predicción fue 100% acertada: ambas máquinas reportaron `changed=2` (una modificación por la creación del directorio `/opt/asl-p07` y otra por la copia del archivo `/opt/asl-p07/healthcheck.sh` con sus permisos). Además, la tarea implícita `Gathering Facts` devolvió `ok` sin cambios.

## Paso 6: Verificación independiente (sin creerle a la herramienta)
- **Permisos y dueño (`stat`):**
  - `cli1`: `755 root:root`
  - `srv1`: `755 root:root`
- **Suma sha256 `srv1`:**
  `fcd42b85075304b4bd2b9cd970497b8e1b29dcc0153ecd267018945579a95996  /opt/asl-p07/healthcheck.sh`
- **Suma sha256 `cli1`:**
  `fcd42b85075304b4bd2b9cd970497b8e1b29dcc0153ecd267018945579a95996  /opt/asl-p07/healthcheck.sh`
- **Suma sha256 fuente (`~/p07/healthcheck.sh`):**
  `fcd42b85075304b4bd2b9cd970497b8e1b29dcc0153ecd267018945579a95996  /home/sysadmin/p07/healthcheck.sh`

> **Conclusión de verificación:** Las tres sumas son idénticas (`fcd42b...`) y los permisos son exactamente `755 root:root` en ambos destinos.
> *Nota sobre la salida de Ansible:* Al ejecutar comandos directos ad-hoc (`-a "stat..."` o `-a "sha256sum..."`), Ansible los marca en amarillo como `CHANGED`, aunque los comandos sean de solo lectura y no modifiquen nada. Esto ocurre porque al ser un comando arbitrario de shell, Ansible desconoce los efectos secundarios y asume cambio por defecto.

## Paso 7: Segunda corrida (idempotencia)
- **Resultado de la segunda corrida:**
  ```text
  PLAY RECAP ***********************************************************************************
  cli1                       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  srv1                       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  ```
- **¿Por qué informa algo distinto de la primera corrida si el comando es el mismo?:**
  Porque Ansible es **idempotente**: evalúa el estado actual de los destinos contra el estado deseado en el contrato. Como en la primera corrida ya se crearon el directorio y el archivo con los permisos y contenidos correctos, en esta segunda pasada Ansible verificó que todas las condiciones ya se cumplían (`ok=3`), por lo que no tuvo que aplicar ninguna modificación (`changed=0`). Aplicar dos veces no es aplicar el doble.

## Paso 8: Desvío en una sola máquina y reparación selectiva
- **Modificación introducida en `srv1`:** `sudo chmod 0644 /opt/asl-p07/healthcheck.sh`
- **Comprobación del desvío (`cli1` vs `srv1`):**
  ```text
  cli1 | CHANGED | rc=0 >>
  755
  srv1 | CHANGED | rc=0 >>
  644
  ```
- **Predicción antes de reparar:**
  - `cli1`: `changed=0` (no requiere ninguna modificación porque ya cumple el contrato).
  - `srv1`: `changed=1` (únicamente en la tarea "El programa es el acordado, con sus permisos", para corregir los permisos de `0644` a `0755`).
- **Resultado de la corrida de reparación:**
  ```text
  TASK [El programa es el acordado, con sus permisos] ******************************************
  ok: [cli1]
  changed: [srv1]

  PLAY RECAP ***********************************************************************************
  cli1                       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  srv1                       : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
  ```
  La predicción fue 100% certera. Demuestra la **reparación selectiva**: ante una misma receta aplicada sobre todo el inventario, Ansible solo modificó el host y la tarea puntual que se habían desviado del contrato.

## Paso 9: Cuarta corrida y tabla resumen

Ambas máquinas volvieron a la estabilidad (`changed=0`) y `stat` confirmó de forma independiente que ambas tienen permisos `755`:

| Corrida | Qué pasó antes | Qué informó `srv1` | Qué informó `cli1` | Explicación |
| :--- | :--- | :--- | :--- | :--- |
| **1ª corrida** (Paso 5) | Estado inicial (directorio y archivo inexistentes) | `changed=2` | `changed=2` | Se crearon la carpeta y se copió el archivo con sus permisos en ambos hosts. |
| **2ª corrida** (Paso 7) | Nada (sin tocar nada desde la 1ª corrida) | `changed=0` | `changed=0` | Idempotencia: el estado del sistema ya cumplía exactamente el contrato. |
| **3ª corrida** (Paso 8) | Desvío manual: `chmod 0644` solo en `srv1` | `changed=1` | `changed=0` | Reparación selectiva: solo se corrigió el permiso en la máquina afectada. |
| **4ª corrida** (Paso 9) | Nada (desvío ya corregido) | `changed=0` | `changed=0` | Estabilidad: ambos sistemas volvieron a cumplir el contrato (`stat` reporta `755`). |

## Paso 10: Límites de esta receta
1. **No recrea el servidor desde cero si se destruye:** Si `srv1` se pierde o formatea por completo, la receta no crea la máquina virtual ni instala el sistema operativo base; solo aplica las directivas declaradas en ella sobre un sistema ya existente y accesible.
2. **Nadie vigila activamente (deriva de configuración / configuration drift):** Entre la modificación accidental de un permiso y la ejecución de la receta, el servidor permanece roto. La receta no monitorea en tiempo real; se requeriría automatizar su ejecución periódica (por ejemplo, mediante un `cron` en el nodo de control o pipelines de CI/CD).
3. **La fuente vive sin versionar en la máquina del usuario:** Los archivos viven en el directorio local de `cli1` (`~/p07`). En un entorno productivo real, la receta, el inventario y las fuentes deben residir en un repositorio Git centralizado para contar con historial, revisión de cambios y trazabilidad.

- **Gancho con P06 (Push vs Pull):** 
  Prometheus utiliza un modelo **Pull** (el recolector consulta periódicamente a los objetivos, que son completamente pasivos y no necesitan conocer a nadie). Ansible utiliza un modelo **Push** (el nodo de control empuja activamente los cambios por SSH hacia cada máquina).
  Para escalar a 20 o 100 servidores, el modelo **Pull** de Prometheus suele ser más simple de operar inicialmente porque no requiere aprovisionar credenciales de acceso administrativo remoto en cada servidor nuevo (basta con exponer el endpoint de métricas y agregar la IP en el recolector). En **Push** (Ansible), aunque es sumamente potente para configurar, exige un paso previo de configuración en cada nodo gestionado (instalar Python, habilitar SSH, copiar la clave pública y conceder permisos de `sudo`), aunque ambos modelos se complementan en producción.

## Preguntas de cierre

1. **La receta no nombra a `srv1`. ¿Qué habría que cambiar para aplicarla a 20 servidores y qué no?:**
   Solo habría que agregar los 20 servidores dentro del archivo `inventario.ini` bajo el grupo `[servidores]`. La receta (`contrato.yml`) **no se toca en absoluto**, ya que está desacoplada y solo hace referencia al grupo general `hosts: servidores`.

2. **¿Cómo distinguió Ansible qué máquina tocar en el paso 8?:**
   Ansible inspecciona primero el estado real de cada máquina antes de aplicar una tarea. Al evaluar los permisos en `cli1`, comprobó que ya estaban en `755` y no hizo nada (`ok`). Al evaluar `srv1`, detectó la discrepancia con el contrato (`644` vs `755`) y ejecutó la corrección solo en ese host (`changed`).

3. **La "ventana" de desvío: ¿Cómo acortarla y qué problema nuevo traería?:**
   Para acortarla se podría programar la ejecución periódica mediante un `cron` en `cli1` (o un pipeline de CI/CD). El problema nuevo es que puede pisar cambios o diagnósticos en progreso que un administrador esté realizando en vivo antes de plasmarlos en la receta, además de generar consumo innecesario de CPU y saturación de conexiones SSH en la red.

4. **Si corriera solo a las 3 AM sin `-K`: ¿Qué cambiaría y qué riesgo aparece?:**
   Habría que configurar en `/etc/sudoers` que el usuario `sysadmin` pueda ejecutar comandos con privilegios sin solicitar contraseña (`NOPASSWD`), o almacenar la clave de sudo de forma automatizada (ej. Ansible Vault). El riesgo es que, si alguien compromete el nodo de control o la clave privada, obtiene acceso root irrestricto e instantáneo sobre toda la infraestructura sin ninguna barrera de autenticación.

5. **¿En qué situación concreta "empujar" (push) es la peor opción?:**
   Cuando los nodos de destino no están siempre en línea (por ejemplo, notebooks, servidores con conexiones inestables) o están detrás de firewalls/NAT estrictos que bloquean conexiones entrantes de SSH. En esos casos, el empuje falla porque el nodo de control no puede alcanzarlos, a diferencia de un modelo pull donde cada cliente pide su configuración cuando levanta conexión.

6. **¿Qué gana y qué pierde el contrato automatizado (`contrato.yml`) respecto al contrato en texto del Paso 0?:**
   - **Qué gana:** Es ejecutable por una máquina, predecible, repetible, idempotente y elimina el error humano y la ambigüedad en la interpretación.
   - **Qué pierde:** Expresividad y contexto. Un archivo YAML solo describe el estado técnico puntual, pero pierde el *por qué* de las decisiones de diseño o la intención que una persona documenta en texto.

7. **¿Cómo sabemos dentro de una hora si sigue bien? ¿Qué avisaría P06 y qué no?:**
   Prometheus (P06) monitorea métricas de recursos del sistema (uso de CPU, saturación de disco `iowait`, memoria RAM disponible o si el host está encendido). Nos avisaría si el servidor se cae o se satura, pero **no nos avisaría** si alguien cambió un permiso de archivo a `0644`, ya que las métricas estándar del sistema operativo no auditan la configuración interna de permisos de archivos. Para eso se complementa con herramientas de gestión de configuración y auditoría.
