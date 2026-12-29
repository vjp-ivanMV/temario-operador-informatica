# Tema 24. Esquema Nacional de Seguridad (RD 311/2022)

---

## 1. Capítulo I: Disposiciones Generales (Arts. 1 a 4)

El **Esquema Nacional de Seguridad (ENS)** está regulado por el **Real Decreto 311/2022, de 3 de mayo** (que derogó al anterior RD 3/2010), en desarrollo del artículo 156.2 de la Ley 40/2015 (LRJSP).

### 1.1. Objeto (Art. 1)

* Determinar la **política de seguridad** en la utilización de medios electrónicos en el ámbito de la Administración Pública.
* Constituir el marco común de **principios básicos y requisitos mínimos** para una protección adecuada de la información tratada y los servicios prestados, con el fin de asegurar el acceso, la confidencialidad, la integridad, la trazabilidad, la autenticidad, la disponibilidad y la conservación de los datos, informaciones y servicios.

### 1.2. Ámbito de aplicación (Art. 2)

* **Sector Público completo** (art. 2 de la Ley 40/2015):
  * Administración General del Estado (AGE).
  * Administraciones de las Comunidades Autónomas.
  * Entidades que integran la Administración Local.
  * Sector público institucional.
* **Sistemas de entidades del sector privado** cuando presten servicios o provean soluciones a las entidades públicas para el ejercicio de sus competencias y potestades administrativas (cadena de suministro / contratistas).
* **Exclusiones:** Sistemas que tratan **información clasificada** regulada por la Ley de Secretos Oficiales (se rigen por su normativa específica).

### 1.3. Definiciones y relación con Protección de Datos (Arts. 3 y 4)

* **Art. 3:** Remite al glosario de términos del **Anexo IV**.
* **Art. 4 (Protección de datos personales):** Cuando un sistema trate datos personales, además del ENS se aplicará el **RGPD** y la **LOPDGDD** (LO 3/2018), prevaleciendo las medidas derivadas del análisis de riesgos de protección de datos si resultan más exigentes.

---

## 2. Capítulo II: Principios Básicos (Arts. 5 a 11)

Son los **7 principios** que deben regir cualquier decisión en materia de seguridad de la información:

| Artículo | Principio Básico | Contenido esencial |
| :--- | :--- | :--- |
| **Art. 5** | **Seguridad como proceso integral** | La seguridad abarca elementos técnicos, humanos, materiales y organizativos, relacionados con el sistema. Se descartan actuaciones puntuales o coyunturales. |
| **Art. 6** | **Gestión de la seguridad basada en los riesgos** | El análisis y gestión de riesgos es parte esencial del proceso de seguridad. Permite mantener un entorno controlado minimizando los riesgos hasta niveles aceptables (nunca riesgo cero). |
| **Art. 7** | **Prevención, detección, respuesta y conservación** | La seguridad debe contemplar los cuatro ejes: prevenir incidentes, detectarlos a tiempo, responder eficazmente y conservar los datos y servicios en el tiempo. |
| **Art. 8** | **Existencia de líneas de defensa** | Estrategia de **defensa en profundidad**: múltiples capas de seguridad (organizativas, físicas y lógicas) para que, si una falla, las siguientes contengan el ataque y den tiempo a reaccionar. |
| **Art. 9** | **Vigilancia continua** | Monitorización permanente para detectar actividades o comportamientos anómalos y evaluar de forma continua el estado de la seguridad de los activos. |
| **Art. 10** | **Reevaluación periódica** | Las medidas de seguridad se reevaluarán y actualizarán periódicamente para adecuar su eficacia a la evolución de los riesgos y los sistemas. |
| **Art. 11** | **Función diferenciada** | Separación de responsabilidades en cuatro roles diferenciados: **Responsable de la Información**, **Responsable del Servicio**, **Responsable de la Seguridad** y **Responsable del Sistema**. *(En categoría BÁSICA o entidades pequeñas pueden acumularse, respetando siempre la segregación de funciones).* |

---

## 3. Anexo I: Categoría de los Sistemas

La categoría de un sistema determina el **nivel de exigencia de las medidas de seguridad** que debe aplicar.

### 3.1. Dimensiones de la seguridad (5 dimensiones)

Cada información tratada y cada servicio prestado se valora en función del impacto que tendría un incidente en cinco dimensiones:

* **Disponibilidad (D):** Propiedad de que los activos sean accesibles y utilizables por entidades autorizadas cuando lo requieran.
* **Autenticidad (A):** Garantía de que una entidad es quien dice ser o que garantiza la fuente de la que proceden los datos.
* **Integridad (I):** Garantía de la exactitud y completitud de la información y los métodos de procesamiento.
* **Confidencialidad (C):** Garantía de que la información no se pone a disposición ni se revela a individuos, entidades o procesos no autorizados.
* **Trazabilidad (T):** Garantía de que las actuaciones de una entidad pueden ser imputadas exclusivamente a dicha entidad (auditoría/registro).

### 3.2. Niveles de impacto por dimensión

Para cada dimensión se asigna un nivel (**BAJO**, **MEDIO** o **ALTO**) según el perjuicio que causaría un incidente:

* **Nivel BAJO:** Perjuicio **limitado** sobre funciones, activos o individuos.
* **Nivel MEDIO:** Perjuicio **grave** sobre funciones, activos o individuos.
* **Nivel ALTO:** Perjuicio **muy grave** sobre funciones, activos o individuos.

### 3.3. Determinación de la Categoría del Sistema

La categoría global del sistema viene determinada por el **nivel más alto** alcanzado en cualquiera de sus cinco dimensiones (**regla del máximo**):

| Categoría del Sistema | Regla de determinación |
| :--- | :--- |
| **CATEGORÍA BÁSICA** | Alguna dimensión alcanza el nivel **BAJO** y ninguna supera ese nivel. |
| **CATEGORÍA MEDIA** | Alguna dimensión alcanza el nivel **MEDIO** y ninguna alcanza el nivel ALTO. |
| **CATEGORÍA ALTA** | Al menos **una** dimensión alcanza el nivel **ALTO**. |

> **Responsables de la valoración:** El **Responsable de la Información** valora las dimensiones de la información; el **Responsable del Servicio** valora las de los servicios; y el **Responsable de la Seguridad** determina la categoría final del sistema.

---

## 4. Anexo II: Medidas de Seguridad

El Anexo II recoge el catálogo de **73 medidas de seguridad** (actualizadas en el RD 311/2022), divididas en **tres grupos**:

### 4.1. Marco Organizativo (`org`)

Conjunto de medidas relacionadas con la organización global de la seguridad:

* `org.1` Política de seguridad.
* `org.2` Normativa de seguridad.
* `org.3` Procedimientos de seguridad.
* `org.4` Proceso de autorización.

### 4.2. Marco Operacional (`op`)

Medidas destinadas a proteger la operación diaria del sistema como conjunto integral de componentes:

* `op.pl` Planificación (análisis de riesgos, arquitectura de seguridad, adquisición de nuevos componentes).
* `op.acc` Control de acceso (identificación, requisitos de acceso, segregación de funciones, mecanismos de autenticación).
* `op.exp` Explotación (inventario de activos, configuración de seguridad, gestión de cambios, protección frente a código dañino, gestión de incidentes, registro de la actividad).
* `op.ext` Recursos externos (contratación y acuerdos de nivel de servicio, relación con proveedores).
* `op.nub` Servicios en la nube (protección de servicios en la nube).
* `op.cont` Continuidad del servicio (análisis de impacto, plan de continuidad, pruebas periódicas).
* `op.mon` Monitorización del sistema (detección de intrusión, sistema de métricas, vigilancia).

### 4.3. Medidas de Protección (`mp`)

Se centran en proteger activos concretos según su naturaleza:

* `mp.if` Protección de las instalaciones e infraestructuras.
* `mp.per` Gestión del personal.
* `mp.eq` Protección de los equipos (puesto de trabajo despejado, bloqueo, dispositivos móviles).
* `mp.com` Protección de las comunicaciones (perímetro seguro, protección de confidencialidad e integridad, separación de flujos de información en la red).
* `mp.si` Protección de los soportes de información.
* `mp.sw` Protección de las aplicaciones informáticas (desarrollo seguro, aceptación y puesta en servicio).
* `mp.info` Protección de la información (datos personales, calificación de la información, **cifrado**, **firma electrónica**, **sellos de tiempo**, limpieza de documentos, **copias de seguridad**).
* `mp.s` Protección de los servicios (correo electrónico, servicios y aplicaciones web, protección frente a denegación de servicio DoS/DDoS).

### 4.4. Reglas de aplicación y Perfiles de Cumplimiento

