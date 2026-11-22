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

**Respaldo de configuración:**

Se realizó una copia de seguridad de la configuración actual de SSH mediante:

    sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.backup

Archivo de respaldo:

    /root/backups_interciclo/sshd_config.backup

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

**Evidencias:**

Estado del servicio SSH

<img width="504" height="194" alt="Estado ssh" src="https://github.com/user-attachments/assets/cfdba29a-0f35-4723-be2e-129b35852e0f" />

Respaldo

<img width="412" height="15" alt="03-Respaldo" src="https://github.com/user-attachments/assets/71102f9a-4fc8-4197-bd20-bf7ff9d2f6ff" />

Firewall y SELinux

<img width="323" height="260" alt="03-firewall" src="https://github.com/user-attachments/assets/e4467816-856e-4328-a394-446ead62c77e" />

Conexión exitosa desde MobaXterm

<img width="701" height="365" alt="03-conexion" src="https://github.com/user-attachments/assets/d535a734-bfbb-4c04-a635-263979086d91" />
