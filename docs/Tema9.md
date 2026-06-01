# TEMA 9: ADMINISTRACIÓN BÁSICA DEL SISTEMA OPERATIVO LINUX: INSTALACIÓN DEL SISTEMA. ESTRUCTURA Y SISTEMA DE ARCHIVOS. USUARIOS Y GRUPOS. UTILIZACIÓN DEL SHELL EN EL SISTEMA OPERATIVO LINUX. ARRANQUES Y PARADAS. HERRAMIENTAS BÁSICAS DE ADMINISTRACIÓN

---

## 1. INTRODUCCIÓN E INSTALACIÓN DEL SISTEMA LINUX

Linux (o GNU/Linux) es una familia de sistemas operativos de código abierto basados en el kernel desarrollado por Linus Torvalds. En el entorno de la Administración Pública, Linux es ampliamente utilizado en servidores web, bases de datos y seguridad perimetral debido a su estabilidad, seguridad y nulo coste de licencias.

### 1.1. Distribuciones (Distros)

A diferencia de Windows, Linux se distribuye en diferentes "sabores" empaquetados por organizaciones o empresas. Las más comunes en entornos corporativos son:

* **Familia Debian:** Ubuntu, Debian, Linux Mint. Utilizan el gestor de paquetes `APT` y paquetes `.deb`.
* **Familia Red Hat:** RHEL (Red Hat Enterprise Linux), CentOS, Fedora, Rocky Linux. Utilizan el gestor `YUM/DNF` y paquetes `.rpm`.
* **Familia SUSE:** SLES, openSUSE. Usan `Zypper`.

### 1.2. Proceso de Instalación

La instalación moderna suele ser gráfica y guiada (como el instalador *Anaconda* en Red Hat o *Ubiquity* en Ubuntu). Fases críticas para el administrador:

1. **Selección del entorno:** En servidores, se suele instalar la versión "Server" (sin entorno gráfico de escritorio o GUI) para maximizar el rendimiento y reducir la superficie de ataque. Todo se gestiona por línea de comandos (CLI).
2. **Particionado de Discos:** Es el paso más crítico.
    * Partición raíz (`/`): Obligatoria. Contiene el sistema operativo.
    * Partición de intercambio (`swap`): Obligatoria tradicionalmente. Actúa como memoria virtual cuando la RAM física se agota. Su tamaño solía ser el doble de la RAM (en equipos antiguos) o igual a la RAM en servidores modernos.
    * Partición `/boot`: (Opcional pero recomendada). Contiene el kernel y el gestor de arranque (GRUB).
    * Partición `/home`: (Opcional pero muy recomendada). Separa los datos de los usuarios del sistema operativo. Si hay que reinstalar el SO, los datos de usuario no se tocan.
3. **Configuración de Red:** Asignación de IP estática o DHCP, puerta de enlace y DNS.
4. **Creación de usuarios:** Se define la contraseña del superusuario (`root`) y se crea un usuario estándar inicial.

---

## 2. ESTRUCTURA Y SISTEMA DE ARCHIVOS

En Linux, la filosofía fundamental es: **"Todo es un archivo"** (Everything is a file). Los directorios, los dispositivos de hardware (discos, ratones, puertos serie) y los procesos en memoria se representan y se acceden como si fueran archivos de texto en una estructura jerárquica de árbol invertido.

### 2.1. El Estándar de Jerarquía del Sistema de Archivos (FHS)

Define el propósito de cada directorio principal. Conocer este árbol es vital para cualquier administrador:

* `/` (Directorio Raíz): La base del sistema. Todo cuelga de aquí. No confundir con el usuario `root`.
* `/bin` (Binarios): Comandos ejecutables básicos para todos los usuarios (ej. `ls`, `cp`, `cat`).
* `/sbin` (Binarios del Sistema): Ejecutables esenciales para la administración del sistema (solo `root`, ej. `fdisk`, `ifconfig`).
* `/boot`: Archivos estáticos del gestor de arranque (GRUB) y el núcleo del sistema operativo (vmlinuz).
* `/dev` (Devices): Archivos especiales que representan a los dispositivos de hardware físicos (ej. `/dev/sda` es el primer disco duro SATA).
* `/etc`: Archivos de **configuración global** del sistema y de los programas instalados. (Muy importante para el examen).
* `/home`: Directorios personales de los usuarios estándar (ej. `/home/juan`). Equivale a "C:\Users" en Windows.
* `/root`: El directorio personal exclusivo del superusuario administrador (`root`).
* `/var` (Variable): Archivos cuyo tamaño crece y cambia dinámicamente. Contiene los registros del sistema (logs en `/var/log`), bases de datos y colas de impresión.
* `/tmp`: Archivos temporales. Se borra su contenido al reiniciar el sistema.
* `/usr` (User System Resources): Programas, librerías y documentación instalada para el uso general de los usuarios.

