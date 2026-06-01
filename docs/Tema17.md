# TEMA 17: SEGURIDAD Y PROTECCIÓN EN REDES DE COMUNICACIONES, CORREO Y SERVICIOS DE INTERNET. SEGURIDAD PERIMETRAL. ACCESO REMOTO SEGURO A REDES. REDES PRIVADAS VIRTUALES (VPN). TÉCNICAS Y MECANISMOS DE SEGURIDAD

---

## 1. SEGURIDAD Y PROTECCIÓN EN REDES DE COMUNICACIONES

La seguridad en redes tiene como objetivo proteger la infraestructura subyacente y los datos que transitan por ella frente a interceptaciones, modificaciones o interrupciones.

### 1.1. Principales Amenazas en Tránsito

* **Sniffing (Husmeo):** Captura pasiva del tráfico de red utilizando analizadores de protocolos (como Wireshark). Si el tráfico viaja en texto plano (HTTP, Telnet, FTP), el atacante puede leer contraseñas y datos confidenciales.
* **Spoofing (Suplantación):** Falsificación de la identidad en la red.
  * *IP Spoofing:* Falsificar la dirección IP de origen en la cabecera del paquete para hacerse pasar por una máquina de confianza.
  * *ARP Spoofing/Poisoning:* Envenenar la caché ARP de los equipos de la red local para asociar la dirección MAC del atacante con la IP de la puerta de enlace (Router), logrando interceptar todo el tráfico.
* **Man-in-the-Middle (MitM):** El atacante se sitúa lógicamente entre dos partes que creen estar comunicándose directamente, interceptando y pudiendo alterar la información al vuelo.
* **Ataques de Denegación de Servicio (DoS / DDoS):** Saturar los recursos de un servidor o el ancho de banda de un enlace de red con tráfico basura para dejarlo indisponible para los usuarios legítimos.

---

## 2. SEGURIDAD PERIMETRAL

La seguridad perimetral es la primera línea de defensa. Separa la red interna (confiable) de las redes externas (no confiables, como Internet), controlando rigurosamente el tráfico que cruza esa frontera.

### 2.1. Cortafuegos (Firewalls)

Dispositivos hardware o software que filtran el tráfico basándose en un conjunto de reglas.

* **Filtrado de Paquetes (Stateless):** Operan en la Capa 3 (Red) y 4 (Transporte). Analizan cada paquete de forma individual basándose en IP de origen/destino y puerto de origen/destino. Son rápidos pero ciegos al contexto.
* **Inspección de Estado (Stateful):** Mantienen una "tabla de estado" de todas las conexiones activas. Si un usuario interno inicia una petición web (saliente), el firewall permite dinámicamente el tráfico de respuesta (entrante) correspondiente a esa conexión específica.
* **Cortafuegos de Nueva Generación (NGFW):** Operan hasta la Capa 7 (Aplicación). No solo miran los puertos, sino que entienden qué aplicación genera el tráfico. Pueden bloquear Facebook, pero permitir el correo electrónico, aunque ambos usen el puerto 443 (HTTPS). Integran antivirus de red e inspección profunda de paquetes (DPI).

### 2.2. Sistemas IDS e IPS

* **IDS (Intrusion Detection System):** Sistema pasivo. Escucha una copia del tráfico de red y genera alertas si detecta firmas de ataques conocidos o anomalías en el comportamiento. *No bloquea el tráfico*.
* **IPS (Intrusion Prevention System):** Sistema activo. Se coloca "en línea" (in-line) con el tráfico. Si detecta un paquete malicioso, tiene la capacidad de descartarlo y bloquear la conexión en tiempo real.

### 2.3. Arquitectura DMZ (Zona Desmilitarizada)

Una DMZ es una subred aislada lógicamente que se sitúa entre la red interna (LAN) e Internet.

