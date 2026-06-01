# TEMA 18: INTERNET. ARQUITECTURA DE RED: ORIGEN, EVOLUCIÓN Y ESTADO ACTUAL. PRINCIPALES SERVICIOS. PROTOCOLOS HTTP, HTTPS Y TLS. CONFIGURACIÓN DE NAVEGADORES WEB. PRIVACIDAD Y SEGURIDAD DE NAVEGADORES WEB

---

## 1. INTERNET. ARQUITECTURA DE RED: ORIGEN, EVOLUCIÓN Y ESTADO ACTUAL

Internet es una red global descentralizada de redes de ordenadores interconectadas que utilizan la familia de protocolos TCP/IP.

### 1.1. Origen y Evolución

* **Años 60 (ARPANET):** El origen de Internet se sitúa en 1969, cuando el Departamento de Defensa de EE.UU. creó ARPANET. Su diseño introdujo un concepto revolucionario: la **conmutación de paquetes** (dividir la información en pequeños bloques que viajan de forma independiente por diferentes rutas), en lugar de la conmutación de circuitos (líneas telefónicas dedicadas). Si un nodo (ciudad) era destruido, la red buscaba automáticamente otra ruta.
* **1983 (El nacimiento de TCP/IP):** ARPANET abandonó el antiguo protocolo NCP y adoptó oficialmente la pila de protocolos TCP/IP (Transmission Control Protocol / Internet Protocol), creando la base técnica del Internet moderno.
* **1989-1991 (La World Wide Web):** Tim Berners-Lee, en el CERN, inventó la "www". Creó el protocolo HTTP, el lenguaje HTML y el primer navegador web, permitiendo navegar mediante hipervínculos y democratizando el uso de la red.
* **Evolución Web:**
  * *Web 1.0 (90s):* Web estática, de solo lectura.
  * *Web 2.0 (2000s):* Web social y colaborativa. El usuario genera contenido (blogs, redes sociales, foros).
  * *Web 3.0 (Actualidad):* Web semántica, descentralizada, inteligencia artificial y Edge Computing.

### 1.2. Estado Actual y Arquitectura de Red (BGP y Sistemas Autónomos)

La arquitectura de Internet actual no tiene un nodo central. Es una estructura de **Sistemas Autónomos (AS)**.

* **Sistemas Autónomos (AS):** Son grandes redes o grupos de redes controladas por una única entidad administrativa (por ejemplo, Telefónica, Google, o la Red SARA de la Administración). A cada AS se le asigna un número único (ASN).
* **BGP (Border Gateway Protocol):** Es el "protocolo de enrutamiento de Internet". Los routers de borde de cada Sistema Autónomo se comunican mediante BGP para intercambiar información sobre qué direcciones IP tienen detrás y cuál es la ruta más corta/eficiente para llegar a ellas.
* **Niveles de Proveedores (Tiers):**
  * *Tier 1:* Proveedores de infraestructura troncal global (Backbone). Poseen cables submarinos e intercontinentales. No pagan por conectarse a otros Tier 1.
  * *Tier 2:* Proveedores nacionales o regionales que compran tránsito a los Tier 1 y hacen *peering* (intercambio gratuito) entre ellos.
  * *Tier 3:* Proveedores de acceso local (el ISP que da Internet al ciudadano en su casa).

---

## 2. PRINCIPALES SERVICIOS DE INTERNET

Los servicios operan en la **Capa de Aplicación** (Capa 7 de OSI o Capa 4 de TCP/IP) y utilizan los protocolos de transporte subyacentes (TCP o UDP).

