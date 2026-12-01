# Bitácora P08 — "Necesito otro igual, para el viernes"

## Paso 0: Qué de `srv1` no sabríamos rehacer

| Qué cosa de `srv1` | Dónde está escrito cómo se hizo |
| :--- | :--- |
| **Configuración de red interna estática (`192.168.100.10`), adaptadores NAT + Red Interna (`lan-empresa`) y reglas de port-forwarding en VirtualBox** | En ningún archivo ejecutable (solo relato en bitácoras de setup inicial / Guía 0). |
| **Esquema completo de LVM (`/dev/sdb` $\rightarrow$ PV $\rightarrow$ VG `datos` $\rightarrow$ LV `respaldos`), formateo `ext4` y montaje persistente por UUID en `/etc/fstab`** | Anotado conceptualmente en la bitácora de P05, pero no existe un script o receta que lo reproduzca automáticamente. |
| **Instalación y estado de servicios acumulados (`prometheus-node-exporter`, permisos de `sudoers.d`, grupo `soporte` con SetGID, script `/usr/local/bin/healthcheck.sh` y `/etc/cron.d/healthcheck`)** | Repartido entre distintas bitácoras (P03, P04, P06) y comandos ejecutados a mano en la terminal; **en ningún lado** como un procedimiento unificado y ejecutable. |

---

## Paso 1: El entorno: Vagrant en la notebook
- **Versión de Vagrant (`vagrant --version`):** `Vagrant 2.4.9` (instalado desde repositorio oficial de HashiCorp).
- **Versión de VirtualBox (`VBoxManage --version`):** `7.2.16r174877`
- **Box agregada (`vagrant box list`):**
  ```text
  debian/bookworm64 (virtualbox, 12.20250126.1, (amd64))
  ```

---

## Paso 2: El archivo del que sale la máquina (`Vagrantfile`)

```ruby
Vagrant.configure("2") do |config|
  config.vm.box      = "debian/bookworm64"
  config.vm.hostname = "srv2"
  config.vm.network "private_network",
    ip: "192.168.100.20",
    virtualbox__intnet: "lan-empresa"
  config.vm.provider "virtualbox" do |vb|
    vb.name   = "srv2"
    vb.memory = 512
  end
end
```

- **Lectura línea por línea del `Vagrantfile`:**
  1. `Vagrant.configure("2") do |config|`: Inicia el bloque de configuración declarativa usando la versión 2 de la sintaxis de Vagrant.
  2. `config.vm.box = "debian/bookworm64"`: Define la imagen base (box) de Debian 12 ya instalada desde la cual se clonará la máquina.
  3. `config.vm.hostname = "srv2"`: Fija el nombre de host interno del sistema operativo Linux dentro de la VM.
  4. `config.vm.network "private_network", ip: "192.168.100.20", virtualbox__intnet: "lan-empresa"`: Agrega un segundo adaptador de red conectado a la Red Interna `lan-empresa` de VirtualBox con IP estática `192.168.100.20`.
  5. `config.vm.provider "virtualbox" do |vb|`: Abre el bloque de opciones específicas del hipervisor VirtualBox.
  6. `vb.name = "srv2"`: Define el nombre visible de la máquina virtual en el administrador de VirtualBox.
  7. `vb.memory = 512`: Asigna 512 MB de memoria RAM a la máquina virtual.
  8. `end` / `end`: Cierran el bloque del provider y el bloque principal de configuración.

- **Predicción de tiempo de creación (escrita antes de ejecutar):** Aproximadamente **1 a 2 minutos**.
- **Tiempo real medido (`time vagrant up`):** **`0m52,388s`** (52,4 segundos).
- **Comprobación independiente de `srv2`:**
  - `hostname`: `srv2`
  - `ip -4 addr show | grep 192.168`: `inet 192.168.100.20/24 brd 192.168.100.255 scope global eth1`
  - `free -m | head -2`:
    ```text
                   total        used        free      shared  buff/cache   available
    Mem:             457          86         272           0         110         370
    ```
  - `ping -c2 192.168.100.20` desde `cli1`:
    ```text
    2 packets transmitted, 2 received, 0% packet loss, time 1002ms
    rtt min/avg/max/mdev = 0.520/0.641/0.762/0.121 ms
    ```

