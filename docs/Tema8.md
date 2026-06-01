# TEMA 8: INTRODUCCIÓN A POWERSHELL: ENTORNO POWERSHELL. AYUDA CON POWERSHELL. VARIABLES Y OPERADORES. ARRAYS. STRINGS. METACARACTERES. TUBERÍAS Y DIRECCIONAMIENTO. ESTRUCTURAS DE CONTROL. FICHEROS

---

## 1. EL ENTORNO POWERSHELL

Windows PowerShell es un framework de automatización de tareas y gestión de configuración multiplataforma, desarrollado por Microsoft. Está compuesto por un **intérprete de línea de comandos (CLI)** y un lenguaje de *scripting* robusto basado en el entorno **.NET**.

A diferencia de la mayoría de los shells tradicionales (como Bash en Linux o el clásico CMD en Windows) que aceptan y devuelven texto plano (cadenas de caracteres simples), **PowerShell se basa completamente en objetos**. Todo en PowerShell (procesos, servicios, archivos, registros) es un objeto .NET con **Propiedades** (datos/atributos que describen el objeto) y **Métodos** (acciones o verbos que el objeto puede realizar).

### 1.1. Los Cmdlets (Command-lets)

Los comandos nativos integrados en PowerShell se denominan **Cmdlets**. Siguen una convención de nomenclatura estricta, predecible y estandarizada de **Verbo-Sustantivo** (en inglés), lo que facilita enormemente su aprendizaje y uso intuitivo.

* **Ejemplos:** `Get-Process` (Obtener procesos), `Stop-Service` (Detener un servicio), `New-Item` (Crear un nuevo elemento/archivo), `Set-ExecutionPolicy` (Establecer política de ejecución).

### 1.2. Políticas de Ejecución (Execution Policies)

Por motivos de seguridad, PowerShell restringe por defecto la ejecución de scripts (`.ps1`) para evitar que software malicioso o scripts no intencionados se ejecuten automáticamente en el sistema. Como administrador, es una tarea habitual tener que modificar esta política mediante el cmdlet `Set-ExecutionPolicy`.

* **Restricted:** Bloquea la ejecución de todos los scripts. Es el estado por defecto en los sistemas Windows cliente. Solo permite la ejecución de comandos interactivos individuales.
* **RemoteSigned:** Permite ejecutar scripts locales (creados en la propia máquina) aunque no estén firmados, pero exige obligatoriamente que los scripts descargados de Internet tengan una firma digital válida de un editor de confianza. (Es la configuración más recomendada y habitual en la Administración Pública).
* **Unrestricted:** Permite ejecutar cualquier script, independientemente de su origen o firma. Es la configuración menos segura.
* **AllSigned:** Requiere que todos los scripts (tanto locales como descargados) estén firmados digitalmente.

---

## 2. AYUDA CON POWERSHELL

El sistema de ayuda integrado es una de las herramientas más potentes y necesarias para el administrador de sistemas. Al carecer de interfaz gráfica para las tareas administrativas, la consola debe ser autodescriptiva.

* **`Get-Help`:** Es el equivalente al comando `man` de los sistemas Unix/Linux. Proporciona la sintaxis, descripción detallada, parámetros y ejemplos de uso de cualquier cmdlet.
  * *Ejemplo 1:* `Get-Help Get-Process -Examples` (Muestra únicamente ejemplos prácticos de uso del comando).
  * *Ejemplo 2:* `Get-Help Get-Process -Detailed` (Muestra información exhaustiva de todos los parámetros disponibles).
* **`Update-Help`:** Descarga e instala los archivos de ayuda más recientes directamente desde los servidores de Microsoft (requiere conexión a Internet y abrir la consola con privilegios de administrador).
* **`Get-Command`:** Permite buscar cmdlets, funciones, flujos de trabajo o alias disponibles instalados en el sistema. Muy útil cuando no se recuerda el nombre exacto de una herramienta.
  * *Ejemplo:* `Get-Command *Network*` (Busca y lista cualquier comando cuyo nombre contenga la palabra "Network").
* **`Get-Member`:** Es un cmdlet crucial para entender y trabajar con la filosofía orientada a objetos de PowerShell. Se utiliza generalmente a través de una tubería para "inspeccionar" un objeto y descubrir exactamente qué Propiedades y Métodos tiene disponibles.
  * *Ejemplo:* `Get-Process | Get-Member`

---

## 3. VARIABLES Y OPERADORES

### 3.1. Variables

Las variables en PowerShell se utilizan para almacenar datos temporalmente en la memoria durante la ejecución de una sesión o de un script.

* **Sintaxis:** El nombre de todas las variables debe comenzar obligatoriamente con el símbolo del dólar **`$`**.
* **Tipado dinámico:** PowerShell infiere automáticamente el tipo de dato (entero, texto, booleano, objeto complejo) basándose en el valor asignado. No es estrictamente necesario declarar el tipo previamente, aunque se puede forzar o "castear" por seguridad (ej. `[int]$Numero = 5` o `[string]$Texto = "Hola"`).
* *Ejemplo de asignación básica:* `$NombreUsuario = "Juan Perez"`

