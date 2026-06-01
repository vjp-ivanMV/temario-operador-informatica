# TEMA 19: PROTOCOLOS IPv4 E IPv6. CABECERAS. DIRECCIONAMIENTO. SUBREDES. MECANISMOS DE CONVIVENCIA Y TRANSICIÓN

---

## 1. INTRODUCCIÓN AL PROTOCOLO IP (INTERNET PROTOCOL)

El Protocolo de Internet (IP) es el núcleo de la arquitectura TCP/IP. Opera en la **Capa 3 (Capa de Red)** del modelo OSI y en la capa de Internet del modelo TCP/IP.

* **Características principales:** Es un protocolo **sin conexión** (no establece una sesión previa antes de enviar datos), de "mejor esfuerzo" (best-effort, no garantiza la entrega ni el orden de los paquetes) y **no fiable** (deja la fiabilidad y el control de errores en manos de capas superiores como TCP).

---

## 2. PROTOCOLO IPv4

La versión 4 del protocolo IP ha sido el estándar mundial durante décadas, aunque su límite matemático de direcciones provocó el desarrollo de IPv6.

### 2.1. Direccionamiento IPv4

Una dirección IPv4 es un identificador lógico de **32 bits**, expresado habitualmente en formato decimal punteado dividiendo los bits en 4 octetos (ej. `192.168.1.50`).

**A. Clasificación Original (Classful):**
Históricamente, el espacio se dividió en clases rígidas según el valor del primer octeto:

* **Clase A:** 1 a 126. Máscara `/8` (255.0.0.0). Para redes gigantes (16 millones de hosts).
* **Clase B:** 128 a 191. Máscara `/16` (255.255.0.0). Para redes medianas (65.534 hosts).
* **Clase C:** 192 a 223. Máscara `/24` (255.255.255.0). Para redes pequeñas (254 hosts).
* **Clase D:** 224 a 239. Reservada para tráfico Multicast.
* **Clase E:** 240 a 255. Reservada para investigación.

**B. Direcciones Especiales (Importante para examen):**

* **Privadas (RFC 1918):** Direcciones no enrutables en Internet, usadas para LANs (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16).
* **Loopback:** `127.0.0.0/8` (típicamente `127.0.0.1`). Utilizada para probar la pila TCP/IP local de la propia máquina.
* **APIPA (Automatic Private IP Addressing):** `169.254.x.x`. El SO se autoasigna esta IP si está configurado por DHCP y no encuentra ningún servidor que le asigne una.

### 2.2. Cabecera IPv4 (Header)

El tamaño mínimo de la cabecera IPv4 es de **20 bytes** (sin opciones). Sus campos más preguntados son:

* **Version:** 4 bits (valor binario `0100` indicando IPv4).
* **TTL (Time to Live):** 8 bits. Un contador que disminuye en 1 cada vez que el paquete pasa por un router. Si llega a 0, el router descarta el paquete y envía un error ICMP. Evita bucles infinitos en la red.
* **Protocol:** 8 bits. Indica qué protocolo de la capa de transporte va encapsulado en la carga útil (Ej. 1 = ICMP, 6 = TCP, 17 = UDP).
* **Fragmentación (Identificación, Flags, Fragment Offset):** Campos utilizados por los routers intermedios para dividir (fragmentar) un paquete si es más grande que la MTU del enlace siguiente, y para que el destino pueda reensamblarlo.
* **Header Checksum:** Suma de comprobación para detectar errores *solo* en la cabecera.

### 2.3. Subredes y CIDR

Para evitar el desperdicio de IPs de las clases rígidas, se introdujo **CIDR (Classless Inter-Domain Routing)**, permitiendo máscaras de subred de longitud variable.

* **Concepto:** Consiste en tomar prestados bits de la porción de host para dárselos a la porción de red.
* **Cálculos de Subnetting:** Si nos dan una red `/24` (ej. 192.168.1.0) y necesitamos 4 subredes, tomamos 2 bits prestados ($2^2 = 4$). La nueva máscara será `/26` (255.255.255.192).
* **Fórmula de hosts válidos:** $2^h - 2$ (donde *h* es el número de bits de host restantes). Se restan 2 porque la primera IP de la subred es la Dirección de Red, y la última es la Dirección de Broadcast.

---

## 3. PROTOCOLO IPv6

Diseñado para solucionar el agotamiento de direcciones IPv4, incorpora seguridad (IPsec nativo), autoconfiguración y elimina el Broadcast.

### 3.1. Direccionamiento IPv6 y Reglas de Compresión

Una dirección IPv6 tiene **128 bits**, representada en formato **Hexadecimal** dividida en 8 bloques de 16 bits separados por dos puntos (`:`).
*Ejemplo completo:* `2001:0db8:0000:0000:0008:0800:200c:417a`

**Reglas de compresión:**