---

## Paso 3: Destruir y volver a tener
- **Predicción sobre qué pasará con `~/importante.txt` y `/opt/trabajo-de-una-hora`:**
  Ambos **van a desaparecer por completo**. Al ejecutar `vagrant destroy -f`, VirtualBox elimina el disco virtual entero de `srv2`. Cuando `vagrant up` la vuelva a crear, nacerá limpia desde la box original y el `Vagrantfile`; todo lo que se hizo a mano adentro y no quedó declarado en el archivo se pierde.

- **Evidencia de destrucción y recreación:**
  - `time vagrant destroy -f`: **`0m5,212s`**
  - `VBoxManage list vms | grep srv2`: sin salida (la VM dejó de existir en VirtualBox).
  - `time vagrant up`: **`0m50,570s`**
  - Comprobación tras recrear:
    ```text
    ls: cannot access '/home/vagrant/importante.txt': No such file or directory
    ls: cannot access '/opt/trabajo-de-una-hora': No such file or directory
    ```

- **Tabla de las dos corridas cronometradas:**

| Corrida | Tiempo | ¿Hubo que decidir algo? |
| :--- | :--- | :--- |
| **Primera creación** | `0m52,388s` | No. Todo salió automáticamente del `Vagrantfile`. |
| **Después de destruir** | `0m50,570s` | No. Exactamente el mismo comando reprodujo la máquina idéntica. |

- **Conclusión (qué sobrevivió y por qué):**
  Sobrevivió únicamente lo que estaba declarado en el `Vagrantfile` (sistema operativo Debian 12, hostname `srv2`, IP `192.168.100.20` en `lan-empresa`, 512 MB de RAM). Tanto `~/importante.txt` como `/opt/trabajo-de-una-hora` desaparecieron porque vivían únicamente dentro del disco virtual descartable de la VM. **Lo que no está en el archivo, no existe.**

---

## Paso 4: Dónde viven los datos (`/vagrant`)
- **Comprobación de `/vagrant/sobrevive.txt` tras destruir y recrear:**
  ```text
  $ cat ~/p08/srv2/sobrevive.txt
  esto vive en la notebook
  $ vagrant destroy -f && vagrant up
  $ vagrant ssh -c "cat /vagrant/sobrevive.txt"
  esto vive en la notebook
  ```
- **Explicación (¿por qué este archivo sobrevivió y el del paso 3 no?):**
  Porque `/vagrant` dentro de la VM no es espacio del disco virtual de `srv2`, sino una **carpeta compartida** montada directamente desde el directorio `~/p08/srv2/` de la notebook anfitriona. Al destruir la VM se borra su disco virtual, pero los archivos del anfitrión permanecen intactos y vuelven a montarse automáticamente cuando la VM nace de nuevo.
- **Consecuencia para un servidor de verdad (si la máquina es descartable, ¿dónde no pueden estar los datos?):**
  Los datos persistentes (bases de datos, archivos subidos por usuarios, backups, logs históricos) **nunca pueden vivir únicamente en el disco efímero de la máquina descartable**. Deben residir fuera de ella: en volúmenes externos desacoplados, almacenamiento en red, servidores de base de datos dedicados o almacenamiento de objetos con respaldo.

---

## Paso 5: Que nazca con algo puesto (El provisioner no idempotente)
- **Primera provisión:** Creó `/opt/asl-p08/partida.txt` con `nacio el 2026-12-01T16:20:47+00:00`.
- **Al correr `vagrant up` sin destruir:** Vagrant informó `Machine already provisioned. Run vagrant provision or use the --provision flag to force provisioning.` (por defecto el provisioner solo corre en la creación inicial).
- **Salida y error textual al ejecutar `vagrant provision` por segunda vez:**
  ```text
  ==> default: Running provisioner: shell...
      default: Running: inline script
      default: mkdir: cannot create directory ‘/opt/asl-p08’: File exists
  ```
- **Comportamiento de Vagrant ante el error:**
  A pesar de imprimir el error de `mkdir`, Vagrant terminó con **código de salida `0`** (`EXIT_CODE=0`) sin reportar falla, como si todo hubiera salido bien.
