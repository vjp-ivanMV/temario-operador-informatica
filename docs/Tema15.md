# TEMA 15: NUEVAS NORMATIVAS Y ESPECIFICACIONES DE DISPOSITIVOS INFORMÁTICOS: CHIP DE SEGURIDAD TPM. CERTIFICACIÓN DE ROBUSTEZ MIL-STD-810H. NORMATIVAS DE PROTECCIÓN Y EVALUACIÓN AMBIENTAL DE DISPOSITIVOS. CERTIFICACIÓN EPEAT Y CERTIFICADO ENERGY STAR

---

## 1. INTRODUCCIÓN A LAS NORMATIVAS DE HARDWARE

En el entorno de la Administración Pública, la adquisición de equipos microinformáticos (ordenadores de sobremesa, portátiles, monitores) no se rige únicamente por la potencia del procesador o la memoria RAM. Para garantizar la seguridad de la información, la durabilidad de la inversión y el respeto al medio ambiente, los equipos deben cumplir con una serie de normativas y certificaciones internacionales estandarizadas.

Conocer estas especificaciones es fundamental para un Operador C1, ya que forman parte del ciclo de vida del hardware, desde su validación al ser recepcionados hasta su reciclaje final.

---

## 2. CHIP DE SEGURIDAD TPM (TRUSTED PLATFORM MODULE)

El **TPM (Módulo de Plataforma Segura)** es un estándar internacional para un criptoprocesador seguro. Es un microchip dedicado (o implementado en el firmware del procesador) diseñado específicamente para asegurar el hardware mediante la integración de claves criptográficas.

La adopción de TPM se ha vuelto un requisito crítico e ineludible en los pliegos de compra desde la salida de **Windows 11**, que exige obligatoriamente la versión **TPM 2.0** para poder ser instalado.

### 2.1. Funciones Principales del TPM

* **Generación y almacenamiento de claves:** El TPM puede crear, almacenar y proteger claves criptográficas, certificados y contraseñas. Estas claves están "selladas" dentro del chip y nunca se exponen a la memoria RAM, lo que las hace invulnerables a ataques de malware o *phishing*.
* **Arranque Seguro (Secure Boot) y Medición de Integridad:** Durante el proceso de arranque (POST/UEFI), el TPM mide el estado del hardware, el firmware y el sector de arranque. Estos valores (hashes) se almacenan en unos registros llamados **PCR** (Platform Configuration Registers). Si un virus de tipo *rootkit* o *bootkit* altera el gestor de arranque, los hashes no coincidirán y el TPM bloqueará el inicio del sistema operativo para proteger los datos.
* **Integración con BitLocker:** Es su uso más común en la Administración. TPM guarda las claves maestras de descifrado del disco duro de forma transparente para el usuario. Si alguien roba un portátil y extrae el disco SSD para leerlo en otro equipo, el disco será completamente ilegible, ya que el chip TPM original (necesario para descifrarlo) se quedó en la placa base del portátil robado.

### 2.2. Tipos de implementación TPM

1. **TPM Discreto (dTPM):** Un chip físico e independiente soldado a la placa base. Es la opción más segura y la requerida en entornos militares o de altísima seguridad.
2. **TPM Integrado:** Integrado físicamente dentro de otro chip principal, pero con hardware lógico separado.
3. **TPM de Firmware (fTPM / PTT):** Es la solución más común en equipos de consumo y oficina actuales. La funcionalidad TPM se ejecuta por software dentro del entorno de ejecución de confianza (TEE) de la propia CPU principal (Ej. *Intel PTT* o *AMD fTPM*).

---

## 3. CERTIFICACIÓN DE ROBUSTEZ MIL-STD-810H

La certificación **MIL-STD-810** (Military Standard) es un estándar del Departamento de Defensa de los Estados Unidos que detalla pruebas rigurosas para evaluar la durabilidad y fiabilidad del equipamiento. La letra **"H"** indica la revisión más reciente (2019).

Aunque su origen es militar, los fabricantes comerciales (HP, Lenovo, Dell) someten sus gamas profesionales de portátiles (como la gama *ThinkPad* o *EliteBook*) a estas pruebas para certificar su altísima resistencia frente al uso diario "agresivo".

### 3.1. Importancia en la Administración

Es una exigencia común para equipos destinados a trabajos de campo (inspectores de Sanidad, Medio Ambiente, técnicos de Fomento) o servicios de emergencias (112, bomberos), donde los dispositivos estarán expuestos a condiciones adversas.

### 3.2. Pruebas de Laboratorio de la MIL-STD-810H

Para obtener el sello, el dispositivo no tiene que pasar "todas" las pruebas del manual, pero sí aquellas relevantes para su categorización como "Rugged" (Ruguerizado/Robusto):

* **Caídas y Choques (Shock):** Caídas desde diferentes alturas (generalmente 1,2 metros - la altura de un escritorio o de la mano) sobre superficies duras, impactando en diferentes ángulos y esquinas, y comprobando que el equipo sigue arrancando y la pantalla no se fractura.
* **Temperaturas Extremas:** Ciclos de funcionamiento continuo y almacenamiento en frío extremo (congelación) y calor extremo.
* **Vibración:** Pruebas que simulan el transporte continuo en vehículos todoterreno o helicópteros, asegurando que las soldaduras de la placa base o los conectores no se suelten.
* **Arena y Polvo:** Exposición a partículas abrasivas impulsadas por viento.
* **Humedad y Niebla Salina:** Pruebas de corrosión para equipos que operarán en entornos marítimos o muy húmedos.

