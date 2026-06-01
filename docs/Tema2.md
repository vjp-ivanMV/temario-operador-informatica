# TEMA 2: ORDENADORES: PRINCIPALES AVERÍAS, MENSAJES DE ERROR DE LA BIOS. SUSTITUCIÓN Y DETECCIÓN DE AVERÍAS (DISCOS DUROS, MEMORIAS, TARJETAS GRÁFICAS, TARJETAS DE RED). PRUEBAS DE RENDIMIENTO BENCHMARK. TIPOS

---

## 1. INTRODUCCIÓN AL DIAGNÓSTICO DE AVERÍAS (TROUBLESHOOTING)

El mantenimiento de equipos microinformáticos en la Administración Pública requiere una metodología sistemática para minimizar el tiempo de inactividad de los usuarios. El proceso de diagnóstico o *troubleshooting* se basa en aislar el problema descartando progresivamente elementos, desde el software hasta el hardware físico, utilizando el principio de "divide y vencerás".

Las averías en un equipo informático se pueden clasificar a grandes rasgos en:

* **Eléctricas:** Fallos en la fuente de alimentación (PSU), picos de tensión, o cortocircuitos en la placa base.
* **Térmicas:** Sobrecalentamiento por fallo en los sistemas de refrigeración o acumulación de polvo, que provoca que el equipo se apague por seguridad (*Thermal Throttling*).
* **Mecánicas:** Desgaste de piezas móviles (ventiladores, cabezales de discos duros HDD).
* **Lógicas/Firmware:** Corrupción de la BIOS/UEFI, controladores (drivers) defectuosos o sectores lógicos dañados en el almacenamiento.

---

## 2. EL PROCESO POST Y MENSAJES DE ERROR DE LA BIOS/UEFI

Cuando se enciende un ordenador, el primer software que se ejecuta es el firmware de la placa base (BIOS o UEFI). Su primera tarea es realizar el **POST (Power-On Self-Test)**, una rutina de autocomprobación que verifica la presencia y el estado básico del hardware crítico (CPU, RAM, GPU y teclado) antes de ceder el control al gestor de arranque del sistema operativo.

Si el POST detecta un fallo, el sistema se detiene y emite un mensaje de error. Dependiendo de si la tarjeta gráfica ha podido inicializarse o no, el error se comunicará de dos formas: señales acústicas o mensajes en pantalla.

### 2.1. Códigos Acústicos (Beep Codes)

Si el fallo ocurre antes de inicializar el vídeo, la placa base emite una serie de pitidos a través del altavoz interno (speaker). Aunque los códigos exactos dependen del fabricante de la BIOS (AMI, Award, Phoenix, UEFI modernas), existen patrones cuasi-universales:

* **1 pitido corto:** El POST se ha completado con éxito. El sistema arranca con normalidad.
* **Pitidos cortos continuos o pitido ininterrumpido:** Generalmente indica un fallo crítico en el suministro eléctrico (fuente de alimentación) o un sobrecalentamiento extremo inmediato.
* **1 pitido largo y repetitivo:** Error grave en la memoria RAM (módulos mal insertados, contactos sucios o dañados).
* **1 pitido largo y 2 (o 3) cortos:** Error en la tarjeta gráfica (VGA). No se detecta la GPU o su memoria VRAM está dañada.
* **5 pitidos cortos:** (Típico en AMI BIOS) Error en el procesador (CPU).

### 2.2. Mensajes Visuales en Pantalla

Si la tarjeta gráfica funciona, los errores menos críticos se muestran en texto. Los más comunes en el soporte a usuarios son:

* **CMOS Checksum Error / CMOS Battery Low:** La pila de botón (CR2032) de la placa base se ha agotado. Se pierden los ajustes de la BIOS y la fecha/hora del sistema. **Solución:** Sustituir la pila y reconfigurar la BIOS.
* **No Boot Device Found / Operating System Not Found:** La BIOS ha completado el POST pero no encuentra un disco duro con una partición de arranque válida. **Causas:** Disco duro averiado, cable SATA/Alimentación desconectado, o sector de arranque (MBR/GPT) corrupto.
* **CPU Fan Error:** El sistema no detecta que el ventilador del disipador del procesador esté girando, apagando el equipo por precaución.
* **Keyboard Error or No Keyboard Present:** Fallo en la conexión del teclado, habitualmente solucionable reconectando el cable USB.

