# Tema 23. Interoperabilidad entre Administraciones Públicas: Infraestructura y servicios comunes. ENI. Plataformas de Interoperabilidad. Red SARA

---

## 1. Concepto y Marco Normativo de la Interoperabilidad

La **interoperabilidad** es la capacidad de los sistemas de información —y de los procedimientos a los que estos dan soporte— de compartir datos y posibilitar el intercambio de información y conocimiento entre ellos.

### 1.1. Marco legal principal

* **Ley 40/2015 (LRJSP):** En su artículo 156 regula el **Esquema Nacional de Interoperabilidad (ENI)** y el **Esquema Nacional de Seguridad (ENS)**, y en los artículos 157 y 158 impulsa la reutilización de sistemas y aplicaciones de propiedad de la Administración.
* **Real Decreto 4/2010, de 8 de enero:** Aprueba el **Esquema Nacional de Interoperabilidad (ENI)** en el ámbito de la Administración Electrónica.
* **Real Decreto 203/2021, de 30 de marzo:** Aprueba el Reglamento de actuación y funcionamiento del sector público por medios electrónicos (desarrolla las Leyes 39/2015 y 40/2015).

### 1.2. Dimensiones de la interoperabilidad (ENI)

El ENI contempla la interoperabilidad como una cualidad integral desde **cuatro dimensiones**:

| Dimensión | Qué abarca |
| :--- | :--- |
| **Organizativa** | Capacidad de las entidades y sus procesos para colaborar y alinear sus objetivos administrativos (ej. inventarios de procedimientos, acuerdos de intercambio). |
| **Semántica** | Garantiza que la información intercambiada pueda ser interpretada de forma automática y con el mismo significado por cualquier aplicación (ej. modelos de datos comunes, metadatos, vocabularios). |
| **Técnica** | Relación entre sistemas y servicios de tecnologías de la información: interfaces, protocolos de comunicación, formatos de datos y redes (ej. Red SARA, estándares abiertos). |
| **En el tiempo** | Preservación y acceso a los documentos y expedientes electrónicos a lo largo de su ciclo de vida (independientemente de la obsolescencia tecnológica). |

---

## 2. Esquema Nacional de Interoperabilidad (RD 4/2010)

### 2.1. Principios específicos de la interoperabilidad (Art. 4)

1. **La interoperabilidad como cualidad integral:** Debe estar presente desde la concepción de los servicios y sistemas (*interoperabilidad por diseño*).
2. **Carácter multidimensional de la interoperabilidad:** Abarca las dimensiones organizativa, semántica y técnica (además de su perspectiva temporal).
3. **Enfoque de soluciones multilaterales:** Priorizar soluciones compartidas y reutilizables frente a acuerdos bilaterales aislados, favoreciendo la economía de escala.

### 2.2. Estándares abiertos y reutilización

* **Estándares abiertos:** Las AAPP deben utilizar estándares abiertos (y, de forma complementaria, estándares de uso generalizado por la ciudadanía) para garantizar la independencia tecnológica y el acceso sin restricciones.
* **Licencias y reutilización (Art. 16 y 17):** Las aplicaciones declaradas de **fuentes abiertas** deben licenciarse preferentemente bajo la **EUPL** (*European Union Public Licence*) u otras licencias libres equivalentes, publicándose en el **CTT** (*Centro de Transferencia de Tecnología*).

### 2.3. Normas Técnicas de Interoperabilidad (NTI)

El ENI se desarrolla mediante **Normas Técnicas de Interoperabilidad (NTI)** de obligado cumplimiento para todas las Administraciones Públicas. Las más preguntadas en examen son:

* **Catálogo de estándares:** Define los formatos permitidos (ej. PDF/A, ODF, OOXML, XML, PNG, etc.).
* **Documento electrónico** y **Expediente electrónico:** Estructura, componentes (contenido, firma electrónica y metadatos mínimos obligatorios) e índice electrónico.
* **Digitalización de documentos:** Requisitos para crear copias electrónicas auténticas a partir de papel (resolución mínima de **200 ppp**, formatos admitidos, metadatos).
* **Política de firma y sello electrónicos y de certificados de la Administración:** Formatos de firma admitidos (**XAdES**, **CAdES**, **PAdES**).
* **Modelo de Datos para el Intercambio de Asientos entre Entidades Registrales (SICRES 3.0):** Base técnica del sistema SIR.
* **Protocolos de intermediación de datos.**
* **Relación de modelos de datos** y **Política de gestión de documentos electrónicos**.
* **Reutilización de recursos de información** (datos abiertos).

