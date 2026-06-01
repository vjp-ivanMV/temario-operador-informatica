# TEMA 6: SISTEMA OPERATIVO WINDOWS 11: INSTALACIÓN DEL CLIENTE WINDOWS. INTERFAZ Y APLICACIONES. GESTIÓN DE DISCOS Y CONTROLADORES. CONFIGURACIÓN DE LA SEGURIDAD EN WINDOWS. CONECTIVIDAD DE RED. PROTECCIÓN Y RECUPERACIÓN DEL SISTEMA

---

## 1. SISTEMA OPERATIVO WINDOWS 11: INTRODUCCIÓN E INSTALACIÓN

Windows 11 es el sistema operativo cliente actual de Microsoft, construido sobre el núcleo (kernel) NT de Windows 10, pero con una profunda revisión estética (Fluent Design) y exigentes cambios en los requisitos de hardware enfocados en la seguridad.

### 1.1. Requisitos Mínimos de Hardware (Muy importante)

Microsoft impuso restricciones estrictas para instalar Windows 11, lo que impide su instalación oficial en equipos antiguos de la Administración:

* **Procesador:** 1 GHz o más rápido con 2 o más núcleos en un procesador de 64 bits compatible (Intel Gen 8 en adelante, AMD Ryzen serie 2000 en adelante). **Ya no existe versión de 32 bits**.
* **Memoria RAM:** 4 GB mínimo.
* **Almacenamiento:** Dispositivo de 64 GB o más.
* **Firmware del sistema:** **UEFI** compatible con Arranque seguro (Secure Boot). Las BIOS "Legacy" ya no son compatibles.
* **Seguridad:** Módulo de plataforma segura (**TPM**) versión **2.0**. (Suele ser una pregunta de examen clásica).
* **Tarjeta gráfica:** Compatible con DirectX 12 o posterior con controlador WDDM 2.0.

### 1.2. Métodos de Instalación

* **Clean Install (Instalación limpia):** Borra el disco duro completamente. Se realiza arrancando desde un medio de instalación (USB creado con la herramienta *Media Creation Tool* o mediante un archivo ISO).
* **In-place Upgrade (Actualización):** Se instala sobre Windows 10 conservando archivos, configuraciones y aplicaciones. Se inicia desde dentro del propio Windows 10.
* **Despliegue Masivo (Enterprise):** En las AAPP, no se instala equipo por equipo con un USB. Se utilizan herramientas como **MDT** (Microsoft Deployment Toolkit) o **SCCM/MECM** (Microsoft Endpoint Configuration Manager) para desplegar imágenes del sistema (archivos `.wim`) a través de la red (arranque PXE - Preboot eXecution Environment).

---

## 2. INTERFAZ Y APLICACIONES

Windows 11 introduce cambios visuales significativos para modernizar la experiencia de usuario.

### 2.1. Novedades de la Interfaz (Fluent Design)

* **Menú Inicio centrado:** La barra de tareas y el botón de inicio se sitúan en el centro de la pantalla por defecto (aunque puede alinearse a la izquierda). Han desaparecido los "Live Tiles" (baldosas animadas) de Windows 10, sustituyéndose por iconos fijos (Aplicaciones ancladas) y una sección de "Recomendaciones" (archivos recientes).
* **Snap Layouts (Diseños de acoplamiento):** Al pasar el ratón sobre el botón de maximizar de una ventana, aparece un menú emergente que permite organizar rápidamente múltiples ventanas en la pantalla (en mitades, tercios, cuartos).
* **Widgets:** Un panel lateral dedicado (que reemplaza a "Noticias e intereses") que muestra información dinámica (clima, tráfico, noticias).

### 2.2. Aplicaciones Integradas

* **Microsoft Edge:** El navegador web predeterminado, basado en el motor Chromium (el mismo que Google Chrome), sustituyendo definitivamente a Internet Explorer.
* **Teams:** Integrado nativamente en la barra de tareas de Windows 11 para chats y videoconferencias.
* **Explorador de Archivos:** Rediseñado con **pestañas** (tabs) al estilo navegador web y un menú contextual (clic derecho) simplificado.

---

## 3. GESTIÓN DE DISCOS Y CONTROLADORES

Como operador, la gestión del hardware es una tarea de soporte básica.

### 3.1. Gestión de Discos (`diskmgmt.msc`)

Es la herramienta gráfica principal para administrar el almacenamiento no volátil. Permite:

* **Inicializar discos nuevos:** Asignar un estilo de partición.
  * *MBR (Master Boot Record):* El estándar antiguo. Limitado a discos de hasta 2 TB y a un máximo de 4 particiones primarias.
  * *GPT (GUID Partition Table):* El estándar moderno, obligatorio para arrancar Windows 11 (requerido por UEFI). Soporta discos de enormes capacidades y hasta 128 particiones primarias en Windows.
* **Formatear particiones:** Asignar un sistema de archivos. En Windows, el estándar es **NTFS** (New Technology File System), que soporta cifrado, cuotas, permisos a nivel de archivo y compresión. FAT32 y exFAT se reservan para pendrives.
* **Redimensionar:** Reducir o extender volúmenes (particiones) en caliente sin perder datos.
* **Asignar letras de unidad:** Cambiar la letra (D:, E:, etc.) a una unidad o montar un disco en una carpeta vacía de NTFS.