* **Propósito:** Alojar los servidores que deben ser accesibles desde el exterior (Servidor Web de la Junta, Servidor de Correo Front-End, Servidor DNS externo).
* **Funcionamiento:** Si un atacante compromete el Servidor Web situado en la DMZ, no tendrá acceso directo a la red interna (donde están las bases de datos y los PCs de los empleados), ya que un cortafuegos interno bloquea el tráfico originado desde la DMZ hacia la LAN.

### 2.4. Servidores Proxy y WAF

* **Proxy de Salida (Forward Proxy):** Intermediario para las conexiones de los empleados hacia Internet. Oculta las IPs internas, cachea páginas web para ahorrar ancho de banda y filtra contenidos (bloqueando acceso a páginas de apuestas o malware).
* **WAF (Web Application Firewall):** Un cortafuegos especializado que se sitúa delante de los servidores web públicos. Inspecciona el tráfico HTTP/HTTPS buscando ataques específicos contra aplicaciones web, como Inyección SQL (SQLi) o Cross-Site Scripting (XSS), que un firewall tradicional de red no detectaría.

---

## 3. SEGURIDAD EN CORREO Y SERVICIOS DE INTERNET

### 3.1. Protección del Correo Electrónico

El correo es el principal vector de entrada de malware y phishing. La seguridad se gestiona mediante pasarelas de correo seguras (Secure Email Gateways - SEG) que realizan filtrado antispam, escaneo antivirus de adjuntos y análisis de URLs en tiempo real (Sandboxing).

Para evitar que los ciberdelincuentes suplanten el dominio de la Administración (ej. enviando un correo falso desde `director@juntaex.es`), se utilizan tres registros DNS críticos:

1. **SPF (Sender Policy Framework):** Es un registro de texto en el DNS que publica una lista de las direcciones IP (servidores) que están autorizadas a enviar correos en nombre de ese dominio.
2. **DKIM (DomainKeys Identified Mail):** Añade una firma criptográfica invisible a la cabecera de cada correo saliente. El servidor receptor usa la clave pública publicada en el DNS para verificar que el correo no ha sido modificado en tránsito.
3. **DMARC:** Es la política suprema que le dice al servidor receptor qué debe hacer si un correo falla las comprobaciones de SPF o DKIM (ej. "Rechazar el correo" o "Enviarlo a la carpeta de Spam").

### 3.2. Seguridad en la Navegación (Internet)

* **HTTPS y TLS:** El protocolo HTTP transmite datos en texto plano. HTTPS utiliza el protocolo **TLS (Transport Layer Security)**, el sucesor seguro de SSL, para establecer un canal cifrado entre el navegador del usuario y el servidor web, garantizando la confidencialidad y la integridad mediante certificados digitales.

---

## 4. ACCESO REMOTO SEGURO Y REDES PRIVADAS VIRTUALES (VPN)

Con la generalización del teletrabajo, el acceso desde redes públicas (hogar, wifi de cafeterías) a la red corporativa requiere de tecnologías de tunelización cifrada.

### 4.1. Concepto de VPN

Una VPN (Virtual Private Network) crea una conexión punto a punto lógica, cifrada y segura a través de una red pública e insegura como Internet. El tráfico viaja encapsulado (un paquete de red dentro de otro paquete de red) formando un "túnel".

### 4.2. VPN IPsec (Internet Protocol Security)

Es el estándar de facto para VPNs corporativas. Opera en la **Capa 3 (Red)** del modelo OSI.

* **Componentes principales:**
  * **IKE (Internet Key Exchange):** Protocolo que negocia los parámetros de seguridad y establece el intercambio inicial de claves criptográficas entre las dos partes.
  * **AH (Authentication Header):** Proporciona integridad y autenticación del origen de los datos, pero *no cifra* el contenido (payload). Prácticamente en desuso por sí solo.
  * **ESP (Encapsulating Security Payload):** Proporciona cifrado del contenido (confidencialidad), además de autenticación e integridad.
