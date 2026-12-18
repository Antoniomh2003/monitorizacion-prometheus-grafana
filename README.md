# Guía Completa de Monitorización con Prometheus, Exporters, OPNsense y Grafana

Esta guía documenta la arquitectura, IPs, puertos, instalación y configuración completa del entorno de monitorización compuesto por **Sevilla** (servidor central de monitorización), **Hanoi** (servidor web Linux con Nginx) y **Roma** (firewall OPNsense / FreeBSD), incluyendo la resolución del problema de red con OPNsense y la configuración de alertas en Grafana con Telegram.

---

## 1. Arquitectura y Resumen de Infraestructura

Todos los equipos se encuentran en la red `172.26.0.0/16` (gateway `172.26.0.1`).

![Esquema de arquitectura de monitorización](img/esquema-arquitectura.png)

| Rol / Servidor | Hostname | Sistema Operativo / Kernel | IP e Interfaz | Servicios y Exporters | Puertos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sevilla** (Central) | `PCXXX` | Ubuntu Linux (`7.0.0-48-generic`) | `172.26.19.255/16` (`eno1`, DHCP) | `prometheus` (`2.53.5`), `grafana-server` (`13.4.0`), `prometheus-node-exporter` (`1.10.2`), `prometheus-blackbox-exporter` (`0.26.0`) | `9090` (Prometheus), `3000` (Grafana), `9100` (Node), `9115` (Blackbox) |
| **Hanoi** (Web) | `Hanoi` | Linux LXC Proxmox (`6.8.12-29-pve`) | `172.26.2.58/16` (`eth0`) | Nginx, `prometheus-node-exporter` (`1.9.0`), `prometheus-nginx-exporter` (`1.4.1`) | `80` (Nginx), `9100` (Node), `9113` (Nginx Exporter) |
| **Roma** (Firewall) | `OPNsense` | FreeBSD `15.1-RELEASE-p8` | `172.26.24.194/16` (`vtnet0`/LAN, DHCP) y `vtnet1`/WAN | Web UI OPNsense, plugin `os-node_exporter` (`1.11.0`) | `80`/`443` (Web UI), `9100` (Node Exporter) |

> [!IMPORTANT]
> **Nota sobre direcciones IP por DHCP:** tanto **Sevilla** (`172.26.19.255`) como **Roma** (`172.26.24.194`) obtienen IP por DHCP en `172.26.0.0/16`. Si tras un reinicio cambia la IP de Roma, habrá que actualizar su IP en `/etc/prometheus/prometheus.yml`. Si cambia la IP de Sevilla y el datasource de Grafana apunta a `http://172.26.19.255:9090`, conviene cambiarlo a `http://localhost:9090` para evitar fallos de conexión locales.

---

## 2. Servidor 1: Sevilla (Prometheus, Blackbox Exporter, Node Exporter y Grafana)

Sevilla actúa como servidor de recolección (**Prometheus**), sondas HTTP (**Blackbox Exporter**), monitorización de sí mismo (**Node Exporter**) y visualización (**Grafana**).

### 2.1. Instalación de paquetes en Ubuntu/Debian

```bash
# Prometheus, Node Exporter y Blackbox Exporter
sudo apt update
sudo apt install -y prometheus prometheus-node-exporter prometheus-blackbox-exporter

# Grafana (repositorio oficial APT)
sudo apt install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafanalabs.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
```

Habilitar e iniciar todos los servicios:

```bash
sudo systemctl enable --now prometheus
sudo systemctl enable --now prometheus-node-exporter
sudo systemctl enable --now prometheus-blackbox-exporter
sudo systemctl enable --now grafana-server
```

### 2.2. Configuración de Prometheus (`/etc/prometheus/prometheus.yml`)

Configuración activa con `scrape_interval: 15s` y los 5 jobs (`sevilla-node`, `hanoi-node`, `hanoi-nginx`, `hanoi-blackbox-http` y `roma-firewall`):

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'sevilla-node'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'hanoi-node'
    static_configs:
      - targets: ['172.26.2.58:9100']

  - job_name: 'hanoi-nginx'
    static_configs:
      - targets: ['172.26.2.58:9113']

  - job_name: 'hanoi-blackbox-http'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
        - http://172.26.2.58
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115

  - job_name: 'roma-firewall'
    static_configs:
      - targets: ['172.26.24.194:9100']
