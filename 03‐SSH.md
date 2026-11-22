## 1. Arquitectura y Requisitos

Se configuró el servicio SSH en CentOS Stream 10 para permitir el acceso remoto seguro al servidor.

**Datos del servidor:**

- Dirección IP: 192.168.0.3.
- Dominio: ssh.interciclo.lab.
- Puerto SSH: 2222.
- Usuario: jmarquez.

## 2. Despliegue y Configuración

Se verificó que el servicio SSH estuviera instalado y funcionando.

Comando utilizado:

    sudo systemctl status sshd

Se configuró el puerto personalizado 2222 en el archivo:

    /etc/ssh/sshd_config

Antes de modificar la configuración se realizó un respaldo:

    /etc/ssh/sshd_config.backup

Se comprobó que SSH estuviera escuchando en el puerto configurado mediante:

    sudo ss -tlnp | grep sshd

## 3. Aseguramiento Seguridad SELinux/Firewall

Se comprobó el estado de SELinux mediante:

    getenforce

Resultado obtenido: Enforcing.

También se verificaron las reglas del firewall mediante:

    sudo firewall-cmd --list-all

Se comprobó que el puerto TCP 2222 estuviera permitido para el acceso SSH.

## 4.  Pruebas de Aceptación y Troubleshooting

Se realizó una conexión remota desde Windows utilizando MobaXterm.

**Datos de conexión:**

- Host: ssh.interciclo.lab
- Usuario: jmarquez
- Puerto: 2222

La conexión se realizó correctamente, comprobando el acceso remoto al servidor mediante el dominio configurado.

**Incidente presentado:**

Al intentar conectarse mediante el dominio ssh.interciclo.lab, Windows no reconocía el nombre del servidor.

**Solución aplicada:**

Se revisó la configuración DNS del adaptador Wi-Fi y se corrigió la resolución de nombres para utilizar el servidor DNS CentOS (192.168.0.3). Después de realizar la comprobación, la conexión SSH mediante el dominio funcionó correctamente.