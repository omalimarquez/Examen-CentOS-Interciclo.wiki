# 01 - Servidor DNS (BIND)

## 01. Arquitectura y requisitos
DNS convierte nombres del laboratorio en direcciones IP. Zona propuesta: `interciclo.lab`; servidor: `192.168.0.11`. Puerto: 53 UDP/TCP.

## 02. Despliegue y configuración
**Estado: pendiente de implementar y comprobar.**

Instalación:
```bash
sudo dnf install -y bind bind-utils
```
Antes de editar `/etc/named.conf`, respaldarlo:
```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.bak
```
Configurar la zona directa con registros SOA, NS y A para el servidor, `web` y `ssh`. Anotar aquí los registros realmente usados.

Validación e inicio:
```bash
sudo named-checkconf
sudo named-checkzone interciclo.lab /var/named/interciclo.lab.zone
sudo systemctl enable --now named
```

## 03. Seguridad: SELinux y Firewall
```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
getenforce
```
No desactivar SELinux.

## 04. Pruebas y solución de problemas
Desde el servidor y desde el cliente:
```bash
dig @127.0.0.1 web.interciclo.lab
nslookup web.interciclo.lab 192.168.0.11
```
**Resultado:** [IP que devuelve la consulta].  
**Problema y solución:** [incidente real y solución].

**Capturas:** `imagenes/01-dns.png`
