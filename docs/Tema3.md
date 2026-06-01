# TEMA 3: SISTEMAS DE ALMACENAMIENTO. SISTEMAS SAN Y NAS. COPIAS DE SEGURIDAD Y RECUPERACIÓN DE DATOS

---

## 1. SISTEMAS DE ALMACENAMIENTO LOCAL

El almacenamiento secundario o masivo es el encargado de guardar la información, el sistema operativo y los programas de forma permanente y no volátil (los datos no se pierden al apagar el equipo).

### 1.1. Discos Duros (HDD - Hard Disk Drive)

Los HDD son dispositivos de almacenamiento magnético y mecánico. Aunque han sido desplazados por los SSD como unidades principales de sistema, siguen siendo el estándar para el almacenamiento masivo de bajo coste y alta capacidad (archivos históricos, backups locales).

* **Estructura Física:** Compuestos por uno o varios **platos** rígidos (de aluminio o cristal recubiertos de material magnético) que giran a alta velocidad (usualmente 5400 rpm o 7200 rpm). La lectura y escritura se realiza mediante **cabezales** magnéticos situados en el extremo de un brazo actuador mecánico. Los cabezales "flotan" a nanómetros de la superficie del plato, por lo que cualquier vibración fuerte puede causar un choque (head crash) y la pérdida irreversible de datos.
* **Estructura Lógica:** Los platos se dividen en **Pistas** (círculos concéntricos), **Cilindros** (el conjunto de pistas en la misma posición en todos los platos) y **Sectores** (la unidad mínima de lectura/escritura, tradicionalmente de 512 bytes, hoy en día de 4 KB con el formato Advanced Format).
* **Interfaces de Conexión:**
  * *SATA (Serial ATA):* El estándar actual en equipos de escritorio. La versión SATA III alcanza velocidades teóricas de 600 MB/s (aunque el límite físico de un HDD mecánico suele rondar los 150-200 MB/s).
  * *SAS (Serial Attached SCSI):* Utilizado en servidores empresariales. Ofrece mayor velocidad (hasta 22.5 Gbps), fiabilidad y permite conectar múltiples discos en cascada.

### 1.2. Discos de Estado Sólido (SSD - Solid State Drive)

Los SSD han revolucionado el rendimiento de los equipos informáticos. Al carecer de partes móviles, su velocidad de acceso a los datos es casi instantánea (latencia mínima), no hacen ruido, consumen menos energía y son muy resistentes a los impactos físicos.

