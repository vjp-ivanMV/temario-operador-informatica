# TEMA 1: ELEMENTOS CONSTITUTIVOS DE UN SISTEMA DE INFORMACIÓN. ARQUITECTURA DE ORDENADORES Y COMPONENTES INTERNOS

---

## 1. EL SISTEMA DE INFORMACIÓN (SI)

Un **Sistema de Información (SI)** se define como un conjunto de elementos interrelacionados que recogen (entrada), manipulan (proceso), almacenan y distribuyen (salida) datos e información, y proporcionan un mecanismo de retroalimentación (feedback) para cumplir un objetivo determinado.

En el contexto de las Administraciones Públicas, el objetivo principal de un SI es dar soporte a los procesos operativos, la toma de decisiones y el control interno, garantizando la disponibilidad, integridad y confidencialidad de la información pública.

### 1.1. Elementos Constitutivos de un SI

Todo Sistema de Información está compuesto por seis elementos fundamentales que interactúan entre sí:

1. **Hardware (Recursos físicos):** Los equipos informáticos, servidores, dispositivos de almacenamiento, periféricos y equipos de comunicaciones (routers, switches).
2. **Software (Recursos lógicos):** Los programas de sistemas (Sistemas Operativos) y los programas de aplicación (bases de datos, ofimática, ERP corporativos).
3. **Bases de Datos (Recursos de datos):** El conjunto de datos organizados, estructurados y almacenados que dan soporte a las operaciones de la organización.
4. **Redes (Recursos de comunicaciones):** Los medios de transmisión (cableado, fibra, wifi) y protocolos que permiten compartir recursos e información.
5. **Personas (Recursos humanos):** Desde los usuarios finales (personal administrativo, ciudadanos) hasta el personal técnico (operadores, administradores de sistemas, desarrolladores).
6. **Procedimientos (Reglas):** Las políticas, manuales, normativas legales (ej. ENS, LOPDGDD) y rutinas operativas que determinan cómo deben usarse los demás recursos.

### 1.2. Características y Funciones de un SI

Un SI eficaz en el entorno público debe cumplir las siguientes características:

* **Fiabilidad:** La información debe ser exacta y estar libre de errores.
* **Relevancia y Oportunidad:** Debe proporcionar la información necesaria en el momento adecuado para la toma de decisiones.
* **Integración:** Capacidad de intercambiar datos con otros sistemas (interoperabilidad).
* **Seguridad:** Garantizar la confidencialidad y la protección contra accesos no autorizados.

**Las funciones básicas de todo SI son cuatro:**

1. **Captura (Entrada):** Recolección de datos crudos, ya sea de forma manual (teclado, escáner) o automática (sensores, importación de archivos).
2. **Procesamiento:** Transformación de los datos crudos en información significativa (cálculos, clasificación, ordenación).
3. **Almacenamiento:** Conservación de la información y los datos en estructuras permanentes (Bases de datos, Data Warehouses) para su uso futuro.
4. **Distribución (Salida):** Transferencia de la información procesada a las personas o sistemas que la utilizarán (informes, pantallas, interfaces API).

---

## 2. ARQUITECTURA DE ORDENADORES

La arquitectura de ordenadores es el diseño conceptual y la estructura operacional fundamental de un sistema informático. Define cómo interactúan los componentes de hardware para ejecutar el software.

### 2.1. El Modelo de Von Neumann

La inmensa mayoría de los ordenadores actuales (desde un PC de escritorio hasta un servidor de la Junta) se basan en la arquitectura de John von Neumann, descrita en 1945.

Su principio fundamental es el de **"Programa Almacenado"**: tanto los datos como las instrucciones del programa que los manipula se almacenan en la misma memoria de lectura-escritura (RAM).

**Componentes del modelo de Von Neumann:**

