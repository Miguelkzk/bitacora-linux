# Bitácora P06 — "Mostrame qué pasó anoche"

## Punto 1: Dónde va cada cosa, y por qué
**Pregunta:** Si el recolector corriera en `srv1` y `srv1` se queda sin memoria y deja de responder, ¿qué podrías averiguar después sobre lo que pasó?
**Respuesta:** Absolutamente nada. Si el recolector está en la misma máquina que colapsa, el recolector también se cae y perdemos el acceso a la historia. Es la misma idea que guardar el backup en el mismo disco que se puede romper. Por eso el vigilante nunca vive en la máquina vigilada.

## Punto 2: `srv1` publica sus números
Se instaló `prometheus-node-exporter` en `srv1` (puerto `9100`) y se verificó conectividad desde `cli1` (`ping 192.168.100.10`).

Métricas reconocidas de la práctica 4:
1. `node_load1` (Representa la carga promedio del sistema en el último minuto, equivalente a lo que muestra el comando `top`).
2. `node_memory_MemAvailable_bytes` (La memoria disponible que devolvía el comando `free`).
3. `node_cpu_seconds_total` (El tiempo acumulado que gasta el procesador en cada estado, como `iowait`, similar a lo que mostraba `vmstat`).

## Punto 3: `cli1` pregunta y guarda
Se instaló `prometheus` en `cli1`, se editó `/etc/prometheus/prometheus.yml` para apuntar al destino `192.168.100.10:9100`, se validó la sintaxis con `promtool check config` (`SUCCESS`), se reinició el servicio y se comprobó que ambos targets respondieron `"health":"up"`:

```text
"scrapeUrl":"http://192.168.100.10:9100/metrics"
"health":"up"
"scrapeUrl":"http://localhost:9090/metrics"
"health":"up"
```

## Punto 4: Ver los gráficos
Se configuró el reenvío de puertos en VirtualBox desde la máquina anfitriona (`localhost:9190` $\rightarrow$ `cli1:9090`) mediante `VBoxManage controlvm cli1 natpf1 "prom,tcp,127.0.0.1,9190,,9090"`, accediendo a la interfaz web de Prometheus en `http://localhost:9190` para graficar métricas en tiempo real e históricas.

## Punto 5: Encontrar un incidente que ya terminó
Se ejecutó el escenario de incidente en `srv1` y luego se analizó el gráfico en Prometheus:
- **¿A qué hora empezó?:** ~23:00 UTC
- **¿A qué hora terminó?:** ~23:15 UTC
- **¿Qué recurso se saturó?:** El disco (I/O). El procesador quedó bloqueado esperando operaciones de entrada/salida (`iowait`). La carga del sistema (`node_load1`) subió en paralelo por la cola de procesos bloqueados esperando al disco.
- **¿Cuánto llegó a valer?:** El `iowait` alcanzó picos de **~87%**, `node_load1` llegó a **~2.4**, mientras que la memoria disponible (`node_memory_MemAvailable_bytes`) se mantuvo estable en **~1.7 GB** libres.
- **Consulta exacta:** `rate(node_cpu_seconds_total{mode="iowait"}[1m]) * 100`

## Punto 6: Por qué `rate()` y no el número suelto
**Pregunta:** ¿Qué pasaría si se leyera el número suelto para decidir si hay un problema?
**Respuesta:** Sería muy complicado a simple vista. Lo único que se podría analizar es qué tan inclinada es la línea (la pendiente) para ver "qué tan rápido" sube, pero al ser un contador acumulativo siempre va a estar subiendo. Además, sería imposible configurar una alarma automática por umbral (ej: "avisame si supera 80"), porque al acumular segundos desde el arranque, tarde o temprano siempre superará cualquier valor simplemente por el paso del tiempo. Por eso se usa `rate()`, que calcula la derivada (velocidad de cambio por segundo en una ventana de tiempo).

## Punto 7: Qué le falta a esto
Limitaciones actuales para ser un monitoreo de producción:
1. **Nadie avisa (hay que estar mirando la pantalla):** De nada sirve automatizar la recolección si seguimos dependiendo de un humano mirando los gráficos todo el día para darse cuenta de una falla. Falta un sistema automático de alertas que avise al superar ciertos umbrales.
2. **El recolector vive en una sola máquina (`cli1`):** Falta redundancia. Si `cli1` se rompe, perdemos todos los gráficos y todo el historial.
3. **Si `cli1` se apaga, esos minutos se pierden:** Como `cli1` es una máquina cliente que puede apagarse, el recolector deja de preguntar y quedan "huecos" irrecuperables en la historia. Se necesitaría un servidor de monitoreo dedicado encendido 24/7.

## Preguntas de cierre

**1. El gerente preguntó qué pasó el martes a las cuatro. Con lo que armaste hoy, ¿desde qué momento vas a poder contestarle esa pregunta, y por qué no antes?**
Solo se le va a poder contestar preguntas sobre incidentes que ocurran **a partir de ahora**, ya que recién ahora empezamos a recolectar y almacenar datos con marca de tiempo en Prometheus. Lo que no se guardó antes simplemente no existe: no hay forma de reconstruir el pasado si nadie estuvo midiendo y guardando métricas en ese instante.

**2. El exportador de `srv1` no fue configurado para hablar con `cli1`: ni siquiera sabe que existe. ¿Qué ventaja operativa tiene eso cuando hay veinte servidores?**
Es una gran ventaja de escalabilidad (modelo *pull*): los servidores monitoreados son completamente pasivos y no necesitan configuración de red hacia el recolector. Con 20 servidores, no hace falta configurar 20 veces la IP del servidor de monitoreo en cada uno; basta con instalar el exportador estándar y centralizar la lista de destinos en un único archivo (`prometheus.yml`). Además, si cambiamos el servidor de monitoreo o agregamos un segundo recolector por redundancia, no hay que tocar ni reiniciar ninguno de los 20 servidores.

**3. El recolector vive en `cli1`. Nombrá un incidente concreto en el que ese armado no te va a poder explicar nada, y qué harías distinto.**
Si la máquina cliente `cli1` estaba apagada, sin red o rota durante la noche mientras `srv1` se cayó o se saturó, no va a quedar registrado ningún dato del incidente. Para solucionarlo, el recolector debe vivir en un servidor dedicado de monitoreo encendido 24/7 y con alta disponibilidad.

**4. Hoy hay que estar mirando la pantalla para enterarse. ¿Qué pieza falta, y en qué se parece al problema de P02 donde el respaldo fallaba y nadie leía el aviso?**
Falta un **sistema de alertas automáticas** (como *Alertmanager* en el ecosistema Prometheus) que evalúe reglas/umbrales (ej: "CPU o `iowait` > 80% por más de 2 minutos") y envíe notificaciones activas por correo, Slack o mensajería. Se parece al problema de P02 porque en ambos casos la herramienta registra el problema, pero si el aviso queda guardado en silencio esperando que un humano mire la pantalla o el log, nadie se entera hasta que el daño ya está hecho.
