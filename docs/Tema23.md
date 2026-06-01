# TEMA 23: INTEROPERABILIDAD ENTRE ADMINISTRACIONES PÚBLICAS EN MATERIA DE ADMINISTRACIÓN ELECTRÓNICA: INFRAESTRUCTURA Y SERVICIOS COMUNES. RED SARA (SISTEMAS DE APLICACIONES Y REDES PARA LAS ADMINISTRACIONES). ESQUEMA NACIONAL DE INTEROPERABILIDAD. PLATAFORMAS DE INTEROPERABILIDAD EXISTENTES. LA RED SARA

---

## 1. INTRODUCCIÓN A LA INTEROPERABILIDAD EN LA ADMINISTRACIÓN ELECTRÓNICA

La interoperabilidad es la capacidad de los sistemas de información, y por ende de los procedimientos a los que estos dan soporte, de compartir datos y posibilitar el intercambio de información y conocimiento entre ellos. En el marco del sector público español, este principio es una obligación legal sustentada en la **Ley 39/2015** (Procedimiento Administrativo Común) y la **Ley 40/2015** (Régimen Jurídico del Sector Público).

Técnicamente, la interoperabilidad evita la existencia de "silos de información" (bases de datos estancas e incomunicadas) y garantiza el derecho fundamental del ciudadano recogido en el artículo 28 de la Ley 39/2015: **el derecho a no aportar documentos que ya se encuentren en poder de la Administración actuante o hayan sido elaborados por cualquier otra Administración.**

### 1.1. Dimensiones de la Interoperabilidad

Para que el intercambio de datos sea efectivo, la interoperabilidad debe abordarse desde cuatro dimensiones:

1. **Legal:** Asegurar que las leyes y normativas no supongan una barrera para el intercambio (ej. cumplimiento estricto del RGPD).
2. **Organizativa:** Coordinar los procesos de negocio, responsabilidades y expectativas de las diferentes administraciones implicadas.
3. **Semántica:** Garantizar que el significado de la información intercambiada se entienda exactamente de la misma manera por todas las partes (ej. estandarizar si "Fecha_Alta" tiene formato DD/MM/AAAA o AAAA-MM-DD, o si usa codificación UTF-8).
4. **Técnica:** Relacionada con las especificaciones de la infraestructura, protocolos de red (TCP/IP, HTTPS), formatos de archivo (XML, JSON, PDF/A) e interfaces (APIs, Servicios Web SOAP/REST).

---

## 2. EL ESQUEMA NACIONAL DE INTEROPERABILIDAD (ENI)

El **Esquema Nacional de Interoperabilidad (ENI)**, regulado por el **Real Decreto 4/2010**, comprende el conjunto de criterios y recomendaciones en materia de seguridad, conservación y normalización de la información, de los formatos y de las aplicaciones que deberán ser tenidos en cuenta por las Administraciones Públicas para asegurar un nivel adecuado de interoperabilidad.

### 2.1. Normas Técnicas de Interoperabilidad (NTI)

El ENI no desciende al detalle técnico absoluto en su articulado general, sino que se desarrolla a través de una serie de **Normas Técnicas de Interoperabilidad (NTI)**, que son de obligado cumplimiento y establecen los estándares precisos. Las más relevantes para el operador son:

* **Catálogo de estándares:** Define qué formatos de archivo son aceptables (ej. para documentos de texto: ODF, OOXML, PDF; para imágenes: JPEG, PNG, TIFF).
* **Documento Electrónico:** Establece la estructura mínima: Contenido + Firma Electrónica + Metadatos mínimos obligatorios (Órgano, Fecha captura, Estado, etc.).
* **Expediente Electrónico:** Define cómo agrupar documentos electrónicos, incluyendo un índice electrónico firmado que garantiza la integridad del expediente completo.
* **Digitalización de Documentos:** Establece los requisitos (resolución, formato) para que una copia digitalizada de un documento en papel tenga la misma validez legal que el original (Copia Auténtica).
* **Política de Firma Electrónica y de Certificados de la AGE:** Establece los formatos de firma admitidos (XAdES, CAdES, PAdES) y algoritmos criptográficos recomendados.

---

## 3. LA RED SARA (SISTEMAS DE APLICACIONES Y REDES PARA LAS ADMINISTRACIONES)

La **Red SARA** es el núcleo de las comunicaciones de la Administración Electrónica española. Es una red de telecomunicaciones privada, gestionada por el Ministerio para la Transformación Digital y de la Función Pública, que interconecta a todas las Administraciones Públicas Españolas y a las instituciones europeas.

### 3.1. Arquitectura y Características Técnicas

* **Topología:** SARA no es una red que parta de cero, sino una "Intranet de Intranets". Conecta la red de la Administración General del Estado (AGE) con las redes corporativas de las Comunidades Autónomas (como la RCJ en Extremadura) y con las Diputaciones/Entidades Locales (EELL).
* **Conexión Europea:** SARA es el nodo nacional español que enlaza con la red **TESTA** (Trans European Services for Telematics between Administrations), la red privada de la Unión Europea.
* **Tecnología Subyacente:** SARA se basa en tecnología IP/MPLS (Multiprotocol Label Switching), que garantiza alta velocidad, baja latencia y, sobre todo, Calidad de Servicio (QoS) priorizando tráfico crítico.
* **Direccionamiento:** Utiliza un plan de direccionamiento privado y está plenamente adaptada al protocolo IPv6, trabajando bajo un esquema de conectividad de Doble Pila (Dual Stack).
* **Seguridad Perimetral y VPN:** Al ser una red cerrada, el tráfico de los ciudadanos no circula por SARA, solo el tráfico entre servidores de la administración (B2B). Las comunicaciones que deben transitar por tramos menos seguros se cifran mediante túneles IPsec.

