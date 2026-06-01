# TEMA 20: REDES DE ÁREA LOCAL: CONCEPTOS. TOPOLOGÍAS. CONTROL DE ACCESO. ESTRATEGIAS DE SEGMENTACIÓN. NORMALIZACIONES INTERNACIONALES: IEEE 802

---

## 1. CONCEPTOS GENERALES DE REDES DE ÁREA LOCAL (LAN)

Una **Red de Área Local (LAN - Local Area Network)** es un grupo de ordenadores y dispositivos periféricos interconectados dentro de un área geográfica físicamente limitada, como una oficina, un edificio o un campus corporativo.

**Características principales de una LAN:**

* **Propiedad privada:** La infraestructura subyacente (cables, switches) pertenece y es administrada por la propia organización (ej. la Junta de Extremadura), a diferencia de las WAN (Internet), donde se alquila la infraestructura a un ISP (proveedor de servicios).
* **Altas velocidades de transmisión:** Debido a las cortas distancias, las LAN operan a velocidades muy superiores a las WAN (1 Gbps, 10 Gbps, e incluso 40/100 Gbps en el núcleo del CPD).
* **Baja tasa de errores y latencia:** Las conexiones de cobre (par trenzado) o fibra óptica en distancias cortas son extremadamente estables frente a interferencias electromagnéticas.

---

## 2. TOPOLOGÍAS DE RED

La topología describe la disposición o el "mapa" de la red. Es fundamental distinguir entre:

* **Topología Física:** Cómo están interconectados realmente los cables y los dispositivos.
* **Topología Lógica:** Cómo viajan realmente las señales eléctricas o los datos a través de los cables, independientemente del diseño físico.

### 2.1. Topología en Bus

Todos los nodos (ordenadores) se conectan a un único cable central continuo (el *backbone* o segmento principal). El cable tiene terminadores en ambos extremos para evitar que la señal eléctrica rebote.

* *Problema:* Si el cable central se rompe, toda la red cae. Además, al compartir el mismo medio físico, solo un equipo puede transmitir a la vez, causando altas tasas de colisiones. Prácticamente en desuso físico (se usaba con cables coaxiales 10Base2).

### 2.2. Topología en Anillo (Ring)

Cada dispositivo se conecta exactamente a otros dos, formando un círculo cerrado. Los datos viajan en una sola dirección (unidireccional).

* *Ventaja:* No hay colisiones.
* *Problema:* Si un nodo falla o se apaga, el anillo se rompe y la red cae (salvo que se use doble anillo, como en la tecnología antigua FDDI).

### 2.3. Topología en Estrella (Star)

Es el **estándar absoluto actual** para redes LAN cableadas. Todos los nodos se conectan mediante cables individuales de par trenzado (UTP) a un dispositivo centralizador, que hoy en día es un **Switch (Conmutador)**.

* *Ventajas:* Tolerancia a fallos: si un cable se rompe, solo ese ordenador pierde la conexión; el resto de la red sigue funcionando perfectamente. Permite diagnosticar errores fácilmente.
* *Inconvenientes:* El switch central es un Punto Único de Fallo (SPOF - Single Point of Failure). Si se quema, toda la red se cae (se soluciona introduciendo redundancia).

### 2.4. Topología en Malla (Mesh)

Cada nodo está conectado directamente a **todos y cada uno** de los demás nodos.

* *Ventaja:* Máxima redundancia y tolerancia a fallos. Si un cable se corta, el tráfico se enruta automáticamente por otro camino.
* *Inconvenientes:* Físicamente inviable e inmensamente caro para redes LAN de puestos de usuario debido a la enorme cantidad de cable necesario (Fórmula de cables: $N*(N-1)/2$). Se reserva exclusivamente para interconectar los routers clave (Core) de la infraestructura.

### 2.5. Topología en Árbol (Jerárquica)

Es una extensión de la topología en estrella (estrellas conectadas entre sí a través de un switch principal). Es el diseño recomendado por fabricantes como Cisco (Capa de Acceso, Distribución y Núcleo).