* **Tecnología Base:** Utilizan memoria **NAND Flash** no volátil. La información se guarda en celdas de memoria microscópicas atrapando electrones.
* **Tipos de memoria NAND:** Según la cantidad de bits que pueden almacenar por celda, se clasifican en: SLC (1 bit, muy rápidas y duraderas, uso empresarial), MLC (2 bits), TLC (3 bits, el estándar de consumo general) y QLC/PLC (4 o 5 bits, más baratas pero con menor vida útil).
* **Desgaste (Endurance):** Cada vez que se borra y reescribe una celda NAND, esta se degrada. La vida útil de un SSD se mide en **TBW** (Terabytes Escritos). Para evitar el desgaste prematuro de ciertas celdas, el controlador del SSD utiliza algoritmos de nivelación de desgaste (*Wear Leveling*) y la instrucción **TRIM** del Sistema Operativo para marcar bloques como libres.
* **Formatos y Protocolos:**
  * *SSD SATA (Formato 2.5"):* Físicamente iguales a los HDD pequeños de portátil. Limitados por el protocolo SATA III (aprox. 550 MB/s).
  * *SSD M.2 SATA:* Tienen formato de tarjeta pequeña, pero siguen usando el protocolo lento SATA.
  * *SSD M.2 NVMe:* Usan el formato de tarjeta M.2, pero se comunican directamente a través del bus PCI Express (PCIe) usando el protocolo NVMe (Non-Volatile Memory Express). Alcanzan velocidades enormes, superando los 7000 MB/s en lectura secuencial.

### 1.3. Memorias Flash (Pendrives, SD)

Utilizan la misma tecnología NAND que los SSD, pero con controladores mucho más sencillos, menores velocidades y menor vida útil. Están diseñados para la portabilidad y transferencia temporal de datos, no para ejecutar sistemas operativos de forma permanente. Su interfaz habitual es USB (tipos A o C) o el formato de tarjeta SD/MicroSD.

---

## 2. SISTEMAS DE ALMACENAMIENTO EN RED (SAN y NAS)

En la Administración Pública, la información no suele almacenarse en los discos duros locales de los usuarios (para evitar pérdidas si el equipo se avería o es robado), sino que se centraliza en sistemas especializados de alta disponibilidad.

### 2.1. NAS (Network Attached Storage)

Un NAS es un dispositivo de almacenamiento (suele ser un equipo con su propio SO especializado y varios discos en RAID) que **se conecta a la red de área local (LAN) TCP/IP convencional**, igual que cualquier otro ordenador o impresora.

* **Funcionamiento:** Proporciona **acceso a nivel de archivo**. Los usuarios y servidores de la red ven el NAS como una "carpeta compartida" o una unidad de red asignada (ej. `Z:\Datos`).
* **Protocolos utilizados:** CIFS/SMB (para entornos Windows), NFS (para Linux/Unix) y FTP.
* **Casos de uso:** Ideal para compartir documentos, guardar copias de seguridad de usuarios y alojar perfiles móviles. Son sistemas más económicos y fáciles de administrar.

### 2.2. SAN (Storage Area Network)

Una SAN es una **red dedicada, separada y de altísima velocidad**, diseñada exclusivamente para conectar servidores con matrices de almacenamiento masivo (Cabinas de discos).

* **Funcionamiento:** A diferencia del NAS, la SAN proporciona **acceso a nivel de bloque**. El servidor al que se le asigna un espacio en la SAN (LUN - Logical Unit Number) "cree" que ese disco está físicamente conectado a su propia placa base. Es el servidor (y no la cabina SAN) quien se encarga de dar formato al sistema de archivos (NTFS, ext4).
* **Protocolos y Hardware:** Tradicionalmente utiliza **Fibre Channel (FC)** sobre cableado de fibra óptica y switches especializados, lo que la hace muy rápida pero también muy costosa y compleja. Una alternativa más económica es **iSCSI**, que encapsula los comandos SCSI sobre una red Ethernet estándar Gigabit o 10GbE.
* **Casos de uso:** Entornos empresariales críticos que requieren máximo rendimiento y escalabilidad: bases de datos transaccionales pesadas (Oracle, SQL Server) y clusters de máquinas virtuales (VMware, Hyper-V).

---

## 3. COPIAS DE SEGURIDAD Y RECUPERACIÓN (BACKUP)

La información pública es un activo crítico y su pérdida por fallo de hardware, error humano o ciberataque es inaceptable.

### 3.1. Regla del 3-2-1

Es el estándar de oro en las políticas de respaldo recomendadas para prevenir desastres totales:

* Tener al menos **3** copias de los datos (la original y 2 backups).
* Almacenadas en al menos **2** soportes o medios diferentes (ej. disco duro y cinta magnética).
* Mantener al menos **1** copia fuera de la ubicación física principal (*offsite* o en la nube), para proteger los datos frente a incendios, inundaciones o robos en el CPD (Centro de Proceso de Datos).

### 3.2. Tipos de Copias de Seguridad

1. **Copia Completa (Full Backup):** Copia todos los archivos y carpetas seleccionados, independientemente de si han cambiado o no desde la última vez. Es el método que requiere más tiempo y espacio de almacenamiento, pero la restauración es la más rápida y sencilla (solo se necesita el último archivo de backup).
2. **Copia Incremental:** Solo copia los archivos que han sido modificados o creados **desde la última copia de seguridad (sea completa o incremental)**. Es la más rápida en realizarse y la que menos espacio ocupa día a día. Sin embargo, la restauración es lenta: si hay que restaurar el sistema un viernes, el técnico necesita cargar primero la copia completa del domingo, luego la incremental del lunes, la del martes... y así sucesivamente hasta el jueves.
3. **Copia Diferencial:** Copia todos los archivos modificados o creados **desde la última copia Completa**. Es un punto intermedio: ocupa más espacio que la incremental, pero la restauración es más rápida, ya que solo se necesita cargar la última copia Completa y la última Diferencial.

### 3.3. Herramientas Software

* **De Copia de Archivos:** Herramientas nativas del SO como *Windows Server Backup* o *rsync/tar* en Linux. Copian archivos y carpetas.
* **De Clonación o Imagen de Disco:** Herramientas como **Clonezilla**, Norton Ghost o Acronis. No copian archivos individuales, sino que realizan una copia exacta ("imagen bit a bit") de toda la partición o el disco duro físico, incluyendo el sector de arranque y los archivos ocultos del SO. Son fundamentales para desplegar de forma masiva (clonar) una misma configuración en decenas de equipos nuevos o para recuperar un ordenador averiado a su estado original en minutos.

### 3.4. Recuperación de Datos

Cuando no existe un backup válido, la recuperación depende de la naturaleza de la pérdida:

* **Borrado accidental o formateo:** Cuando se borra un archivo, el SO (salvo en SSDs con TRIM activo de inmediato) no destruye los datos reales en el plato magnético, sino que simplemente borra su referencia en la tabla de asignación de archivos (MFT/FAT), marcando ese espacio como "libre para ser reescrito". Si no se ha guardado nada encima, herramientas de software como **TestDisk, Recuva o EaseUS Data Recovery** pueden escanear la superficie cruda del disco y recuperar los archivos.
  * *Regla de oro:* Si un usuario borra algo crítico, lo primero que debe hacer el operador es **apagar o desenchufar** el equipo inmediatamente para evitar que el SO reescriba ese espacio libre con archivos temporales.
* **Ataque de Virus (Ransomware):** Si los archivos están cifrados con claves militares actuales, la recuperación matemática es imposible sin pagar el rescate (práctica desaconsejada y a menudo ilegal en el sector público). La única solución viable es borrar todo el disco (wipe), reinstalar el SO y restaurar la última copia de seguridad completa (offline).
* **Avería Física del HDD:** Si el disco no gira, la placa controladora (PCB) está quemada, o los cabezales hacen ruido mecánico ("clic de la muerte"), el software no sirve de nada. Se requiere enviar el disco a laboratorios especializados en "Data Recovery" que cuentan con cámaras blancas (salas limpias sin polvo) para abrir el disco, transplantar los platos mecánicos a otra carcasa y extraer los datos a bajo nivel. Es un proceso extremadamente costoso.
