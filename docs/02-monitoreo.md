# 2. Monitoreo con Prometheus y Grafana

Cada servicio es un archivo `.container` (Quadlet). Se copia a `/etc/containers/systemd/` y se activa con `daemon-reload`.

## 2.1 Exporters (en todas las PCs)

Los archivos están en `monitoring/quadlet/`: `node-exporter`, `cadvisor` y `podman-exporter`.

```bash
for IP in IP_PC1 IP_PC2; do
  scp $SSHO monitoring/quadlet/{node-exporter,cadvisor,podman-exporter}.container core@$IP:/tmp/
  ssh $SSHO core@$IP 'sudo install -m 0644 /tmp/node-exporter.container /tmp/cadvisor.container /tmp/podman-exporter.container /etc/containers/systemd/ && sudo systemctl enable --now podman.socket && sudo systemctl daemon-reload && sudo systemctl start node-exporter cadvisor podman-exporter'
done
```

Comprobar que publican métricas:

```bash
curl -s http://IP_PC1:9100/metrics | head -3
curl -s http://IP_PC1:8081/metrics | head -3
curl -s http://IP_PC1:9882/metrics | grep '^podman_container_info' | cut -c1-200
```

## 2.2 Prometheus y Grafana (solo en el equipo de monitoreo)

1. Copiar `monitoring/prometheus/prometheus.yml` a `/etc/prometheus/prometheus.yml` y ajustar las IPs.
2. Copiar `monitoring/grafana/datasource.yml` a `/etc/grafana/provisioning/datasources/prometheus.yml`.
3. Instalar y arrancar:

```bash
ssh $SSHO core@IP_MONITOREO 'sudo install -m 0644 /tmp/prometheus.container /tmp/grafana.container /etc/containers/systemd/ && sudo systemctl daemon-reload && sudo systemctl start prometheus grafana'
curl -s http://IP_MONITOREO:9090/-/ready
```

La primera vez Grafana tarda un poco en arrancar. Si el navegador dice "Unable to connect", esperar un minuto.

Entrar en `http://IP_MONITOREO:3000` (`admin` / `admin`, cambiar la contraseña de inmediato). En `http://IP_MONITOREO:9090/targets` todos los objetivos deben aparecer en **UP**.

## 2.3 Dashboards

- **1860** (Node Exporter Full): CPU, RAM, disco y red de cada PC, con selector de equipo.
- **21559** (Podman Exporter): contenedores con nombre, imagen, CPU y memoria.
- **14282** (cAdvisor para Docker) sale vacío con Podman, porque no hay etiquetas de nombre ni imagen.

Panel propio con cAdvisor (CPU y memoria por servicio; agregar los propios a la lista):

```
sum by (host, service) (label_replace(rate(container_cpu_usage_seconds_total{id=~"/system.slice/(node-exporter|cadvisor|prometheus|grafana|podman-exporter)\\.service"}[2m]), "service", "$1", "id", "/system.slice/(.+)\\.service"))

sum by (host, service) (label_replace(container_memory_working_set_bytes{id=~"/system.slice/(node-exporter|cadvisor|prometheus|grafana|podman-exporter)\\.service"}, "service", "$1", "id", "/system.slice/(.+)\\.service"))
```

Unidades: CPU en `Percent (0.0-1.0)`, memoria en `bytes (IEC)`. Leyenda: `{{host}} / {{service}}`.

## 2.4 Contenedores propios

El exporter de Podman solo ve contenedores que corren como **root**. Uno lanzado como usuario normal (rootless) no aparece en Grafana. Para verlo hay que definirlo en `/etc/containers/systemd/` (ver `monitoring/quadlet/contenedor-propio.container.example`).

Al pasar de rootless a root:

- `UserNS=keep-id` se quita y se reemplaza por `User=` y `Group=`.
- `%h` se cambia por la ruta absoluta (`/var/home/core/...`).
- `[Install]` solo se agrega si debe arrancar al encender el equipo.

Uso diario:

```bash
sudo systemctl daemon-reload
sudo systemctl start NOMBRE
sudo systemctl stop NOMBRE
sudo journalctl -u NOMBRE -n 30 --no-pager
```

## 2.5 Herramientas de consola

El sistema base es de solo lectura, así que no se usa `dnf`:

```bash
ssh pc-1 'sudo rpm-ostree install fzf ripgrep ncdu zoxide'
ssh pc-1 'sudo rpm-ostree apply-live'   # o reiniciar
```

## 2.6 Comandos de uso diario

```bash
ssh pc-1 'sudo podman ps --format "{{.Names}} {{.Status}}"'
ssh pc-1 'systemctl is-active node-exporter cadvisor podman-exporter'
ssh pc-1 'sudo journalctl -u cadvisor --no-pager -n 30'
sudo systemctl reset-failed NOMBRE    # si quedó bloqueado por start-limit-hit
```
