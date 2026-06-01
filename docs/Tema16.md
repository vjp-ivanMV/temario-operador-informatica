# TEMA 16: SEGURIDAD INFORMÁTICA EN EL PUESTO DE USUARIO: MECANISMOS DE INFECCIÓN Y PROTECCIÓN EN LOS SISTEMAS OPERATIVOS DE ORDENADORES PERSONALES. ANTIVIRUS. MALWARE: VIRUS, GUSANOS, TROYANOS, ADWARE, SPYWARE Y RANSOMWARE

---

## 1. INTRODUCCIÓN A LA SEGURIDAD EN EL ENDPOINT

En el ámbito de la ciberseguridad corporativa, el puesto de trabajo del empleado público (el PC de escritorio o el portátil) se denomina **Endpoint** (Punto final). La seguridad perimetral (cortafuegos de la red general) no es suficiente si el usuario ejecuta un archivo malicioso dentro de la red corporativa. Por ello, la seguridad en el puesto de usuario se basa en el principio de **Defensa en Profundidad** (múltiples capas de seguridad superpuestas).

El objetivo principal es proteger los tres pilares de la seguridad de la información (la tríada CID): **Confidencialidad, Integridad y Disponibilidad** de los datos públicos.

---

## 2. MECANISMOS DE INFECCIÓN (VECTORES DE ATAQUE)

Un vector de ataque es la ruta o método utilizado por el software malicioso (malware) o un atacante (hacker) para comprometer un equipo.

### 2.1. Ingeniería Social y Phishing

Es el vector de infección número uno en las Administraciones Públicas. No ataca a los sistemas, sino a la psicología del usuario.

* **Phishing:** Correos electrónicos fraudulentos enviados de forma masiva que suplantan la identidad de una entidad de confianza (un banco, Correos, la Seguridad Social) para engañar al usuario y que haga clic en un enlace malicioso o descargue un adjunto infectado.
* **Spear Phishing:** Un ataque altamente dirigido y personalizado. El atacante investiga previamente a un empleado público concreto (por ejemplo, a un jefe de servicio) y le envía un correo que parece provenir de su superior o de un proveedor habitual.

### 2.2. Explotación de Vulnerabilidades (Exploits)

Los sistemas operativos y las aplicaciones (navegadores, lectores PDF, Office) tienen fallos de programación (vulnerabilidades).

* **Vulnerabilidades Zero-Day (Día Cero):** Son fallos críticos que acaban de ser descubiertos por los atacantes y para los cuales el fabricante aún no ha publicado un parche de seguridad.
* **Drive-by Download:** Descargas automáticas "al pasar". El simple hecho de que un usuario visite una página web comprometida (sin ni siquiera hacer clic en descargar nada) permite que un script oculto detecte una vulnerabilidad en su navegador web y descargue el malware de forma invisible en su equipo.

### 2.3. Dispositivos Extraíbles (USB)

Históricamente, los "pendrives" han sido grandes vectores de infección.

* **Abuso de Autorun/AutoPlay:** Antiguamente, Windows ejecutaba automáticamente el archivo `autorun.inf` al conectar un USB. Aunque Microsoft deshabilitó esta función por defecto, los usuarios suelen hacer doble clic en archivos disfrazados de carpetas.
* **BadUSB / Rubber Ducky:** Un ataque físico. Un dispositivo que parece un pendrive normal pero, al conectarlo, el sistema operativo lo reconoce como si fuera un teclado y comienza a escribir comandos maliciosos a una velocidad sobrehumana (abriendo consolas PowerShell y descargando malware).

### 2.4. Macros Maliciosas (Office)

Documentos de Word o Excel que contienen código de programación (VBA - Visual Basic for Applications). Al abrir el documento, se pide al usuario que "Habilite el contenido". Si lo hace, la macro se ejecuta y descarga el malware real de Internet (técnica conocida como *Dropper*).

---

## 3. MECANISMOS DE PROTECCIÓN EN LOS SISTEMAS OPERATIVOS

