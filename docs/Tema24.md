# TEMA 24: ESQUEMA NACIONAL DE SEGURIDAD: CAPÍTULO I: DISPOSICIONES GENERALES. CAPÍTULO II: PRINCIPIOS BÁSICOS. ANEXO I. CATEGORÍA DE LOS SISTEMAS. ANEXO II: MEDIDAS DE SEGURIDAD. ANEXO III: AUDITORÍA DE LA SEGURIDAD. ANEXO IV: GLOSARIO

---

## 1. INTRODUCCIÓN Y CAPÍTULO I: DISPOSICIONES GENERALES

El **Esquema Nacional de Seguridad (ENS)** está regulado actualmente por el **Real Decreto 311/2022, de 3 de mayo** (que deroga al anterior RD 3/2010). Su objetivo es establecer la política de seguridad en la utilización de medios electrónicos en el ámbito de la Administración, para crear un clima de confianza que permita a los ciudadanos ejercer sus derechos telemáticamente.

### 1.1. Objeto y Ámbito de Aplicación

* **Objeto:** Establecer los principios básicos y requisitos mínimos para una protección adecuada de la información tratada y los servicios prestados.
* **Ámbito Subjetivo (A quién aplica):** 1. A todo el Sector Público (Administración General del Estado, Comunidades Autónomas, Entidades Locales, Universidades Públicas).
    2. *Novedad del RD 311/2022:* Aplica explícitamente a las **entidades del sector privado (proveedores)** que presten servicios o provean soluciones tecnológicas al sector público.

---

## 2. CAPÍTULO II: PRINCIPIOS BÁSICOS

La seguridad no se entiende como un producto que se compra, sino como un estado que se mantiene. El ENS establece **siete principios básicos** que rigen toda la política de seguridad:

1. **Seguridad como proceso integral:** La seguridad debe abarcar todos los elementos (humanos, técnicos, materiales y organizativos) y estar presente en todo el ciclo de vida del sistema (desde el diseño hasta la retirada).
2. **Gestión de la seguridad basada en los riesgos:** Es el motor del ENS. No se puede proteger todo de la misma forma. Se deben identificar los activos, las amenazas a las que están expuestos y calcular el riesgo para aplicar medidas proporcionales.
3. **Prevención, detección, respuesta y conservación:** * *Prevención:* Evitar que los incidentes ocurran (disuadir y proteger).
    * *Detección:* Monitorización continua para saber de forma inmediata si algo falla.
    * *Respuesta:* Reaccionar rápido (mitigar y recuperar).
    * *Conservación:* Mantener la información a lo largo del tiempo.
4. **Existencia de líneas de defensa:** Estrategia de defensa en profundidad. Varias capas de seguridad físicas, lógicas y organizativas (si falla el firewall perimetral, actúa el antivirus del endpoint; si falla el antivirus, actúan los permisos restrictivos de usuario).
5. **Vigilancia continua:** Monitorización ininterrumpida para detectar anomalías y posibles intrusiones.
6. **Reevaluación periódica:** Las medidas de seguridad deben revisarse y actualizarse constantemente porque la tecnología y las amenazas (malware, exploits) cambian cada día.
7. **Diferenciación de responsabilidades:** Principio organizativo crucial. Debe haber separación de funciones entre:
    * El *Responsable de la Información* y el *Responsable del Servicio* (determinan los requisitos funcionales).
    * El *Responsable de la Seguridad* (determina los requisitos de seguridad).
    * El *Responsable del Sistema* (el informático que implementa y explota el sistema).

---

## 3. ANEXO I: CATEGORÍA DE LOS SISTEMAS

Para saber qué medidas técnicas de seguridad hay que aplicar a un sistema informático de la Administración (un servidor, un portal web), primero hay que categorizarlo. La categoría depende del impacto que tendría un incidente de seguridad sobre él.

### 3.1. Dimensiones de Seguridad

El ENS evalúa el impacto en base a cinco dimensiones fundamentales de la información:

1. **Confidencialidad (C):** Que la información solo sea conocida por quienes tienen permiso.
2. **Integridad (I):** Que la información no sea alterada de forma no autorizada.
3. **Trazabilidad (T):** Garantizar que se puede rastrear quién hizo qué y cuándo.
4. **Autenticidad (A):** Garantizar la identidad del que origina la información.
5. **Disponibilidad (D):** Que la información y los servicios estén accesibles y utilizables cuando se necesiten.

### 3.2. Niveles de Impacto

Para cada dimensión, se evalúa si las consecuencias de un fallo serían:

* **BAJO:** Perjuicio limitado a las funciones de la organización o a los ciudadanos. (Ej. Se cae el portal de noticias corporativas).
* **MEDIO:** Perjuicio grave. (Ej. Pérdida de historiales de notas de alumnos).
* **ALTO:** Perjuicio muy grave o desastroso, que amenaza la supervivencia del servicio o causa daños irreparables a las personas. (Ej. Caída del sistema de control del 112 o robo de historias clínicas hospitalarias).

