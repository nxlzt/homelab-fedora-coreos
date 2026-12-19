# 3. Problemas comunes y su solución

| Síntoma | Causa | Solución |
|---|---|---|
| Tras reiniciar, `Permission denied (publickey)` | La configuración del live no se copió al disco | Pasarla con `coreos-installer install --ignition-file` y verificar en `/mnt/boot/ignition` antes de apagar |
| `Permission denied` en el live con la ISO personalizada | Un `Host *` en `~/.ssh/config` forzaba otra llave | `-i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes` o bloques `Host` específicos |
| `grep` da 0 en `iso ignition show` | La configuración va comprimida (gzip + base64) | Descomprimir con python antes del `grep` |
| `ls: Permission denied` en `/mnt/boot/ignition` | La carpeta es de root | Usar `sudo ls` |
| cAdvisor falla con `open //run/.containerenv` | Montar `/var/run` del host tapa el `/run` del contenedor | Quitar `Volume=/var/run:/var/run:ro` |
| `start-limit-hit` | Demasiados reinicios fallidos | `sudo systemctl reset-failed NOMBRE` |
| cAdvisor solo ve 1 serie por equipo (`id="/"`) | Namespace de cgroups propio | `--cgroupns=host`, montar `/sys/fs/cgroup`, `--docker_only=false` |
| Dashboard 14282 vacío | Con Podman no hay etiquetas `name` ni `image` | prometheus-podman-exporter y dashboard 21559 |
| Un contenedor no aparece en Grafana | Corre rootless y el exporter lee el socket de root | Migrarlo a Quadlet de sistema |
| `ls /run/podman/podman.sock` da Permission denied | `/run/podman` es de root | Usar `sudo ls` |
| Grafana "Unable to connect" al inicio | Aún estaba arrancando | Esperar y probar con `curl -sI http://IP:3000/login` |

El error de Grafana sobre el plugin `elasticsearch` en el log (no puede actualizar un plugin incluido) es inofensivo.