### 3.2. Administrador de Dispositivos (`devmgmt.msc`)

Es la consola centralizada para gestionar el hardware y sus **controladores (drivers)**. Un controlador es un pequeño programa que permite al núcleo del SO comunicarse con un componente físico específico.

* **Iconos de advertencia:** Un triángulo amarillo con signo de exclamación indica que el dispositivo tiene un problema o falta su driver. Una flecha hacia abajo indica que el dispositivo está deshabilitado.
* **Acciones:** Permite actualizar, deshabilitar, desinstalar o "Revertir al controlador anterior" (Rollback) si una nueva actualización causa pantallazos azules.

---

## 4. CONFIGURACIÓN DE LA SEGURIDAD BÁSICA EN WINDOWS

Windows 11 centraliza sus defensas en la aplicación **Seguridad de Windows** (anteriormente Windows Defender).

### 4.1. Protección contra virus y amenazas

Es el motor antivirus/antimalware nativo. Ofrece protección en tiempo real contra software malicioso, escaneo periódico y protección contra ransomware (mediante la función "Acceso controlado a carpetas", que impide que aplicaciones no autorizadas modifiquen archivos de las carpetas de usuario).

### 4.2. Aislamiento del Núcleo (Core Isolation) / VBS

Es una de las características de seguridad más potentes (y exigentes a nivel de CPU) de Windows 11. Utiliza la virtualización basada en hardware (**VBS**) para crear un área de memoria segura, completamente aislada del sistema operativo normal. Dentro de este enclave se protege el código de seguridad crítico, impidiendo que el malware lo modifique, incluso si el malware ha conseguido privilegios de administrador.

### 4.3. Control de Cuentas de Usuario (UAC - User Account Control)

Mecanismo de seguridad que mitiga el impacto del malware. Evita que los usuarios estándar realicen cambios que afecten a todo el sistema (instalar programas, cambiar el registro). Cuando se requiere, la pantalla se oscurece (Escritorio Seguro) y aparece una ventana de diálogo pidiendo la contraseña de un Administrador para elevar privilegios temporalmente.

### 4.4. BitLocker

Es la herramienta de **cifrado de volumen completo** de Microsoft (disponible en las versiones Pro y Enterprise, que son las usadas en la Junta). Cifra todo el disco duro utilizando el chip **TPM** de la placa base para guardar las claves criptográficas. Protege los datos confidenciales de la Administración si un portátil es robado o perdido; sin la contraseña o el chip original, los datos son ilegibles.

---

## 5. CONECTIVIDAD DE RED

La configuración de red permite al equipo comunicarse en la LAN del organismo y acceder a Internet.

### 5.1. Perfiles de Red en Windows

El Firewall de Windows Defender aplica reglas de seguridad diferentes (bloquear puertos, permitir descubrimiento de equipos) dependiendo del perfil asignado a la conexión:

* **Red Pública:** (Aeropuertos, cafeterías). Oculta el PC a otros equipos de la red y desactiva la compartición de archivos y carpetas. **Máxima seguridad.**
* **Red Privada:** (Casa, entorno de trabajo). Permite que el PC sea "descubierto" por otros dispositivos (impresoras de red, carpetas compartidas). Se asume que los equipos conectados son de confianza.
* **Red de Dominio:** Perfil automático y administrado centralizadamente que se aplica cuando el equipo está unido a un dominio corporativo (Active Directory).

### 5.2. Herramientas de diagnóstico de red

En consola (CMD o PowerShell):

* `ipconfig /all`: Muestra toda la configuración TCP/IP de las tarjetas de red.
* `ping`: Comprueba la conectividad básica con otro equipo usando paquetes ICMP.
* `tracert`: Traza la ruta (los routers por los que pasa) que sigue un paquete hasta su destino.
* `nslookup`: Consulta al servidor DNS para traducir un nombre de dominio en su dirección IP.

---

## 6. PROTECCIÓN Y RECUPERACIÓN DEL SISTEMA

Los mecanismos para devolver un equipo inestable a un estado operativo sin necesidad de formatearlo por completo.

### 6.1. Restaurar Sistema (System Restore)

Crea periódicamente "instantáneas" del sistema operativo llamadas **Puntos de Restauración**. Estos puntos se crean automáticamente antes de eventos importantes (instalar un driver, una gran actualización de Windows Update o un programa nuevo). Si el equipo se vuelve inestable, el operador puede volver a un punto de restauración anterior. **Importante:** Restaura el registro, los drivers y programas, pero *no* afecta ni borra los archivos personales del usuario (documentos, fotos).

### 6.2. Opciones de Recuperación Avanzadas (WinRE)

El Entorno de Recuperación de Windows (Windows RE) es un SO mínimo que reside en una partición oculta del disco duro. Se activa automáticamente si Windows falla al arrancar dos veces seguidas, o se puede forzar manteniendo presionada la tecla *Shift* al hacer clic en "Reiniciar".

* Permite acceder a herramientas de solución de problemas (Símbolo del sistema, Reparación de inicio, Restaurar sistema) antes de que cargue el entorno gráfico de Windows.
* **Restablecer este PC:** Reinstala Windows 11 devolviéndolo a sus valores de fábrica. Permite elegir entre "Conservar mis archivos" o "Quitar todo" (borrado seguro para dar de baja el equipo).