1. **Unidad Central de Procesamiento (CPU):** Es el "cerebro". Se encarga de leer, decodificar y ejecutar las instrucciones. A su vez, se divide en:
    * **Unidad de Control (UC):** Coordina y dirige el funcionamiento de todos los componentes del sistema. Lee las instrucciones de la memoria, las decodifica y envía señales de control al resto del hardware para ejecutarlas.
    * **Unidad Aritmético-Lógica (ALU):** Realiza las operaciones matemáticas (suma, resta) y las operaciones lógicas (AND, OR, NOT, comparaciones).
    * **Registros:** Pequeñas y ultrarrápidas áreas de almacenamiento interno dentro de la CPU (ej. el Contador de Programa - PC, que indica la dirección de la siguiente instrucción).
2. **Memoria Principal (RAM):** Almacena de forma temporal los programas en ejecución y los datos con los que están trabajando. Es volátil.
3. **Sistema de Entrada/Salida (E/S):** Permite la comunicación del ordenador con el mundo exterior (teclado, monitor, discos duros).
4. **Buses del Sistema:** Son los canales físicos de comunicación (pistas de cobre en la placa base) por donde viaja la información entre la CPU, la memoria y la E/S. Se dividen en:
    * *Bus de Datos:* Transporta la información en sí.
    * *Bus de Direcciones:* Indica la ubicación en memoria donde se debe leer o escribir el dato.
    * *Bus de Control:* Transporta las órdenes y señales de sincronización desde la Unidad de Control.

**El Cuello de Botella de Von Neumann:**
Dado que la memoria RAM es mucho más lenta que la CPU, y que comparten un único bus, el procesador pasa gran parte de su tiempo "esperando" a que lleguen los datos. Para mitigar este problema, las arquitecturas modernas implementan la **Memoria Caché**.

### 2.2. Arquitectura Harvard

A diferencia de Von Neumann, la arquitectura Harvard (usada principalmente en microcontroladores y DSPs) utiliza memorias físicas separadas y buses distintos para los datos y para las instrucciones. Esto permite a la CPU leer una instrucción y leer/escribir un dato simultáneamente, eliminando el cuello de botella, aunque su diseño es más complejo y costoso.

---

## 3. COMPONENTES INTERNOS DE LOS EQUIPOS MICROINFORMÁTICOS

Un equipo microinformático (PC, Workstation, Servidor pequeño) está compuesto por una serie de elementos físicos interconectados.

### 3.1. La Placa Base (Motherboard / Mainboard)

Es la placa de circuito impreso principal (PCB). Todos los demás componentes se conectan a ella directa o indirectamente. Contiene los buses del sistema que permiten la comunicación.

**Elementos integrados en la Placa Base:**

* **Zócalo (Socket):** Receptáculo físico donde se inserta el microprocesador. (Ej. LGA 1700 para Intel, AM5 para AMD).
* **El Chipset:** Es el conjunto de circuitos integrados diseñados para coordinar la comunicación entre la CPU y el resto de periféricos. Tradicionalmente se dividía en dos:
  * *Northbridge (Puente Norte):* Gestionaba el tráfico de altísima velocidad (RAM y tarjeta gráfica PCIe). Hoy en día, sus funciones están integradas dentro del propio procesador.
  * *Southbridge (Puente Sur):* Gestiona las conexiones más lentas (USB, SATA, Audio, LAN, BIOS). Es lo que hoy se suele denominar PCH (Platform Controller Hub).
