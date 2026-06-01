# TEMA 11: VIRTUALIZACIÓN DE SISTEMAS PARA LA GESTIÓN: VIRTUALIZACIÓN ESCRITORIO REMOTO. MODELOS VIRTUALIZACIÓN: PC VIRTUAL, ESCRITORIO VIRTUAL, VIRTUALIZACIÓN DE APLICACIONES, WORKSPACE VIRTUAL. MODOS DE DESPLIEGUE ON-PREMISE, CLOUD E HÍBRIDOS

---

## 1. INTRODUCCIÓN A LA VIRTUALIZACIÓN

La virtualización es una tecnología fundamental en la gestión de infraestructuras IT modernas. Consiste en crear una representación basada en software (lógica) de algo físico, como servidores, redes, sistemas de almacenamiento o aplicaciones.

* **Hipervisor (Hypervisor o VMM):** Es el software esencial que hace posible la virtualización. Actúa como una capa intermedia que separa el sistema operativo y las aplicaciones del hardware físico, asignando recursos (CPU, RAM, disco) de forma dinámica a cada entorno virtual.
  * *Hipervisor Tipo 1 (Bare Metal):* Se instala directamente sobre el hardware físico del servidor (sin un SO anfitrión previo). Ofrece el máximo rendimiento y seguridad. Ejemplos: VMware ESXi, Microsoft Hyper-V Server, Proxmox KVM.
  * *Hipervisor Tipo 2 (Hosted):* Se instala sobre un sistema operativo anfitrión convencional (Windows, Linux, macOS). Es más lento y se usa principalmente para pruebas y desarrollo en puestos de usuario. Ejemplos: Oracle VirtualBox, VMware Workstation.

La virtualización aporta enormes ventajas a la Administración Pública: consolidación de servidores (ahorro de energía y espacio), aislamiento de seguridad, rápida recuperación ante desastres (clonación de snapshots) y flexibilidad para despliegues masivos.

---

## 2. MODELOS DE VIRTUALIZACIÓN EN EL PUESTO DE TRABAJO

Mientras que la virtualización de servidores es invisible para el usuario final, la virtualización orientada a la gestión del puesto de trabajo (Client Virtualization) busca desacoplar el entorno del usuario del dispositivo físico que está utilizando.

### 2.1. PC Virtual (Virtual Machine - VM Local)

Es el modelo más básico de virtualización en el puesto cliente.

* **Concepto:** Consiste en ejecutar un sistema operativo completo (Guest OS) dentro de otro sistema operativo (Host OS) en el mismo ordenador físico del empleado, utilizando un Hipervisor Tipo 2.
* **Características:**
  * El procesamiento (CPU/RAM) recae totalmente sobre el hardware local del empleado.
  * Aislamiento: Lo que ocurre en el PC Virtual no afecta al PC físico.
* **Casos de uso:** Ejecutar una aplicación antigua (Legacy) que solo funciona en Windows XP dentro de un equipo moderno con Windows 11; o permitir a los desarrolladores probar software en un entorno Linux sin formatear su máquina principal.

### 2.2. Escritorio Virtual (VDI - Virtual Desktop Infrastructure)

Es el estándar corporativo para la gestión centralizada de puestos de trabajo.

* **Concepto:** El sistema operativo de escritorio del usuario (ej. Windows 11), junto con sus aplicaciones y datos, no se ejecuta en el PC de su mesa, sino como una Máquina Virtual alojada en los servidores del Centro de Proceso de Datos (CPD) de la Administración.
* **Funcionamiento:**
  * El usuario accede a su escritorio desde cualquier dispositivo (un Thin Client básico, un portátil corporativo, o incluso su ordenador personal desde casa) a través de un protocolo de conexión remota (como RDP, PCoIP o HDX).
  * Toda la carga de procesamiento (cálculos, memoria, almacenamiento) se realiza en el servidor. El dispositivo cliente solo envía pulsaciones de teclado/ratón y recibe los píxeles de la pantalla.
* **Ventajas:**
  * *Seguridad Extrema:* Los datos nunca abandonan el CPD. Si roban el portátil del usuario, no hay información confidencial que extraer.
  * *Mantenimiento Centralizado:* El equipo de IT parchea o actualiza una única "imagen maestra" (Golden Image) en el servidor, y al día siguiente, miles de usuarios arrancan con el sistema actualizado.

### 2.3. Virtualización de Aplicaciones (App Virtualization)

Este modelo no virtualiza el sistema operativo completo, sino únicamente aplicaciones individuales.

* **Concepto:** La aplicación se encapsula en una "burbuja" junto con todas las librerías, registros y dependencias que necesita para funcionar, aislarla del sistema operativo subyacente y de otras aplicaciones.
* **Modelos de ejecución:**
  * *Streaming (Streaming App):* La aplicación reside en un servidor y se descarga y ejecuta temporalmente en la memoria del PC cliente bajo demanda. (Ej. Microsoft App-V).
  * *Publicación de Aplicaciones (RemoteApp / Citrix Virtual Apps):* La aplicación se ejecuta al 100% en los servidores del CPD. El usuario ve una ventana integrada en su propio escritorio que parece local, pero en realidad es una proyección remota de esa única aplicación (no de todo un escritorio VDI).
* **Ventajas:** Evita conflictos de versiones (ej. tener Java 6 y Java 8 funcionando a la vez en el mismo PC para distintas plataformas de la Administración) y facilita la actualización de software crítico sin intervención manual en cada equipo.

### 2.4. Workspace Virtual (Espacio de Trabajo Digital)

Es la evolución moderna de la virtualización, orientada a la experiencia del usuario y al teletrabajo.

