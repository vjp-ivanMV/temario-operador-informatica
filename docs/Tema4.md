# TEMA 4: PERIFÉRICOS: ELEMENTOS DE IMPRESIÓN, ALMACENAMIENTO, VISUALIZACIÓN Y MULTIMEDIA. CONECTIVIDAD: USB, RJ45, VGA, DVI, HDMI, DISPLAYPORT

---

## 1. CONCEPTOS GENERALES SOBRE PERIFÉRICOS

Se denomina periférico a cualquier dispositivo de hardware independiente que se conecta a la unidad central de procesamiento (CPU) y a la memoria para dotar al equipo de capacidades de Entrada, Salida o Entrada/Salida mixta (E/S). En la Administración Pública, la correcta elección y mantenimiento de estos dispositivos es vital para la ergonomía y productividad del puesto de trabajo.

---

## 2. ELEMENTOS DE IMPRESIÓN

Los dispositivos de salida por excelencia en el entorno administrativo. Transforman los documentos digitales en formato físico. Se clasifican según su tecnología de fijación en el papel:

### 2.1. Impresoras Láser

Son el estándar en las oficinas públicas debido a su alta velocidad, bajo coste por página impresa y gran volumen de ciclo de trabajo mensual.

* **Funcionamiento:** Utilizan electricidad estática y un haz de luz láser. El láser "dibuja" la imagen en un **tambor fotosensible** (drum) cargado eléctricamente. El **tóner** (polvo de plástico y resina finamente triturado) se adhiere a las zonas marcadas por el láser. Finalmente, el papel pasa por el **fusor**, un rodillo que aplica calor (unos 200ºC) y presión para derretir y fijar el tóner permanentemente al papel.
* **Ventajas:** Textos extremadamente nítidos, el tóner no se seca si no se usa, alta velocidad (PPM - Páginas por Minuto).

### 2.2. Impresoras de Inyección de Tinta (Inkjet)

* **Funcionamiento:** Pulverizan gotas microscópicas de tinta líquida sobre el papel a través de diminutos inyectores (nozzles) situados en el cabezal de impresión. Pueden usar tecnología **térmica** (calientan la tinta para crear una burbuja que expulsa la gota) o **piezoeléctrica** (un cristal cambia de forma al recibir corriente, empujando la tinta).
* **Uso:** Habituales en entornos donde se requiere impresión a color de altísima calidad fotográfica, pero con menor volumen de impresión, ya que el coste por página es mayor y la tinta puede secarse u obstruir los inyectores si no se usa regularmente.

### 2.3. Impresoras Térmicas

* **Térmicas Directas:** Utilizan papel sensible al calor (termosensible). El cabezal aplica calor directamente sobre el papel para oscurecerlo. Muy usadas para tickets, recibos y etiquetas de turnos en registros públicos. *Inconveniente:* La impresión se borra con el tiempo y el calor ambiental.
* **Transferencia Térmica:** Usan una cinta (ribbon) de tinta que se funde sobre el papel al aplicarle calor. Son muy duraderas, ideales para códigos de barras y etiquetas de inventario.

### 2.4. Impresoras Matriciales (de Impacto)

Tecnología heredada (legacy). Un cabezal con una matriz de agujas golpea una cinta entintada contra el papel (similar a una máquina de escribir).

* **Uso actual:** Prácticamente relegadas a la impresión de **formularios multicopia (papel carbón)** o recibos bancarios donde se requiere la presión física para marcar las copias inferiores. Son lentas y ruidosas.

---

## 3. ELEMENTOS DE ALMACENAMIENTO (PERIFÉRICOS EXTERNOS)

A diferencia del almacenamiento interno (Tema 3), estos dispositivos están diseñados para la portabilidad, el archivo externo o la transferencia de datos entre equipos aislados.

