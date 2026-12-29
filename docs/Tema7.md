# Tema 7. Administración de Windows 11: Centro de notificaciones. Personalización del sistema. Configuración básica y avanzada

---

## 1. Centro de Notificaciones y Configuración Rápida

En Windows 11, el antiguo *Centro de actividades* de Windows 10 se divide en **dos paneles independientes** situados en el extremo derecho de la barra de tareas:

| Panel | Atajo de teclado | Contenido y función |
| :--- | :--- | :--- |
| **Centro de notificaciones** | `Win + N` | Muestra las notificaciones recibidas (sistema, correo, seguridad, apps) junto con el **calendario** y el acceso a las **sesiones de concentración**. |
| **Configuración rápida** | `Win + A` | Controles inmediatos de hardware y conectividad: Wi-Fi, Bluetooth, Modo avión, Ahorro de batería, Luz nocturna, Accesibilidad, Proyectar, volumen y brillo. |

### 1.1. Gestión de notificaciones y "No molestar"

* **Ruta:** `Configuración > Sistema > Notificaciones`.
* **Prioridad de notificaciones:** Cada aplicación puede configurarse individualmente (mostrar banners, mostrar en el centro de notificaciones, reproducir sonido, ocultar contenido en pantalla de bloqueo) y asignarle prioridad (*Normal*, *Alta* o *Superior*).
* **No molestar (antiguo Asistente de concentración):** Silencia los banners emergentes y envía las notificaciones directamente al centro de notificaciones. Permite definir **reglas automáticas** (por horario, al duplicar pantalla, al jugar o al usar una app a pantalla completa) y establecer **notificaciones prioritarias** (contactos o apps permitidas que sí rompen el silencio).
* **Concentración (*Focus*):** Integrada en la app *Reloj* y en el calendario del centro de notificaciones; inicia temporizadores tipo Pomodoro activando automáticamente *No molestar* y ocultando distintivos en la barra de tareas.

---

## 2. Personalización del Sistema

* **Ruta principal:** `Configuración > Personalización` (o clic derecho en el escritorio > *Personalizar*).

### 2.1. Elementos personalizables clave

* **Fondo:** Imagen, color sólido, presentación de diapositivas o **Contenido destacado de Windows** (*Windows Spotlight*).
* **Colores:** Selección de modo (**Claro**, **Oscuro** o **Personalizado** para separar Windows y aplicaciones), efectos de transparencia (material *Mica* / *Acrylic*) y color de énfasis.
* **Temas:** Paquetes (`.themepack` / `.deskthemepack`) que agrupan fondo, esquema de colores, sonidos del sistema y cursor del ratón.
* **Pantalla de bloqueo:** Fondo personalizado, estado rápido de apps (tiempo, calendario, correo) y configuración del protector de pantalla.
* **Menú Inicio:**
  * Diseño de distribución: *Más anclajes*, *Predeterminado* o *Más recomendaciones*.
  * Carpetas junto al botón de inicio/apagado (Configuración, Explorador, Documentos, Descargas, etc.).
* **Barra de tareas:**
  * Alineación de iconos (**Centro** por defecto en Windows 11, o **Izquierda**).
  * Elementos visibles: Búsqueda, Vista de tareas, Widgets y botón de mostrar escritorio.
  * Bandeja del sistema (*System Tray*) y comportamiento en múltiples monitores.
* **Fuentes:** Instalación de tipografías (TrueType `.ttf`, OpenType `.otf`) arrastrándolas directamente a la sección *Fuentes* (o desde Microsoft Store).
* **Multitarea y productividad visual:**
  * **Diseños de acoplamiento (*Snap Layouts*):** Al pasar el ratón sobre el botón de maximizar o pulsar `Win + Z`, permite organizar ventanas en cuadrículas predefinidas.
  * **Escritorios virtuales:** Accesibles con `Win + Tab` (crear nuevo con `Win + Ctrl + D`, cambiar con `Win + Ctrl + Flechas`, cerrar con `Win + Ctrl + F4`). Permiten fondos independientes por escritorio.

---

## 3. Configuración Básica: Partición de Recuperación y Panel de Configuración

### 3.1. Partición de Recuperación (WinRE)

