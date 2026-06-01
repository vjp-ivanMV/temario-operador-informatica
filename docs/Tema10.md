# TEMA 10: ADMINISTRACIÓN AVANZADA EN EL SISTEMA OPERATIVO LINUX: SISTEMAS DE FICHEROS Y GESTIÓN DE DISCOS. ADMINISTRACIÓN DEL SOFTWARE. SALVAGUARDA Y RESTAURACIÓN. FILTROS: LA FAMILIA GREP. EL EDITOR DE FLUJO SED. EL LENGUAJE DE MANEJO Y PROCESO DE PATRONES AWK

---

## 1. SISTEMAS DE FICHEROS Y GESTIÓN DE DISCOS

La gestión del almacenamiento físico en Linux requiere entender cómo el kernel interactúa con los dispositivos de bloques y cómo estos se integran en la jerarquía del sistema (montaje).

### 1.1. Identificación de Dispositivos

En Linux, los discos se representan como archivos en el directorio `/dev`.

* **Discos SATA/SAS/USB:** Se denominan `sda` (primer disco), `sdb` (segundo), etc. Las particiones se numeran: `sda1`, `sda2`.
* **Discos NVMe:** Siguen la nomenclatura `nvme0n1` (disco 0, nodo 1), y sus particiones son `nvme0n1p1`, `nvme0n1p2`.

### 1.2. Particionado de Discos

Antes de albergar datos, un disco debe dividirse en particiones lógicas.

* **`fdisk`:** Herramienta interactiva clásica en modo texto para gestionar tablas de particiones MBR (limitadas a 2 TB y 4 particiones primarias).
* **`gdisk` / `parted`:** Herramientas modernas diseñadas para gestionar tablas GPT (necesarias para discos mayores de 2 TB y sistemas UEFI).

### 1.3. Creación de Sistemas de Archivos (Formateo)

Una vez creada la partición, se le debe dar un formato lógico mediante la familia de comandos `mkfs` (Make FileSystem).

* *Ejemplo ext4:* `mkfs.ext4 /dev/sdb1`
* *Ejemplo XFS:* `mkfs.xfs /dev/sdb2`
* *Creación de Swap:* Se formatea con `mkswap /dev/sdc1` y se activa con `swapon /dev/sdc1`.

### 1.4. Montaje de Dispositivos (`mount` y `/etc/fstab`)

En Linux no existen las letras de unidad (C:, D:). Las particiones se "enganchan" a un directorio vacío existente llamado **punto de montaje**.

* **Montaje manual:** `mount /dev/sdb1 /mnt/datos` (Si se reinicia el sistema, este montaje se pierde).
* **Montaje persistente (`/etc/fstab`):** Archivo de configuración crítico que lee el sistema al arrancar para montar los discos automáticamente. Su estructura tiene 6 columnas obligatorias:
  1. *Dispositivo:* Ruta (ej. `/dev/sdb1`) o, preferiblemente, su UUID unívoco.
  2. *Punto de montaje:* Directorio donde se montará (ej. `/mnt/datos`).
  3. *Tipo de sistema de archivos:* `ext4`, `xfs`, `vfat`, `swap`.
  4. *Opciones de montaje:* Habitualmente `defaults` (rw, suid, dev, exec, auto, nouser, async).
  5. *Dump:* Activa/desactiva la copia de seguridad con la utilidad dump (suele ser 0).
  6. *Pass:* Orden en el que la herramienta `fsck` revisará el disco buscando errores al arrancar (1 para el sistema raíz, 2 para el resto, 0 para no revisar).

### 1.5. Monitorización de Espacio

* **`df` (Disk Free):** Muestra el espacio libre y ocupado de los sistemas de archivos montados. (Opción útil: `-h` para formato "Human readable" en MB/GB).
* **`du` (Disk Usage):** Calcula el espacio ocupado por un directorio específico y sus subcarpetas. (Opción útil: `du -sh /var` muestra el resumen total de la carpeta /var).

---

## 2. ADMINISTRACIÓN DEL SOFTWARE

Linux utiliza un sistema centralizado de gestión de software a través de "repositorios" (servidores en internet que alojan los programas).

### 2.1. Familia Debian / Ubuntu

* **Gestor de bajo nivel (`dpkg`):** Instala paquetes locales `.deb` descargados manualmente. *No resuelve dependencias*. (Ej. `dpkg -i paquete.deb`).
* **Gestor de alto nivel (`apt` / `apt-get`):** Herramienta principal. Descarga el paquete del repositorio oficial, busca qué otras librerías necesita (dependencias), las descarga y las instala todas juntas.
  * `apt update`: Actualiza la lista local de software disponible en los repositorios definidos en `/etc/apt/sources.list`.
  * `apt upgrade`: Instala las nuevas versiones de los paquetes ya instalados.
  * `apt install [paquete]`: Instala un programa nuevo.

### 2.2. Familia Red Hat / CentOS

* **Gestor de bajo nivel (`rpm`):** Instala paquetes `.rpm`. (Ej. `rpm -ivh paquete.rpm`).
* **Gestor de alto nivel (`yum` / `dnf`):** Herramienta que resuelve dependencias automáticamente. `dnf` es la versión moderna y optimizada que sustituye progresivamente a `yum`.

### 2.3. Compilación desde el Código Fuente

Cuando un programa no está en los repositorios, se debe compilar manualmente a partir de su código fuente (normalmente distribuido en un archivo comprimido o *tarball*). El proceso clásico de tres pasos es:

1. `./configure` (Comprueba las dependencias y prepara el entorno).
2. `make` (Compila el código fuente y genera los binarios).
3. `make install` (Copia los binarios a las carpetas del sistema, ej. `/usr/local/bin`).

---

