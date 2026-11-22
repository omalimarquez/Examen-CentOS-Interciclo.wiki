## 01. Arquitectura y requisitos
Servidor CentOS Stream 10 en máquina virtual. Datos: usuario `jmarquez`, IP `192.168.0.11`.

## 02. Despliegue y configuración
Comandos de identificación y conectividad:

```bash
whoami
hostname
ip a
ping -c 10 8.8.8.8
```

Hostname personalizado: **[localhost]**.

## 03. Aseguramiento Seguridad SELinux y Firewall
```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
```
Mantener SELinux y firewalld activos.

## 04. Pruebas de Aceptación y Troubleshooting
**Resultado:**
- Usuario: jmarquez
- Hostname: localhost
- Dirección IP: 192.168.0.3
- Conectividad: 10 paquetes enviados, 10 recibidos, 0% de pérdida  

**Problema y solución:**
Se presentó un problema al conectar mediante SSH.
Se revisó la configuración del servicio, el puerto y las reglas del firewall hasta conseguir una conexión correcta.

**Evidencias:** 

<img width="425" height="382" alt="00-entorno-base" src="https://github.com/user-attachments/assets/5549ad50-b901-4819-80fc-69a1a9e8c676" />