```

![Configuración de /etc/prometheus/prometheus.yml](img/prometheus-yml.png)

Validar sintaxis y reiniciar Prometheus tras cualquier cambio:

```bash
sudo promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

### 2.3. Configuración de Blackbox Exporter (`/etc/prometheus/blackbox.yml`)

Para la sonda HTTP contra Hanoi se utiliza el módulo `http_2xx` forzado a IPv4:

```yaml
modules:
  http_2xx:
    prober: http
    http:
      preferred_ip_protocol: "ip4"
```

---

## 3. Servidor 2: Hanoi (Linux LXC + Nginx + Exporters)

En **Hanoi** (`172.26.2.58`) se monitorizan tanto los recursos del sistema como el servidor web Nginx.

### 3.1. Node Exporter (puerto `9100`)

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

> **Nota técnica sobre LXC en Proxmox:** al ejecutarse Hanoi dentro de un contenedor LXC sobre Proxmox, `node_disk_*` expone decenas de volúmenes `dm-*` del host Proxmox. Por ello, en su dashboard no se muestran métricas de `node_disk_*` sin filtrar y se utiliza `node_filesystem_*` para el uso del disco `/`.

### 3.2. Nginx `stub_status` y `prometheus-nginx-exporter` (puerto `9113`)

Para que `prometheus-nginx-exporter` pueda leer las conexiones y peticiones de Nginx, primero hay que habilitar el módulo `stub_status` en Nginx (escuchando en local, por ejemplo en `127.0.0.1:8080/stub_status`):

```nginx
# /etc/nginx/conf.d/stub_status.conf
server {
    listen 127.0.0.1:8080;
    server_name localhost;

    location /stub_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

Recargar Nginx y comprobar que responde:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -s http://127.0.0.1:8080/stub_status
```

Instalar y configurar `prometheus-nginx-exporter` apuntando al `stub_status`:

```bash
sudo apt install -y prometheus-nginx-exporter
```

En `/etc/default/prometheus-nginx-exporter` (o en la unidad systemd del exporter), indicar el endpoint de `stub_status`:

```bash
ARGS="-nginx.scrape-uri=http://127.0.0.1:8080/stub_status"
```

Habilitar y verificar el servicio en el puerto `9113`:

```bash
sudo systemctl enable --now prometheus-nginx-exporter
curl -s http://127.0.0.1:9113/metrics | grep -E 'nginx_up|nginx_http_requests_total'
```

### 3.3. Sonda HTTP externa (Blackbox desde Sevilla)

No requiere agente adicional en Hanoi: **Sevilla** consulta `http://172.26.2.58` (puerto `80`) a través de `prometheus-blackbox-exporter` (`127.0.0.1:9115`), generando métricas como `probe_success`, `probe_http_status_code` y `probe_duration_seconds`.

---

## 4. Servidor 3: Roma (OPNsense / FreeBSD)

**Roma** (`172.26.24.194`) es un firewall **OPNsense** sobre FreeBSD.

### 4.1. Acceso e instalación del plugin `os-node_exporter`

1. Acceder al panel web: `https://172.26.24.194/` (credenciales por defecto de instalación: usuario `root`, contraseña `opnsense`).
2. Ir a **System → Firmware → Plugins**, buscar **`os-node_exporter`** e instalarlo.

### 4.2. Configuración de `Services → Prometheus Exporter`

Por defecto los colectores vienen desactivados, por lo que si no se marcan, Prometheus solo recibe métricas Go básicas (`go_*`) y faltan CPU, RAM, disco y red.

