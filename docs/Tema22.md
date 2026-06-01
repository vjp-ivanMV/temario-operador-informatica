# TEMA 22: CRIPTOGRAFÍA: ALGORITMOS. CERTIFICADOS DIGITALES. AUTORIDADES DE CERTIFICACIÓN. SELLADO DE TIEMPO. FIRMA ELECTRÓNICA. INSTALACIÓN Y ADMINISTRACIÓN DE CERTIFICADOS ELECTRÓNICOS. EL SOFTWARE DE LA FNMT

---

## 1. CRIPTOGRAFÍA: ALGORITMOS

La criptografía es la ciencia que aplica métodos matemáticos para proteger la información (cifrado) y verificar su autenticidad. En la Administración Pública, es la base técnica que permite garantizar la Confidencialidad, Integridad, Autenticidad y el No Repudio de los datos.

Existen tres familias principales de algoritmos criptográficos:

### 1.1. Criptografía Simétrica (De clave secreta)

Utiliza **una única clave** tanto para cifrar (ocultar) como para descifrar el mensaje. El emisor y el receptor deben conocer y compartir esta clave secreta previamente.

* **Ventajas:** Es un proceso matemático muy rápido y consume pocos recursos computacionales. Ideal para cifrar grandes volúmenes de datos (ej. un disco duro entero con BitLocker).
* **Inconvenientes:** El "problema de la distribución de claves". Si interceptan la clave mientras se envía al destinatario, el sistema se compromete totalmente.
* **Algoritmos principales:**
  * *DES / 3DES:* Obsoletos y vulnerables.
  * *AES (Advanced Encryption Standard):* El estándar actual. Es extremadamente robusto. Utiliza bloques de 128 bits y tamaños de clave de 128, 192 o 256 bits.

### 1.2. Criptografía Asimétrica (De clave pública)

Utiliza un par de claves matemáticamente vinculadas para cada usuario: una **Clave Pública** (que se comparte con todo el mundo) y una **Clave Privada** (que el usuario guarda celosamente y no comparte nunca).

**Regla de oro matemática:** Lo que se cifra con una de las claves, *solo* se puede descifrar con la otra.

* **Uso 1 (Confidencialidad):** Si quiero enviar un mensaje secreto a Ana, lo cifro con la *Clave Pública de Ana*. Así, me aseguro de que solo Ana podrá descifrarlo usando su *Clave Privada*.
* **Uso 2 (Autenticidad/Firma):** Si quiero demostrar que un mensaje lo he escrito yo, lo cifro con *Mi Clave Privada*. Cualquiera podrá descifrarlo usando *Mi Clave Pública* y sabrá, sin lugar a dudas, que solo yo pude haberlo cifrado.
* **Ventajas:** Soluciona el problema de la distribución de claves. Permite la firma electrónica.
* **Inconvenientes:** Es matemáticamente muy compleja y lenta, miles de veces más lenta que la simétrica.
* **Algoritmos principales:** *RSA* (el más histórico y usado, basado en la factorización de números primos grandes) y *ECC* (Criptografía de Curva Elíptica, más moderno y eficiente con claves más cortas).

### 1.3. Funciones Resumen (Algoritmos Hash)

No cifran la información (ya que el proceso es irreversible), sino que aplican un algoritmo matemático a un archivo de cualquier tamaño para generar una cadena de caracteres de **longitud fija** llamada *Hash* (o huella digital).

* **Propiedades:** Es unidireccional (no se puede obtener el archivo original a partir del hash) y está libre de colisiones (es estadísticamente imposible que dos archivos diferentes generen el mismo hash). Si se cambia una sola coma del documento original, el hash resultante será completamente distinto. Garantiza la **Integridad**.
* **Algoritmos:** *MD5* y *SHA-1* (Obsoletos y vulnerables a colisiones). *SHA-256*, *SHA-384*, *SHA-512* (Estándares actuales robustos).

---

## 2. CERTIFICADOS DIGITALES Y AUTORIDADES DE CERTIFICACIÓN