### 3.2. Operadores

PowerShell utiliza una sintaxis de operadores basada en letras (similar a la de lenguajes como Bash) en lugar de los tradicionales símbolos matemáticos (`>`, `<`) para las comparaciones lógicas. Esto se debe a que los símbolos matemáticos tradicionales están reservados para funciones de redireccionamiento de archivos.

* **Operadores de Comparación:**
  * `-eq` (Equal): Igual a.
  * `-ne` (Not Equal): Distinto de.
  * `-gt` (Greater Than): Mayor que.
  * `-lt` (Less Than): Menor que.
  * `-ge` (Greater or Equal): Mayor o igual que.
  * `-le` (Less or Equal): Menor o igual que.
  * `-like`: Coincidencia de patrones utilizando caracteres comodín (ej. `if ($Nombre -like "A*")`).
  * `-match`: Coincidencia avanzada utilizando expresiones regulares (RegEx).
* **Operadores Lógicos:** `-and` (Y lógico), `-or` (O lógico), `-not` o `!` (Negación lógica).
* **Operadores Aritméticos:** `+` (suma), `-` (resta), `*` (multiplicación), `/` (división), `%` (módulo o resto de la división).

---

## 4. ARRAYS Y STRINGS

### 4.1. Arrays (Matrices o Arreglos)

Un array es una estructura de datos secuencial que permite almacenar una colección de múltiples valores (elementos) bajo el nombre de una misma variable.

* **Creación:** La forma más sencilla de crear un array es separando los elementos por comas.
  * *Ejemplo:* `$Servidores = "SRV01", "SRV02", "SRV03", "SRV04"`
* **Acceso a elementos:** Se accede a elementos individuales especificando su índice (su posición en la lista) entre corchetes, recordando siempre que **los índices comienzan a contar desde el cero `[0]`**.
  * *Ejemplo:* `$Servidores[0]` devolvería la cadena `"SRV01"`. `$Servidores[-1]` devolvería el último elemento, `"SRV04"`.

### 4.2. Strings (Cadenas de texto)

Se utilizan para almacenar secuencias de caracteres (texto). Es fundamental entender cómo PowerShell procesa los dos tipos de comillas utilizadas para delimitar strings:

* **Comillas simples (`' '`):** Tratan el contenido de forma estrictamente literal. Todo lo que escribes entre ellas se interpreta exactamente como texto, sin evaluar variables ni caracteres especiales.
* **Comillas dobles (`" "`):** Permiten la **expansión de variables** (interpolación) y la interpretación de caracteres de escape especiales (como `` `n `` para una nueva línea o `` `t `` para una tabulación).
  * *Ejemplo:* Si hemos definido la variable `$Edad = 30`:
    * El comando `Write-Host "El usuario tiene $Edad años"` imprimirá en pantalla: *El usuario tiene 30 años*.
    * El comando `Write-Host 'El usuario tiene $Edad años'` imprimirá en pantalla literalmente: *El usuario tiene $Edad años*.

---

## 5. METACARACTERES (COMODINES / WILDCARDS)

Los metacaracteres (wildcards) se utilizan intensivamente para realizar búsquedas o filtrados mediante patrones aproximados cuando no se conoce el nombre exacto del elemento (archivo, proceso, servicio) que se busca.

* **Asterisco (`*`):** Es el comodín más utilizado. Sustituye a **cero, uno o múltiples** caracteres cualesquiera en esa posición.
  * *Ejemplo:* `Get-Service *SQL*` (Devuelve la lista de todos los servicios cuyo nombre contenga la palabra SQL, sin importar qué texto haya antes o después).
* **Signo de interrogación (`?`):** Sustituye a **un único** carácter específico en esa posición.
  * *Ejemplo:* `Get-Process app?` (Coincidiría con procesos llamados "app1", "appA" o "appX", pero no coincidiría con "app12" ni con "app").
* **Corchetes (`[ ]`):** Coincide con caracteres específicos individuales o rangos de caracteres definidos dentro de los corchetes.
  * *Ejemplo:* `Get-ChildItem [a-c]archivo.txt` (Buscaría y listaría archivos que se llamen exactamente aarchivo.txt, barchivo.txt o carchivo.txt).

---

## 6. TUBERÍAS (PIPELINES) Y DIRECCIONAMIENTO

El uso de tuberías es el concepto arquitectónico más potente de PowerShell, heredado conceptualmente de los sistemas Unix, pero llevado a un nuevo nivel gracias al uso de objetos.

### 6.1. El Pipeline (`|`)

La tubería (representada por el carácter de barra vertical `|`) se utiliza para encadenar comandos. Toma la salida (output) generada por el comando de la izquierda y la envía directamente como entrada (input) al comando situado a su derecha.
La diferencia fundamental con otros shells es que en PowerShell **lo que viaja a través de la tubería no es texto plano (strings), sino objetos .NET estructurados con todas sus propiedades y métodos intactos**.