Configuración aplicada en **Services → Prometheus Exporter**:
- **Enabled:** marcado (`1`)
- **Listen Address:** `0.0.0.0`
- **Listen Port:** `9100`
- **Colectores activados:** `cpu`, `filesystem`, `loadavg`, `meminfo`, `netdev`, `time`, `devstat` (`exec`, `interrupts`, `ntp` y `zfs` desactivados).
- Pulsar **Save** y verificar que el servicio figura como **running**.

### 4.3. Configuración crítica del Firewall (`LAN`) y solución al timeout

#### Problema observado
Aunque el servicio `node_exporter` estaba corriendo en `0.0.0.0:9100` y existía una regla de permiso para el puerto `9100`, Prometheus mostraba:

`roma-firewall -> http://172.26.24.194:9100/metrics : down (context deadline exceeded)`

Las causas fueron:
1. La IP `172.26.24.194/16` pertenece a la interfaz **`LAN` (`vtnet0`)**, configurada por DHCP con gateway `172.26.0.1`.
2. Al tener gateway en `LAN`, `pf` en OPNsense añade automáticamente **`reply-to (vtnet0 172.26.0.1)`** a las reglas `pass` de `vtnet0`. Esto hacía que las respuestas TCP de vuelta hacia Sevilla (`172.26.19.255`, en la misma subred `/16`) salieran hacia el router `172.26.0.1` en vez de responder directamente en capa 2 (motivo por el cual incluso `ping` devolvía `ttl=63` y `172.26.0.1` descartaba el tráfico asimétrico del puerto `9100`; el panel web `80`/`443` funcionaba porque las reglas *anti-lockout* no llevan `reply-to`).
3. Además, la regla del puerto `9100` tenía una secuencia (`111`) posterior a `Default allow LAN to any rule` (secuencia `1`), de modo que los paquetes coincidían antes con `Default allow LAN to any rule` (que también tenía `reply-to`).

#### Solución aplicada en **Firewall → Rules → LAN**
1. Mover `Default allow LAN to any rule` a la secuencia **`10`**.
2. Configurar la regla **`Prometheus node_exporter`** con:
   - **Action:** `Pass` (`Quick` activado)
   - **Interface:** `LAN`
   - **Direction:** `In`
   - **TCP/IP Version:** `IPv4`
   - **Protocol:** `TCP`
   - **Source:** `any` (o `LAN net` / `172.26.0.0/16` para soportar cambios DHCP)
   - **Destination:** `This Firewall` (`(self)`)
   - **Destination port range:** `9100`
   - **Sequence:** `1` (por encima de `Default allow LAN to any rule`)
   - **Disable reply-to:** activado (`disablereplyto = 1`, para que `pf` responda directamente por L2 sin pasar por `172.26.0.1`)
3. Pulsar **Apply changes** para recargar `pf`.

### 4.4. Diferencias de métricas entre FreeBSD (OPNsense) y Linux

`node_exporter` en FreeBSD expone nombres distintos a los de Linux para memoria y disco:
- **RAM usada (%) en FreeBSD:**
  `(1 - ((node_memory_free_bytes + node_memory_inactive_bytes + node_memory_cache_bytes) / node_memory_size_bytes)) * 100`
  *(Linux usa `node_memory_MemAvailable_bytes` y `node_memory_MemTotal_bytes`)*.
- **I/O de disco en FreeBSD:**
  `node_devstat_bytes_total{device!="pass0",type="read|write"}` *(Linux usa `node_disk_read_bytes_total` / `node_disk_written_bytes_total`)*.
- **Sistema de archivos `/`:** UFS (`/dev/gpt/rootfs`).
- **Interfaces de red:** `vtnet0` (LAN) y `vtnet1` (WAN).

---

## 5. Configuración de Grafana

### 5.1. Acceso y Data Source

- **URL:** `http://localhost:3000` (o `http://172.26.19.255:3000`)
- **Credenciales por defecto de Grafana:** usuario `admin`, contraseña `admin` (en este equipo ya fue cambiada tras el primer inicio de sesión).
  - Si alguna vez necesitas restablecerla desde terminal:
    ```bash
    sudo grafana-cli admin reset-admin-password <nueva_contraseña>
    ```
