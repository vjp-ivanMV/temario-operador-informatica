# TEMA 5: SISTEMAS OPERATIVOS. CONCEPTOS GENERALES. COMPONENTES FUNCIONALES Y ESTRUCTURA. GESTIÓN DE PROCESOS. ALGORITMOS DE PLANIFICACIÓN DE PROCESOS. CONCURRENCIA. MULTITAREA. MULTIPROGRAMACIÓN

---

## 1. SISTEMAS OPERATIVOS: CONCEPTOS GENERALES

Un **Sistema Operativo (SO)** es el software base o de sistema que actúa como intermediario (interfaz) entre el hardware del ordenador y los programas de usuario. Su propósito principal es proporcionar un entorno en el cual el usuario pueda ejecutar programas de manera cómoda y eficiente, ocultando la complejidad del hardware subyacente.

### 1.1. Objetivos Principales de un SO

1. **Abstracción (Máquina Extendida/Virtual):** Oculta al programador y al usuario los detalles de bajo nivel del hardware (como el funcionamiento exacto de un disco duro o la gestión de la memoria física), ofreciendo un conjunto de instrucciones y llamadas al sistema (System Calls) mucho más sencillas y seguras de utilizar.
2. **Gestión de Recursos:** Actúa como un árbitro que asigna de forma justa y eficiente los recursos limitados del sistema (tiempo de CPU, espacio en memoria RAM, acceso a periféricos de E/S y almacenamiento) a los diferentes programas y usuarios que compiten por ellos.
3. **Seguridad y Protección:** Garantiza que un programa defectuoso o malintencionado no pueda interferir con otros programas en ejecución, ni acceder a áreas de memoria que no le corresponden, ni dañar el propio sistema operativo.

---

## 2. COMPONENTES FUNCIONALES Y ESTRUCTURA

Un sistema operativo moderno no es un bloque monolítico, sino que está compuesto por varios módulos o componentes lógicos que trabajan de forma conjunta.

### 2.1. El Núcleo (Kernel)

Es el componente central y más crítico del sistema operativo. Es la parte del software que se carga primero en la memoria RAM durante el arranque y permanece allí hasta que el equipo se apaga. Tiene **control total y absoluto** sobre todo lo que ocurre en el sistema.

**Tipos de diseño de Kernel:**

* **Kernel Monolítico:** Todo el sistema operativo (gestión de memoria, sistema de archivos, drivers de dispositivos) se ejecuta en el mismo espacio de memoria (modo núcleo). Es muy rápido, pero si un componente falla (ej. un driver gráfico), todo el sistema puede colapsar (Kernel Panic / BSoD). *Ejemplos: Linux, MS-DOS.*
* **Microkernel:** Solo las funciones más elementales (comunicación entre procesos, gestión básica de memoria) se ejecutan en modo núcleo. El resto de servicios (sistemas de archivos, drivers) se ejecutan como procesos normales en "modo usuario". Es más seguro y estable (si un driver falla, solo se reinicia ese proceso), pero la comunicación constante entre el modo usuario y el modo núcleo añade sobrecarga (overhead) y lentitud. *Ejemplo: QNX.*
* **Kernel Híbrido:** Un compromiso entre ambos. Mantiene muchos servicios en el espacio del núcleo para ganar velocidad, pero estructurados de forma modular. *Ejemplos: Windows NT (el corazón de Windows 10/11) y macOS (XNU/Darwin).*

### 2.2. Otros Componentes Funcionales

* **Gestor de Memoria Principal:** Administra la RAM. Decide qué procesos se cargan en memoria, rastrea qué partes de la memoria están en uso y cuáles están libres, y gestiona la **memoria virtual** (haciendo creer a los programas que hay más memoria disponible de la que físicamente existe, usando el disco duro como apoyo - *Paginación/Swapping*).
* **Gestor de Entrada/Salida (E/S):** Oculta las peculiaridades de cada dispositivo de hardware a través de los **Controladores de Dispositivo (Drivers)**. Proporciona una interfaz estándar para que los programas lean o escriban datos sin saber si están usando un disco SATA, un SSD NVMe o un pendrive USB.
* **Sistema de Archivos (File System):** Organiza el almacenamiento secundario en estructuras lógicas comprensibles para el ser humano (archivos y directorios/carpetas). Gestiona los permisos de acceso y el espacio libre. *(Ejemplos: NTFS en Windows, ext4/XFS en Linux).*
* **Intérprete de Comandos (Shell):** Es la interfaz de usuario. Puede ser de línea de comandos (CLI, como Bash en Linux o PowerShell en Windows) o una Interfaz Gráfica de Usuario (GUI, como el Explorador de Windows o el entorno GNOME en Linux).

