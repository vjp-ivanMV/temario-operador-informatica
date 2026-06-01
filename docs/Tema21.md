# TEMA 21: REDES INALÁMBRICAS IEEE 802.11: ESTÁNDARES. TÉCNICAS DE TRANSMISIÓN. DISPOSITIVOS DE INTERCONEXIÓN. TOPOLOGÍAS. SEGURIDAD, AUTENTICACIÓN 802.1X

---

## 1. INTRODUCCIÓN Y TÉCNICAS DE TRANSMISIÓN

Las redes inalámbricas de área local (WLAN) utilizan ondas de radiofrecuencia (RF) o infrarrojos para transmitir datos por el aire, eliminando la necesidad de cableado físico. El estándar **IEEE 802.11**, comercialmente conocido como **Wi-Fi**, opera en las bandas de frecuencia ISM (Industrial, Scientific, and Medical) que no requieren licencia: principalmente **2.4 GHz**, **5 GHz** y, más recientemente, **6 GHz**.

### 1.1. Técnicas de Transmisión de Espectro Ensanchado

Para evitar interferencias y solapamientos en frecuencias públicas, 802.11 utiliza técnicas complejas de modulación a nivel de la Capa Física (Capa 1 del modelo OSI):

* **DSSS (Direct Sequence Spread Spectrum):** Usado en los primeros estándares (802.11b). Multiplica los datos por un código de "ruido" de banda ancha (código Barker). Es muy resistente a las interferencias, pero ineficiente en cuanto a velocidad.
* **OFDM (Orthogonal Frequency-Division Multiplexing):** Es la tecnología base desde 802.11a/g hasta la actualidad. Divide el canal de transmisión de radio en múltiples subportadoras más pequeñas y estrechas que transmiten datos simultáneamente en frecuencias "ortogonales" (matemáticamente perpendiculares) para que no interfieran entre sí.
* **MIMO (Multiple Input, Multiple Output):** Introducido en 802.11n. Utiliza múltiples antenas tanto en el emisor (AP) como en el receptor (Cliente) para aprovechar un fenómeno físico llamado *propagación multitrayecto* (los rebotes de las ondas en las paredes). Permite enviar flujos de datos espaciales paralelos, multiplicando el ancho de banda.
* **MU-MIMO (Multi-User MIMO):** Introducido en 802.11ac Wave 2. Permite al Punto de Acceso transmitir flujos de datos a *múltiples clientes de forma simultánea* (en lugar de tener que atenderlos uno a uno en microsegundos), mejorando drásticamente el rendimiento en redes muy congestionadas.

---

## 2. EVOLUCIÓN DE LOS ESTÁNDARES IEEE 802.11

Para el examen, es imprescindible dominar las características de cada enmienda del estándar y su nomenclatura comercial.

* **802.11b (Wi-Fi 1 - 1999):** Opera solo en la banda de **2.4 GHz**. Velocidad teórica máxima de **11 Mbps**. Modulación DSSS.
* **802.11a (Wi-Fi 2 - 1999):** Opera en la banda de **5 GHz**. Velocidad teórica de **54 Mbps**. Fue el primero en usar modulación OFDM. Al usar 5 GHz, tiene menor alcance físico que la norma 'b' pero no sufre las interferencias de microondas o Bluetooth.
* **802.11g (Wi-Fi 3 - 2003):** Opera en **2.4 GHz**. Velocidad de **54 Mbps**. Introduce OFDM en 2.4 GHz. Es retrocompatible con 802.11b.
* **802.11n (Wi-Fi 4 - 2009):** Opera simultáneamente en **2.4 GHz y 5 GHz**. Velocidad de hasta **600 Mbps**. Hito tecnológico: introduce **MIMO** y la agregación de tramas (MAC).
* **802.11ac (Wi-Fi 5 - 2013):** Opera **exclusivamente en 5 GHz**. Alcanza velocidades Gigabit (hasta **6.9 Gbps** teóricos). Introduce modulación 256-QAM, canales más anchos (hasta 160 MHz) y **MU-MIMO** (solo en enlace descendente, AP a Cliente).
* **802.11ax (Wi-Fi 6 / 6E - 2019/2020):** Opera en 2.4 GHz, 5 GHz y añade la nueva banda de **6 GHz (Wi-Fi 6E)** para evitar el ruido espectral. Introduce **OFDMA** (asignación dinámica de subportadoras para reducir la latencia en IoT) y modulación 1024-QAM.