- **Data Source configurado (**Connections → Data sources**):**
  - **Nombre:** `prometheus` (`uid: ag7j7lfhal98gf`, marcado como **Default**)
  - **Tipo:** `Prometheus`
  - **URL:** `http://172.26.19.255:9090` *(recomendable cambiar a `http://localhost:9090` si la IP DHCP de Sevilla cambia)*.

### 5.2. Configuración de Alertas con Telegram

#### 1) Creación del bot en Telegram (`@BotFather`)
1. En Telegram, buscar **`@BotFather`** y enviar `/newbot`.
2. Indicar un nombre y un nombre de usuario terminado en `bot`.
3. Guardar el token devuelto (`<TU_BOT_API_TOKEN>`).

#### 2) Obtención del `Chat ID`
1. Abrir el chat con el bot recién creado, pulsar **Iniciar** (`/start`) y enviarle un mensaje (por ejemplo, `hola`).
2. Consultar las actualizaciones desde terminal:
   ```bash
   curl -s "https://api.telegram.org/bot<TU_BOT_API_TOKEN>/getUpdates"
   ```
   *(Si `result` aparece vacío `[]`, falta enviar un mensaje previo al bot.)*
3. Localizar `"chat":{"id":...}` en la respuesta JSON y anotar el identificador (`<TU_CHAT_ID>`).

#### 3) Configuración del Contact Point y Política en Grafana
1. En **Alerting → Contact points → + Create contact point**:
   - **Name:** `Telegram`
   - **Integration:** `Telegram`
   - **BOT API Token:** `<TU_BOT_API_TOKEN>`
   - **Chat ID:** `<TU_CHAT_ID>`
2. Pulsar **Test → Send test notification** para verificar que llega el mensaje de prueba a Telegram y guardar (**Save contact point**).
3. En **Alerting → Notification policies**, editar la **Default policy** y seleccionar **`Telegram`** como **Default contact point**.

#### 4) Creación de una regla de alerta (**Alerting → Alert rules → + New alert rule**)
Ejemplo de regla para detectar caída de cualquiera de los servidores o exporters monitorizados:
- **Name:** `Servidor caído`
- **Query (datasource `prometheus`):** métrica `up` (en modo *Builder* o *Code*)
- **Alert condition (`WHEN QUERY`):** **`IS BELOW`** **`1`**
- **Folder:** crear o seleccionar carpeta (p. ej. `Alertas`)
- **Evaluation behavior:** grupo de evaluación cada `30s` o `1m`, *Pending period* en `None` (o `1m`) y *Keep firing for* en `None` (`0s`)
- **Configure notifications → Contact point:** `Telegram`
- Pulsar **Save rule and exit**.

#### 5) Comprobación de la alerta (`[FIRING]` y `[RESOLVED]`)
1. Parar temporalmente un exporter (por ejemplo, en Sevilla):
   ```bash
   sudo systemctl stop prometheus-node-exporter
   ```
2. Esperar un ciclo de evaluación (`30s`–`1m`): en **Alerting → Alert rules** la regla pasará a **`Firing`** y llegará la notificación **`[FIRING]`** a Telegram.
3. Volver a iniciar el servicio:
   ```bash
   sudo systemctl start prometheus-node-exporter
   ```
4. En el siguiente ciclo de evaluación volverá a **`Normal`** y llegará la notificación **`[RESOLVED]`** a Telegram.

---

## 6. Comandos de Verificación y Troubleshooting

### Comprobación de servicios y puertos en Sevilla

```bash
# Estado de servicios
systemctl status prometheus grafana-server prometheus-node-exporter prometheus-blackbox-exporter --no-pager

# Puertos escuchando (3000, 9090, 9100, 9115)
ss -tln | grep -E '3000|9090|9100|9115'

# Salud de Prometheus y Grafana
curl -s http://localhost:9090/-/healthy
curl -s http://localhost:3000/api/health
```

### Comprobación de cada exporter desde Sevilla

