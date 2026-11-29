# Práctica LDAP + XAMPP

## 1. Servicio SSH activo en el cliente

Se comprueba con `systemctl status ssh` que el servidor SSH está activo (`active (running)`). Así se puede trabajar en la VM desde la terminal de Windows.

![Servicio SSH activo](LDAPssh.png)

## 2. Instalación de las dependencias de XAMPP

Con `sudo apt install -y wget net-tools` se instala `net-tools`, que XAMPP necesita. `wget` ya estaba instalado.

![Dependencias de XAMPP](Captura_de_pantalla_2026-11-27_175929.png)

## 3. Descarga del instalador de XAMPP

Se descarga con `wget` el instalador de XAMPP 8.2.12 para Linux desde SourceForge (153 MB). El archivo se guarda con el nombre `download`.

![Descarga del instalador](Captura_de_pantalla_2026-11-27_181825.png)

## 4. Instalación de XAMPP

Se renombra el archivo descargado, se le dan permisos de ejecución con `chmod +x` y se lanza el instalador con `sudo`. El asistente instala XAMPP en `/opt/lampp` y termina con *Setup has finished installing XAMPP*.

![Instalación de XAMPP](Captura_de_pantalla_2026-11-27_183735.png)

## 5. Arranque de XAMPP

Con `sudo /opt/lampp/lampp start` se arrancan los servicios y con `lampp status` se comprueba que Apache, MySQL y ProFTPD están en marcha.

![Servicios de XAMPP en marcha](Captura_de_pantalla_2026-11-27_184306.png)

## 6. Apache responde

Con `curl -sL http://localhost` se comprueba desde la propia VM que Apache sirve la página de bienvenida de XAMPP.

![Apache respondiendo](Captura_de_pantalla_2026-11-27_185336.png)

## 7. Página de XAMPP desde el navegador

Se abre `http://localhost:8080` en el navegador de Windows (puerto redirigido a la VM) y aparece la página *Welcome to XAMPP for Linux 8.2.12*.

![Página de bienvenida de XAMPP](Captura_de_pantalla_2026-11-27_185714.png)

## 8. Contenido del directorio LDAP

Con `sudo slapcat` se muestra el contenido del directorio LDAP: el dominio `dc=midominio,dc=local` y las unidades organizativas `Usuarios` y `Grupos`.

![slapcat](Captura_de_pantalla_2026-11-27_190537.png)

## 9. Instalación del cliente LDAP (nslcd)

Se instalan los paquetes del cliente LDAP (`libpam-ldapd`, `libnss-ldapd`, `nslcd`). El asistente de configuración pide la base de búsqueda del servidor LDAP.

![Instalación de nslcd](nslcdDC.png)

## 10. Conexión con el servidor mediante Tailscale

Con `sudo tailscale up` la VM cliente se une a la red de Tailscale. `tailscale status` muestra las dos máquinas, el cliente `ldpa` (`100.88.217.49`) y el servidor `ldap` (`100.121.155.28`), y el ping al servidor responde sin pérdida de paquetes.

![Tailscale y ping al servidor](conexionLDAP.png)

## 11. Creación del login en PHP

Se crea con nano el archivo `/opt/lampp/htdocs/login.php`: un formulario que valida el usuario y la contraseña contra el servidor LDAP con `ldap_bind`.

![login.php](phpLDAP.png)

## 12. Comprobación del archivo y arranque de XAMPP

Se comprueba con `ls -l` que `login.php` está en `htdocs`. Como XAMPP estaba parado, se arranca con `sudo /opt/lampp/lampp start`.

![Comprobaciones](comprobacionesLDAP.png)