- **Explicación de las dos cosas:**
  1. **¿Por qué falló `mkdir`?** Porque un script de shell es **imperativo** (dice *qué hacer*: "creá este directorio"), no declarativo. La primera vez el directorio no existía y funcionó; la segunda vez ya existía y `mkdir` sin opciones falla.
  2. **¿Por qué Vagrant no lo notó?** Porque el bloque inline de shell no tiene `set -e` (no aborta ante el primer error). Después de que `mkdir` falla, el script continúa y ejecuta `echo "nacio el $(date -Is)" > /opt/asl-p08/partida.txt`, que termina con éxito (`exit 0`). Como Vagrant evalúa únicamente el código de salida del **último comando** del script, asume erróneamente que el aprovisionamiento fue exitoso.
- **Versión que rompe (no idempotente):**
  ```ruby
  config.vm.provision "shell", inline: <<-SHELL
    mkdir /opt/asl-p08
    echo "nacio el $(date -Is)" > /opt/asl-p08/partida.txt
  SHELL
  ```
- **Versión corregida (idempotente y segura ante errores — comprobada con `vagrant provision` sin errores, `exit 0`):**
  ```ruby
  config.vm.provision "shell", inline: <<-SHELL
    set -e
    mkdir -p /opt/asl-p08
    if [ ! -f /opt/asl-p08/partida.txt ]; then
      echo "nacio el $(date -Is)" > /opt/asl-p08/partida.txt
    fi
  SHELL
  ```
  *(Usar `mkdir -p` evita el error si el directorio ya existe; `set -e` garantiza que cualquier falla real detenga el script y le avise a Vagrant; y el `if [ ! -f ... ]` evita sobrescribir la fecha original de nacimiento si se vuelve a correr).*

---

## Paso 6: Que `cli1` le aplique el contrato de P07
- **Ingreso por SSH desde `cli1` a `srv2` (`192.168.100.20`):**
  Se guardó la llave pública de `cli1` (`~/.ssh/id_ed25519.pub`) en `~/p08/srv2/cli1.pub` (visible en `/vagrant/cli1.pub`) y se agregó a `~/.ssh/authorized_keys` de `vagrant` en `srv2`.
  - Verificación sin contraseña desde `cli1`:
    ```text
    $ ssh vagrant@192.168.100.20 hostname
    srv2
    ```
- **Inventario actualizado en `cli1` (`~/p07/inventario.ini`):**
  Se agregó una sola línea al grupo `[servidores]` sin tocar `contrato.yml`:
  ```ini
  [servidores]
  srv2 ansible_host=192.168.100.20 ansible_user=vagrant
  srv1 ansible_host=192.168.100.10
  cli1 ansible_connection=local

  [servidores:vars]
  ansible_user=sysadmin
  ansible_python_interpreter=/usr/bin/python3
  ```
- **Verificación de `ansible -m ping` sobre `srv2`:**
  ```text
  srv2 | SUCCESS => {
      "changed": false,
      "ping": "pong"
  }
  ```
- **Predicción antes de aplicar el playbook:**
  - `cli1` y `srv1`: `changed=0` (ya cumplen el contrato de P07).
  - `srv2`: `changed=2` (máquina nueva; debe crear `/opt/asl-p07` y copiar `/opt/asl-p07/healthcheck.sh` con permisos `0755`).
- **Salida real de `ansible-playbook -i inventario.ini contrato.yml --limit srv2`:**
  ```text
  PLAY [El chequeo queda instalado como lo acordamos] ****************************

  TASK [Gathering Facts] *********************************************************
  ok: [srv2]

  TASK [El directorio existe] ****************************************************
  changed: [srv2]

  TASK [El programa es el acordado, con sus permisos] ****************************
  changed: [srv2]

  PLAY RECAP *********************************************************************
  srv2                       : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
  ```
- **Comprobación independiente por SSH con `stat` (sin usar Ansible):**
  ```text
  $ ssh vagrant@192.168.100.20 "stat -c '%a %U:%G' /opt/asl-p07/healthcheck.sh"
  755 root:root
  ```

---

