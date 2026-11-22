# 02 - Servidor Web HTTPD (Apache)

## 01. Arquitectura y requisitos

El servidor Apache permite alojar y mostrar páginas web dentro de la red local.

- **Sistema operativo:** CentOS Stream 10.
- **Servidor web:** Apache HTTPD.
- **Dirección IP:** 192.168.0.3.
- **Dominio:** web.interciclo.lab.

## 02. Despliegue y configuración

Se verificó que Apache estuviera instalado y funcionando correctamente.

**Comprobación del servicio:**

`sudo systemctl status httpd`

El servicio HTTPD se encuentra activo.

**Copia de seguridad:**

Antes de trabajar con la configuración se realizó una copia de seguridad:

`sudo cp -a /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.backup`

**Página web personalizada:**

Se utilizó el directorio `/var/www/html/` para alojar el archivo `index.html`, que contiene el nombre del estudiante y la información del servidor.

`sudo curl -o /var/www/html/index.html http://localhost`

**Prueba local:**

`curl http://localhost`

**Prueba mediante dominio DNS:**

`curl http://web.interciclo.lab`

La prueba mediante dominio se realizó correctamente después de configurar CentOS para utilizar el servidor DNS `192.168.0.3`.

## 03. Aseguramiento Seguridad SELinux/Firewall

Para comprobar el estado de SELinux:

`getenforce`

Para permitir el servicio HTTP en el firewall:

`sudo firewall-cmd --permanent --add-service=http`

`sudo firewall-cmd --reload`

Para comprobar las reglas:

`sudo firewall-cmd --list-all`

## 04. Pruebas de Aceptación y Troubleshooting

**Pruebas realizadas:**

- Comprobación del estado del servicio HTTPD.
- Acceso local mediante `curl http://localhost`.
- Acceso mediante el dominio `web.interciclo.lab`.
- Comprobación de la página personalizada.

**Error encontrado: No se pudo resolver el dominio web.interciclo.lab.**

**Causa:** CentOS estaba utilizando el servidor DNS `192.168.0.1` en lugar del servidor DNS configurado para el laboratorio (`192.168.0.3`).

**Solución:** Se modificó temporalmente el archivo `/etc/resolv.conf` para utilizar `192.168.0.3` como servidor DNS. Después se repitió la consulta y Apache respondió correctamente.

**Evidencias:**

Agregar capturas del estado de Apache, la copia de seguridad, la página personalizada y las pruebas de acceso mediante el dominio.

Apache activo

<img width="638" height="263" alt="02-apache activo" src="https://github.com/user-attachments/assets/94642d7a-51f0-4c71-b574-a484aa4048aa" />

Copia de seguridad

<img width="503" height="73" alt="02-copia" src="https://github.com/user-attachments/assets/663e5bca-a03a-4014-aa04-6f395f7819cb" />

Servidor DNS configurado

<img width="308" height="52" alt="02-dns configurado" src="https://github.com/user-attachments/assets/b4e16529-e6be-4623-afd5-e86b93dd31b0" />

Página personalizada

<img width="941" height="506" alt="02-pagina personalizada" src="https://github.com/user-attachments/assets/d6ccf7ca-0e34-44df-9d4e-d10ac2c300e5" />
