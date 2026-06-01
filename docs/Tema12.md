# TEMA 12: HERRAMIENTAS COLABORATIVAS MICROSOFT: USOS. MÉTODOS DE COMPARTICIÓN DE LA INFORMACIÓN. TRABAJO EN EQUIPO OFFICE 365: ONEDRIVE, TEAMS Y SHAREPOINT

---

## 1. INTRODUCCIÓN AL ECOSISTEMA MICROSOFT 365

Microsoft 365 (anteriormente Office 365) es una plataforma de productividad basada en la nube que se ofrece bajo el modelo **SaaS (Software as a Service)**. En el contexto de la Administración Pública, su adopción supone un cambio de paradigma: se pasa de un modelo donde la información reside en servidores de archivos locales (File Servers) y se envía por correo electrónico (generando duplicidades), a un modelo donde la información reside en un único punto en la nube y los usuarios acceden a ella de forma centralizada y concurrente.

Todo este ecosistema está respaldado por **Microsoft Entra ID** (anteriormente Azure Active Directory), que gestiona las identidades de los empleados públicos, la autenticación (SSO y MFA) y las políticas de acceso condicional.

---

## 2. MÉTODOS DE COMPARTICIÓN DE LA INFORMACIÓN

El núcleo de la colaboración moderna es dejar de enviar archivos como datos adjuntos. En su lugar, el archivo se almacena en la nube (OneDrive o SharePoint) y **se envía un enlace con permisos específicos**.

### 2.1. Tipos de Vínculos de Uso Compartido

Cuando un usuario decide compartir un documento en M365, el sistema genera un enlace lógico. Existen cuatro niveles principales de vínculos, que los administradores pueden restringir a nivel global (mediante políticas del Centro de Administración):

1. **Cualquier persona con el vínculo (Acceso anónimo):** No requiere autenticación. Cualquiera que tenga la URL puede acceder. Por motivos de seguridad, en la Administración Pública este tipo de enlaces suele estar **deshabilitado por defecto** o configurado para que caduque automáticamente a los pocos días.
2. **Personas de [Nombre de la Organización]:** El enlace solo funciona para empleados que tengan una cuenta activa en el *tenant* (inquilino) de la Junta de Extremadura. Requiere inicio de sesión. Si el enlace se reenvía a alguien de fuera, le dará error de acceso.
3. **Personas que tienen acceso:** No otorga permisos nuevos; simplemente genera un enlace limpio para enviar a alguien que *ya* tenía permisos sobre el archivo o carpeta (por ejemplo, porque ambos son miembros del mismo Equipo de Teams).
4. **Personas específicas:** Es el método más seguro. El enlace solo funcionará para las direcciones de correo electrónico explícitamente indicadas por el remitente. El destinatario deberá verificar su identidad mediante inicio de sesión o un código enviado a su correo.

### 2.2. Niveles de Permisos

A los vínculos anteriores se les debe asignar un nivel de interacción:

* **Ver (Lectura):** El usuario puede visualizar el documento y descargarlo (a menos que se marque la opción "Bloquear descarga", útil para documentos confidenciales).
* **Revisar:** El usuario solo puede añadir comentarios o sugerir cambios (Control de cambios habilitado a la fuerza), pero no puede modificar el texto original directamente. (Especialmente útil en Word).
* **Editar:** Control total sobre el contenido del documento.

### 2.3. Coautoría y Control de Versiones

La compartición moderna habilita dos características técnicas fundamentales:

* **Coautoría en tiempo real:** Múltiples usuarios (hasta 99, aunque Microsoft recomienda un máximo de 10 concurrentes para un rendimiento óptimo) pueden editar el mismo documento de Word, Excel o PowerPoint exactamente al mismo tiempo. Los cambios se sincronizan en segundos y se indica visualmente dónde está el cursor de cada usuario.
* **Historial de versiones:** M365 guarda automáticamente versiones anteriores del documento cada vez que se guarda un cambio. Si un usuario borra por error un párrafo crítico, cualquier coautor puede acceder al historial de versiones y restaurar el documento a su estado exacto de hace unas horas o días, eliminando la necesidad de guardar archivos con nombres como "Documento_Final_v3_Definitivo.docx".