---

## 3. DETECCIÓN DE AVERÍAS Y SUSTITUCIÓN DE COMPONENTES ESPECÍFICOS

Antes de cualquier intervención física en el interior del chasis, el técnico debe aplicar estrictas medidas de seguridad, fundamentalmente desconectar la corriente y descargarse de electricidad estática (ESD) mediante una pulsera antiestática o tocando el chasis metálico.

### 3.1. Memoria RAM

La memoria RAM es uno de los componentes más sensibles.

* **Síntomas de avería:** Pantallazos azules aleatorios (BSoD en Windows, Kernel Panic en Linux), reinicios espontáneos sin patrón aparente, congelación del sistema bajo carga de trabajo, o fallos de lectura/escritura en direcciones de memoria específicas.
* **Diagnóstico:** Se debe utilizar software que estrese la memoria escribiendo y leyendo patrones de bits en todas sus direcciones. La herramienta estándar de la industria es **Memtest86+** (ejecutada desde un USB de arranque para que el SO no interfiera). En Windows se dispone del "Diagnóstico de memoria de Windows" (mdsched.exe).
* **Sustitución:** Si un módulo falla, debe retirarse. En sistemas que usan *Dual-Channel* o *Quad-Channel*, los módulos deben reemplazarse por pares idénticos (misma frecuencia, latencia y capacidad) para mantener el rendimiento óptimo y la estabilidad. En ocasiones, limpiar los contactos de cobre con una goma de borrar o alcohol isopropílico soluciona falsos positivos por suciedad.

### 3.2. Discos Duros (HDD) y Discos de Estado Sólido (SSD)

El almacenamiento alberga los datos críticos, por lo que su fallo requiere actuación inmediata.

* **Diagnóstico preventivo (S.M.A.R.T.):** Todos los discos modernos incluyen la tecnología S.M.A.R.T. (Self-Monitoring, Analysis and Reporting Technology). Evalúa métricas como sectores reasignados, horas de encendido o temperatura. Herramientas como *CrystalDiskInfo* (Windows) o `smartctl` (Linux) permiten leer estos datos y anticiparse al fallo.
* **Averías en HDD (Mecánicos):**
  * *Síntomas:* Lentitud extrema, cuelgues al acceder al explorador de archivos, ruidos metálicos repetitivos (conocido como el "clic de la muerte" debido a que los cabezales chocan contra los platos).
  * *Actuación:* Cuando un disco mecánico hace ruido, el fallo físico es inminente. Se debe apagar el equipo, clonar el disco a nivel de bloques (ej. con Clonezilla o dd) o intentar extraer los datos a otro soporte.
* **Averías en SSD (Estado Sólido):**
  * *Síntomas:* Los SSD no avisan con ruido. Cuando los chips NAND Flash alcanzan su límite de ciclos de escritura (TBW - Terabytes Written), el disco suele entrar en "modo de solo lectura" (protegiendo los datos para su extracción, pero impidiendo que el SO arranque). En ocasiones, sufren "muerte súbita" electrónica sin previo aviso.

### 3.3. Tarjetas Gráficas (GPU)

* **Síntomas de avería:**
  * *Físicos:* Ausencia total de señal de vídeo, aparición de "artefactos" (cuadrados, puntos o rayas de colores) en la pantalla (síntoma claro de que la VRAM o soldaduras están fallando).
  * *Lógicos:* El controlador de pantalla deja de responder y se recupera repetidamente, o el equipo se apaga al ejecutar aplicaciones que usan aceleración gráfica por hardware.
* **Diagnóstico:** Ejecutar herramientas de test de estrés gráfico (como FurMark). Si la tarjeta falla bajo estrés térmico/eléctrico, el sistema se colgará.
* **Sustitución:** Desinstalar los drivers antiguos (usando herramientas como DDU - Display Driver Uninstaller), desconectar la alimentación PCIe, liberar el pestillo de la ranura y retirar la tarjeta.

