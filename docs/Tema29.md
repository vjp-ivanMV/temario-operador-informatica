# TEMA 29: PROTECCIÓN DE DATOS DE CARÁCTER PERSONAL. EL REGLAMENTO (UE) 2016/679 (RGPD) Y LA LEY ORGÁNICA 3/2018 (LOPDGDD). PRINCIPIOS. DERECHOS DE LAS PERSONAS. GARANTÍA DE LOS DERECHOS DIGITALES

---

## 1. INTRODUCCIÓN Y MARCO NORMATIVO

El derecho fundamental a la protección de datos personales en España emana del artículo 18.4 de la Constitución Española. En la actualidad, este derecho se rige por un marco normativo dual y complementario:

1. **Reglamento (UE) 2016/679 (RGPD):** Es la norma suprema a nivel europeo. Al ser un Reglamento (y no una Directiva), es de **aplicación directa** en todos los Estados miembros sin necesidad de transposición, unificando las reglas del juego en toda la Unión Europea.
2. **Ley Orgánica 3/2018, de 5 de diciembre, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD):** Adapta el ordenamiento jurídico español al RGPD europeo y desarrolla aspectos específicos (como la edad de consentimiento o los derechos digitales en el ámbito laboral).

---

## 2. CONCEPTOS BÁSICOS Y SUJETOS IMPLICADOS

Para dominar este tema y superar cualquier test, es imprescindible no confundir a los distintos actores y conceptos que define el RGPD:

* **Dato personal:** Toda información sobre una persona física identificada o identificable (el *interesado*). Puede ser el nombre, el DNI, una IP de conexión, la huella dactilar o una fotografía. (Atención: la ley NO protege a las personas jurídicas/empresas, solo a las físicas).
* **Tratamiento:** Cualquier operación o conjunto de operaciones realizadas sobre datos personales (recogida, registro, estructuración, conservación, modificación, consulta, difusión o destrucción). Da igual si se hace a mano en papel o mediante un servidor informático.
* **Interesado:** La persona física titular de los datos personales.
* **Responsable del Tratamiento:** La persona física o jurídica, autoridad pública o servicio que decide los *fines y los medios* del tratamiento. (Ej. La Consejería de Educación es la Responsable de los datos de los alumnos).
* **Encargado del Tratamiento:** La persona o entidad que trata datos personales *por cuenta del Responsable*. (Ej. Una empresa informática privada contratada por la Junta para alojar los servidores en la nube. La empresa trata los datos, pero no son suyos ni decide para qué se usan).

---

## 3. PRINCIPIOS DEL TRATAMIENTO DE DATOS (Art. 5 RGPD)

Todos los sistemas informáticos de la Administración deben diseñarse respetando escrupulosamente estos principios:

1. **Licitud, lealtad y transparencia:** Los datos deben tratarse de forma lícita, respetando la ley, y el ciudadano debe ser informado de forma clara y sencilla sobre qué se hace con sus datos.
2. **Limitación de la finalidad:** Los datos solo se pueden recoger con fines determinados, explícitos y legítimos. (No se pueden usar los datos de Sanidad para cruzar multas de Tráfico, salvo que una ley lo autorice expresamente).
3. **Minimización de datos:** Los datos recogidos deben ser los *adecuados, pertinentes y estrictamente limitados* a lo necesario para los fines del tratamiento. (Ej. Para darte de alta en una biblioteca, no necesitan saber tu grupo sanguíneo).
4. **Exactitud:** Los datos deben ser exactos y estar actualizados.
5. **Limitación del plazo de conservación:** Los datos se mantendrán de forma que se permita identificar a los interesados durante no más tiempo del necesario. Una vez cumplida su finalidad, deben bloquearse o destruirse.
6. **Integridad y confidencialidad:** Se deben aplicar medidas técnicas (encriptación, firewalls, ENS) para garantizar que los datos no se pierdan, no se destruyan y no sean accedidos por terceros sin autorización.
7. **Responsabilidad Proactiva (Accountability):** Es el cambio de paradigma más importante del RGPD. Ya no basta con "cumplir" la ley; el Responsable del Tratamiento debe **ser capaz de demostrar** en todo momento que la cumple (mediante registros, evaluaciones de impacto y medidas de seguridad previas).

### 3.1. Bases de Licitud (¿Cuándo es legal tratar datos?)

El consentimiento del interesado es la base más conocida, pero **NO es la única**. En la Administración Pública, el tratamiento suele ser lícito sin necesidad de pedir consentimiento porque se basa en:

* El cumplimiento de una **obligación legal** (ej. Hacienda pidiendo datos de ingresos).
* El cumplimiento de una misión realizada en **interés público** o en el ejercicio de poderes públicos.

---

## 4. DERECHOS DE LOS CIUDADANOS (DERECHOS ARSULIPO)

Los tradicionales derechos "ARCO" se han ampliado con el RGPD. Ahora los ciudadanos disfrutan de los siguientes derechos (que deben ser atendidos gratuitamente en el plazo de **1 mes**, prorrogable a 2 más si es complejo):

* **A**cceso: Derecho a saber si la Administración está tratando tus datos, qué datos tiene, para qué los usa y a quién se los cede.
* **R**ectificación: Derecho a corregir datos inexactos, erróneos o incompletos.
* **S**upresión (Derecho al Olvido): Derecho a que se borren tus datos si ya no son necesarios, si retiras el consentimiento o si se obtuvieron ilícitamente. *(Excepción: En la Administración, este derecho está muy limitado si los datos son necesarios para fines de archivo en interés público o cumplimiento legal).*
* **L**imitación del tratamiento: Permite al ciudadano "congelar" sus datos. La Administración los conserva, pero no los usa, mientras se resuelve una reclamación sobre su exactitud o licitud.
* **P**ortabilidad: Derecho a recibir tus datos en un formato estructurado, de uso común y lectura mecánica (ej. XML o CSV) y transmitirlos a otro Responsable. *(Excepción: No aplica cuando el tratamiento es necesario para el cumplimiento de una misión de interés público, por lo que su uso en la Administración es escaso).*
* **O**posición: Derecho a oponerte a que tus datos se traten para fines concretos (como el marketing directo o decisiones basadas en intereses legítimos).
* **Decisiones individuales automatizadas:** Derecho a no ser objeto de una decisión basada *únicamente* en el tratamiento automatizado de datos (incluida la elaboración de perfiles) que produzca efectos jurídicos sobre el ciudadano, exigiendo que una persona humana revise el expediente.

---

## 5. EL DELEGADO DE PROTECCIÓN DE DATOS (DPD / DPO)

Es una figura estelar introducida por el RGPD. Es el "guardián" de la privacidad dentro de la organización.

* **Obligatoriedad:** Es **obligatorio** nombrar a un DPD en todas las Administraciones y organismos públicos (con la única excepción de los tribunales en el ejercicio de su función judicial).
* **Funciones:**
  * Informar y asesorar a la Administración y a los empleados públicos sobre sus obligaciones legales.
  * Supervisar el cumplimiento de la normativa y de las políticas internas de privacidad.
  * Cooperar y actuar como punto de contacto con la Agencia Española de Protección de Datos (AEPD).
* **Posición:** El DPD debe ser independiente, no puede recibir instrucciones en lo que respecta al ejercicio de sus funciones, ni ser sancionado por desempeñarlas. Puede ser un empleado de la propia Administración o un profesional externo.

---

## 6. GARANTÍA DE LOS DERECHOS DIGITALES (TÍTULO X LOPDGDD)

La LOPDGDD española es pionera al incluir un título entero dedicado a los derechos de los ciudadanos (y especialmente de los empleados públicos) en el entorno digital. Destacan:

* **Derecho a la neutralidad de Internet:** Proveedores de servicios deben proporcionar acceso transparente sin discriminación por motivos comerciales.
* **Derecho a la seguridad digital:** Derecho a que las comunicaciones transmitidas y recibidas por internet sean seguras.
* **Derecho a la desconexión digital en el ámbito laboral:** Los empleados públicos tienen derecho a no responder a correos, mensajes o llamadas de trabajo fuera de su tiempo de jornada legal, para garantizar el respeto a su tiempo de descanso, permisos y vacaciones.
* **Derecho a la intimidad frente al uso de dispositivos de videovigilancia y geolocalización en el trabajo:** La Administración puede instalar cámaras o GPS en los vehículos oficiales para controlar el trabajo, pero debe informar expresamente a los empleados antes. (Están prohibidas las cámaras en aseos, vestuarios o comedores).
* **Derecho a la intimidad en el uso de dispositivos digitales corporativos:** El empleado público tiene derecho a la protección de su intimidad al usar el PC o el móvil que le facilita la Junta. La Administración debe establecer protocolos claros sobre qué usos privados están permitidos y cómo se realizarán los controles si hay sospechas de incumplimiento.
* **Testamento digital:** Derecho de los familiares a acceder, modificar o eliminar los perfiles en redes sociales y servicios digitales de personas fallecidas, salvo que el fallecido lo hubiera prohibido expresamente en vida.