Para mitigar los vectores de infección, los sistemas operativos modernos (como Windows 11) integran múltiples barreras arquitectónicas.

### 3.1. Control de Cuentas de Usuario (UAC - User Account Control)

Mecanismo fundamental de Windows introducido desde Windows Vista.

* **Principio de Menor Privilegio:** Incluso si el usuario tiene una cuenta del grupo Administradores, Windows ejecuta todos los programas con privilegios estándar.
* **Elevación segura:** Cuando un programa intenta hacer un cambio a nivel de sistema (modificar el registro, instalar software, alterar carpetas de Windows), la pantalla se oscurece (Escritorio Seguro) y aparece un cuadro de diálogo del UAC solicitando permiso expreso o credenciales. Esto impide que el malware se instale silenciosamente en segundo plano.

### 3.2. Aislamiento y Virtualización (Sandboxing)

* **ASLR (Address Space Layout Randomization):** Carga los componentes del sistema operativo y los programas en ubicaciones de memoria RAM aleatorias cada vez que se reinicia el PC. Así, el malware no puede predecir dónde inyectar el código malicioso.
* **DEP (Data Execution Prevention):** Marca ciertas zonas de la memoria RAM como "Solo datos". Si el malware intenta ejecutar código desde esas zonas, DEP cierra el programa para evitar la infección.
* **Windows Sandbox:** Entorno de escritorio temporal y aislado basado en hipervisor (virtualización). Permite a un administrador ejecutar un archivo sospechoso de forma segura. Al cerrar el Sandbox, todo su contenido se borra irreversiblemente.

### 3.3. Políticas de Ejecución (GPOs) y AppLocker

En un dominio corporativo (Active Directory), los administradores aplican políticas para restringir qué puede hacer el usuario.

* **AppLocker / Windows Defender Application Control (WDAC):** Permite crear reglas de "Lista Blanca" (Whitelisting). En lugar de intentar bloquear el malware conocido, el sistema operativo bloquea la ejecución de *absolutamente todo*, excepto de aquellos programas que estén firmados digitalmente por la Administración o instalados en carpetas seguras como `C:\Program Files`. Si un usuario descarga un archivo `.exe` malicioso en "Descargas" y hace doble clic, AppLocker bloquea la ejecución.

### 3.4. Cortafuegos (Firewall Local)

Software integrado (como Windows Defender Firewall) que monitoriza y filtra el tráfico de red entrante y saliente del puesto de usuario basándose en reglas predefinidas, bloqueando conexiones no autorizadas (vital para frenar la expansión de Gusanos).

---

## 4. ANTIVIRUS Y SOLUCIONES EDR

El concepto de Antivirus (AV) tradicional ha evolucionado enormemente.

### 4.1. Antivirus Tradicional (Basado en Firmas)

Funciona como una base de datos de delincuentes. El fabricante del AV analiza un nuevo virus, extrae su "huella digital" (un hash o firma) y actualiza la base de datos de los clientes.

* *Problema:* Solo puede detectar malware que ya conoce. Si se crea un virus nuevo hoy (Zero-day) o un malware polimórfico (que cambia su propio código en cada infección para alterar su firma), el AV tradicional no lo detectará.

### 4.2. Análisis Heurístico y EDR (Endpoint Detection and Response)

Para solventar las carencias de las firmas, se utiliza la **Heurística** (análisis de comportamiento). En lugar de buscar una firma conocida, el software observa qué *intenta hacer* el archivo. Si un programa intenta cifrar cientos de archivos de Excel rápidamente o inyectar código en un proceso del sistema, el motor heurístico lo detendrá, aunque no tenga su firma.

* **EDR:** Es la evolución corporativa del antivirus. No solo bloquea, sino que recopila y registra todas las acciones del equipo (procesos, conexiones de red, cambios en el registro) enviándolas a una consola central. Esto permite a los analistas de seguridad (SOC) investigar cómo entró el malware (Análisis Forense) y aislar el equipo de la red con un clic.

---

## 5. TAXONOMÍA DEL MALWARE (SOFTWARE MALICIOSO)