### 3.2. Ventajas de la Red SARA

* **Seguridad:** Aislamiento total de Internet. Menor exposición a ataques DDoS o filtraciones.
* **Fiabilidad y Disponibilidad:** Topología en malla redundante. Si cae un nodo troncal de SARA, el protocolo de enrutamiento (BGP) redirige automáticamente el tráfico por una ruta alternativa sin interrupción de servicio.
* **Ancho de Banda Garantizado:** Soporta el inmenso volumen de intercambio de datos (millones de transacciones diarias).

---

## 4. INFRAESTRUCTURA Y SERVICIOS COMUNES

Para evitar que cada organismo público (ministerio, consejería, ayuntamiento) tenga que desarrollar desde cero las mismas funcionalidades tecnológicas (la rueda), el Estado, apoyándose en la Red SARA, provee una serie de "Servicios Comunes" bajo el modelo de servicios en la nube (SaaS/PaaS).

### 4.1. Servicios de Identidad y Firma

* **Cl@ve:** Plataforma común de identificación, autenticación y firma electrónica. Integra DNIe, Certificados Digitales, Cl@ve PIN (un solo uso) y Cl@ve Permanente (contraseña + SMS/App).
* **@firma (Plataforma de Validación):** Servicio que permite a las aplicaciones de las AAPP comprobar si una firma electrónica recibida es válida, y si el certificado utilizado no está revocado.
* **VALIDe:** Aplicación web pública (y servicio web) para que ciudadanos y AAPP validen firmas y certificados directamente.
* **AutoFirma:** (Mencionado en el tema 22), es la aplicación de cliente de escritorio para realizar firmas locales.

### 4.2. Servicios de Notificación

* **Notific@:** Gestor centralizado de notificaciones. La Administración emisora deposita la notificación, y Notific@ se encarga de enviarla por la vía que elija el ciudadano (correo postal certificado mediante el CIE de Correos, o vía telemática).
* **DEHú (Dirección Electrónica Habilitada única):** Portal único donde los ciudadanos y empresas pueden consultar todas las notificaciones y comunicaciones electrónicas que les envían las distintas Administraciones.

### 4.3. Servicios de Registro e Intercambio de Expedientes

* **SIR (Sistema de Interconexión de Registros):** Infraestructura básica que permite el intercambio de asientos registrales en formato electrónico (estándar SICRES) entre las oficinas de registro físicas y telemáticas de cualquier Administración. Si un ciudadano extremeño registra un papel en Mérida dirigido al Ministerio de Cultura en Madrid, SIR digitaliza, sella y envía el asiento electrónicamente en segundos, y el papel se devuelve al ciudadano.
* **ORVE (Oficina de Registro Virtual):** Aplicación en la nube para oficinas de asistencia en materia de registros que no disponen de sistema propio, conectada directamente a SIR.
* **GEISER:** Solución integral de gestión de registro, destinada a ser el registro principal para todas las entidades de la AGE y organismos vinculados.
* **INSIDE:** Sistema para la gestión y archivo de expedientes electrónicos y su remisión entre organismos, cumpliendo con la NTI.
* **Archive:** Solución de archivo definitivo para la conservación a largo plazo de expedientes electrónicos cerrados.

---

## 5. PLATAFORMAS DE INTEROPERABILIDAD EXISTENTES (PID)

El pilar técnico fundamental que materializa el derecho del ciudadano a no aportar documentos es la **Plataforma de Intermediación de Datos (PID)**, accesible a través de la red SARA.

### 5.1. ¿Qué es la PID?

Es una arquitectura orientada a servicios (SOA). La PID actúa como un nodo de conmutación central de Servicios Web. En lugar de que la Junta de Extremadura tenga que establecer conexiones dedicadas punto a punto con la Policía Nacional (para comprobar el DNI), con el SEPE (para comprobar el desempleo) y con la AEAT (para comprobar estar al corriente de pago), la Junta realiza una única petición estandarizada a la PID, y la PID se encarga de rutear la consulta al emisor original de los datos, devolviendo el resultado de forma segura y auditada.

### 5.2. Sustitución de Certificados en Soporte Papel (SCSP)

Es el estándar técnico (basado en XML/SOAP) utilizado dentro de la PID.

* **Sincronicidad:** Las consultas SCSP son síncronas. El sistema informático de la administración (ej. la aplicación de becas de la Junta) hace una petición web ("¿Está empadronado el usuario 12345678Z en Mérida?") y la PID responde en tiempo real (milisegundos) "Sí" o "No", sin que un funcionario humano intervenga.
* **Seguridad y Auditoría:** Toda transacción SCSP debe ir firmada electrónicamente por el sistema que la pide (con un certificado de sello de órgano). Además, requiere especificar un "Código de Procedimiento" exacto y una justificación legal. La PID audita absolutamente todas las consultas para evitar accesos indebidos de funcionarios (control estricto de la LOPDGDD).

### 5.3. Servicios más demandados a través de la PID

* Verificación de Identidad (DNI/NIE) - Dirección General de la Policía.
* Verificación de Datos de Residencia (Empadronamiento) - INE.
* Estar al corriente de obligaciones tributarias - AEAT.
* Estar al corriente de pagos con la Seguridad Social - TGSS.
* Titulación Universitaria o No Universitaria - Ministerio de Educación.
* Consulta de Antecedentes Penales - Ministerio de Justicia.