---

## 3. GESTIÓN DE PROCESOS

Un **proceso** se define formalmente como **un programa en ejecución**.

Es vital entender la diferencia:

* Un **programa** es una entidad pasiva (un archivo ejecutable almacenado en el disco duro, compuesto por código e instrucciones).
* Un **proceso** es una entidad activa. Ocurre cuando el programa se carga en la memoria RAM y comienza a ejecutarse. Un proceso requiere recursos: tiempo de CPU, memoria, archivos abiertos y dispositivos de E/S.

### 3.1. El Bloque de Control de Proceso (PCB)

El sistema operativo necesita mantener un seguimiento de todos los procesos. Para ello, crea una estructura de datos en la memoria llamada **PCB (Process Control Block)** por cada proceso activo. El PCB contiene información crítica:

* **Identificador del proceso (PID):** Un número único.
* **Estado del proceso:** (Nuevo, Preparado, En ejecución, Bloqueado, Terminado).
* **Contador de Programa (Program Counter):** Indica la dirección de memoria de la *siguiente* instrucción que debe ejecutar ese proceso.
* **Registros de la CPU:** Donde se guardan los datos temporales con los que está operando el proceso al ser interrumpido.
* **Información de gestión de memoria y E/S:** Cuánta RAM usa y qué archivos tiene abiertos.

### 3.2. Estados de un Proceso

Durante su ciclo de vida, un proceso transita por cinco estados fundamentales:

1. **Nuevo (New):** El proceso está siendo creado (se está reservando memoria y creando su PCB).
2. **Preparado (Ready):** El proceso está cargado en la memoria RAM y tiene todo lo que necesita para ejecutarse, *excepto la CPU*. Está esperando en una "cola de preparados" a que el planificador del SO le asigne su turno.
3. **En Ejecución (Running):** Las instrucciones del proceso están siendo ejecutadas físicamente por la CPU en este preciso instante. (En un procesador de un solo núcleo, solo puede haber *un* proceso en estado Running a la vez).
4. **Bloqueado o En Espera (Blocked / Waiting):** El proceso no puede continuar su ejecución porque está esperando que ocurra un evento externo. Por ejemplo: esperando a que el usuario pulse una tecla, o esperando a que el disco duro termine de leer un archivo. Mientras está bloqueado, el SO le quita la CPU y se la da a otro proceso de la cola de Preparados.
5. **Terminado (Terminated):** El proceso ha finalizado su ejecución (con éxito o por un error). El SO libera su memoria y destruye su PCB.

---

## 4. ALGORITMOS DE PLANIFICACIÓN DE PROCESOS (SCHEDULING)

El **Planificador (Scheduler)** es la parte del SO (específicamente del Kernel) encargada de decidir qué proceso de la cola de "Preparados" debe pasar al estado "En Ejecución" para usar la CPU.

Existen dos filosofías principales de planificación:

* **No Apropiativa (Non-Preemptive):** Una vez que el SO le da la CPU a un proceso, este no la suelta hasta que termina voluntariamente o se bloquea por una operación de E/S.
* **Apropiativa (Preemptive):** El SO puede interrumpir a la fuerza a un proceso que se está ejecutando (por ejemplo, si se le acaba su tiempo asignado o si llega un proceso más urgente) y devolverlo a la cola de Preparados. Esto es imprescindible en los sistemas modernos.

### 4.1. Principales Algoritmos de Planificación

1. **FCFS (First-Come, First-Served) / FIFO (First-In, First-Out):**
    * *Funcionamiento:* El primer proceso en llegar a la cola de Preparados es el primero en usar la CPU. Es **no apropiativo**.
    * *Problema:* Sufre el "Efecto Convoy". Si un proceso muy largo llega el primero, todos los procesos cortos que llegan después tienen que esperar muchísimo tiempo, reduciendo drásticamente la interactividad del sistema.

2. **SJF (Shortest Job First - El Trabajo Más Corto Primero):**
    * *Funcionamiento:* El planificador evalúa a todos los procesos en la cola de Preparados y le da la CPU al que se estima que necesitará *menos* tiempo para terminar su ráfaga de CPU.
    * *Ventaja:* Es matemáticamente el algoritmo óptimo para minimizar el tiempo de espera promedio de todos los procesos.
    * *Problema:* Causa **Inanición (Starvation)**. Si no paran de llegar procesos cortos, un proceso largo podría quedarse esperando eternamente en la cola sin llegar a ejecutarse nunca.