* **Ejemplo clásico de filtrado y ordenación:** `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5`
    1. El comando `Get-Process` se ejecuta primero y obtiene todos los objetos que representan a los procesos activos en el sistema.
    2. Pasa todos esos objetos a través del pipeline `|` al comando `Sort-Object`, que los recibe y los ordena basándose en el valor de su propiedad numérica "CPU", de mayor a menor consumo (-Descending).
    3. Pasa esa lista de objetos ya ordenada a través del siguiente pipeline `|` al comando `Select-Object`, que filtra la lista y se queda únicamente con los 5 primeros objetos, descartando el resto. Finalmente, esos 5 objetos se imprimen en pantalla.

### 6.2. Direccionamiento (Redirección de Salida)

Se utiliza para capturar la salida (ya sea el resultado exitoso o los mensajes de error) de un comando y enviarla a un archivo de texto en el disco, en lugar de mostrarla por la pantalla de la consola.

* **`>`** : Redirección de sobrescritura. Crea un nuevo archivo con la salida. Si el archivo ya existía, borra todo su contenido previo y lo reemplaza. (Ej. `Get-Process > procesos_actuales.txt`)
* **`>>`** : Redirección de adición (Append). Añade la nueva información al final del archivo existente sin borrar el contenido previo. Si el archivo no existe, lo crea.

---

## 7. ESTRUCTURAS DE CONTROL DE FLUJO

Las estructuras de control permiten a un script tomar decisiones (ejecutar bloques de código condicionalmente) o repetir acciones en bucle (iteraciones), dotando a PowerShell de capacidades completas de un lenguaje de programación procedimental.

### 7.1. Condicionales (IF / ELSEIF / ELSE)

Evalúan una expresión lógica. Si la condición se evalúa como verdadera (`$true`), se ejecuta el bloque de código encerrado entre llaves `{}` correspondiente; si es falsa (`$false`), el script salta al siguiente bloque `elseif` o `else` (si existen).

```powershell
$Servicio = Get-Service -Name "Spooler"
if ($Servicio.Status -eq "Running") {
    Write-Host "La cola de impresión está funcionando correctamente."
} elseif ($Servicio.Status -eq "Paused") {
    Write-Host "La cola de impresión está en pausa."
} else {
    Write-Host "Atención: El servicio de impresión está detenido. Intentando iniciarlo..."
    Start-Service -Name "Spooler"
}
```

### 7.2. Bucles (Loops)

Repiten un bloque de código múltiple veces.

* **Foreach:** Es el bucle más utilizado en tareas de administración de sistemas. Itera secuencialmente a través de cada objeto individual dentro de una colección (como un array o la salida de un cmdlet).
  * *Ejemplo:* `foreach ($pc in $ListaOrdenadores) { Restart-Computer -ComputerName $pc }` (Toma la lista de ordenadores y ejecuta el comando de reinicio para cada uno de ellos, uno por uno).
* **While:** Repite el bloque de código continuamente *mientras* la condición especificada siga evaluándose como verdadera.
* **Do-While / Do-Until:** A diferencia del While normal, esta estructura garantiza que el bloque de código se ejecute al menos una vez antes de evaluar la condición por primera vez.
* **For:** Repite el bloque de código un número exacto y controlado de veces mediante la inicialización de una variable contador, una condición de límite y un incremento en cada pasada.

---

## 8. FICHEROS (SISTEMA DE ARCHIVOS)

PowerShell maneja el acceso al sistema de archivos (y a otras estructuras jerárquicas como el Registro de Windows o el almacén de Certificados) mediante una abstracción llamada **Proveedores (Providers)** y **Unidades (Drives)**. Para PowerShell, navegar por el disco duro C: (`C:\`) o por la clave local del registro de Windows (`HKLM:\`) se realiza exactamente de la misma forma, utilizando los mismos cmdlets genéricos.

Los cmdlets principales para trabajar con archivos y directorios utilizan el sustantivo genérico **Item** (Elemento) o **ChildItem** (Elemento hijo o contenido):

* **`Get-ChildItem`:** (Alias comunes: `dir` o `ls`). Lista el contenido (archivos y subcarpetas) de un directorio especificado.
* **`New-Item`:** Crea un nuevo elemento. Requiere especificar el tipo de elemento (archivo o directorio).
  * *Ejemplo:* `New-Item -Path "C:\temp\informe_mensual.txt" -ItemType File`
* **`Remove-Item`:** (Alias comunes: `rm` o `del`). Elimina archivos o carpetas.
* **`Copy-Item` / `Move-Item`:** Copia o mueve elementos de una ubicación a otra.
* **`Get-Content`:** (Alias común: `cat`). Lee el contenido de texto del interior de un archivo y lo devuelve línea por línea para mostrarlo por pantalla o pasarlo por el pipeline.
* **`Set-Content` / `Add-Content`:** Escribe texto nuevo reemplazando todo el contenido (`Set-Content`) o añade líneas nuevas al final del archivo existente (`Add-Content`).