* **Discos Duros Externos (HDD/SSD):** Unidades SATA o NVMe empaquetadas en una carcasa con una controladora puente que convierte la señal a USB o Thunderbolt. Los SSD externos son cada vez más comunes para transferencias masivas rápidas sin partes móviles.
* **Unidades Flash USB (Pendrives):** Utilizan memoria NAND Flash EEPROM (Electrically Erasable Programmable Read-Only Memory). Son dispositivos de estado sólido ultraportátiles, pero con controladoras más simples que las de un SSD, lo que limita su vida útil en ciclos de lectura/escritura y su velocidad máxima.
* **Tarjetas de Memoria:** Formatos como SD (Secure Digital), MicroSD o CF (CompactFlash). Utilizan tecnología Flash. Su velocidad se clasifica en "Clases" (Class 10, UHS-I, UHS-II, V30, etc.).
* **Almacenamiento Óptico (CD, DVD, Blu-Ray):** Utilizan un láser para leer "hoyos" (pits) y "llanos" (lands) en una capa de policarbonato. En desuso para el día a día, pero todavía empleados en la Administración para la entrega de expedientes judiciales o pruebas periciales inalterables (WORM - Write Once, Read Many).
* **Cintas Magnéticas (LTO - Linear Tape-Open):** Aunque parezca tecnología antigua, el estándar LTO (actualmente LTO-9) sigue siendo el rey del almacenamiento profundo (Cold Storage) en los Centros de Proceso de Datos (CPD) por su coste por Terabyte extremadamente bajo y su altísima durabilidad para copias de seguridad de largo plazo.

---

## 4. ELEMENTOS DE VISUALIZACIÓN Y DIGITALIZACIÓN

### 4.1. Monitores (Visualización)

El dispositivo principal de salida. La tecnología dominante actual es el LCD con retroiluminación LED (Liquid Crystal Display / Light Emitting Diode).

* **Tipos de Paneles:**
  * **TN (Twisted Nematic):** Tiempos de respuesta muy rápidos y baratos, pero peores ángulos de visión y reproducción de color.
  * **IPS (In-Plane Switching):** Excelente precisión de color y amplios ángulos de visión (178º). Es el estándar de calidad en monitores profesionales de oficina.
    * **VA (Vertical Alignment):** Punto intermedio. Destacan por tener el mejor contraste y negros más profundos.
* **Parámetros Técnicos:**
  * *Resolución:* Cantidad de píxeles (ancho x alto). Ej. Full HD (1920x1080), 4K UHD (3840x2160).
  * *Tasa de Refresco:* Veces por segundo que se actualiza la imagen. Se mide en Hercios (Hz). El estándar ofimático es 60Hz.
  * *Tiempo de Respuesta:* Lo que tarda un píxel en cambiar de color (gris a gris), medido en milisegundos (ms).

### 4.2. Escáneres (Digitalización)

Periféricos de entrada que digitalizan documentos físicos mediante sensores ópticos (generalmente CIS o CCD).

* **Tipos en la Administración:**
  * *De cama plana (Flatbed):* Para escanear páginas sueltas, libros o DNIs de alta resolución.
  * *ADF (Automatic Document Feeder):* Escáneres con alimentador automático de hojas. Cruciales en registros de entrada para digitalizar decenas de páginas rápidamente.
* **OCR (Optical Character Recognition):** Software que acompaña al escáner y convierte la imagen rasterizada del texto en texto plano editable y buscable (PDF buscable).
* **Tabletas de Firma Digital:** Dispositivos digitalizadores (ej. Wacom) con lápiz stylus que capturan no solo el trazo, sino la presión y la velocidad biométrica de la firma manuscrita para su validez legal en la Administración Electrónica.

---

## 5. ELEMENTOS MULTIMEDIA

Dispositivos que procesan señales de audio y vídeo.

* **Audio:** Altavoces (salida) y micrófonos (entrada). Requieren una tarjeta de sonido (integrada en la placa base) que cuente con convertidores DAC (Digital-to-Analog Converter) para la salida, y ADC (Analog-to-Digital Converter) para capturar el sonido del micrófono.
* **Vídeo (Webcams):** Cámaras de vídeo digitales diseñadas para videoconferencias. Se caracterizan por su resolución nativa de grabación (ej. 1080p) y sus fotogramas por segundo (fps).

---

## 6. CONECTIVIDAD: PUERTOS E INTERFACES

Dominar los puertos de comunicación es vital para el soporte técnico. Diferenciamos interfaces de datos, de red y de vídeo.