La **partición de recuperación** es una partición oculta (sin letra de unidad asignada) creada durante la instalación de Windows 11 que aloja el **Entorno de Recuperación de Windows (WinRE — *Windows Recovery Environment*)**, basado en la imagen `winre.wim`.

* **Ubicación en disco GPT (UEFI):** Se sitúa habitualmente al final del disco (después de la partición principal `C:`), separada de la partición EFI (ESP) y la partición MSR. Su tamaño mínimo recomendado en Windows 11 moderno ronda los **750 MB – 1 GB** (ampliado respecto a los 500 MB antiguos para evitar errores en actualizaciones de seguridad de WinRE).
* **Herramientas disponibles dentro de WinRE:**
  * **Restablecer este PC:** Reinstala Windows manteniendo archivos personales o quitándolo todo (descarga en la nube o reinstalación local).
  * **Reparación de inicio:** Corrige archivos de arranque dañados (BCD, cargador UEFI).
  * **Desinstalar actualizaciones:** Permite revertir la última actualización de calidad o de características si impide arrancar.
  * **Configuración de inicio:** Permite arrancar en **Modo seguro** (con o sin funciones de red), deshabilitar el uso obligatorio de controladores firmados, habilitar registro de arranque, etc.
  * **Símbolo del sistema (CMD)**, **Restaurar sistema** y **Recuperación de imagen del sistema**.
* **Formas de acceso a WinRE:**
  * Desde Windows: `Configuración > Sistema > Recuperación > Inicio avanzado > Reiniciar ahora`.
  * Manteniendo pulsada la tecla `Shift` mientras se hace clic en **Reiniciar**.
  * Comando: `shutdown /r /o /t 0`.
  * Automáticamente tras varios intentos fallidos consecutivos de arranque.
* **Administración por consola (`reagentc.exe`, requiere privilegios de administrador):**
  * `reagentc /info` → Muestra si WinRE está habilitado y la ruta de la partición de recuperación.
  * `reagentc /enable` → Habilita WinRE.
  * `reagentc /disable` → Deshabilita WinRE (mueve `winre.wim` a `C:\Windows\System32\Recovery`).

### 3.2. Panel de Configuración vs. Panel de Control

Windows 11 consolida la administración en la aplicación moderna **Configuración** (`Win + I`), manteniendo el **Panel de control** clásico (`control.exe`) para herramientas heredadas y administrativas avanzadas (ODBC, credenciales, opciones avanzadas de red o energía, administración de color).

**Estructura de las 11 categorías principales de Configuración en Windows 11:**

1. **Sistema:** Pantalla, sonido, notificaciones, energía, almacenamiento, recuperación, acerca de, **Para programadores**.
2. **Bluetooth y dispositivos:** Impresoras, ratón, teclado, USB, cámaras.
3. **Red e Internet:** Wi-Fi, Ethernet, VPN, Proxy, configuración avanzada de red.
4. **Personalización:** Temas, colores, barra de tareas, inicio, fuentes.
5. **Aplicaciones:** Aplicaciones instaladas, predeterminadas, inicio automático, características opcionales.
6. **Cuentas:** Información de cuenta Microsoft/local, opciones de inicio de sesión (Windows Hello), acceso a trabajo o escuela (Active Directory / Entra ID).
7. **Hora e idioma:** Fecha/hora (NTP), idioma y región, escritura.
8. **Juegos:** Barra de juegos, Modo de juego.
9. **Accesibilidad:** Narrador, Lupa, subtítulos, temas de contraste.
10. **Privacidad y seguridad:** Seguridad de Windows (Defender, Firewall), permisos de apps, cifrado de dispositivo/BitLocker.
11. **Windows Update:** Búsqueda, historial y opciones avanzadas de actualización.

**Atajos URI útiles desde Ejecutar (`Win + R`):**

* `ms-settings:` → Abre Configuración.
* `ms-settings:windowsupdate` → Windows Update.
* `ms-settings:developers` → Para programadores.
* `ms-settings:recovery` → Recuperación.
* `control` → Panel de control clásico.

---

## 4. Configuración Avanzada

### 4.1. Modo Desarrollador (*Para programadores*)