## Paso 7: El ciclo entero, de la nada al contrato cumplido
- **`Vagrantfile` con aprovisionamiento idempotente de la llave pública:**
  ```ruby
  config.vm.provision "shell", inline: <<-SHELL
    set -e
    mkdir -p /opt/asl-p08
    if [ ! -f /opt/asl-p08/partida.txt ]; then
      echo "nacio el $(date -Is)" > /opt/asl-p08/partida.txt
    fi
    install -d -m 0700 -o vagrant -g vagrant /home/vagrant/.ssh
    touch /home/vagrant/.ssh/authorized_keys
    grep -qxFf /vagrant/cli1.pub /home/vagrant/.ssh/authorized_keys ||
      cat /vagrant/cli1.pub >> /home/vagrant/.ssh/authorized_keys
    chown vagrant:vagrant /home/vagrant/.ssh/authorized_keys
    chmod 0600 /home/vagrant/.ssh/authorized_keys
  SHELL
  ```
- **Prueba de fuego cronometrada (de la nada al contrato cumplido sin tocar `srv2` a mano):**
  - `time vagrant destroy -f`: **`0m4,797s`**
  - `time vagrant up` (crea la VM e instala automáticamente `/vagrant/cli1.pub`): **`1m3,236s`**
  - `ssh vagrant@192.168.100.20 hostname` desde `cli1`: devolvió **`srv2`** sin pedir contraseña.
  - `time ansible-playbook -i inventario.ini contrato.yml --limit srv2`: **`0m3,117s`** (`ok=3`, `changed=2`, `failed=0`).
  - `stat -c '%a %U:%G' /opt/asl-p07/healthcheck.sh` por SSH: **`755 root:root`**.
- **Tiempo total medido vs Tiempo que costó armar `srv1`:**
  - **Ciclo completo de `srv2` (`vagrant up` + `ansible-playbook`):** **1 minuto y 6 segundos** (`1m6,35s`), completamente desatendido.
  - **Armar `srv1` desde cero:** varias horas repartidas a lo largo de múltiples clases (bajar ISO, instalador interactivo de Debian, red, usuarios, SSH, permisos y servicios a mano).

---

## Paso 8: Dónde no llega esto
1. **Riesgos de la box de un tercero (llave de fábrica y qué revisar):**
   En la salida de `vagrant up` aparece explícitamente:
   > `Vagrant insecure key detected. Vagrant will automatically replace this with a newly generated keypair for better security.`
   Las boxes públicas traen una llave privada conocida mundialmente que Vagrant reemplaza al crear la VM. Sin embargo, antes de conectar una box de terceros a una red de producción habría que auditar qué usuarios y contraseñas existen (`/etc/passwd`, `/etc/shadow`), qué reglas de `sudoers` trae (el usuario `vagrant` tiene `NOPASSWD: ALL` por defecto), qué servicios escuchan en red (`ss -tulpn`), los repositorios `apt` configurados y las actualizaciones de seguridad pendientes.
2. **Por qué `vagrant destroy` no reemplaza a un respaldo (relación con P05):**
   Vagrant y Ansible reconstruyen la **infraestructura y la configuración** (el "envase" y el software), pero **no recuperan los datos generados en producción** (bases de datos, archivos de usuarios, registros históricos de `/var/log/healthcheck.log`). Si se ejecuta `vagrant destroy` sin un respaldo externo como el de P05, los datos se pierden para siempre.
3. **Relectura de la tabla del Paso 0:**
   De las tres filas del Paso 0, **las tres siguen sin estar automatizadas por completo para `srv1`**: hoy logramos aprovisionar la máquina base (`srv2`) y desplegar la copia didáctica de `/opt/asl-p07/healthcheck.sh`, pero el esquema LVM (`/backup`), el `healthcheck.sh` real con su `cron`, el `node_exporter` de P06 y las reglas de usuarios/permisos de P04 todavía no están escritos en playbooks de Ansible. Para que ninguna fila diga "en ningún lado", habría que pasar toda esa configuración a playbooks/roles de Ansible versionados en Git.

---

## Preguntas de cierre

