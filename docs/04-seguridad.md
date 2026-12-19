# 4. Seguridad y buenas prácticas

## Rootless o root

Rootless es más seguro: si alguien escapa del contenedor, queda como usuario normal. La contraparte es que el exporter no lo ve sin un segundo exporter con el socket del usuario. Root está bien para servicios internos en red local si el proceso corre con `User=` no root y capacidades reducidas.

## Los contenedores más delicados

`podman-exporter` (monta el socket de root) y cAdvisor (`--privileged`, SELinux desactivado). No exponerlos.

## Lista de revisión para cada contenedor nuevo

- Versión fija de la imagen (evitar `:latest`).
- Rutas absolutas.
- `:Z` en los volúmenes de datos.
- Puerto único.
- `User=` distinto de root.
- `DropCapability=ALL` y `NoNewPrivileges=true`.
- Límites de memoria y de procesos.
- Respaldo de los datos.

`ReadOnly=true` con `Tmpfs=/tmp` endurece más, pero puede romper aplicaciones que escriben fuera del volumen. Conviene probarlo aparte.

## Secretos

No subir a GitHub el hash de contraseña, la ISO personalizada (lo contiene) ni llaves privadas.

## Exponer un servicio mediante VPS y WireGuard (plan, no implementado)

```
Internet -> VPS (IP pública) -> túnel WireGuard -> PC en casa
```

- La PC abre el túnel hacia la VPS (saliente): el router no abre puertos, la IP de casa no se publica y funciona incluso con CGNAT.
- En la PC, permitir por el túnel solo el puerto del servicio, para que si comprometen la VPS no lleguen a Grafana, Prometheus ni SSH.
- `AllowedIPs` mínimos (`/32`), `PersistentKeepalive = 25` y una pareja de llaves por equipo.
- En la VPS solo el puerto del servicio, `51820/udp` y SSH por llave. En Oracle Cloud hay que abrir los puertos en la Security List **y** dentro del sistema (iptables).
- Tratar la VPS como equipo no confiable. El servicio publicado sigue siendo público, así que debe estar actualizado.