### 6.1. USB (Universal Serial Bus)

Es el bus estándar "Plug and Play" (conectar y usar) que permite conexión en caliente (Hot-swapping) y proporciona suministro eléctrico.

* **Generaciones y Velocidades (Ancho de Banda Teórico):**
  * USB 2.0 (High-Speed): 480 Mbps. (Color interno del conector suele ser negro o blanco).
  * USB 3.0 / 3.1 Gen 1 / 3.2 Gen 1x1 (SuperSpeed): 5 Gbps. (Suele ser azul).
  * USB 3.1 Gen 2 / 3.2 Gen 2x1: 10 Gbps. (Suele ser rojo o turquesa).
  * USB 3.2 Gen 2x2: 20 Gbps (Solo posible con conectores Tipo-C).
  * USB 4: Basado en Thunderbolt, alcanza hasta 40 Gbps.
* **Formatos de Conector:**
  * *Tipo A:* El rectangular clásico de toda la vida.
  * *Tipo B:* Cuadrado con esquinas achaflanadas (típico de impresoras y escáneres).
  * *Tipo C (USB-C):* Reversible, pequeño y ovalado. Soporta el protocolo **Power Delivery (PD)** para cargar portátiles (hasta 100W/240W) y el modo **DisplayPort Alt Mode** para transmitir vídeo nativo.

### 6.2. Conectividad de Red y Thunderbolt

* **RJ45 (Registered Jack 45):** Conector físico estándar para redes Ethernet de par trenzado (cables Cat5e, Cat6). Tiene 8 pines (8P8C) y transmite datos digitales mediante señales eléctricas. Puede transportar energía para alimentar teléfonos IP o cámaras mediante el estándar PoE (Power over Ethernet).
* **Thunderbolt:** Estándar desarrollado por Intel y Apple. Su versión actual (Thunderbolt 3 y 4) utiliza físicamente el conector **USB Tipo C**, pero no es solo USB. Multiplexa en un solo cable señales de datos (PCI Express), vídeo (DisplayPort) y energía, alcanzando 40 Gbps. Permite conexión en cadena (Daisy Chain) de hasta 6 dispositivos.

### 6.3. Interfaces de Vídeo (Pantallas)

Es crucial distinguir entre las señales analógicas y digitales, y sus capacidades de transmisión de audio.

* **VGA (Video Graphics Array):**
  * *Señal:* Puramente **Analógica**.
  * *Conector:* DE-15 (15 pines en tres filas). Suele ser de color azul.
  * *Características:* No transmite audio. Susceptible a interferencias y pérdida de calidad en altas resoluciones y distancias largas. Tecnología *legacy* en proceso de eliminación.
* **DVI (Digital Visual Interface):**
  * *Señal:* Fue el puerto de transición. Existen variantes: DVI-A (solo analógico), DVI-D (solo digital) y DVI-I (integrado, soporta ambas señales).
  * *Características:* La señal digital de vídeo del DVI-D es idéntica a la del HDMI inicial, pero por defecto **no transmite audio**.
* **HDMI (High-Definition Multimedia Interface):**
  * *Señal:* **Digital**.
  * *Características:* Transmite vídeo y audio de alta definición sin comprimir en el mismo cable. Es el estándar absoluto en el mercado de consumo y audiovisual.
  * *Versiones:* HDMI 1.4 (soporta 4K a 30Hz), HDMI 2.0 (4K a 60Hz) y HDMI 2.1 (soporta 4K a 120Hz y resoluciones 8K).
* **DisplayPort (DP):**
  * *Señal:* **Digital** (Vídeo y Audio).
  * *Características:* Diseñado por la VESA como el estándar definitivo para la industria informática (libre de royalties, a diferencia de HDMI). Soporta un ancho de banda masivo, lo que permite altísimas resoluciones y tasas de refresco (muy superior al HDMI en sus versiones equiparables).
  * *Ventajas Técnicas:* Soporta **Daisy Chaining** (conectar un monitor al PC, y el segundo monitor conectarlo directamente al primer monitor, ahorrando cables). La versión DP++ (Dual-Mode) permite emitir señales HDMI o DVI con un simple adaptador pasivo.
  