* **Ruta:** `Configuración > Sistema > Para programadores` (o `ms-settings:developers`).
* **Qué habilita activar el Modo de programador:**
  * **Instalación de aplicaciones desde cualquier origen (*Sideloading*):** Permite instalar y depurar paquetes MSIX/APPX sin pasar por la Microsoft Store (incluidos paquetes sin firmar o en desarrollo).
  * **Creación de enlaces simbólicos (`mklink`)** sin necesidad de elevar privilegios de administrador.
  * **Acceso rápido a utilidades de desarrollo:**
    * **Terminal:** Elegir la aplicación de terminal predeterminada (*Windows Terminal* o *Host de consola de Windows*).
    * **PowerShell:** Cambiar la directiva de ejecución para permitir scripts locales sin firmar (`RemoteSigned`).
    * **Explorador de archivos:** Mostrar extensiones de archivo, archivos ocultos/del sistema, ruta completa en la barra de título y opción *Finalizar tarea* en la barra de tareas.
    * **Escritorio remoto (RDP)** y **Sudo para Windows** (en compilaciones recientes de Windows 11 24H2+).
    * **Portal de dispositivos** y detección de dispositivos en red local para depuración remota.

> **Advertencia de seguridad:** En entornos corporativos de la Administración, el Modo de programador suele estar **deshabilitado por GPO** para impedir la instalación de software no autorizado.

---

### 4.2. Políticas de Grupo (GPO — *Group Policy Objects*)

Las **Directivas de Grupo (GPO)** permiten administrar y aplicar configuraciones centralizadas o locales sobre usuarios y equipos en Windows.

* **Disponibilidad por edición:** El Editor de directivas de grupo local (`gpedit.msc`) solo está disponible en **Windows 11 Pro, Enterprise y Education**. **NO existe de forma nativa en Windows 11 Home**.
* **Estructura de una GPO:** Se divide siempre en dos nodos raíz:
  1. **Configuración del equipo (*Computer Configuration*):** Se aplica al iniciar el equipo, independientemente del usuario que inicie sesión.
  2. **Configuración de usuario (*User Configuration*):** Se aplica cuando el usuario inicia sesión en el sistema.
  * *Dentro de cada nodo existen tres subramas:* **Configuración de software**, **Configuración de Windows** (scripts, seguridad, registro) y **Plantillas administrativas** (basadas en archivos XML `.admx` y archivos de idioma `.adml`, almacenados en `C:\Windows\PolicyDefinitions`).
* **Estados de una directiva administrativa:**
  * *No configurada* (no modifica el registro).
  * *Habilitada* (aplica el valor configurado).
  * *Deshabilitada* (niega expresamente la característica).

#### Orden de aplicación y resolución de conflictos en Active Directory (Regla LSDOU)

Las GPO se procesan de lo más general a lo más específico; **la última que se aplica prevalece** en caso de conflicto:

1. **L**ocal (GPO local del equipo).
2. **S**itio (*Site*).
3. **D**ominio (*Domain*).
4. **OU** (Unidad Organizativa, de padre a hija).

* **Excepciones a la regla LSDOU:**
  * **Bloquear herencia (*Block Inheritance*):** Se aplica sobre una OU para impedir que herede GPOs de niveles superiores.
  * **Exigido (*Enforced* / *No Override*):** Se aplica sobre un vínculo de GPO superior. **Prevalece siempre sobre el Bloqueo de herencia** y no puede ser sobrescrita por GPOs de niveles inferiores.
  * **Procesamiento en bucle invertido (*Loopback Processing*):** Permite aplicar directivas de *Configuración de usuario* en función del equipo en el que se inicia sesión (muy usado en aulas o escritorios remotos).

* **Comandos esenciales de GPO:**
  * `gpedit.msc` → Editor de directivas de grupo local.
  * `gpupdate /force` → Fuerza la reaplicación inmediata de todas las GPO (sin esperar al ciclo automático de **90 minutos** ± 30 min aleatorio en equipos cliente).
  * `gpresult /r` → Muestra el conjunto resultante de directivas (**RSoP**) aplicadas al equipo y usuario actuales.
  * `gpresult /h informe.html` → Genera un informe detallado en HTML.
  * `rsop.msc` → Consola gráfica del Conjunto resultante de directivas.

---

### 4.3. Puntos de Restauración (*Restaurar sistema*)

Permiten devolver el estado del sistema operativo a un momento anterior estable sin perder los documentos personales del usuario.