* **Modos de funcionamiento:**
  * **Modo Transporte:** Solo se cifra la carga útil (payload) del paquete IP original. La cabecera IP original (con las IP origen y destino reales) se mantiene en texto plano. Se usa generalmente para conexiones cliente-servidor de extremo a extremo.
  * **Modo Túnel:** El paquete IP original al completo (cabecera + payload) se cifra y se encapsula dentro de un **nuevo paquete IP** con una nueva cabecera. Es el modo estándar para conectar dos sedes a través de Internet (VPN Site-to-Site), ya que oculta por completo las direcciones IP de las redes internas.

### 4.3. VPN SSL / TLS

A diferencia de IPsec, operan en las **Capas 4 a 7** (Transporte/Aplicación).

* **Características:** Utilizan el mismo protocolo criptográfico que las páginas web seguras (TLS) utilizando el puerto TCP 443.
* **Ventajas en el teletrabajo:** Como el puerto 443 casi nunca está bloqueado por los routers y firewalls de los operadores domésticos (a diferencia de los puertos especiales que requiere IPsec), las VPNs SSL son mucho más fáciles de desplegar para usuarios móviles (Client-to-Site).
* *Ejemplos comunes:* OpenVPN, Microsoft SSTP.

---

## 5. TÉCNICAS Y MECANISMOS DE SEGURIDAD (CONTROL DE ACCESO)

Para controlar quién se conecta a la red y qué puede hacer, se implementan marcos arquitectónicos de control de acceso.

### 5.1. El Modelo AAA

Es un marco conceptual fundamental en seguridad de redes:

1. **Autenticación (Authentication):** Identificar inequívocamente al usuario o dispositivo (¿Quién eres?). Se basa en algo que sabes (contraseña), algo que tienes (tarjeta inteligente) o algo que eres (biometría).
2. **Autorización (Authorization):** Determinar a qué recursos tiene acceso el usuario una vez autenticado (¿Qué puedes hacer?).
3. **Contabilidad / Auditoría (Accounting):** Registrar y monitorizar las acciones que realizó el usuario, cuánto tiempo estuvo conectado y qué datos transfirió (¿Qué hiciste?).

### 5.2. Protocolos RADIUS y TACACS+

Son servidores centralizados que implementan el modelo AAA. Si un usuario intenta conectarse a la VPN o al Wi-Fi corporativo, el Router/Switch no verifica la contraseña localmente, sino que reenvía la petición al servidor AAA central.

* **RADIUS (Remote Authentication Dial-In User Service):** Protocolo estándar abierto. Combina Autenticación y Autorización en el mismo proceso. Utiliza protocolo de transporte UDP. Solo cifra la contraseña en el paquete de red.
* **TACACS+ (Terminal Access Controller Access-Control System Plus):** Protocolo propietario de Cisco (aunque muy estandarizado). Separa la Autenticación de la Autorización, permitiendo un control de comandos muy granular (ej. permitir a un técnico júnior usar el comando `show` pero no `configure` en un switch). Utiliza TCP y cifra el paquete de red completo.

### 5.3. Control de Acceso a la Red (NAC / 802.1X)

El estándar **IEEE 802.1X** es un mecanismo de autenticación a nivel de puerto físico.

* **Funcionamiento:** Si un intruso entra en una oficina pública y conecta su portátil a una toma de red de la pared (RJ45), el switch bloquea el tráfico de datos inmediatamente. El switch (Autenticador) pide credenciales al portátil (Suplicante) y las envía al servidor RADIUS. Solo si el dispositivo es corporativo y el usuario es válido, el puerto del switch se "abre" y se le asigna una VLAN de trabajo.
* En soluciones NAC (Network Access Control) modernas, además de la contraseña, se verifica la "Postura" del equipo: ¿Tiene el antivirus actualizado?, ¿Tiene los parches de Windows instalados? Si no cumple, se le asigna una VLAN de cuarentena aislada.