### 3.3. Determinación de la Categoría Final

La regla general y estricta del ENS para categorizar un sistema es: **La categoría del sistema vendrá determinada por el NIVEL DE IMPACTO MÁS ALTO de entre todas las dimensiones.**

* *Ejemplo de examen:* Si un sistema tiene un impacto Bajo en Confidencialidad, Bajo en Trazabilidad y **Medio** en Disponibilidad, el sistema global es de Categoría **MEDIA**.

---

## 4. ANEXO II: MEDIDAS DE SEGURIDAD

Una vez determinada la categoría del sistema (Básica, Media o Alta), el ENS especifica un catálogo de medidas de seguridad que se deben aplicar obligatoriamente. A mayor categoría, las medidas son más estrictas.

Las medidas se dividen en tres grandes marcos:

1. **Marco Organizativo:** Políticas de seguridad, normativas internas, procedimientos de gestión de riesgos, nombramiento de responsables y formación/concienciación del personal (ej. que los funcionarios no compartan contraseñas).
2. **Marco Operacional:** Procedimientos técnicos del día a día: gestión de incidentes, copias de seguridad (backups), gestión de cambios (parches), protección frente a malware y gestión de capacidades.
3. **Medidas de Protección:** Mecanismos técnicos de seguridad lógica y física.
    * *Protección de las instalaciones:* Control de accesos físicos al Centro de Proceso de Datos (CPD).
    * *Protección de los equipos (Endpoints).*
    * *Protección de las comunicaciones:* Cortafuegos, cifrado VPN.
    * *Protección de la información:* Cifrado de datos, control de acceso basado en roles, firma electrónica.

*Novedad RD 311/2022:* Se introducen los **Perfiles de Cumplimiento Específicos (PCE)**, que permiten adaptar estas medidas generales a realidades concretas, como los servicios en la nube (Cloud) o el tratamiento de datos personales.

---

## 5. ANEXO III: AUDITORÍA DE LA SEGURIDAD

Las medidas de seguridad no sirven de nada si no se comprueba periódicamente que siguen funcionando correctamente y cumpliendo la ley.

### 5.1. Periodicidad

Todos los sistemas de información a los que se aplica el ENS deben someterse a una revisión **por lo menos cada dos años (24 meses)** o cada vez que se realice una modificación sustancial en el sistema de información que pueda repercutir en su seguridad.

### 5.2. Tipos de Auditoría según la Categoría

* **Sistemas de Categoría BÁSICA:** Solo están obligados a realizar una **Autoevaluación** (puede ser realizada por el propio personal interno del organismo que mantiene el sistema).
* **Sistemas de Categoría MEDIA y ALTA:** Deben someterse obligatoriamente a una **Auditoría Formal** realizada por entidades independientes cualificadas y profesionales externos (no pueden ser los mismos informáticos que operan el sistema).

### 5.3. Resultado de la Auditoría

La auditoría emitirá un **Informe de Auditoría** que dictaminará el grado de cumplimiento. Si se detectan deficiencias (No Conformidades), la organización debe elaborar un **Plan de Adecuación o Plan de Acción** detallando qué medidas va a tomar para corregir los fallos y en qué plazos.

---

## 6. ANEXO IV: GLOSARIO

El ENS incluye un glosario oficial para que todos los organismos públicos hablen el mismo idioma técnico. Es fuente inagotable de preguntas directas de test. Conceptos clave:

* **Activo:** Cualquier recurso del sistema de información o relacionado con este que es necesario para que la organización funcione y alcance sus objetivos (un servidor, una base de datos, el personal, el local físico).
* **Amenaza:** Causa potencial de un incidente no deseado que puede provocar daños a un sistema o a la organización (ej. un incendio, un hacker, un virus, un corte de luz).
* **Vulnerabilidad:** Debilidad de un activo o de un control que puede ser explotada por una o más amenazas (ej. un fallo en el código de Windows, una cerradura rota en la puerta del CPD, la falta de formación de un empleado).
* **Impacto:** Consecuencia (daño) producida si una amenaza llega a materializarse aprovechando una vulnerabilidad.
* **Riesgo:** Estimación del grado de exposición a que una amenaza se materialice. Se calcula matemáticamente como la combinación de la **Probabilidad** de que ocurra la amenaza y el **Impacto** que tendría. (Riesgo = Probabilidad x Impacto).
* **Riesgo Residual:** El riesgo que subsiste y queda presente *después* de haber aplicado las medidas de seguridad. (La seguridad al 100% no existe, siempre hay que asumir un riesgo residual).
* **Incidente de Seguridad:** Suceso inesperado o no deseado que puede comprometer las operaciones de negocio y la seguridad de la información.