---

## 3. Infraestructuras y Servicios Comunes de Administración Electrónica

Para evitar que cada Administración desarrolle sus propias herramientas desde cero, la Administración General del Estado (a través de la Secretaría General de Administración Digital / Agencia Estatal de Administración Digital) ofrece un catálogo de **servicios comunes** reutilizables:

| Servicio / Plataforma | Función principal |
| :--- | :--- |
| **Cl@ve** | Plataforma común de **identificación, autenticación y firma electrónica** para ciudadanos (Cl@ve PIN / Móvil, Cl@ve Permanente, DNIe y certificados electrónicos). |
| **@firma** | Plataforma de **validación de certificados y firmas electrónicas** de cualquier prestador de servicios de confianza reconocido. |
| **VALIDe** | Servicio web de validación de firmas y certificados, y generación de firmas electrónicas. |
| **Port@firmas** | Herramienta para el flujo de trabajo de firma electrónica de documentos por parte de los empleados públicos y cargos de la Administración. |
| **SIR** (*Sistema de Interconexión de Registros*) | Permite el intercambio electrónico de asientos registrales y documentación adjunta entre todas las oficinas de registro de las AAPP, evitando el envío en papel. Usa la NTI **SICRES 3.0**. |
| **ORVE** (*Oficina de Registro Virtual*) | Aplicación en la nube que permite a las entidades (especialmente ayuntamientos) digitalizar y enviar registros a través de SIR sin desplegar infraestructura propia. |
| **DIR3** (*Directorio Común*) | Inventario unificado y codificado de **Unidades Orgánicas y Oficinas** de todas las AAPP (imprescindible para SIR, FACe y notificaciones). |
| **SIA** (*Sistema de Información Administrativa*) | Inventario de procedimientos administrativos y servicios prestados por las AAPP. |
| **DEHú** (*Dirección Electrónica Habilitada única*) | Punto centralizado donde ciudadanos y empresas pueden consultar y comparecer a sus **notificaciones y comunicaciones electrónicas** de las distintas AAPP. |
| **Notific@** | Servicio común que gestiona el envío masivo de notificaciones y comunicaciones hacia DEHú, Carpeta Ciudadana y correo postal. |
| **FACe** | Punto General de Entrada de **Facturas Electrónicas** de la Administración General del Estado (y entidades adheridas). |
| **Carpeta Ciudadana** | Punto de acceso personalizado para que el ciudadano consulte sus expedientes, citas, notificaciones, registros y datos en poder de las AAPP. |
| **GEISER** | Solución integral de registro electrónico de entrada/salida en la nube. |
| **INSIDE** | Sistema para la gestión de documentos y expedientes electrónicos en formato ENI. |
| **ARCHIVE** | Servicio de archivo electrónico definitivo a largo plazo. |

---

## 4. Plataformas de Interoperabilidad Existentes

El objetivo de las plataformas de interoperabilidad es hacer efectivo el derecho del ciudadano a **no aportar datos y documentos que ya obren en poder de las Administraciones Públicas** (Art. 28 de la Ley 39/2015).

### 4.1. Plataforma de Intermediación de Datos (PID) — Red Estatal

* Gestionada por la Administración General del Estado y desplegada sobre la **Red SARA**.
* Actúa como **nodo central de intermediación** entre:
  * **Organismos Cesionarios (requirentes):** AAPP que necesitan consultar un dato para tramitar un procedimiento.
  * **Organismos Cedentes (emisores):** Organismos titulares del dato (Dirección General de la Policía para DNI, INE para empadronamiento, AEAT para datos tributarios, TGSS para Seguridad Social, Ministerio de Educación para títulos, etc.).
* **Servicios destacados en la PID:**
  * **SVDI:** Servicio de Verificación de Datos de Identidad.
  * **SVDR:** Servicio de Verificación de Datos de Residencia.