3. **Round Robin (RR - Turno Rotatorio):**
    * *Funcionamiento:* Es el algoritmo **apropiativo** estándar para sistemas de tiempo compartido (como Windows o Linux). El SO asigna a cada proceso un intervalo de tiempo de CPU muy pequeño y fijo, llamado **Quantum** (o Cuanto), que suele durar unos pocos milisegundos (ej. 10 a 100 ms).
    * Si el proceso no ha terminado cuando se agota su quantum, el SO genera una interrupción de reloj, le quita la CPU a la fuerza (esto se llama **Cambio de Contexto**) y lo manda al final de la cola de Preparados. Luego le da la CPU al siguiente proceso de la cola durante otro quantum.
    * *Ventaja:* Garantiza que todos los procesos avancen y proporciona una excelente respuesta interactiva al usuario.

4. **Planificación por Prioridades:**
    * *Funcionamiento:* A cada proceso se le asigna un número que representa su prioridad. El SO siempre elige de la cola de Preparados al proceso con la prioridad más alta. Puede ser apropiativo o no apropiativo.
    * *Problema:* También sufre de Inanición para los procesos de baja prioridad. Para solucionarlo, los SO modernos usan una técnica llamada **Envejecimiento (Aging)**: si un proceso lleva mucho tiempo esperando en la cola, el SO le va subiendo artificialmente su prioridad poco a poco, hasta que se asegura de que sea atendido.

---

## 5. MULTIPROGRAMACIÓN, MULTITAREA Y CONCURRENCIA

Aunque a menudo se usan como sinónimos en el lenguaje coloquial, estos conceptos representan diferentes niveles de evolución en el diseño de los Sistemas Operativos.

### 5.1. Multiprogramación (Multiprogramming)

Es el concepto base. Nació en la época de los grandes *mainframes* para solucionar un problema económico: la CPU era muy cara y pasaba la mayor parte del tiempo inactiva esperando a que los lentísimos dispositivos de Entrada/Salida terminaran sus tareas.

* **Definición:** Es la capacidad del SO de mantener **varios programas cargados en la memoria principal al mismo tiempo**.
* **Funcionamiento:** La CPU ejecuta el Programa A. Si el Programa A necesita leer un dato del disco duro (una operación muy lenta que lo hace pasar a estado Bloqueado), el SO, en lugar de dejar la CPU inactiva esperando, le quita la CPU al Programa A y se la da al Programa B. El objetivo puro de la multiprogramación es **maximizar el uso de la CPU** para que nunca esté ociosa.

### 5.2. Multitarea (Multitasking / Time-Sharing)

Es una extensión lógica de la multiprogramación, pero enfocada en la experiencia del usuario, no solo en la eficiencia de la máquina.

* **Definición:** Es la capacidad del sistema de ejecutar aparentemente varios procesos "al mismo tiempo", permitiendo que los usuarios interactúen con ellos.
* **Funcionamiento:** Utiliza un algoritmo de planificación **Round Robin**. La CPU cambia de un proceso a otro a una velocidad extrema (cada pocos milisegundos, al agotar el *quantum*). Este cambio de contexto es tan rápido que el ojo humano no lo percibe, creando la **ilusión de paralelismo**.
* *Nota:* En un procesador clásico de un solo núcleo, la multitarea es una ilusión; los programas no se ejecutan físicamente a la vez, sino que se alternan muy rápidamente.

### 5.3. Concurrencia (Concurrency)

La concurrencia es un concepto más abstracto y amplio de la ingeniería de software.

* **Definición:** Ocurre cuando dos o más procesos (o hilos/threads dentro de un mismo proceso) avanzan en su ejecución durante el mismo intervalo de tiempo, y **comparten los mismos recursos del sistema** (memoria, archivos, variables).
* **El Problema de la Concurrencia:** Dado que varios procesos interactúan, si dos procesos intentan modificar el mismo dato en la memoria RAM exactamente al mismo instante, se produce una condición de carrera (Race Condition), corrompiendo la información.
* **Solución:** Los sistemas operativos proporcionan mecanismos de **Sincronización** (como Semáforos, Mutex o Monitores) para asegurar la "exclusión mutua". Esto garantiza que si el Proceso A está usando un recurso crítico compartido, el Proceso B tenga que esperar a que A termine antes de poder tocarlo.