* **Concepto:** Es un portal unificado (generalmente accesible vía web o mediante un agente ligero) que agrupa todos los recursos que un empleado necesita: escritorios VDI, aplicaciones virtualizadas, aplicaciones web SaaS (Software as a Service, como Office 365) y acceso a archivos compartidos.
* **Características clave:**
  * *Single Sign-On (SSO):* El usuario se autentica una sola vez (a menudo con doble factor de autenticación, MFA) y tiene acceso seguro a todo su ecosistema laboral.
  * Independencia total del dispositivo (BYOD - Bring Your Own Device).

---

## 3. VIRTUALIZACIÓN DE ESCRITORIO REMOTO (RDS - Remote Desktop Services)

A menudo confundido con VDI, el modelo de Servicios de Escritorio Remoto (tradicionalmente conocido como *Terminal Services* en entornos Microsoft) es una arquitectura diferente y más antigua.

* **Concepto RDS:** Múltiples usuarios se conectan simultáneamente al **mismo** sistema operativo de servidor físico o virtual (ej. Windows Server 2022). Todos comparten el mismo kernel, los mismos recursos de hardware y la misma instalación de las aplicaciones. A cada usuario se le asigna una "sesión" aislada.
* **Diferencia clave con VDI:**
  * En VDI: 100 usuarios = 100 Máquinas Virtuales (cada una con su propio Windows 11 aislado).
  * En RDS: 100 usuarios = 1 Servidor Windows Server que gestiona 100 sesiones concurrentes.
* **Ventajas RDS:** Menor consumo de recursos de servidor (mayor densidad de usuarios) y licencias más económicas.
* **Desventajas RDS:** Menor aislamiento (si un usuario logra colgar el servidor con un proceso defectuoso, afecta a todos los demás) y problemas de compatibilidad (algunas aplicaciones no soportan ejecutarse en modo multisesión en un SO de servidor).

---

## 4. MODOS DE DESPLIEGUE: ON-PREMISE, CLOUD E HÍBRIDOS

La ubicación física y la propiedad de la infraestructura de virtualización (y de los servicios IT en general) definen el modelo de despliegue de la organización.

### 4.1. Despliegue On-Premise (Local / Tradicional)

Es el modelo clásico e históricamente predominante en la Administración Pública por motivos estrictos de soberanía de datos.

* **Concepto:** Todo el hardware (servidores físicos, cabinas de almacenamiento SAN/NAS, switches, firewalls) y el software de virtualización están ubicados físicamente en las instalaciones de la organización (el Centro de Proceso de Datos de la Junta).
* **Gestión:** La propia organización (o una empresa subcontratada) es 100% responsable de la compra, mantenimiento físico, refrigeración, seguridad perimetral, licencias y actualizaciones.
* **Ventajas:** Control absoluto y total soberanía sobre los datos confidenciales; latencia mínima (si los usuarios están en el mismo edificio).
* **Desventajas:** Requiere una enorme inversión inicial de capital (CAPEX) para comprar el hardware; escasa agilidad para crecer rápidamente (si se necesita más potencia, hay que licitar y comprar más servidores físicos).

### 4.2. Despliegue Cloud (Computación en la Nube)

En este modelo, la infraestructura IT se externaliza a proveedores de nube pública (como Amazon Web Services AWS, Microsoft Azure o Google Cloud GCP).

* **Concepto:** La Administración no posee los servidores físicos. Contrata "capacidad de cómputo y almacenamiento" como un servicio a través de Internet, ejecutando sus máquinas virtuales y aplicaciones en los enormes centros de datos del proveedor.
* **Modelos de Servicio Cloud:**
  * **IaaS (Infrastructure as a Service):** El proveedor ofrece el hardware virtualizado (servidores, redes, almacenamiento). La Administración instala y gestiona el SO y las aplicaciones.
  * **PaaS (Platform as a Service):** El proveedor gestiona el hardware y el sistema operativo. La Administración solo se enfoca en desplegar sus bases de datos o aplicaciones.
  * **SaaS (Software as a Service):** El proveedor gestiona todo. La Administración solo consume el software final (Ej. Microsoft 365, Webex).
* **Ventajas:** Pago por uso (OPEX, gasto operativo), escalabilidad infinita y casi instantánea (Elasticidad) y alta disponibilidad global.
* **Desventajas:** Dependencia de la conexión a Internet, pérdida de control físico sobre el hardware y retos complejos de cumplimiento normativo (GDPR, Esquema Nacional de Seguridad) si los datos se alojan fuera de la UE.

### 4.3. Despliegue Híbrido (Hybrid Cloud)

Es la tendencia actual y el modelo hacia el que transita gran parte del sector público.

* **Concepto:** Combina la infraestructura On-Premise local con recursos en la Nube Pública, permitiendo que datos y aplicaciones se compartan entre ambos entornos de forma transparente y segura (mediante conexiones VPN o enlaces dedicados como Azure ExpressRoute).
* **Casos de uso estratégicos:**
  * *Clasificación de datos:* Alojar la base de datos de ciudadanos (crítica y confidencial) en los servidores On-Premise blindados, pero alojar el portal web público y los servidores front-end en la Nube para absorber picos masivos de tráfico.
  * *Desbordamiento (Cloud Bursting):* Trabajar 100% On-Premise durante el año, pero alquilar servidores en la nube temporalmente durante la campaña de la Renta o periodos de matriculación masiva.
  * *Disaster Recovery (DRaaS):* Mantener copias de seguridad replicadas en la nube para levantar la infraestructura allí si el CPD local sufre un desastre físico.