---

## 3. CONTROL DE ACCESO AL MEDIO (MAC)

Cuando múltiples ordenadores comparten el mismo cable (o el mismo espectro de radiofrecuencia en Wi-Fi), necesitan reglas para decidir "quién puede hablar ahora" sin pisarse. A esto se le llama **Control de Acceso al Medio** (Subcapa MAC de la Capa 2 del modelo OSI).

Existen dos estrategias principales:

### 3.1. Acceso por Contención (No determinista)

Los nodos compiten por usar el medio. Si dos hablan a la vez, se produce una **colisión**. El sistema no garantiza cuándo podrá transmitir un equipo.

* **CSMA/CD (Carrier Sense Multiple Access with Collision Detection):** El algoritmo clásico de Ethernet.
    1. *Escuchar (Carrier Sense):* El PC escucha el cable. Si hay tráfico, espera.
    2. *Transmitir:* Si hay silencio, transmite.
    3. *Detección de Colisión (CD):* Si otro PC transmitió exactamente a la vez, el voltaje del cable sube, detectando la colisión. Ambos equipos dejan de transmitir, generan un número aleatorio de milisegundos de espera (*Backoff algorithm*), y vuelven a intentarlo.
* **CSMA/CA (Collision Avoidance):** Utilizado en redes inalámbricas (Wi-Fi). Como las radios no pueden escuchar y emitir al mismo tiempo para detectar colisiones, intentan *evitarlas* avisando antes de transmitir.

### 3.2. Acceso Controlado (Determinista)

Los nodos no compiten. Existe un orden estricto, garantizando que todos tendrán su turno en un tiempo determinado.

* **Paso de Testigo (Token Passing):** Se usaba en las redes Token Ring de IBM. Un paquete especial llamado "Token" (Testigo) da vueltas por el anillo. Un PC solo puede transmitir datos si tiene el Token "en la mano". Cero colisiones, pero ineficiente si hay poca carga de red (los equipos deben esperar a que les llegue el token aunque nadie más esté hablando).

---

## 4. ESTRATEGIAS DE SEGMENTACIÓN (DOMINIOS DE COLISIÓN Y BROADCAST)

Conforme las LAN crecen, el rendimiento cae en picado debido a dos problemas físicos que el Operador debe saber diferenciar:

### 4.1. Dominios de Colisión

Es el segmento físico de una red en el que, si dos dispositivos transmiten datos al mismo tiempo, los paquetes chocarán (colisionarán) y se destruirán.

* **Hubs (Concentradores):** Dispositivos de Capa 1 (Física). Simplemente repiten la señal eléctrica por todos los puertos. **Toda la red unida por Hubs es un único y enorme Dominio de Colisión**. (Están obsoletos).
* **Switches (Conmutadores):** Dispositivos de Capa 2 (Enlace). Aprenden las direcciones MAC de los equipos y crean un "circuito dedicado" entre el emisor y el receptor. **Cada puerto de un Switch crea su propio Dominio de Colisión aislado**. En una red de switches puros operando en Full-Duplex, las colisiones desaparecen (Segmentación Física).

### 4.2. Dominios de Broadcast (Difusión)

Un broadcast es un mensaje dirigido a "todos" (ej. cuando el equipo hace una petición ARP preguntando "Quién tiene esta IP"). Los switches por defecto reenvían los paquetes de broadcast por todos sus puertos. Si hay 1.000 ordenadores en la red, un broadcast interrumpe a los 1.000, generando "Tormentas de Broadcast" que ahogan la red.

* **Routers:** Son los únicos dispositivos físicos que, por defecto, **no dejan pasar (bloquean) los mensajes de Broadcast**. Un router segmenta la red en múltiples Dominios de Broadcast (uno por cada puerto).

### 4.3. VLANs (Redes de Área Local Virtuales) - La Segmentación Lógica