---

## 3. DISPOSITIVOS DE INTERCONEXIÓN

El hardware que compone una infraestructura WLAN se divide en:

### 3.1. Estaciones Inalámbricas (STA)

Cualquier dispositivo que contenga una tarjeta de interfaz de red inalámbrica (NIC/WNIC), como portátiles, smartphones o escáneres PDA.

### 3.2. Puntos de Acceso (AP - Access Point)

Es el puente (bridge) de Capa 2 entre la red cableada (Ethernet 802.3) y la red inalámbrica (802.11). Transforma las tramas de radiofrecuencia en tramas eléctricas para el switch.

* **APs Autónomos (Fat AP):** Cada AP opera de manera independiente. Toda la configuración (SSID, contraseñas, canales, potencia de radio) se realiza localmente en el propio dispositivo. Útiles en despliegues muy pequeños, pero inmanejables en un edificio administrativo con decenas de equipos.
* **APs Ligeros (Lightweight APs / Thin APs):** No tienen inteligencia propia de red. Delegan todo el procesamiento de seguridad y gestión en un equipo central llamado **WLC (Wireless LAN Controller)** mediante el protocolo CAPWAP o LWAPP. El WLC gestiona automáticamente el canal y la potencia de todos los APs del edificio para minimizar las interferencias y gestionar el balanceo de carga.

---

## 4. TOPOLOGÍAS 802.11

El estándar define cómo se organizan las estaciones (STA) para comunicarse.

### 4.1. IBSS (Independent Basic Service Set) / Modo Ad-Hoc

Las estaciones se conectan directamente entre sí sin la intervención de ningún Punto de Acceso (AP) ni router central (Topología Peer-to-Peer). Es útil para transferencias rápidas y temporales de archivos, pero no escala.

### 4.2. BSS (Basic Service Set) / Modo Infraestructura

Es la célula fundamental de las redes Wi-Fi. Compuesta por **un Punto de Acceso (AP)** y todas las estaciones asociadas a él.

* El AP actúa como coordinador central. Todo el tráfico, incluso si el PC-A quiere enviar un archivo al PC-B (estando ambos conectados a la misma red Wi-Fi), debe pasar obligatoriamente a través del AP.
* **BSSID (Basic Service Set Identifier):** Es la dirección MAC real de la antena del Punto de Acceso que da servicio a esa red.

### 4.3. ESS (Extended Service Set)

Diseñado para cubrir grandes áreas (ej. una facultad o un hospital). Consiste en **dos o más BSS conectados entre sí a través de un Sistema de Distribución (DS)**, que habitualmente es la red LAN cableada Ethernet de la organización.

* Todos los Puntos de Acceso emiten el mismo nombre de red o **SSID (Service Set Identifier)**, como por ejemplo "WIFI_JUNTA".
* **Roaming (Itinerancia):** Permite que un usuario camine por el edificio con su portátil y su conexión "salte" automáticamente de un Punto de Acceso a otro sin perder la conectividad ni tener que volver a autenticarse.

---

## 5. SEGURIDAD EN REDES INALÁMBRICAS

El medio inalámbrico es inherentemente inseguro (cualquiera con una antena dentro del rango puede "escuchar" los paquetes en el aire). El estándar 802.11 define protocolos criptográficos para proporcionar a las WLAN un nivel de privacidad equivalente a las redes cableadas.

### 5.1. WEP y WPA (Obsolescencia)

* **WEP (Wired Equivalent Privacy):** Algoritmo original del estándar (1999). Utiliza cifrado de flujo RC4. Es vulnerable a ataques de inyección de paquetes porque su vector de inicialización (IV) es muy corto (24 bits) y se reutiliza, permitiendo descifrar la clave en minutos. (Deprecado y prohibido en entornos corporativos).
* **WPA (Wi-Fi Protected Access):** Medida transitoria introducida por la Wi-Fi Alliance. Utiliza TKIP, que rota dinámicamente las claves de cifrado, pero mantiene la base matemática de RC4 para ser compatible con hardware antiguo. También vulnerable.