## 3. SALVAGUARDA Y RESTAURACIÓN

### 3.1. Empaquetado y Compresión (`tar`)

El comando `tar` (Tape Archive) agrupa múltiples archivos y directorios en un solo archivo, preservando los permisos y la estructura. Originalmente no comprime, por lo que se combina con herramientas de compresión:

* `gzip` (extensión `.gz`), `bzip2` (extensión `.bz2`), `xz` (extensión `.xz`, mayor compresión).
* **Crear un backup comprimido:** `tar -czvf copia_seguridad.tar.gz /home/usuario`
  *(c = create, z = compresión gzip, v = verbose/detallado, f = file/indica el nombre del archivo).*
* **Extraer:** `tar -xzvf copia_seguridad.tar.gz` *(x = extract).*

### 3.2. Sincronización Remota (`rsync`)

Es la herramienta por excelencia para copias incrementales y clonación de directorios a través de la red. Solo transfiere las partes de los archivos que han cambiado, ahorrando muchísimo ancho de banda y tiempo.

* *Ejemplo:* `rsync -avz /datos/local usuario@servidor:/datos/remoto` (Sincroniza la carpeta local con el servidor remoto, archivando atributos, con detalle y compresión en tránsito).

### 3.3. Copia a Nivel de Bloques (`dd`)

Realiza copias "bit a bit" ignorando el sistema de archivos. Peligroso pero extremadamente potente para clonar discos duros completos o crear USBs arrancables.

* *Ejemplo clonación de disco:* `dd if=/dev/sda of=/dev/sdb bs=4M` (Copia todo el contenido físico del disco sda al disco sdb usando bloques de 4 Megabytes).

---

## 4. FILTROS: LA FAMILIA GREP

`grep` (Global Regular Expression Print) es un filtro de texto que busca un patrón o expresión regular dentro de uno o varios archivos, e imprime por pantalla únicamente las líneas que coinciden con dicho patrón.

### 4.1. Variantes

* **`grep`:** Búsqueda básica utilizando expresiones regulares estándar (BRE).
* **`egrep` (o `grep -E`):** Permite usar expresiones regulares extendidas (ERE), soportando operadores lógicos complejos como `|` (OR) o `+`.
* **`fgrep` (o `grep -F`):** Búsqueda de cadenas de texto fijas y literales (ignora el significado especial de los metacaracteres, lo que lo hace más rápido para buscar texto plano).

### 4.2. Opciones de examen muy comunes

* `-i` (ignore case): Ignora la distinción entre mayúsculas y minúsculas.
* `-v` (invert match): Muestra **solo** las líneas que **NO** coinciden con el patrón.
* `-r` (recursive): Busca dentro de todos los archivos de un directorio y sus subdirectorios.
* `-c` (count): No muestra el texto, solo el número total de líneas que coinciden.
* `-n` (number): Muestra el número de la línea donde se encontró la coincidencia.

---

## 5. EL EDITOR DE FLUJO SED (Stream Editor)

A diferencia de editores interactivos como `nano` o `vim`, `sed` procesa el texto sobre la marcha a través de tuberías (pipelines) o scripts, modificando los datos sin intervención manual.

### 5.1. Función Principal: Búsqueda y Reemplazo

La sintaxis más utilizada de `sed` sirve para sustituir un texto por otro.

* **Comando:** `sed 's/palabra_vieja/palabra_nueva/g' archivo.txt`
  *(s = substitute, g = global/reemplaza todas las apariciones en la misma línea, no solo la primera).*

### 5.2. Edición In-line (Peligrosa)

Por defecto, `sed` no modifica el archivo original, solo muestra el resultado transformado por la salida estándar (pantalla). Para sobreescribir el archivo original directamente con los cambios, se usa la opción `-i` (in-place).

* *Ejemplo:* `sed -i 's/192.168.1.50/10.0.0.5/g' /etc/network/interfaces` (Cambia una IP en el archivo de configuración y lo guarda).

### 5.3. Eliminación de líneas

* `sed '3d' archivo.txt` (Elimina la línea 3).
* `sed '/ERROR/d' archivo.log` (Elimina todas las líneas que contengan la palabra ERROR).

---

## 6. EL LENGUAJE DE MANEJO Y PROCESO DE PATRONES AWK

Mientras que `grep` busca líneas y `sed` las modifica, **`awk`** está diseñado específicamente para procesar datos estructurados en columnas o tablas (como archivos CSV o la salida del comando `ls -l`). `awk` es en realidad un lenguaje de programación completo.

### 6.1. Conceptos Básicos

`awk` lee el archivo línea por línea (a las que llama **Registros**) y divide automáticamente cada línea en palabras o columnas (a las que llama **Campos**).

* **Variables integradas clave:**
  * `$0` representa la línea completa actual.
  * `$1, $2, $3...` representan el primer, segundo, tercer campo (columna), respectivamente.
  * `FS` (Field Separator): El separador de campos. Por defecto, `awk` asume que las columnas están separadas por espacios o tabuladores.
  * `NR` (Number of Records): El número de la línea que se está procesando actualmente.

### 6.2. Ejemplos de uso típicos

* **Extraer columnas específicas:**
  `awk '{print $1, $5}' archivo.txt` (Imprime solo la primera y la quinta columna de cada línea del archivo).
* **Cambiar el separador de campos:** El archivo `/etc/passwd` separa a los usuarios y sus datos por dos puntos (`:`). Para extraer solo los nombres de usuario (columna 1):
  `awk -F":" '{print $1}' /etc/passwd`
* **Filtrado condicional:** Imprimir solo el nombre de los procesos (columna 1) si su consumo de CPU (columna 3) es mayor a 50:
  `awk '$3 > 50 {print $1}' procesos.txt`