* **Tecnología subyacente:** Utiliza el servicio **Instantáneas de volumen (VSS — *Volume Shadow Copy Service*)**.
* **Acceso:** `sysdm.cpl` (Propiedades del sistema > pestaña **Protección del sistema**) o directamente `rstrui.exe` para lanzar el asistente de restauración.
* **Qué SÍ restaura:** Archivos críticos del sistema Windows, el **Registro de Windows**, controladores (*drivers*), programas instalados y actualizaciones recientes.
* **Qué NO afecta:** **No elimina ni modifica archivos personales** del usuario (documentos, fotos, correos, descargas).
* **Cuándo se crean:**
  * **Automáticamente:** Antes de instalar controladores nuevos, actualizaciones críticas de Windows o instalaciones MSI compatibles (si la Protección del sistema está activada en la unidad `C:`).
  * **Manualmente:** Desde *Protección del sistema > Crear*.
* **Configuración del espacio:** Se asigna un porcentaje máximo del disco (habitualmente 3%–10%). Al llenarse, Windows elimina automáticamente los puntos de restauración más antiguos (FIFO).

---

### 4.4. Opciones de Reinicio para Instalar Actualizaciones (Windows Update)

* **Ruta:** `Configuración > Windows Update > Opciones avanzadas`.

| Opción / Configuración | Función |
| :--- | :--- |
| **Horas activas (*Active Hours*)** | Define la franja horaria en la que el usuario trabaja habitualmente (hasta un máximo de **18 horas** diarias, manual o ajustada automáticamente por Windows). El sistema **no reiniciará automáticamente** dentro de esa franja. |
| **Programar el reinicio** | Permite elegir una fecha y hora concretas para reiniciar e instalar una actualización ya descargada. |
| **Ponme al día lo antes posible** | Si está activado, Windows puede reiniciar el dispositivo fuera de horas activas e incluso mostrar notificaciones urgentes cuando una actualización requiera reinicio. |
| **Notificarme cuando se requiera un reinicio** | Muestra un aviso interactivo antes de proceder al reinicio automático. |
| **Pausar actualizaciones** | Permite aplazar temporalmente la instalación de actualizaciones en incrementos de 1 semana (hasta **5 semanas** desde la interfaz estándar). |
| **Reiniciar aplicaciones** | En `Cuentas > Opciones de inicio de sesión`, guarda y vuelve a abrir automáticamente las aplicaciones compatibles tras un reinicio por actualización. |
| **Opciones en el menú de apagado** | Cuando hay actualizaciones pendientes, el menú Inicio añade **Actualizar y apagar** y **Actualizar y reiniciar**. |

* **Control en entornos corporativos:** En redes de la Administración, el comportamiento de reinicio y los plazos límite (*deadlines*) se controlan mediante **Directivas de Grupo (GPO)** o **WSUS / Windows Update for Business**, pudiendo impedir reinicios automáticos mientras haya usuarios con sesión iniciada.

---

## 5. Puntos Trampa de Examen

* **Atajos de Windows 11:** Centro de notificaciones = `Win + N`; Configuración rápida = `Win + A`; Configuración = `Win + I`; Diseños de acoplamiento (*Snap Layouts*) = `Win + Z`.
* **Edición para `gpedit.msc`:** Windows 11 **Home NO incluye** el Editor de directivas de grupo local (`gpedit.msc`); solo está en **Pro, Enterprise y Education**.
* **Conflicto de GPOs:** Una GPO vinculada en un nivel superior marcada como **Exigida (*Enforced*)** siempre **gana** frente a una OU inferior que tenga activado **Bloquear herencia**.
* **Refresco automático de GPO:** En estaciones de trabajo Windows se actualiza cada **90 minutos** (con un desplazamiento aleatorio de hasta 30 minutos). En controladores de dominio es cada 5 minutos.
* **Extensiones de plantillas GPO:** `.admx` (definición independiente del idioma) y `.adml` (textos traducidos por idioma), ambas en formato **XML**.
* **Puntos de restauración y archivos personales:** Restaurar sistema **NUNCA** recupera documentos personales borrados ni borra documentos personales creados después del punto de restauración; solo revierte sistema, registro, controladores y software.
* **Comando de gestión de la partición de recuperación (WinRE):** `reagentc` (`/info`, `/enable`, `/disable`).
* **Límite de Horas activas en Windows Update:** Máximo **18 horas** al día (no 24).