---

## 3. ONEDRIVE FOR BUSINESS: TRABAJO INDIVIDUAL Y COMPARTICIÓN PUNTUAL

OneDrive para la Empresa es la plataforma de **almacenamiento en la nube personal** orientada al empleado. Es el sustituto natural de la carpeta "Mis Documentos" o de las antiguas unidades de red personales (comúnmente la unidad H: o U:).

### 3.1. Arquitectura y Características

* **Almacenamiento Base:** Aunque el servicio se llama OneDrive, técnicamente cada usuario de OneDrive for Business tiene asignada una **Colección de Sitios personal de SharePoint** bajo el capó. Por defecto, Microsoft asigna 1 TB de espacio por usuario.
* **Propósito:** Está diseñado para archivos de trabajo en curso de un solo usuario, borradores, o documentos que no pertenecen a ningún departamento concreto. Solo el propietario tiene acceso por defecto, aunque puede decidir compartir archivos o carpetas puntuales con otros compañeros.

### 3.2. Cliente de Sincronización (OneDrive Sync App)

Es el programa instalado localmente en Windows 11 (`onedrive.exe`). Su función es mantener la estructura de carpetas de la nube replicada en el Explorador de archivos del PC local.

**Concepto Crítico: Archivos a petición (Files On-Demand)**
Esta característica (preguntada habitualmente en los exámenes) permite acceder a todo el almacenamiento de la nube (ej. 1 TB) sin tener que descargar ese Terabyte en el disco duro local (que podría tener solo 256 GB). El estado de los archivos se identifica con tres iconos en el Explorador de Windows:

1. **Nube azul:** El archivo es *solo en línea*. No ocupa espacio en el disco duro local. Se requiere conexión a Internet para abrirlo; al hacer doble clic, se descarga en ese momento.
2. **Círculo verde con check blanco:** El archivo está *disponible localmente*. El usuario lo ha abierto, por lo que se ha descargado a la caché del disco duro. Se puede abrir sin internet. Si el PC se queda sin espacio, Windows puede volver a pasarlo al estado "solo en línea" automáticamente gracias al *Sensor de Almacenamiento* (Storage Sense).
3. **Círculo verde sólido con check blanco:** *Mantener siempre en este dispositivo*. El usuario ha forzado manualmente (clic derecho) que este archivo/carpeta se guarde permanentemente en el disco duro para trabajar offline de forma garantizada. El sistema no lo borrará aunque falte espacio.

### 3.3. Movimiento de Carpetas Conocidas (KFM - Known Folder Move)

Es una directiva administrativa muy utilizada. Configura automáticamente el cliente de OneDrive para que "secuestre" las carpetas locales de **Escritorio, Documentos e Imágenes** del PC del usuario y las sincronice con la nube. Así, si el PC se avería o se pierde, el usuario recupera todo su entorno de trabajo simplemente iniciando sesión en un PC nuevo.

---

## 4. MICROSOFT TEAMS: EL HUB PARA EL TRABAJO EN EQUIPO

Teams no es solo una herramienta de chat y videoconferencia (como lo era Skype for Business), es una **plataforma unificadora** que aglutina todas las herramientas de Microsoft 365 en una sola interfaz.

### 4.1. Arquitectura de Almacenamiento de Teams

Este es uno de los conceptos técnicos más importantes de M365. Teams **no tiene almacenamiento propio de archivos**. Actúa como una fachada que guarda la información en otras plataformas:

* **Chats 1:1 o Chats de Grupo privados:** Cuando envías un archivo por un chat privado a un compañero, ese archivo se sube automáticamente a una carpeta oculta llamada *"Archivos de chat de Microsoft Teams"* dentro de **TU OneDrive**. A continuación, Teams otorga permisos de lectura/escritura a la otra persona del chat automáticamente.
* **Archivos en Canales de un Equipo:** Cuando subes un archivo a la pestaña "Archivos" de un canal de Teams, ese archivo se guarda físicamente en una biblioteca de documentos de **SharePoint Online** vinculada a ese Equipo.

