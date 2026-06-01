# TEMA 13: OFIMÁTICA MICROSOFT OFFICE 365: WORD, EXCEL Y POWERPOINT. OUTLOOK: CONFIGURACIÓN DE UN CLIENTE DE CORREO ELECTRÓNICO Y FUNCIONALIDADES. INTEGRACIÓN CON LAS HERRAMIENTAS COLABORATIVAS DE OFFICE 365

---

## 1. INTRODUCCIÓN A MICROSOFT 365 APPS (OFIMÁTICA DE ESCRITORIO)

La suite ofimática de Microsoft 365 (anteriormente Office 365) representa el paso del modelo de licencia perpetua (pago único por versión, ej. Office 2016 o 2019) a un modelo de **suscripción (SaaS)**.

A nivel técnico, las aplicaciones de escritorio (Word, Excel, PowerPoint) utilizan el formato de archivo **Office Open XML** (extensiones acabadas en "x" como `.docx`, `.xlsx`, `.pptx`), que son en realidad contenedores comprimidos (archivos ZIP) que almacenan el texto y los metadatos en formato XML, lo que reduce el tamaño del archivo y disminuye el riesgo de corrupción.

---

## 2. MICROSOFT WORD: PROCESADOR DE TEXTOS AVANZADO

Para un usuario C1, el uso de Word va más allá de escribir texto; implica la automatización y la estructuración lógica de documentos largos (pliegos, normativas, informes).

### 2.1. Estilos y Estructura

* **Los Estilos:** Son conjuntos de formatos (fuente, tamaño, color, espaciado) agrupados bajo un nombre (ej. "Título 1", "Normal", "Énfasis").
  * *Ventaja técnica:* Su uso es obligatorio para generar **Tablas de Contenido (Índices) automáticas**. Si se modifica la definición del estilo "Título 1", todos los títulos del documento que usen ese estilo se actualizarán automáticamente sin tener que ir uno por uno.
* **Saltos de Sección:** Permiten dividir un documento en partes independientes. Son esenciales para tener orientación horizontal y vertical en el mismo documento, o para tener diferentes encabezados/pies de página en diferentes capítulos.

### 2.2. Combinar Correspondencia (Mail Merge)

Herramienta crítica en la Administración para la generación masiva de documentos personalizados (ej. notificaciones o resoluciones a miles de ciudadanos).

* **Componentes:** Requiere un **Documento Principal** (la plantilla en Word) y un **Origen de datos** (una tabla de Excel, una lista de SharePoint o contactos de Outlook).
* **Proceso:** Word inserta "Campos combinados" (ej. `«Nombre»`, `«DNI»`) en el documento. Al ejecutar la combinación, genera un documento nuevo por cada registro del origen de datos.

### 2.3. Revisión y Protección

* **Control de Cambios:** Registra cada inserción, eliminación o cambio de formato, asignándole un color y el nombre del autor. Esencial para la revisión de borradores de leyes o normativas.
* **Restringir Edición:** Permite proteger el documento con contraseña, permitiendo a otros usuarios solo acciones específicas (ej. "Solo lectura", "Solo rellenar formularios" o "Solo añadir comentarios").

---

## 3. MICROSOFT EXCEL: HOJA DE CÁLCULO Y ANÁLISIS DE DATOS

Excel es la herramienta más potente de análisis de datos ofimático.

### 3.1. Fórmulas, Funciones y Referencias

* **Fórmula vs Función:** Una fórmula es una ecuación escrita por el usuario (ej. `=A1+B1`). Una función es una operación predefinida de Excel (ej. `=SUMA(A1:B1)`).
* **Tipos de Referencias (Crítico para el examen):**
  * *Relativas (A1):* Al copiar y pegar la fórmula en otra celda, las filas y columnas se ajustan automáticamente a la nueva posición.
  * *Absolutas ($A$1):* El símbolo del dólar "fija" la columna y la fila. Al copiar la fórmula, siempre apuntará a la celda A1. (Se cambia pulsando la tecla `F4`).
  * *Mixtas ($A1 o A$1):* Fija solo la columna o solo la fila.

### 3.2. Herramientas de Análisis de Datos

* **Tablas Dinámicas (Pivot Tables):** Permiten resumir, analizar, explorar y presentar grandes volúmenes de datos. No modifican los datos de origen, solo crean una "vista" calculada.
* **Validación de Datos:** Restringe el tipo de datos o los valores que los usuarios pueden introducir en una celda (ej. crear un menú desplegable o forzar que una fecha sea posterior a hoy).
* **Formato Condicional:** Aplica un formato (color, icono, barra de datos) a una celda automáticamente basándose en su valor o en el resultado de una fórmula lógica.

---

## 4. MICROSOFT POWERPOINT: PRESENTACIONES PROFESIONALES

### 4.1. Patrón de Diapositivas (Slide Master)

Es la característica de diseño más importante para el cumplimiento corporativo. El Patrón de Diapositivas almacena información sobre el tema y los diseños de una presentación (fondos, colores corporativos, tipografías institucionales, logotipos y marcadores de posición).