Dividir físicamente una organización comprando docenas de switches y routers independientes para cada departamento (Recursos Humanos, Informática, Contabilidad) es insostenible. La solución es la segmentación lógica mediante **VLANs (Estándar 802.1Q)**.

* **Concepto:** Una VLAN permite crear redes lógicas independientes dentro de un mismo Switch físico.
* **Funcionamiento:** Se le dice al Switch que los puertos 1 a 10 pertenecen a la VLAN 10 (RRHH) y los puertos 11 a 20 a la VLAN 20 (Informática).
* **Ventajas Críticas:**
  * *Reducción del Dominio de Broadcast:* Un paquete broadcast enviado por un PC de RRHH solo llegará a los otros 9 PCs de su VLAN. El Switch no dejará que el paquete salte a los puertos de Informática.
  * *Seguridad y Aislamiento:* Por diseño, dos VLANs diferentes no pueden comunicarse entre sí a nivel 2. (Es como si estuvieran en switches separados sin ningún cable que los una). Para que RRHH y la VLAN de Informática puedan hablarse, el tráfico debe subir a la Capa 3 a través de un **Router**, quien podrá aplicar reglas de Firewall (Listas de Control de Acceso - ACL) antes de permitir el paso.

---

## 5. NORMALIZACIONES INTERNACIONALES: IEEE 802

El Instituto de Ingenieros Eléctricos y Electrónicos (IEEE) creó el comité 802 en 1980 para estandarizar las tecnologías de las Redes de Área Local y Metropolitana (LAN y MAN).
El estándar IEEE 802 abarca las **Capas 1 (Física) y 2 (Enlace de Datos)** del modelo OSI.

### 5.1. División de la Capa de Enlace de Datos

El IEEE 802 dividió la Capa 2 de OSI en dos subcapas para independizar el software de red del hardware físico:

1. **Subcapa MAC (Media Access Control - 802.3, 802.11):** La mitad inferior. Controla cómo se accede al cable físico y cómo se ensamblan las tramas con las direcciones físicas (MAC Address, formadas por 48 bits / 6 bytes hexadecimales). Depende de la tecnología (es distinta para Wi-Fi que para cable).
2. **Subcapa LLC (Logical Link Control - 802.2):** La mitad superior. Es idéntica para todas las tecnologías LAN. Actúa como intermediaria (buffer) entre la tarjeta de red (MAC) y la Capa 3 (Protocolo IP), añadiendo información sobre qué protocolo de red se está transportando para que el sistema operativo sepa a quién entregar los datos.

### 5.2. Estándares IEEE clave a memorizar para el examen

* **IEEE 802.1:** Gestión de red de alto nivel y protocolos de interconexión.
  * *802.1D / 802.1w:* Spanning Tree Protocol (STP). Evita bucles infinitos cuando se conectan switches de forma redundante.
  * *802.1Q:* **VLANs** (Virtual LAN Tagging). Es el protocolo que "etiqueta" las tramas para saber a qué VLAN pertenecen al cruzar un cable troncal (Trunk).
  * *802.1X:* Control de acceso a la red basado en puertos (visto en el Tema 17, NAC).
* **IEEE 802.3:** El estándar de las redes **Ethernet** (LAN por cable).
  * *802.3u:* Fast Ethernet (100 Mbps).
  * *802.3z / 802.3ab:* Gigabit Ethernet (1000 Mbps).
  * *802.3ae:* 10 Gigabit Ethernet (por fibra óptica).
  * *802.3af / 802.3at:* **PoE (Power over Ethernet)**. Permite enviar corriente eléctrica a través del cable de red UTP para alimentar teléfonos IP o puntos de acceso Wi-Fi.
* **IEEE 802.11:** Redes inalámbricas **Wi-Fi** (WLAN). (Se desarrollará en detalle en el Tema 21).
* **IEEE 802.15:** Redes de Área Personal Inalámbrica (**WPAN**). Su implementación más famosa es **Bluetooth**.
* **IEEE 802.16:** Redes Inalámbricas de Banda Ancha (**WiMAX**).