### 4.2. Estructura Lógica: Equipos y Canales

* **Equipos (Teams):** Agrupaciones lógicas de personas, conversaciones, archivos y herramientas (por ejemplo, el "Equipo de Soporte de Informática"). Todo Equipo de Teams tiene por debajo un "Grupo de Microsoft 365" que gestiona la membresía.
* **Canales (Channels):** Son subdivisiones temáticas dentro de un Equipo (por ejemplo, canal "Averías de Hardware", canal "Turnos y Vacaciones"). Existen tres tipos de canales:
    1. *Estándar:* Abiertos a todos los miembros del Equipo.
    2. *Privados:* Restringidos solo a un subconjunto específico de miembros del Equipo. Tienen su propio subsitio de SharePoint independiente para aislar sus archivos.
    3. *Compartidos (Shared Channels):* Permiten invitar a personas (incluso de otras organizaciones) a colaborar *solo* en ese canal, sin tener que añadirlas como invitadas a todo el Equipo general.

---

## 5. SHAREPOINT ONLINE: INTRANET Y GESTIÓN DOCUMENTAL CORPORATIVA

Si OneDrive es "Mis Documentos", SharePoint es la evolución moderna de la "Unidad de Red Compartida del Departamento". Es la plataforma de gestión documental, intranets y sitios de colaboración a nivel organizativo.

### 5.1. Tipos de Sitios en SharePoint

1. **Sitios de Grupo (Team Sites):** Orientados a la colaboración de un equipo cerrado. Están conectados automáticamente a un Grupo de Microsoft 365 y a un Equipo de Teams. Sirven para coeditar, compartir actas y guardar los archivos departamentales.
2. **Sitios de Comunicación (Communication Sites):** Orientados a la difusión de información. Pocos autores publican contenido (noticias, manuales, normativas) para que sea consumido (solo lectura) por un gran número de usuarios (toda la Consejería, por ejemplo). No están vinculados a Teams.

### 5.2. Estructuras de Datos: Bibliotecas y Listas

* **Bibliotecas de Documentos:** Son contenedores para guardar archivos. Soportan control de versiones complejo, extracción y protección de documentos (Check-in / Check-out) para evitar que dos personas editen a la vez si se requiere un control estricto, y flujos de trabajo (aprobaciones).
* **Listas:** Son el equivalente a tablas de bases de datos o excels avanzados. Sirven para almacenar datos estructurados (inventarios, seguimiento de incidencias, listados de contactos). Pueden integrarse con Power Apps para crear formularios de entrada personalizados.

### 5.3. El Concepto de Metadatos

Una de las grandes ventajas de SharePoint frente al servidor de archivos clásico es el uso de **metadatos** (columnas de información) en lugar de complejas estructuras de carpetas anidadas.
En lugar de tener una ruta infinita como `C:\Contratos\2023\Obras\Expediente01.pdf`, en SharePoint los documentos se suben a una única vista plana y se les asignan etiquetas (metadatos): Año (2023), Tipo (Obra), Estado (Aprobado). Esto permite filtrar, agrupar y buscar documentos de forma inmensamente más rápida y dinámica.

### 5.4. Gestión de Permisos (Herencia)

En SharePoint, los permisos fluyen desde arriba hacia abajo.

* **Herencia:** Si un usuario tiene permiso de "Miembro" (Edición) en el nivel superior del Sitio, heredará ese permiso para todas las Bibliotecas, carpetas y archivos que contenga el sitio.
* **Romper la herencia:** El administrador puede seleccionar una carpeta o archivo concreto y "detener la herencia de permisos", creando permisos exclusivos para ese elemento aislando al resto del grupo. (Práctica desaconsejada en exceso porque dificulta enormemente la administración).