* Modificar el Patrón asegura que todas las diapositivas del mismo tipo cambien automáticamente, garantizando la uniformidad y evitando que los usuarios "rompan" el diseño institucional.

### 4.2. Transiciones vs. Animaciones

* **Transiciones:** Es el efecto visual que ocurre al pasar *de una diapositiva a la siguiente*.
* **Animaciones:** Es el efecto aplicado a un *objeto específico dentro de una misma diapositiva* (hacer que una foto aparezca, que un texto se desplace).

---

## 5. MICROSOFT OUTLOOK: CLIENTE DE CORREO Y CONFIGURACIÓN

Outlook es un gestor de información personal (PIM) que integra correo, calendario, contactos y tareas.

### 5.1. Protocolos de Correo Electrónico (Fundamental)

En la configuración manual de Outlook, el técnico debe introducir los puertos y protocolos correctos.

* **Protocolos de Entrada (Recepción):**
  * **POP3 (Post Office Protocol v3):** Descarga los correos del servidor al disco duro local y, por defecto, los borra del servidor. Ideal cuando hay poco espacio en el servidor, pero pésimo si el usuario consulta el correo desde varios dispositivos.
    * *Puertos:* **110** (Sin cifrar) / **995** (Con cifrado SSL/TLS).
  * **IMAP (Internet Message Access Protocol):** Sincroniza el cliente con el servidor. Muestra un "reflejo" de lo que hay en el servidor. Si borras un correo en Outlook, se borra en el servidor y en el móvil.
    * *Puertos:* **143** (Sin cifrar o con STARTTLS) / **993** (Con cifrado SSL/TLS).
  * **MAPI / Exchange:** El protocolo nativo de Microsoft. Sincroniza no solo el correo, sino el calendario, contactos y tareas de forma transparente.
* **Protocolos de Salida (Envío):**
  * **SMTP (Simple Mail Transfer Protocol):** Utilizado para enviar el correo desde el cliente al servidor.
    * *Puertos:* **25** (Clásico, sin cifrar, muy bloqueado por SPAM), **465** (SSL implícito), o **587** (STARTTLS, el estándar actual más recomendado).

### 5.2. Tipos de Archivos de Almacenamiento (PST vs. OST)

* **PST (Personal Storage Table):** Es un archivo de datos local que contiene los correos, calendario y contactos. Se usa comúnmente con cuentas POP3 o para crear copias de seguridad locales (Archivado) vaciando el buzón del servidor. **Peligro:** Si el PC se rompe y no hay backup de este archivo, los correos se pierden.
* **OST (Offline Storage Table):** Es una caché local (una copia sincronizada) del buzón del usuario alojado en el servidor Exchange (o MAPI/IMAP). Permite al usuario leer correos antiguos y redactar respuestas sin conexión a Internet. Al recuperar la conexión, los cambios se sincronizan. Si el archivo OST se corrompe, simplemente se borra y Outlook lo vuelve a descargar del servidor.

### 5.3. Funcionalidades Avanzadas

* **Reglas y Alertas:** Automatizaciones que mueven, marcan o reenvían correos entrantes automáticamente según condiciones (remitente, palabras en el asunto).
* **Acceso Delegado:** Permite a un usuario (ej. un asistente administrativo) leer el correo, enviar mensajes "En nombre de" o gestionar el calendario de otro usuario (ej. un Director General).

---

## 6. INTEGRACIÓN CON LAS HERRAMIENTAS COLABORATIVAS

El salto cualitativo de Office 365 respecto a versiones anteriores es su integración profunda con la nube (OneDrive, SharePoint y Teams).

### 6.1. Autoguardado (AutoSave)

Si un documento de Word/Excel/PowerPoint se crea y se guarda en una ubicación local (C:), el botón de Autoguardado en la esquina superior izquierda estará desactivado.
Solo si el archivo se guarda en una ubicación en la nube (**OneDrive for Business o SharePoint Online**), el Autoguardado se activa. Los cambios se sincronizan en los servidores de Microsoft casi en tiempo real (cada pocos segundos), eliminando la necesidad de pulsar `Ctrl+G` o usar el botón de guardar tradicional.

### 6.2. Coautoría en Tiempo Real

Una vez el documento reside en la nube, múltiples usuarios pueden abrirlo simultáneamente usando sus aplicaciones de escritorio (Word, Excel) o las versiones web.

* El sistema bloquea a nivel de párrafo (en Word) o a nivel de celda (en Excel) para que dos usuarios no escriban exactamente en el mismo carácter a la vez.

### 6.3. Integración Directa (Vínculos Inteligentes)

* En Outlook 365, al intentar adjuntar un archivo que ya reside en OneDrive o SharePoint, el programa no envía el archivo físico pesado (ej. un Excel de 20 MB). En su lugar, envía automáticamente un **Vínculo para compartir** con un icono de nube. Esto evita que los buzones de correo se llenen y garantiza que todos los destinatarios lean siempre la versión más actualizada del documento, sin generar copias conflictivas (V1, V2, V_Final).
* Las aplicaciones de Office están directamente integradas en **Teams**. Se puede abrir y editar un documento de Excel sin salir de la interfaz de Microsoft Teams, facilitando el chat simultáneo sobre el documento que se está editando.