* Utiliza el protocolo estándar **SCSP** (*Sustitución de Certificados en Soporte Papel*).

### 4.2. Nodos Autonómicos de Interoperabilidad

Las Comunidades Autónomas disponen de sus propios nodos conectados a la PID estatal a través de Red SARA para dar servicio a sus consejerías y entidades locales.

* En **Extremadura**, el sistema autonómico de interoperabilidad es la **Plataforma de Intermediación de Datos de la Junta de Extremadura (PIDEx / Nodo de Interoperabilidad de Extremadura)**, integrada con la PID estatal.

### 4.3. Interoperabilidad Europea

* **TESTA** (*Trans European Services for Telematics between Administrations*): Red privada transeuropea que interconecta las redes nacionales (como Red SARA en España) con las instituciones de la Unión Europea.
* **eIDAS** (Reglamento UE 910/2014 y su reforma eIDAS 2): Marco europeo para el reconocimiento transfronterizo de identidades electrónicas y servicios de confianza (firma, sello, sellado de tiempo).
* **Marco Europeo de Interoperabilidad (EIF):** Referente estratégico europeo en el que se inspira el ENI español.

---

## 5. La Red SARA (Sistemas de Aplicaciones y Redes para las Administraciones)

La **Red SARA** es el conjunto de infraestructuras de comunicaciones y servicios básicos que conecta las redes de las distintas **Administraciones Públicas españolas** (Administración General del Estado, Comunidades Autónomas y Entidades Locales) y las enlaza con la **red europea TESTA**.

### 5.1. Características principales

* **Red privada y segura:** Independiente de Internet pública, cifrada y con alta disponibilidad y calidad de servicio (QoS).
* **Interconexión jerárquica y controlada:** Las redes de cada Administración no se conectan directamente entre sí, sino a través de puntos de presencia seguros.
* **Áreas de Conexión (AC):** Son los puntos de entrada a la Red SARA donde se conectan los distintos organismos (ministerios, comunidades autónomas, diputaciones, ayuntamientos) mediante dispositivos de interconexión y seguridad gestionados (**PDI** — *Punto de Interconexión* / cortafuegos perimetrales).
* **Interconexión con la UE:** A través de la pasarela hacia la red **TESTA**.

### 5.2. Servicios que presta la Red SARA

1. **Conectividad y transporte de red:** Interconexión IP segura entre organismos, acceso a Internet corporativo y acceso a la red europea TESTA.
2. **Servicios horizontales básicos:** DNS interno de las AAPP, sincronización horaria segura (**NTP**), correo electrónico seguro entre administraciones y directorio.
3. **Alojamiento y acceso a servicios comunes:** Es la autopista sobre la que corren **SIR**, **PID**, **@firma**, **Cl@ve**, **DIR3**, **DEHú**, **FACe**, etc.

---

## 6. Puntos Trampa de Examen

* **Norma que aprueba el ENI:** **Real Decreto 4/2010**, de 8 de enero (no confundir con el ENS, que es el **Real Decreto 311/2022**).
* **Dimensiones del ENI:** Organizativa, semántica y técnica (y su perspectiva en el tiempo). *No confundir con las dimensiones de seguridad del ENS* (disponibilidad, autenticidad, integridad, confidencialidad y trazabilidad).
* **SIR vs. DIR3 vs. SIA:**
  * **SIR** intercambia asientos registrales (usa **SICRES 3.0**).
  * **DIR3** codifica **unidades orgánicas y oficinas**.
  * **SIA** cataloga **procedimientos administrativos**.
* **SVDI y SVDR:** Son servicios de la **PID** para verificar **Identidad** (DNI) y **Residencia** (empadronamiento), evitando pedir fotocopias al ciudadano.
* **Red SARA vs. Red TESTA:** **SARA** es la red estatal española que une AGE, CCAA y Entidades Locales; **TESTA** es la red europea a la que se conecta SARA.
* **Resolución mínima en la NTI de Digitalización:** **200 ppp** (píxeles por pulgada).
* **Licencia preferente para software de fuentes abiertas en el ENI:** **EUPL** (*European Union Public Licence*).
