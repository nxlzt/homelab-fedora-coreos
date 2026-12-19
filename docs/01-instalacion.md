# 1. Instalación por SSH

Todo se hace desde el equipo de control. No hace falta teclear en las PCs destino.

## 1.1 Configuración con la llave SSH

Copiar `ignition/config.bu.example` como `config.bu` y completar la llave pública y el hash.

El hash sirve como respaldo para entrar por consola local (CoreOS no permite contraseñas por SSH). Se genera con:

```bash
podman run -it --rm quay.io/coreos/mkpasswd --method=yescrypt
```

Convertir a formato Ignition:

```bash
podman run --rm -i quay.io/coreos/butane:release --pretty --strict < config.bu > config.ign
grep -c ssh-ed25519 config.ign   # debe imprimir 1
```

## 1.2 ISO personalizada

Con esto el sistema de la USB ya arranca con la llave y se puede administrar por SSH.

```bash
podman run --rm -v "$PWD":/data:Z -w /data quay.io/coreos/coreos-installer:release \
  iso customize --live-ignition config.ign -o fcos-custom.iso \
  fedora-coreos-VERSION-live-iso.x86_64.iso
```

La configuración queda comprimida dentro de la ISO. Por eso un `grep` directo da 0 aunque la llave esté. Para verificar:

```bash
podman run --rm -v "$PWD":/data:Z -w /data quay.io/coreos/coreos-installer:release \
  iso ignition show fcos-custom.iso \
  | python3 -c 'import sys,json,base64,gzip; j=json.load(sys.stdin); d=j["ignition"]["config"]["merge"][0]["source"].split("base64,")[1]; print(gzip.decompress(base64.b64decode(d)).decode())' \
  | grep -c ssh-ed25519   # debe imprimir 1
```

## 1.3 Grabar la USB

```bash
lsblk -o NAME,SIZE,MODEL,TRAN /dev/sdX   # confirmar que sdX es la USB
sudo umount /dev/sdX* 2>/dev/null
sudo wipefs -a /dev/sdX
sudo dd if=fcos-custom.iso of=/dev/sdX bs=4M status=progress conv=fsync oflag=direct
sync
sudo cmp -n $(stat -c %s fcos-custom.iso) fcos-custom.iso /dev/sdX && echo USB_OK
```

## 1.4 Instalar en el disco

Arrancar la PC destino desde la USB (menú de arranque: F12, F10 o Esc). No hace falta iniciar sesión: basta con anotar la IP que muestra la pantalla. Esa IP puede no ser la definitiva.

```bash
SSHO="-i $HOME/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"
IP=IP_DEL_LIVE
DISCO=/dev/sda   # confirmar con lsblk. NUNCA la USB

ssh $SSHO core@$IP lsblk -o NAME,SIZE,MODEL,TRAN
scp $SSHO config.ign core@$IP:/home/core/config.ign
ssh $SSHO core@$IP "sudo coreos-installer install $DISCO --ignition-file /home/core/config.ign"
```

Debe terminar con `Install complete.`

## 1.5 Verificar ANTES de apagar

Este paso evita quedarse sin acceso. Confirma que la llave quedó dentro del disco:

```bash
ssh $SSHO core@$IP 'sudo mkdir -p /mnt/boot && sudo mount /dev/disk/by-label/boot /mnt/boot && sudo ls -l /mnt/boot/ignition/ && sudo grep -c ssh-ed25519 /mnt/boot/ignition/config.ign; sudo umount /mnt/boot && echo DESMONTADO'
```

Debe listar `config.ign`, imprimir `1` y terminar en `DESMONTADO`.

```bash
ssh $SSHO core@$IP 'sudo poweroff'
```

Quitar la USB, encender la PC y esperar uno o dos minutos. Repetir para cada equipo (el nombre del disco puede variar: `sda`, `nvme0n1`).

## 1.6 Nombres y IPs fijas

```bash
ssh $SSHO core@IP_PC1 'sudo hostnamectl set-hostname pc-1'
```

Conviene hacer una reserva DHCP por MAC en el router para que las IPs no cambien.

## 1.7 Acceso SSH cómodo

Agregar en `~/.ssh/config`. Los bloques específicos van **antes** de cualquier `Host *`, porque si no SSH puede ofrecer otra llave y dar `Permission denied (publickey)`.

```
Host pc-1
    HostName 192.168.1.10
    User core
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Para ver qué llave se está ofreciendo: `ssh -v host 2>&1 | grep -E "Offering|Authentications"`.
