# Apuntes de Comandos Linux

## Gestión de Archivos y Directorios
- **ls** – Lista archivos y directorios.
- **pwd** – Muestra la ruta actual.
- **cd** – Cambia de directorio.
- **cp** – Copia archivos o carpetas.
- **mv** – Mueve o renombra archivos.
- **rm** – Elimina archivos.
- **rm -r** - Elimina carpetas 
- **mkdir** – Crea directorios.

## Permisos y Propietarios
- **chown usuario:grupo archivo** – Cambia propietario y grupo.
- **setfacl -m g:grupo:permisos archivo** – Asigna permisos ACL.
- **getfacl archivo** – Muestra permisos ACL.
- **groups usuario** – Muestra grupos del usuario.
- **cat /etc/group** – Lista todos los grupos del sistema.


## Gestión de Usuarios
- **useradd usuario** – Crea un usuario.
- **passwd usuario** – Asigna o cambia contraseña.
- **userdel usuario** – Elimina usuario.
- **userdel -r usuario** – Elimina usuario y su carpeta `/home`.
- **id usuario** – Ver información del usuario (UID, GID, grupos).
- **whoami** – Muestra el usuario actual.


## Gestión de Grupos
- **groupadd nombre_grupo** – Crea un grupo.
- **groupdel nombre_grupo** – Elimina un grupo.
- **cat /etc/group** – Lista todos los grupos del sistema.
- **groups usuario** – Muestra los grupos de un usuario.


## Monitoreo y Gestión de Procesos
- **ps** – Muestra procesos del usuario actual.
- **ps aux** – Lista todos los procesos del sistema.
- **top** – Vista dinámica de procesos.
- **dnf install htop** - Instala htop.
- **htop** – Versión mejorada de top.
- **kill PID** – Finaliza un proceso.
- **kill -9 PID** – Fuerza el cierre de un proceso.


## Comandos para ver RAM, Disco y red
- **free -h** - Uso de memoria RAM
- **top / htop** - muestran consumo RAM en tiempo real
- **df -h** - Uso de Disco
- **du -sh /carpeta** - tamaño de carpetas
- **netstat -tuln** - Ver puertos abiertos
- **netstat -tulpn** - Ver puertos + procesos
- **netstat -r** - Ver tabla de rutas


## Redes
- **ifconfig / ip a** – Muestra interfaces de red.
- **ping dirección** – Verifica conectividad.
- **netstat -tulnp** – Muestra conexiones y puertos en uso (con números).
- **ss -tulnp** – Alternativa moderna a netstat.


## Otros
- **whoami** – Muestra usuario actual.
- **clear** – Limpia la terminal.