1. Se pueden **omitir los ceros a la izquierda** dentro de cualquier bloque (ej. `0db8` pasa a `db8`; `0008` pasa a `8`). Si un bloque es `0000`, pasa a `0`.
2. Una secuencia de dos o más bloques consecutivos formados íntegramente por ceros se puede comprimir con **dos puntos dobles (`::`)**. Esta regla **solo se puede usar una vez** por dirección (para evitar ambigüedades en la descompresión).
*Ejemplo comprimido:* `2001:db8::8:800:200c:417a`

### 3.2. Tipos de Direcciones IPv6

En IPv6 desaparece el Broadcast. Solo existen 3 tipos principales:

1. **Unicast (Uno a Uno):**
    * *Global Unicast:* Equivalentes a las IPs públicas de IPv4. Suelen empezar por `2000::/3`.
    * *Link-Local:* Equivalente a APIPA, pero siempre presentes e indispensables. Sirven para comunicarse únicamente en el mismo segmento de red local (los routers no las enrutan). Empiezan por **`fe80::/10`**.
    * *Unique Local (ULA):* Equivalentes a las IPs privadas de IPv4 (las típicas 192.168.x.x). Empiezan por **`fc00::/7`** o `fd00::/8`.
    * *Loopback:* `::1` (equivalente a 127.0.0.1).
2. **Multicast (Uno a Varios):**
    * Sustituye al Broadcast. Sirve para enviar tráfico a un grupo de equipos. Empiezan siempre por **`ff00::/8`**.
3. **Anycast (Uno al más Cercano):**
    * Una misma dirección IP se asigna a múltiples equipos (generalmente servidores DNS o routers). El protocolo de enrutamiento entregará el paquete solo a la máquina que esté físicamente más cerca.

### 3.3. Cabecera IPv6 (Header)

La cabecera de IPv6 es de **tamaño fijo (40 bytes)** y mucho más simple y rápida de procesar por los routers que la de IPv4.
**Cambios clave respecto a IPv4:**

* El campo *TTL* se renombra a **Hop Limit** (Límite de saltos).
* El campo *Protocol* se renombra a **Next Header** (Siguiente Cabecera).
* **Desaparece el Header Checksum.** Se confía en que las capas superiores (TCP/UDP) y las inferiores (Ethernet) ya realizan control de errores.
* **Desaparece la Fragmentación en ruta.** Los routers intermedios IPv6 ya no fragmentan paquetes pesados (lo cual consumía mucha CPU). Ahora, la fragmentación solo la pueden realizar el origen y el destino mediante "Cabeceras de Extensión".
* **Traffic Class y Flow Label:** Nuevos campos orientados a mejorar la calidad de servicio (QoS) para tráfico de voz y vídeo.

---

## 4. MECANISMOS DE CONVIVENCIA Y TRANSICIÓN

Dado que IPv4 e IPv6 no son directamente compatibles (un nodo que solo habla IPv4 no entiende a uno que solo habla IPv6), existen tres familias de técnicas para asegurar que Internet siga funcionando durante la transición (que lleva años y aún continúa).

### 4.1. Doble Pila (Dual Stack)

Es la solución ideal y más utilizada a nivel de infraestructura.

* **Concepto:** Todos los routers, servidores y sistemas operativos cliente de la red tienen **activados simultáneamente** los dos protocolos TCP/IP.
* **Funcionamiento:** Tienen una IP v4 y una IP v6 configuradas en la misma tarjeta de red. Si el destino soporta IPv6, usan IPv6; si es un servidor antiguo (legacy), usan IPv4.

### 4.2. Túneles (Tunneling)

Se utilizan cuando dos islas que hablan IPv6 necesitan comunicarse atravesando un océano (la red pública de Internet) que aún solo habla IPv4.

* **Concepto:** El router de borde encapsula el paquete IPv6 completo dentro del *payload* de un paquete IPv4 tradicional. El paquete viaja por Internet como IPv4 y, al llegar al router de destino, se desencapsula, liberando el paquete IPv6 original.
* **Protocolos de Túnel más conocidos:**
  * **6to4:** Túnel automático que encapsula IPv6 sobre IPv4. Requiere IPs públicas.
  * **Teredo:** Protocolo desarrollado por Microsoft para equipos cliente detrás de NAT. Encapsula paquetes IPv6 dentro de datagramas UDP (puerto 3544) para lograr atravesar los routers domésticos.
  * **ISATAP:** Usado principalmente para conectar nodos IPv6 dentro de una intranet IPv4 corporativa.

### 4.3. Traducción de Direcciones (Translation)

Se utiliza cuando un equipo que *solo* tiene IPv6 necesita conectarse a un servidor que *solo* tiene IPv4.

* **NAT64 / DNS64:** Es la evolución del NAT tradicional.
  * *DNS64:* Engaña al cliente IPv6 respondiéndole con una IP v6 "sintética" cuando este intenta acceder a un dominio que solo tiene registros IPv4 (A).
  * *NAT64:* El router intermedio recibe el paquete IPv6 sintético del cliente y traduce (reescribe) las cabeceras en tiempo real al formato IPv4 para enviarlo al servidor destino.
  