### 2.2. Tipos de Sistemas de Archivos Lógicos

El formato en el que se graban los datos en el disco.

* **ext4 (Fourth Extended Filesystem):** Es el estándar más utilizado y maduro en la mayoría de distribuciones. Soporta *Journaling* (registro por transacciones que previene la corrupción de datos ante apagones repentinos).
* **XFS:** Sistema de archivos de alto rendimiento, excelente para manejar archivos muy grandes. Es el predeterminado en Red Hat/CentOS.
* **Btrfs / ZFS:** Sistemas de archivos de nueva generación con características avanzadas como instantáneas (snapshots) nativas y volúmenes dinámicos.

---

## 3. USUARIOS Y GRUPOS

Linux es un sistema operativo multiusuario nativo. La seguridad se basa en un estricto control de quién puede acceder a qué.

### 3.1. Tipos de Usuarios

* **El superusuario (root):** Tiene identificador de usuario (`UID = 0`). Posee privilegios absolutos sobre el sistema. Puede borrar cualquier archivo, parar cualquier servicio y cambiar cualquier permiso. No debe usarse para el trabajo diario, sino que los administradores usan el comando `sudo` para elevar sus privilegios puntualmente.
* **Usuarios del sistema:** (UIDs del 1 al 999). Son cuentas creadas automáticamente durante la instalación de programas (ej. el usuario `apache` o `mysql`) para ejecutar servicios (demonios) con privilegios mínimos por seguridad. No pueden iniciar sesión interactiva.
* **Usuarios regulares:** (UIDs a partir del 1000). Personas físicas. Tienen permisos restringidos, normalmente solo pueden modificar archivos dentro de su propio directorio `/home/usuario`.

### 3.2. Gestión de Usuarios y Grupos (Archivos clave)

* `/etc/passwd`: Almacena la información de las cuentas de usuario (nombre, UID, GID principal, directorio personal y el shell asignado). *Nota: A pesar de su nombre, hoy en día ya NO almacena la contraseña por seguridad.*
* `/etc/shadow`: Almacena las contraseñas cifradas (hashes) de los usuarios y las políticas de caducidad de las claves. Solo es legible por `root`.
* `/etc/group`: Define los grupos del sistema y qué usuarios pertenecen a ellos.

### 3.3. Comandos de Administración de Cuentas

* `useradd` o `adduser`: Crea un nuevo usuario.
* `usermod`: Modifica las propiedades de un usuario existente (ej. añadirlo a un grupo secundario con `usermod -aG grupo usuario`).
* `userdel`: Elimina un usuario (la opción `-r` borra también su carpeta `/home`).
* `passwd`: Cambia la contraseña de un usuario.
* `groupadd` / `groupdel`: Crea y elimina grupos.

---

## 4. UTILIZACIÓN DEL SHELL EN EL SISTEMA OPERATIVO LINUX

El **Shell** es el intérprete de comandos. Es el programa que lee lo que escribes en la terminal, lo interpreta, lo envía al Kernel para su ejecución y te devuelve el resultado. El shell predeterminado en casi todas las distribuciones es **Bash (Bourne Again SHell)**.

### 4.1. Características del Shell (Bash)

* **Autocompletado:** Al escribir las primeras letras de un comando o ruta y pulsar el tabulador (`Tab`), Bash completa el nombre automáticamente.
* **Historial:** Almacena los comandos ejecutados previamente. Se puede navegar por ellos con las flechas Arriba/Abajo, o buscar con `Ctrl+R`. El comando `history` muestra la lista completa.
* **Sensibilidad a mayúsculas (Case Sensitive):** En Linux, "Archivo.txt", "archivo.txt" y "ARCHIVO.TXT" son tres archivos completamente diferentes.
* **El Prompt:** Es el indicador de que la terminal está lista para recibir órdenes.
  * Si termina en `$`, estás logueado como un usuario regular. (Ej. `usuario@servidor:~$`)
  * Si termina en `#`, estás logueado como superusuario (`root`). (Ej. `root@servidor:~#`)

### 4.2. Tuberías (Pipes) y Redireccionamiento