* **Aplicación proporcional:** Las medidas se aplican según la categoría del sistema (Básica, Media o Alta) y el nivel de las dimensiones afectadas.
* **Refuerzos (`r`):** El RD 311/2022 introduce refuerzos opcionales/obligatorios para elevar la protección de una medida concreta.
* **Perfiles de Cumplimiento Específicos (PCE):** Conjunto de medidas adaptadas a un colectivo o tipo de entidad concreta (ej. pequeños ayuntamientos) aprobados por el **CCN** (*Centro Criptológico Nacional*).

---

## 5. Anexo III: Auditoría de la Seguridad

La auditoría verifica el grado de cumplimiento del ENS y el funcionamiento real de las medidas implantadas.

### 5.1. Periodicidad y tipos de auditoría

* **Auditoría ordinaria:** Al menos **cada 2 años**.
* **Auditoría extraordinaria:** Siempre que se realicen **modificaciones sustanciales** en el sistema de información que puedan repercutir en el cumplimiento de las medidas de seguridad.

### 5.2. Mecanismos de conformidad según la categoría del sistema

| Categoría del Sistema | Mecanismo de conformidad | Quién lo realiza |
| :--- | :--- | :--- |
| **CATEGORÍA BÁSICA** | **Autoevaluación** → **Declaración de Conformidad** | Personal propio de la entidad o terceros (no exige certificación externa obligatoria). |
| **CATEGORÍA MEDIA** | **Auditoría formal** → **Certificación de Conformidad** | Entidad de certificación acreditada por **ENAC** (o auditoría interna/externa equivalente según normativa CCN-STIC). |
| **CATEGORÍA ALTA** | **Auditoría formal** → **Certificación de Conformidad** | Entidad de certificación acreditada por **ENAC** (con mayores exigencias técnicas y evidencias). |

### 5.3. Informe de Auditoría

Debe dictaminar sobre el grado de cumplimiento del ENS, identificar hallazgos y **no conformidades**, y proponer medidas correctoras. El informe se presentará al **Responsable del Sistema** y al **Responsable de la Seguridad**, y será analizado por este último para elevar conclusiones al órgano responsable.

---

## 6. Anexo IV: Glosario (Términos Clave de Examen)

* **Activo:** Componente o funcionalidad de un sistema de información susceptible de ser atacado deliberada o accidentalmente con consecuencias para la organización (información, datos, servicios, aplicaciones, equipos, comunicaciones, personal).
* **Amenaza:** Evento que puede desencadenar un incidente en la organización, produciendo daños materiales o pérdidas inmateriales en sus activos.
* **Vulnerabilidad:** Debilidad de un activo o control que puede ser explotada por una o más amenazas.
* **Riesgo:** Estimación del grado de exposición a que una amenaza se materialice sobre uno o más activos causando daños o perjuicios a la organización.
* **Incidente de seguridad:** Suceso inesperado o no deseado con consecuencias en detrimento de la seguridad del sistema de información.
* **CCN-CERT:** Capacidad de Respuesta a Incidentes de Seguridad de la Información del Centro Criptológico Nacional (adscrito al CNI). Coordina la respuesta a incidentes en el sector público español.
* **Declaración de Aplicabilidad:** Documento que relaciona las medidas del Anexo II aplicables a un sistema concreto, justificando las exclusiones y los refuerzos.
* **Política de seguridad:** Conjunto de directrices plasmadas en documento escrito que rigen la forma en que una organización gestiona y protege la información y los servicios que considera críticos.
* **Sistema de Información:** Conjunto organizado de recursos para que la información se pueda recoger, almacenar, procesar o tratar, mantener, usar, compartir, distribuir, poner a disposición, presentar o transmitir.

---

## 7. Puntos Trampa de Examen

* **Norma vigente del ENS:** **Real Decreto 311/2022**, de 3 de mayo *(no confundir con el derogado RD 3/2010)*.
* **Categoría del sistema:** Basta con que **UNA sola dimensión** tenga nivel MEDIO o ALTO para que todo el sistema suba a esa categoría (regla del máximo, nunca se hace media aritmética).
* **Número de principios básicos (Capítulo II):** **7 principios** (Arts. 5 al 11).
* **Número de dimensiones de seguridad (Anexo I):** **5 dimensiones** (D, A, I, C, T).
* **Periodicidad de la auditoría ordinaria:** Cada **2 años** (y extraordinaria ante modificaciones sustanciales).
* **Categoría BÁSICA vs. MEDIA/ALTA:** La categoría **BÁSICA** solo requiere **autoevaluación** (Declaración de Conformidad); las categorías **MEDIA y ALTA** requieren **Certificación de Conformidad**.
* **Información clasificada:** Queda **excluida** del ámbito del ENS (se rige por la Ley de Secretos Oficiales).