### 3.4. Tarjetas de Red (NIC - Network Interface Card)

* **Síntomas de avería:** El equipo no obtiene dirección IP (obtiene una dirección APIPA `169.254.x.x`), microcortes de conexión, o el sistema operativo no detecta el adaptador de red en el administrador de dispositivos.
* **Diagnóstico:** 1. Comprobar los LEDs de enlace (Link/Act) en el puerto RJ45 físico. Si no hay luz, no hay conexión eléctrica con el switch (fallo de cable, puerto del switch o de la propia tarjeta).
    2. Ejecutar un *ping a la dirección de bucle local* (`ping 127.0.0.1`). Si falla, la pila TCP/IP del sistema operativo está corrupta o la tarjeta de red está físicamente inoperativa.
* **Sustitución:** En las placas base modernas la NIC suele ir integrada (soldada). Si se avería, la solución más económica y rápida es deshabilitar la NIC integrada desde la BIOS y añadir una tarjeta de red PCIe dedicada o, en su defecto, un adaptador USB a Ethernet.

---

## 4. PRUEBAS DE RENDIMIENTO (BENCHMARK). TIPOS

Un **Benchmark** es una prueba de rendimiento estandarizada, diseñada para evaluar y comparar la capacidad de procesamiento, velocidad y eficiencia de un componente de hardware o de un sistema completo, utilizando cargas de trabajo computacionales específicas y medibles.

En el contexto de la Administración, se utilizan para auditar el rendimiento de equipos recién adquiridos (para verificar que cumplen con los pliegos técnicos de la licitación), comprobar la estabilidad de un sistema tras una reparación o identificar cuellos de botella.

### 4.1. Tipos de Benchmarks según su Enfoque

1. **Benchmarks Sintéticos:**
    Están diseñados para someter a un componente específico a cargas de trabajo artificiales extremas, calculando su rendimiento teórico máximo. No reflejan el uso real diario del usuario, pero son excelentes para pruebas de estabilidad y para comparar hardware puro.
    * *Para CPU:* **Prime95** (calcula números primos para estresar los núcleos y comprobar la estabilidad térmica) o **Cinebench** (renderizado de imágenes).
    * *Para GPU:* **3DMark** o **FurMark** (evalúa el rendimiento en renderizado 3D y temperatura).
    * *Para Almacenamiento:* **CrystalDiskMark** o **ATTO Disk Benchmark** (mide velocidades de lectura/escritura secuencial y aleatoria, así como operaciones por segundo - IOPS).

2. **Benchmarks de Aplicación (o del "Mundo Real"):**
    Simulan el comportamiento de un usuario real utilizando aplicaciones de uso diario (navegación web, edición de hojas de cálculo complejas, videoconferencias, manipulación de archivos). Evalúan el conjunto completo del sistema (CPU + RAM + Disco).
    * *Ejemplos:* **PCMark** (muy utilizado para evaluar ofimática) o **SYSmark**.

3. **Benchmarks a Nivel de Sistema Operativo:**
    Están integrados en el propio SO. Por ejemplo, en Windows, la herramienta "Monitor de Rendimiento" (perfmon) o las evaluaciones de experiencia de Windows (WinSAT).

### 4.2. Métricas obtenidas en un Benchmark

Al ejecutar estas pruebas, el técnico obtiene métricas específicas que debe saber interpretar:

* **FLOPS (Floating-point Operations Per Second):** Mide la capacidad de cálculo bruto de la CPU/GPU.
* **IOPS (Input/Output Operations Per Second):** Métrica fundamental en discos duros (sobre todo SSD y sistemas SAN/NAS empresariales) que indica cuántas peticiones de lectura/escritura concurrentes puede gestionar.
* **Ancho de banda (Bandwidth):** Medido habitualmente en MB/s o GB/s, indica el volumen de datos que se transfiere por unidad de tiempo (crítico en memoria RAM y almacenamiento).
* **Temperaturas y Consumo:** Durante el test, se monitorizan los sensores térmicos para asegurar que el sistema de refrigeración es capaz de mantener el hardware dentro del TDP (Thermal Design Power) sin hacer estrangulamiento térmico.