* **Ranuras de Memoria (Slots DIMM/SO-DIMM):** Donde se insertan los módulos de memoria RAM.
* **Ranuras de Expansión (PCIe):** Para conectar tarjetas adicionales (tarjetas gráficas, controladoras de red, tarjetas de sonido). El estándar actual es PCI Express (PCIe).
* **Conectores de Almacenamiento:** Interfaces SATA III (discos mecánicos o SSD SATA) y ranuras M.2 (para unidades SSD NVMe de alta velocidad).
* **BIOS / UEFI:** Es el firmware grabado en un chip de memoria Flash de sólo lectura. Es el primer programa que se ejecuta al encender el PC para inicializar y probar el hardware (POST - Power-On Self Test) antes de cargar el Sistema Operativo. UEFI es el estándar moderno que sustituye a la BIOS tradicional, ofreciendo interfaz gráfica, uso del ratón y soporte para discos mayores de 2TB (mediante particionado GPT).
* **Pila CMOS (CR2032):** Una pequeña batería de botón que mantiene la energía para que un pequeño chip de memoria volátil (CMOS) conserve la configuración de la BIOS/UEFI y el reloj del sistema (RTC) cuando el PC está desenchufado.

### 3.2. El Microprocesador (CPU)

Es el circuito integrado más complejo del sistema. Su rendimiento se mide por varios factores:

* **Frecuencia de Reloj:** Se mide en Gigahercios (GHz) e indica el número de ciclos de instrucciones que puede ejecutar por segundo.
* **Número de Núcleos (Cores) e Hilos (Threads):** Los procesadores actuales son multicore, lo que significa que contienen múltiples CPU físicas en un solo chip. Tecnologías como Hyper-Threading (Intel) o SMT (AMD) permiten que cada núcleo físico maneje dos hilos lógicos, mejorando la multitarea.
* **Memoria Caché:** Es una memoria estática (SRAM) ultrarrápida integrada en el procesador que almacena los datos de uso frecuente para no tener que pedirlos a la RAM. Se divide en tres niveles (L1 - más rápida y pequeña; L2 - intermedia; L3 - más lenta, grande y compartida entre todos los núcleos).

### 3.3. La Memoria RAM (Random Access Memory)

Es la memoria principal de trabajo. Es volátil (pierde la información al apagarse). El estándar actual en equipos nuevos es **DDR4** y **DDR5** (Double Data Rate). Se conecta en los módulos DIMM de la placa base. Su función es almacenar los programas y datos que la CPU necesita ejecutar en el momento presente.

### 3.4. Sistemas de Almacenamiento Interno

Almacenamiento masivo no volátil donde reside el Sistema Operativo, los programas y los datos del usuario.

* **HDD (Hard Disk Drive):** Discos duros mecánicos y magnéticos. Son más lentos, frágiles y ruidosos, pero ofrecen gran capacidad a bajo coste. Se conectan por cable SATA.
* **SSD (Solid State Drive):** Unidades de estado sólido basadas en memoria Flash NAND (sin partes móviles). Son muchísimo más rápidos, silenciosos y resistentes a golpes.
  * *SSD SATA:* Tienen formato de 2.5 pulgadas y están limitados por la velocidad del bus SATA III (aprox. 600 MB/s).
  * *SSD M.2 NVMe:* Tienen formato de tarjeta pequeña (semejante a una memoria RAM pequeña) y utilizan el protocolo NVMe sobre el bus PCI Express, alcanzando velocidades teóricas superiores a los 7.000 MB/s (en PCIe Gen4).

### 3.5. La Fuente de Alimentación (PSU - Power Supply Unit)

Componente crítico que convierte la corriente alterna (AC) de la red eléctrica en corriente continua (DC) estabilizada y en los diferentes voltajes (12V, 5V, 3.3V) que requieren los componentes internos del equipo. Su eficiencia energética se certifica mediante el estándar "80 PLUS" (Bronze, Silver, Gold, Platinum, Titanium).

### 3.6. Sistema de Refrigeración

Dada la alta concentración de transistores, la CPU y la GPU generan mucho calor por el Efecto Joule. Es imprescindible el uso de:

* **Disipador térmico:** Bloque metálico (aluminio o cobre) con aletas que absorbe el calor del chip (facilitado por la pasta térmica).
* **Ventilador:** Fuerza el flujo de aire a través de las aletas del disipador para expulsar el calor (refrigeración activa por aire). En sistemas de alto rendimiento o servidores se puede emplear refrigeración líquida.