*(Nota: En ocasiones, se complementa con la certificación civil **IP** (Ingress Protection), donde el primer dígito indica protección contra polvo y el segundo contra agua. Ej: IP68 = Totalmente estanco al polvo e inmersión prolongada).*

---

## 4. NORMATIVAS DE PROTECCIÓN Y EVALUACIÓN AMBIENTAL DE DISPOSITIVOS (COMPRA VERDE)

La Estrategia de Contratación Pública Ecológica obliga a las AAPP a integrar consideraciones ambientales en sus contratos, reduciendo el impacto ecológico de la tecnología (Green IT).

### 4.1. Certificación EPEAT (Electronic Product Environmental Assessment Tool)

EPEAT es un sistema de clasificación global, gestionado por el GEC (Global Electronics Council), que evalúa el impacto ambiental de los productos electrónicos basándose en el estándar técnico IEEE 1680.1. Es el estándar de oro en las licitaciones públicas.

**Criterios de Evaluación EPEAT:**
EPEAT evalúa el ciclo de vida completo del producto (de la cuna a la tumba) en base a numerosos criterios obligatorios y opcionales:

1. **Reducción de sustancias tóxicas:** Ausencia de plomo, mercurio, PVC y retardantes de llama bromados (BFR).
2. **Selección de materiales:** Porcentaje de plásticos reciclados postconsumo utilizados en la carcasa.
3. **Diseño para el fin de su vida útil:** Que el equipo sea fácilmente desmontable por un técnico con herramientas comunes para facilitar el reciclaje de sus piezas.
4. **Embalaje:** Uso de cartón reciclado y eliminación de plásticos de un solo uso en las cajas.
5. **Desempeño corporativo:** La empresa fabricante debe tener políticas ambientales demostrables.

**Niveles de Certificación:**

* **EPEAT Bronze:** Cumple el 100% de los criterios obligatorios.
* **EPEAT Silver:** Cumple todos los obligatorios + al menos el 50% de los criterios opcionales.
* **EPEAT Gold:** Cumple todos los obligatorios + al menos el 75% de los criterios opcionales. (Es el nivel que suelen exigir los pliegos de prescripciones técnicas para ordenadores en la Administración).

---

## 5. CERTIFICADO ENERGY STAR

Mientras que EPEAT evalúa el ciclo de vida completo y los materiales, **Energy Star** se centra única y exclusivamente en la **eficiencia energética**.

Fue creado en EE. UU. por la Agencia de Protección Ambiental (EPA), pero es un estándar reconocido mundialmente (adoptado en su momento por la UE, aunque ahora se integra en normativas de ecodiseño europeas). Es requisito previo (criterio obligatorio) para poder obtener el nivel Bronce de EPEAT.

### 5.1. Criterios de Energy Star en Equipos Informáticos

Los equipos con esta pegatina azul garantizan un menor consumo eléctrico (reduciendo los gastos corrientes/OPEX de la Administración) y generan menos calor, lo que alarga su vida útil.

* **Límites de Consumo Eléctrico Típico (TEC):** Fija el máximo de kilovatios-hora (kWh) que un ordenador puede consumir en un año bajo un patrón de uso normal.
* **Modos de Energía Exigidos:**
  * *Modo de Suspensión (Sleep Mode):* El equipo debe entrar automáticamente en este modo tras un periodo de inactividad, reduciendo su consumo a menos de 2 o 3 vatios. (Salva el estado en la RAM).
  * *Modo de Apagado (Standby):* Cuando el equipo está apagado pero enchufado a la corriente, el consumo debe ser casi nulo (habitualmente inferior a 0.5 o 1 vatio).
* **Eficiencia de la Fuente de Alimentación:** Las fuentes de los ordenadores de sobremesa y servidores deben tener una alta eficiencia de conversión (ej. convertir el 80% o más de la energía alterna del enchufe en energía continua para los componentes, desperdiciando el mínimo en forma de calor - Relacionado con la certificación **80 PLUS**).

---

## 6. OTRAS NORMATIVAS EUROPEAS RELACIONADAS

Para completar la visión sobre certificaciones que un técnico puede encontrar en las etiquetas de los dispositivos, destacan:

* **RoHS (Restriction of Hazardous Substances):** Directiva europea que prohíbe el uso de seis materiales peligrosos en la fabricación de equipos electrónicos (Plomo, Mercurio, Cadmio, Cromo hexavalente, PBB y PBDE). Sin RoHS, un equipo no se puede vender en la UE.
* **Marcado CE (Conformité Européenne):** Declaración obligatoria del fabricante de que el producto cumple con los requisitos mínimos de seguridad, salud y protección ambiental exigidos por las directivas de la Unión Europea. No es una certificación de calidad, sino un pasaporte legal para su venta en la UE.