* **DNS (Domain Name System - Puerto 53 TCP/UDP):** El "listín telefónico" de Internet. Traduce nombres de dominio legibles por humanos (`www.juntaex.es`) a direcciones IP legibles por máquinas (`82.223.x.x`). Funciona de forma jerárquica (Servidores Raíz -> Servidores TLD (.es, .com) -> Servidores Autoritativos).
* **DHCP (Dynamic Host Configuration Protocol - Puertos 67/68 UDP):** Asigna dinámicamente direcciones IP, máscara de subred, puerta de enlace y servidores DNS a los clientes que se conectan a una red.
* **FTP (File Transfer Protocol - Puertos 20/21 TCP):** Protocolo clásico para transferencia de archivos. Es inseguro por defecto (texto plano). Hoy en día se sustituye por **SFTP** (FTP sobre SSH) o **FTPS** (FTP con capa TLS).
* **SSH (Secure Shell - Puerto 22 TCP):** Permite el acceso remoto seguro (consola de comandos cifrada) a servidores, sustituyendo al antiguo e inseguro Telnet (puerto 23).
* **NTP (Network Time Protocol - Puerto 123 UDP):** Sincroniza los relojes de los sistemas informáticos. Es crítico en la Administración porque si la hora de un servidor y un cliente difiere, los certificados digitales y los protocolos de seguridad (como TLS o Kerberos) fallarán, impidiendo la conexión.

---

## 3. PROTOCOLOS HTTP, HTTPS Y TLS

El protocolo de transferencia de hipertexto es la base de la WWW.

### 3.1. HTTP (Puerto 80 TCP)

Es un protocolo **sin estado (stateless)** y de texto plano. Cada petición es independiente; el servidor no "recuerda" peticiones anteriores (por eso se inventaron las cookies).
**Métodos HTTP (Verbos):**

* `GET`: Solicita datos al servidor (ej. cargar una página web). Los parámetros viajan visibles en la URL.
* `POST`: Envía datos al servidor para crear un recurso (ej. enviar un formulario con usuario y contraseña). Los datos viajan ocultos en el cuerpo (body) del mensaje.
* `PUT` / `PATCH`: Actualizan un recurso existente en el servidor.
* `DELETE`: Elimina un recurso.

**Códigos de Estado HTTP (Respuestas del Servidor):**

* **1xx (Informativos):** Petición recibida, el proceso continúa.
* **2xx (Éxito):** `200 OK` (La petición se procesó correctamente).
* **3xx (Redirección):** `301 Moved Permanently` (La web ha cambiado de dirección).
* **4xx (Error del Cliente):** `403 Forbidden` (Acceso denegado), `404 Not Found` (El recurso o página no existe).
* **5xx (Error del Servidor):** `500 Internal Server Error` (Fallo interno en el código del servidor web), `503 Service Unavailable` (Servidor caído o en mantenimiento).

### 3.2. HTTPS y TLS (Puerto 443 TCP)

HTTPS no es un protocolo nuevo, es simplemente "HTTP encapsulado dentro de una capa de seguridad TLS" (antiguamente SSL). Proporciona Autenticación (el servidor es quien dice ser), Confidencialidad (cifrado) e Integridad (los datos no se han alterado en tránsito).

**Funcionamiento del Handshake (Apretón de manos) TLS:**

1. **Client Hello:** El navegador dice al servidor qué versiones de TLS soporta y qué algoritmos de cifrado (Cipher Suites) conoce.
2. **Server Hello & Certificate:** El servidor elige el algoritmo y envía su **Certificado Digital** (que contiene su Clave Pública y está firmado por una Autoridad de Certificación - CA).
3. **Key Exchange (Intercambio de Claves):** El navegador verifica que el certificado es válido. A continuación, utilizando criptografía **Asimétrica** (RSA o Diffie-Hellman), el navegador y el servidor negocian de forma segura una **Clave de Sesión Simétrica**.
4. **Tráfico Cifrado:** A partir de ese momento, todos los datos (el GET, el POST, las contraseñas) se cifran rápidamente utilizando la clave Simétrica acordada.

*Nota técnica para C1:* La versión actual y recomendada en AAPP es **TLS 1.3**, que es mucho más rápida (reduce los pasos del Handshake) y elimina algoritmos de cifrado antiguos y vulnerables presentes en TLS 1.2.

---

## 4. CONFIGURACIÓN DE NAVEGADORES WEB

Los navegadores (Edge, Chrome, Firefox) son las aplicaciones más utilizadas en un puesto de trabajo. Su configuración a nivel corporativo se gestiona centralizadamente (GPO en Windows).