El problema de la criptografía asimétrica es el "ataque de intermediario". ¿Cómo sé que la clave pública que me descargo pertenece realmente a la "Junta de Extremadura" y no a un ciberdelincuente que dice serlo? Se soluciona con la Infraestructura de Clave Pública (PKI).

### 2.1. El Certificado Digital (Estándar X.509 v3)

Es un documento electrónico (un archivo) que **vincula de forma criptográfica y legal una identidad (persona o empresa) con una Clave Pública**. Contiene los datos del titular, su clave pública, la fecha de caducidad y, lo más importante, está **firmado digitalmente por una Autoridad de Certificación**.

### 2.2. Componentes de la PKI (Public Key Infrastructure)

* **CA (Autoridad de Certificación):** Es una entidad de confianza (Tercero de Confianza) reconocida por el Estado y los navegadores web. Su función es dar fe de que la clave pública pertenece a quien dice ser. Emite y revoca certificados. Ejemplo: FNMT (Fábrica Nacional de Moneda y Timbre).
* **RA (Autoridad de Registro):** Es la entidad encargada de la identificación presencial del usuario. Cuando un ciudadano va al ayuntamiento a pedir su certificado, el funcionario actúa como RA comprobando su DNI y enviando la orden a la CA para que genere el certificado.
* **VA (Autoridad de Validación):** Sistema que permite comprobar en tiempo real si un certificado es válido o ha sido revocado (anulado por robo o cese). Utiliza dos mecanismos:
  * *CRL (Certificate Revocation List):* Una lista negra de certificados revocados que se descarga.
  * *OCSP (Online Certificate Status Protocol):* Un protocolo de consulta online en tiempo real (más rápido y eficiente).

---

## 3. SELLADO DE TIEMPO (TIME STAMPING)

En la Administración Electrónica, a menudo es vital demostrar que un documento existía en un momento temporal concreto (ej. entrega de una oferta en una licitación pública antes del plazo de cierre). La fecha del reloj del ordenador del usuario no tiene validez legal porque es fácilmente manipulable.

* **TSA (Time Stamping Authority):** Es una Autoridad de Sellado de Tiempo (un tercero de confianza).
* **Funcionamiento:** 1. El usuario aplica una función Hash a su documento y envía ese Hash a la TSA.
    2. La TSA (cuyo reloj está sincronizado con un patrón oficial, como el del Real Instituto y Observatorio de la Armada) une el Hash del usuario con la fecha y hora exactas.
    3. La TSA firma digitalmente ese paquete (Hash + Hora) con su propia clave privada y se lo devuelve al usuario. Este paquete es el **Sello de Tiempo**.
* Garantiza la **Integridad Temporal** y el **No Repudio**.

---

## 4. FIRMA ELECTRÓNICA

La firma electrónica es el equivalente digital de la firma manuscrita, pero con mayores garantías de seguridad técnica.

### 4.1. Proceso Técnico de la Firma

Nunca se cifra el documento entero (sería ineficiente). El proceso es el siguiente:

1. El software de firma (ej. AutoFirma) aplica un algoritmo Hash (ej. SHA-256) al documento original (PDF), obteniendo su huella digital.
2. El software **cifra ese Hash usando la Clave Privada del usuario**. Ese hash cifrado es, técnicamente, la firma digital.
3. Se adjunta la firma y el certificado (con la clave pública) al documento.

* *Verificación:* El receptor usa la clave pública del remitente para descifrar el hash. Luego, calcula su propio hash del documento. Si ambos hashes coinciden, el documento es auténtico (lo firmó esa persona) e íntegro (no se modificó después de firmarse).

### 4.2. Tipos de Firma (Reglamento europeo eIDAS 910/2014)

Para el examen, es crucial dominar esta categorización legal:

1. **Firma Electrónica Simple:** Datos en formato electrónico anejos a otros datos. (Ej. poner el nombre al final de un correo electrónico o firmar con un dedo en la pantalla del repartidor). Bajo nivel de seguridad legal.
2. **Firma Electrónica Avanzada:** Está vinculada al firmante de manera única, permite su identificación, ha sido creada utilizando datos de creación que el firmante puede utilizar bajo su control exclusivo, y está vinculada a los datos de modo que cualquier modificación posterior sea detectable. (Ej. Firmar un PDF con un certificado software instalado en tu PC).
3. **Firma Electrónica Cualificada (Reconocida en la antigua ley):** Es una firma avanzada que se crea mediante un **dispositivo cualificado de creación de firmas** (QSCD, como el chip de un DNI electrónico o una tarjeta criptográfica física) y se basa en un **certificado cualificado**. Tiene un valor jurídico **idéntico al de la firma manuscrita** sin necesidad de prueba adicional.

---

## 5. INSTALACIÓN Y ADMINISTRACIÓN DE CERTIFICADOS ELECTRÓNICOS

El Operador C1 a menudo debe dar soporte en la instalación de certificados en los equipos de los usuarios.

### 5.1. Formatos de Archivos de Certificados

* **`.p12` o `.pfx` (PKCS#12):** Es el formato que contiene la "joya de la corona". Incluye tanto el certificado (clave pública) como la **Clave Privada**. Para poder importarlo, el sistema siempre exigirá la contraseña con la que se protegió al exportarlo.
* **`.cer` o `.crt` (DER/PEM):** Contiene únicamente la Clave Pública y los datos de identidad. Se usa para compartirlo con otras personas para que puedan enviarnos correos cifrados, o para instalar certificados de Autoridades Raíz.

### 5.2. Almacenes de Certificados

* **Windows (Certmgr.msc):** Es el almacén de certificados gestionado por el sistema operativo. Navegadores como Google Chrome y Microsoft Edge utilizan directamente este almacén. Se divide en categorías: "Personal" (los certificados del propio usuario) y "Entidades de certificación raíz de confianza".
* **Mozilla Firefox:** Utiliza su propio almacén de certificados independiente del sistema operativo. Si se instala un `.p12` en Windows, no aparecerá en Firefox automáticamente, hay que importarlo también desde las opciones de seguridad del propio navegador (aunque en las últimas versiones se puede configurar mediante directivas para que lea el almacén de Windows).

---

## 6. EL SOFTWARE DE LA FNMT (FÁBRICA NACIONAL DE MONEDA Y TIMBRE)

La FNMT - Real Casa de la Moneda, a través de su departamento CERES (Certificación Española), es la principal Autoridad de Certificación en España.

### 6.1. Proceso de obtención (Certificado Software)

1. **Configuración previa:** Instalación del software generador de claves proporcionado por la FNMT.
2. **Solicitud vía internet:** El navegador (o el software instalable de la FNMT) genera el par de claves (Pública/Privada) **en el equipo del usuario**. La Clave Privada nunca viaja a la FNMT, se queda en el PC local oculta. Se envía la Clave Pública.
3. **Acreditación presencial:** El usuario acude con su código de solicitud y DNI a una Oficina de Registro (RA) para identificarse físicamente. (Excepción: se puede acreditar online si ya se dispone de un DNIe o Cl@ve).
4. **Descarga:** El usuario descarga el certificado y este se une a la Clave Privada que esperaba en su ordenador.

### 6.2. AutoFirma

Es una aplicación de escritorio multiplataforma promovida por el Ministerio de Asuntos Económicos y Transformación Digital.

* **Problema que soluciona:** Antiguamente, la firma electrónica en portales web de la Administración se realizaba mediante "Applets de Java". Cuando los navegadores modernos bloquearon Java por razones de seguridad, la firma en la web dejó de funcionar.
* **Funcionamiento:** Las Sedes Electrónicas ejecutan un script JavaScript que "llama" a la aplicación AutoFirma instalada en el ordenador local del ciudadano. AutoFirma accede al almacén de certificados local (sin que el navegador tenga que procesar la clave privada), realiza el cifrado criptográfico localmente y devuelve la firma generada a la página web.