1. **El `Vagrantfile` tiene nueve líneas y describe una máquina entera. ¿Qué partes de `srv2` no están en esas nueve líneas y sin embargo existen? ¿Quién las decidió?**
   No están el sistema de archivos raíz ni el particionado del disco, la versión exacta del kernel de Linux, los paquetes preinstalados (como SSH y Python), el usuario `vagrant` con permisos de `sudo` sin contraseña, ni la configuración del primer adaptador de red NAT. Todo eso lo decidió **el autor de la box `debian/bookworm64`** y los valores por defecto de Vagrant/VirtualBox.

2. **En el paso 3 destruyeron la máquina sin pensarlo mucho. ¿Harían lo mismo con `srv1`? La diferencia entre las dos respuestas, ¿es sobre las máquinas o es sobre lo que tienen escrito?**
   No lo haríamos con `srv1`. La diferencia **no está en las máquinas en sí** (ambas son VMs de Debian 12 en VirtualBox), sino **en lo que tenemos escrito como código ejecutable**: `srv2` nace de un `Vagrantfile` + `contrato.yml` reproducibles en 1 minuto, mientras que `srv1` es un servidor armado a mano ("mascota" / *snowflake*) cuya reconstrucción dependería de memoria y bitácoras.

3. **Agregar `srv2` al laboratorio fue una línea en el inventario de P07. ¿Qué habría costado si `srv2` hubiera nacido como nació `srv1`?**
   Habría costado bajar la ISO, crear la VM en el asistente de VirtualBox, completar todas las pantallas del instalador de Debian, configurar manualmente las dos interfaces de red, crear usuarios, instalar SSH y Python, copiar llaves a mano y recién ahí aplicar la configuración: alrededor de 30 a 60 minutos de trabajo manual propenso a errores.

4. **La box la armó alguien que no conocen y se bajó de internet. Enumeren dos cosas concretas que podría tener adentro y que ustedes no revisaron.**
   1) Un usuario adicional con acceso root o una llave SSH extra oculta en `/root/.ssh/authorized_keys` (puerta trasera / *backdoor*).
   2) Un servicio, tarea de `cron` o binario modificado enviando telemetría o tráfico saliente a un servidor externo, o repositorios de paquetes alterados.

5. **El provisioner del paso 5 falló la segunda vez y el de Ansible nunca falla por repetirse. ¿Por qué la diferencia? Contesten con las palabras *qué hacer* y *qué tiene que valer*.**
   El provisioner de shell dice **qué hacer** (enfoque imperativo: "ejecutá `mkdir`"), por lo que si el directorio ya existe la acción choca y falla. En cambio, Ansible dice **qué tiene que valer** (enfoque declarativo: "el directorio debe existir con estos permisos"), por lo que primero verifica el estado actual y, si ya vale lo pedido, no hace nada y nunca falla al repetirse (idempotencia).

6. **Hoy `srv2` nació lista para que `cli1` la configure. Si mañana hubiera que levantar diez `srv2`, ¿qué parte del trabajo de hoy se repite diez veces y qué parte se hace una sola?**
   - **Se hace una sola vez:** descargar la box base, escribir el `Vagrantfile` (parametrizado en un bucle o plantilla), mantener el archivo `contrato.yml` y generar la llave SSH de `cli1`.
   - **Se repite diez veces:** la asignación de nombre e IP única para cada instancia (en el `Vagrantfile` y en el `inventario.ini`), la creación/arranque de cada VM y la aplicación del contrato sobre cada destino (aunque Ansible las configura a las diez con una sola orden).

7. **Si se les muriera `srv1` esta noche: ¿qué podrían reconstruir con archivos y qué no?**
   - **Se puede reconstruir con archivos:** una VM base Debian 12 en la red `lan-empresa` (con `Vagrantfile`), el acceso SSH desde `cli1`, y el contrato de `/opt/asl-p07/healthcheck.sh` (con `contrato.yml`), además de restaurar el `healthcheck` real desde el `.tar.gz` guardado en `cli1` en P05.
   - **No se puede reconstruir automáticamente con archivos:** la arquitectura LVM (`/dev/sdb`, VG `datos`, LV `respaldos`, `/etc/fstab`), la instalación de `prometheus-node-exporter` (P06), las configuraciones de usuarios/grupos y `sudoers` de P04, y cualquier dato o log generado después del último respaldo.