### 5.2. WPA2 (El estándar dominante)

Establecido en la enmienda 802.11i. Implementa el algoritmo de cifrado **AES (Advanced Encryption Standard)** operando en modo **CCMP**, ofreciendo una confidencialidad criptográfica robusta.

La vulnerabilidad principal de WPA2-Personal (PSK) reside en la captura del *4-way handshake* (el apretón de manos de 4 vías) durante el proceso de asociación inicial de un cliente. En las auditorías de seguridad física, es una práctica estándar forzar la desautenticación de dispositivos legítimos inyectando tramas de gestión (Deauth frames) para capturar este intercambio o interceptar el PMKID. El uso de herramientas compactas de análisis de radiofrecuencia y módulos de inyección (como las placas *WiFi Marauder* integradas en herramientas multipropósito para redteaming) permite automatizar esta captura sobre el terreno para su posterior descifrado *offline* mediante ataques de diccionario o fuerza bruta.

### 5.3. WPA3 (El futuro)

Es el estándar de seguridad actual, diseñado para mitigar las debilidades de WPA2 frente a ataques de fuerza bruta offline.

* **SAE (Simultaneous Authentication of Equals):** Sustituye al PSK tradicional. Protege contra ataques de diccionario bloqueando el descifrado offline (incluso si la clave es "123456", el atacante no puede extraerla capturando el tráfico pasivo).
* **Perfect Forward Secrecy (Secreto Perfecto Hacia Adelante):** Si un atacante descubre hoy la contraseña del Wi-Fi, no podrá utilizarla para descifrar paquetes de datos que hubiera capturado e interceptado en el pasado.
* Utiliza cifrado GCMP de 192 bits en su variante empresarial (WPA3-Enterprise), certificado para uso gubernamental.

---

## 6. AUTENTICACIÓN 802.1X (MODO ENTERPRISE)

En redes corporativas grandes, compartir una única contraseña de Wi-Fi (WPA2-Personal/PSK) es un grave riesgo de seguridad. Si un empleado es despedido, habría que cambiar la contraseña de todos los equipos del edificio. Para solucionar esto se utiliza el estándar de control de acceso a redes basado en puertos **IEEE 802.1X** (WPA2/WPA3 Enterprise).

### 6.1. Componentes de la Arquitectura 802.1X

1. **Suplicante (Supplicant):** El software cliente en el dispositivo del usuario (ej. Windows 11) que solicita acceso a la red.
2. **Autenticador (Authenticator):** El dispositivo de red de acceso, generalmente el Punto de Acceso Wi-Fi (o el switch en redes de cable). Actúa como un "portero de discoteca": bloquea todo el tráfico de datos del cliente hasta que verifique su identidad. No procesa las contraseñas, solo las reenvía.
3. **Servidor de Autenticación (Authentication Server):** El servidor central (habitualmente un **Servidor RADIUS**, como Cisco ISE o FreeRADIUS) conectado al Directorio Activo (AD). Es el único que valida la base de datos de credenciales.

### 6.2. Protocolo EAP (Extensible Authentication Protocol)

Es el marco de encapsulación que transporta los métodos de autenticación a través de la red (EAP no es un método de cifrado en sí, es el "sobre" en el que viajan las credenciales).

* **PEAP (Protected EAP):** El método más común en AAPP. El servidor RADIUS presenta un certificado digital al cliente para demostrar que es legítimo. A continuación, se crea un túnel cifrado TLS. Dentro de ese túnel seguro, el usuario envía su Nombre de Usuario y Contraseña estándar del Directorio Activo (MSCHAPv2).
* **EAP-TLS:** Es el método más seguro existente. No utiliza contraseñas. Requiere el uso de infraestructura de clave pública (PKI). Tanto el servidor RADIUS como el dispositivo del usuario deben presentar **certificados digitales** (instalados previamente vía MDM o GPO). Impide por completo que usuarios no corporativos conecten sus móviles personales a la red de la Administración, ya que carecen del certificado de máquina.
