## 01. Arquitectura y requisitos

DNS permite convertir nombres de dominio en direcciones IP. Se configuró la zona interciclo.lab en un servidor CentOS Stream 10.

- Sistema operativo: CentOS Stream 10.
- Servicio DNS: BIND (named).
- Dominio: interciclo.lab.
- Dirección IP: 192.168.0.3.
- Puerto: 53 UDP/TCP.

## 02. Despliegue y configuración

**Estado: instalado, configurado y activo.**

### Instalación

Se instalaron los paquetes bind y bind-utils mediante el comando:

    sudo dnf install bind bind-utils -y

### Respaldo

Antes de modificar la configuración se creó una copia de seguridad:

    sudo mkdir -p /root/backups_interciclo
    sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.backup

### Configuración

Se modificó el archivo /etc/named.conf para permitir consultas desde la red local 192.168.0.0/24.

Se creó el archivo /var/named/interciclo.lab.zone con los siguientes registros:

- ns1.interciclo.lab: 192.168.0.3
- web.interciclo.lab: 192.168.0.3
- ssh.interciclo.lab: 192.168.0.3

### Validación e inicio

Se comprobaron los archivos de configuración y se inició el servicio named.

    sudo named-checkconf
    sudo named-checkzone interciclo.lab /var/named/interciclo.lab.zone
    sudo systemctl enable named
    sudo systemctl start named
    sudo systemctl status named

El servicio quedó activo y en ejecución.

## 03. Aseguramiento Seguridad SELinux/Firewal

Se configuraron los permisos del archivo de zona y se restauró su contexto de SELinux.

    sudo chown root:named /var/named/interciclo.lab.zone
    sudo chmod 640 /var/named/interciclo.lab.zone
    sudo restorecon -v /var/named/interciclo.lab.zone

Se habilitó el servicio DNS en el firewall.

    sudo firewall-cmd --permanent --add-service=dns
    sudo firewall-cmd --reload
    sudo firewall-cmd --list-all

Para comprobar SELinux:

    getenforce

## 04. Pruebas de Aceptación y Troubleshooting

Se realizaron consultas DNS desde CentOS mediante:

    dig @127.0.0.1 interciclo.lab SOA
    dig @192.168.0.3 web.interciclo.lab +short
    dig @192.168.0.3 ssh.interciclo.lab +short

Las consultas de los registros web y SSH devolvieron la dirección IP 192.168.0.3.

También se realizó una consulta desde Windows:

    nslookup web.interciclo.lab 192.168.0.3

### Problema encontrado y solución

Durante las pruebas se obtuvo el estado NXDOMAIN debido a un error al escribir el dominio. Se escribió intercilo.lab en lugar de interciclo.lab.

Se corrigió el nombre y la consulta DNS respondió correctamente.

### Evidencias

Instalación, configuración, validación, servicio activo, firewall y pruebas DNS.

**Imagenes:**

Instalación de BIND

<img width="626" height="341" alt="02-instalacion" src="https://github.com/user-attachments/assets/b38b57e3-719a-45ac-a01f-3a0769c327fe" />

Configuración DNS

<img width="557" height="118" alt="01-Configuracion" src="https://github.com/user-attachments/assets/414590a1-cb81-4b93-9cc2-52913bd0de69" />

Validación de la zona

<img width="680" height="48" alt="01-zona" src="https://github.com/user-attachments/assets/acd95c8f-5429-4698-b961-ef0216d57e8c" />

Servicio DNS activo

<img width="469" height="209" alt="01-dns activo" src="https://github.com/user-attachments/assets/3574492c-90b1-408e-acd4-4cb83be25b5d" />

Configuración del firewall

<img width="362" height="165" alt="01-firewall" src="https://github.com/user-attachments/assets/f9a9f1d1-3aa5-4129-86ea-0a86ed5b23ea" />

Prueba DNS

<img width="536" height="272" alt="01-Prueba DNS" src="https://github.com/user-attachments/assets/b5fbbc71-f5b6-4fd0-8f11-fdce9a7df7b5" />

Prueba desde Windows

<img width="470" height="152" alt="01-desde windows" src="https://github.com/user-attachments/assets/3651aab5-e420-439c-a916-44258798014c" />