Al igual que en PowerShell (Tema 8), Bash permite conectar comandos, aunque en Linux lo que viaja por la tubería es **texto plano** (flujo de caracteres), no objetos.

* **`|` (Tubería):** Pasa la salida estándar (stdout) del comando izquierdo como entrada estándar (stdin) al comando derecho.
  * *Ejemplo:* `ls -la /etc | less` (Lista el contenido de /etc y lo pasa al paginador 'less' para leerlo pantalla a pantalla).
* **`>` (Redirección de salida):** Guarda la salida de un comando en un archivo de texto, sobrescribiéndolo.
* **`>>` (Redirección de adición):** Añade la salida al final del archivo de texto existente.

---

## 5. ARRANQUES Y PARADAS

El control del ciclo de vida del servidor es esencial para evitar la pérdida de datos o la corrupción de los sistemas de archivos.

### 5.1. El proceso de Arranque (Boot)

1. **BIOS/UEFI:** Realiza el chequeo de hardware (POST) y busca un dispositivo arrancable.
2. **GRUB (GRand Unified Bootloader):** Es el gestor de arranque. Muestra un menú (si hay varios SO instalados) y carga el Kernel de Linux en la memoria RAM.
3. **Kernel:** El núcleo toma el control, inicializa el hardware y carga los drivers.
4. **Init / Systemd:** Es el primer proceso que se ejecuta (siempre tiene el `PID = 1`). Es el "padre de todos los procesos". En los sistemas modernos, el antiguo programa `init` ha sido sustituido por **`systemd`**, que se encarga de arrancar todos los servicios (demonios) del sistema de forma paralela y montar las unidades de disco según el archivo `/etc/fstab`.

### 5.2. Comandos de Parada y Reinicio

**Nunca** se debe apagar un servidor cortando la corriente, ya que los datos en la memoria caché RAM no se habrán escrito en el disco, provocando corrupción.

* `shutdown -h now` o `poweroff`: Apaga el sistema de forma segura inmediatamente.
* `shutdown -h +15`: Programa un apagado en 15 minutos (avisa a todos los usuarios conectados por terminal).
* `shutdown -r now` o `reboot`: Reinicia el sistema inmediatamente.
* `shutdown -c`: Cancela un apagado programado pendiente.

---

## 6. HERRAMIENTAS BÁSICAS DE ADMINISTRACIÓN (COMANDOS ESENCIALES)

El operador C1 debe dominar un conjunto básico de comandos para moverse por el sistema, manipular archivos y obtener información del entorno.

### 6.1. Navegación y Gestión de Directorios

* `pwd` (Print Working Directory): Muestra la ruta absoluta del directorio en el que estás actualmente.
* `cd` (Change Directory): Cambia de directorio. (`cd /var/log` va a esa ruta; `cd ..` sube un nivel; `cd ~` va a tu directorio personal).
* `ls` (List): Lista el contenido de un directorio.
  * *Opciones clave:* `-l` (formato largo con permisos y dueño), `-a` (muestra archivos ocultos, que empiezan por punto `.`), `-h` (tamaños legibles para humanos: KB, MB).

### 6.2. Manipulación de Archivos

* `cp` (Copy): Copia archivos o directorios. (Usar `-r` para copiar carpetas enteras de forma recursiva).
* `mv` (Move): Mueve un archivo a otra ubicación, o lo **renombra** si el destino es en la misma carpeta.
* `rm` (Remove): Elimina archivos de forma permanente. (Usar `-r` para borrar directorios y su contenido). **Peligro:** No hay papelera de reciclaje por defecto en consola.
* `touch`: Crea un archivo vacío nuevo, o actualiza la fecha de modificación de un archivo existente.
* `mkdir` (Make Directory): Crea un directorio nuevo.

### 6.3. Visualización de Archivos de Texto

* `cat` (Concatenate): Muestra todo el contenido de un archivo de texto de golpe por la pantalla. (Ideal para archivos cortos).
* `less` o `more`: Paginadores. Permiten leer archivos de texto muy largos desplazándose línea a línea o página a página (usando las flechas o AvPág).
* `head`: Muestra por defecto las 10 **primeras** líneas de un archivo.
* `tail`: Muestra por defecto las 10 **últimas** líneas de un archivo.
  * *Opción vital:* `tail -f /var/log/syslog` (Follow). Mantiene el archivo abierto y muestra en tiempo real las nuevas líneas que se van añadiendo. Es la herramienta principal para leer logs y diagnosticar errores al momento.