```bash
# Sevilla (local)
curl -s -o /dev/null -w "Sevilla node: %{http_code}\n" http://localhost:9100/metrics

# Hanoi (node_exporter, nginx_exporter y sonda blackbox)
curl -s -o /dev/null -w "Hanoi node: %{http_code}\n" http://172.26.2.58:9100/metrics
curl -s -o /dev/null -w "Hanoi nginx: %{http_code}\n" http://172.26.2.58:9113/metrics
curl -s -o /dev/null -w "Hanoi blackbox: %{http_code}\n" "http://127.0.0.1:9115/probe?module=http_2xx&target=http://172.26.2.58"

# Roma (OPNsense node_exporter)
curl -s -o /dev/null -w "Roma firewall: %{http_code}\n" http://172.26.24.194:9100/metrics
```

### Ver el estado de todos los targets en Prometheus

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -c "
import sys, json
for t in json.load(sys.stdin)['data']['activeTargets']:
    print(f\"{t['labels']['job']} -> {t['scrapeUrl']} : {t['health']} ({t.get('lastError','')})\")
"
```

### Diagnóstico rápido de errores frecuentes

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `context deadline exceeded` (timeout) en un target | Firewall bloqueando el puerto o `reply-to` desviando la respuesta (caso OPNsense) | Abrir puerto TCP correspondiente en el firewall y, en OPNsense sobre interfaz con gateway, activar **Disable reply-to** y colocar la regla por encima de la regla por defecto. |
| `connection refused` | El exporter no está arrancado o escucha solo en `127.0.0.1` | Iniciar el servicio (`systemctl start ...`) y configurar la dirección de escucha en `0.0.0.0`. |
| Target cambia de IP tras reiniciar | Asignación por DHCP en `172.26.0.0/16` | Comprobar la nueva IP (`ip a`), actualizar `/etc/prometheus/prometheus.yml` y reiniciar `prometheus`. |
| Panel en Grafana sin datos (`No data`) en Roma | Colectores de `os-node_exporter` desactivados o métrica de Linux en lugar de FreeBSD | Activar los colectores en **Services → Prometheus Exporter** y usar `node_memory_size_bytes` / `node_devstat_bytes_total` para FreeBSD. |

---

## 7. Pruebas de Estrés

### 7.1. Prueba de estrés a Roma (OPNsense)

Se lanzó una prueba de carga HTTPS con **ApacheBench (`ab`)** desde Sevilla (`PCXXX`) contra la interfaz web de OPNsense (`https://172.26.24.194/`), ejecutando **1500 peticiones** con **10 conexiones concurrentes**:

```bash
ab -n 1500 -c 10 https://172.26.24.194/
```

![Comando de prueba de estrés contra Roma (OPNsense)](img/estres-roma-comando.png)

En el dashboard **Roma - Firewall OPNsense** de Grafana se observa claramente el impacto de la prueba: subida de **Uso de CPU** (`user`), aumento del **tráfico de red** en `vtnet0` (`RX` y `TX`), incremento en la **escritura de disco** (`da0`) y pico en la **carga del sistema (`Load Average 1m`)**:

![Evidencia en Grafana - Roma Firewall OPNsense](img/estres-roma-grafana.png)

### 7.2. Prueba de estrés a Hanoi (Linux LXC + Nginx)

Se ejecutó **`stress-ng`** directamente en **Hanoi** (`root@Hanoi`) generando carga sobre **2 workers de CPU** y **512 MB de memoria RAM** durante **60 segundos**:

```bash
stress-ng --cpu 2 --vm 1 --vm-bytes 512M --timeout 60s --metrics-brief
```

![Comando de prueba de estrés en Hanoi](img/estres-hanoi-comando.png)

En el dashboard **Hanoi - Servidor Linux y Nginx** de Grafana se refleja el impacto de la prueba: el **Uso de RAM** sube hasta el `97.6%`, el **Uso de CPU** alcanza el `8.4%`, la **Latencia HTTP** medida por Blackbox repunta hasta `5.019 ms` y aumenta la **Carga del Sistema (`Load Average 1m`)**:

![Evidencia en Grafana - Hanoi Servidor Linux y Nginx](img/estres-hanoi-grafana.jpg)
