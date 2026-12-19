# HomeLab con Fedora CoreOS

Instalar Fedora CoreOS en varias PCs **sin teclado ni monitor**, todo por SSH desde un equipo de control, y dejar un monitoreo centralizado con Prometheus y Grafana.

Está basado en un montaje real de dos PCs administradas desde una tercera. Aquí todo está en versión genérica: solo hay que cambiar nombres e IPs por los propios.

## Qué se logra

- Fedora CoreOS instalado en disco en varias PCs, con la misma llave SSH.
- Métricas de cada equipo (CPU, memoria, disco, red y contenedores) en un solo lugar.
- Todo corre en contenedores Podman, administrados con Quadlet. No se instala nada en el sistema base.

## Cómo está armado

| Equipo | Rol |
|---|---|
| Control | Administra todo por SSH |
| pc-1 | Exporters (envían métricas) |
| pc-2 | Exporters, Prometheus y Grafana |

| Servicio | Puerto |
|---|---|
| node_exporter | 9100 |
| cAdvisor | 8081 |
| podman-exporter | 9882 |
| Prometheus | 9090 |
| Grafana | 3000 |

> CoreOS no trae firewall activo. Estos puertos quedan abiertos en la red local, por lo que **no conviene exponerlos a internet**.

## Contenido del repositorio

```
ignition/                 Plantilla de configuración con la llave SSH
monitoring/quadlet/       Archivos .container de cada servicio
monitoring/prometheus/    Configuración de Prometheus
monitoring/grafana/       Fuente de datos de Grafana
docs/                     Guías paso a paso
```

## Guías

1. [Instalación por SSH](docs/01-instalacion.md)
2. [Monitoreo con Prometheus y Grafana](docs/02-monitoreo.md)
3. [Problemas comunes y su solución](docs/03-problemas-comunes.md)
4. [Seguridad y buenas prácticas](docs/04-seguridad.md)

## La idea clave

La configuración que se usa al arrancar desde la USB **no se guarda sola en el disco**. Hay que pasarla de forma explícita durante la instalación (`--ignition-file`). Si no se hace, al primer reinicio no habrá acceso al equipo. La guía de instalación incluye una verificación para confirmarlo antes de apagar.

## Un aviso importante

Si copias este proyecto, no publiques nunca tu ISO personalizada, tu `config.ign`, el hash de contraseña ni tus llaves privadas. El `.gitignore` ya cubre lo más común.

# homelab-fedora-coreos