El término **Malware** (Malicious Software) engloba cualquier programa diseñado para causar daños o acceder de forma no autorizada a un sistema. Es vital para el examen conocer las diferencias exactas entre los distintos tipos.

### 5.1. Virus

Programa malicioso diseñado para alterar el funcionamiento del equipo.

* **Característica principal:** Necesita "infectar" o **adherirse a un archivo anfitrión legítimo** (un `.exe` o documento) para poder existir, al igual que un virus biológico necesita una célula.
* **Propagación:** No se propaga por sí solo. Requiere la intervención humana (que el usuario copie el archivo infectado a otro PC en un pendrive o lo envíe por correo) y que lo ejecute voluntaria o involuntariamente.

### 5.2. Gusanos (Worms)

Programa malicioso diseñado para replicarse y expandirse agresivamente por redes informáticas.

* **Característica principal:** A diferencia del virus, el gusano **no necesita un archivo anfitrión ni la intervención del usuario**. Se ejecuta a sí mismo como un proceso independiente y busca activamente vulnerabilidades en la red para copiarse a otros ordenadores vulnerables (ej. Conficker, o el módulo de expansión de WannaCry explotando el protocolo SMB).
* **Impacto:** Suelen causar colapsos en las redes corporativas debido al consumo extremo de ancho de banda generado por su propagación masiva.

### 5.3. Troyanos (Trojans)

Recibe su nombre del Caballo de Troya.

* **Característica principal:** Se presenta al usuario como un **software legítimo, inofensivo e incluso útil** (un juego gratis, un parche para un programa, una utilidad para limpiar el PC). Una vez que el usuario lo instala, el programa realiza su función aparente, pero en segundo plano abre una "puerta trasera" (Backdoor).
* **Diferencia clave:** Los troyanos **no se autorreplican** ni infectan otros archivos.
* **RAT (Remote Access Trojan):** Variante común que permite al atacante tomar control total remoto del PC de la víctima (ver la cámara, controlar el ratón, leer archivos).

### 5.4. Adware (Advertising-Supported Software)

Software cuyo objetivo es mostrar publicidad intrusiva y no deseada en el equipo del usuario (ventanas emergentes constantes, redirección a sitios de compras).

* **Impacto:** Aunque suele considerarse de bajo riesgo en comparación con otros, consume enormes recursos del equipo (lentitud extrema) y a menudo se instala oculto dentro de software "gratuito".

### 5.5. Spyware (Software Espía)

Software diseñado para recopilar información sobre el usuario o la organización sin su conocimiento ni consentimiento.

* **Tipos comunes:**
  * *Keyloggers:* Registran cada pulsación del teclado para robar contraseñas, números de tarjeta o mensajes confidenciales.
  * *Monitores de actividad:* Capturan la pantalla periódicamente o registran el historial de navegación.
* **Ejemplo famoso:** Pegasus (software espía avanzado a nivel estatal).

### 5.6. Ransomware (Secuestro de Datos)

Es actualmente la amenaza más devastadora y rentable para las organizaciones públicas y privadas.

* **Funcionamiento:** Una vez infecta el equipo, utiliza algoritmos de cifrado de grado militar (ej. AES-256 o RSA) para **encriptar todos los documentos, bases de datos y fotos** del disco duro y de las unidades de red compartidas a las que el usuario tenga acceso.
* **Extorsión:** Tras el cifrado, bloquea la pantalla o deja un archivo de texto exigiendo el pago de un "rescate" (ransom), generalmente en criptomonedas (Bitcoin), a cambio de la clave de descifrado.
* **Doble extorsión:** Hoy en día, antes de cifrar, los atacantes exfiltran (roban) una copia de los datos confidenciales y amenazan con publicarlos en la "Deep Web" si la Administración no paga, exponiéndose a enormes multas de la Agencia de Protección de Datos y daños reputacionales.
* **Defensa:** La única defensa 100% efectiva contra un ataque de ransomware consumado es disponer de copias de seguridad desconectadas de la red (Backups Offline o inmutables).