### 4.1. Configuración de Proxy

En entornos corporativos, el navegador no sale directamente a Internet, sino a través de un servidor Proxy que filtra el contenido.

* Se configura manualmente especificando la IP y el Puerto del proxy, o de forma automática mediante un archivo **PAC (Proxy Auto-Configuration)** o el protocolo **WPAD**.

### 4.2. Motores de Renderizado

* **Blink (Chromium):** Motor utilizado por Google Chrome, Microsoft Edge moderno, Opera y Vivaldi. (Es el estándar de facto actual).
* **Gecko:** Motor utilizado por Mozilla Firefox.
* **WebKit:** Motor de Safari (Apple).

### 4.3. Gestión de la Caché

El navegador guarda copias locales (imágenes, hojas de estilo CSS, scripts JS) de las webs visitadas en el disco duro. Si el usuario vuelve a visitar la web, se carga desde el disco en milisegundos en lugar de descargarla otra vez. El operador debe saber vaciar la caché (`Ctrl+Shift+Supr`) cuando un usuario dice que "una página de la Junta se ve mal o desactualizada" debido a una caché corrupta o antigua.

---

## 5. PRIVACIDAD Y SEGURIDAD EN NAVEGADORES WEB

El navegador es un campo de batalla crítico para la seguridad del Endpoint.

### 5.1. Políticas del Mismo Origen (SOP - Same-Origin Policy)

Es el concepto de seguridad más crítico implementado por los navegadores. Impide que un script cargado desde un origen (ej. `web-mala.com`) pueda leer o interactuar con los datos de una pestaña abierta de otro origen distinto (ej. `sede-electronica.juntaex.es`). Si no existiera la SOP, una web maliciosa podría robar tu sesión bancaria abierta en otra pestaña.

* *CORS (Cross-Origin Resource Sharing):* Es el mecanismo oficial para "relajar" la SOP y permitir controladamente que una web consuma recursos (APIs) de un dominio diferente.

### 5.2. Cookies de Navegación

Pequeños archivos de texto que las webs guardan en el navegador para tener "estado" (recordar el inicio de sesión o los artículos de un carrito de la compra).

* **First-Party Cookies (Propias):** Creadas por el dominio que el usuario está visitando. Son esenciales para el funcionamiento web.
* **Third-Party Cookies (De Terceros):** Creadas por dominios externos (ej. redes de anuncios, botones de Facebook integrados). Son el principal problema de privacidad, ya que se usan para rastrear al usuario por toda la web. (Los navegadores modernos tienden a bloquearlas por defecto).
* **Banderas de Seguridad (Flags):** Las cookies críticas (como el ID de sesión) deben emitirse desde el servidor con dos banderas de seguridad activadas:
  * `Secure`: Obliga a que la cookie solo viaje por conexiones HTTPS.
  * `HttpOnly`: Impide que la cookie sea leída por scripts locales (JavaScript), mitigando ataques XSS (Cross-Site Scripting).

### 5.3. HSTS (HTTP Strict Transport Security)

Es un mecanismo de seguridad (una cabecera que envía el servidor web) que le dice al navegador: "A partir de ahora, comunícate con este dominio única y exclusivamente por HTTPS, aunque el usuario teclee manualmente *http://...*". Evita ataques MitM (Man in the Middle) de rebajado (downgrade) de protocolo.

### 5.4. Sandboxing (Aislamiento de Procesos)

Los navegadores modernos ejecutan cada pestaña y cada extensión en un "SandBox" (caja de arena) o proceso separado en la memoria RAM. Si una web contiene código malicioso que logra bloquear o comprometer la pestaña, el resto de pestañas y el sistema operativo subyacente (Windows) permanecen aislados y seguros.

### 5.5. Fingerprinting (Huella Digital)

Técnica avanzada de rastreo sin usar cookies. La web lee los datos del entorno del usuario (resolución de pantalla, versión exacta del navegador, fuentes tipográficas instaladas, tarjeta gráfica) para crear un "hash" o huella única que permite identificar a ese PC específico de entre millones, comprometiendo severamente el anonimato y la privacidad.
