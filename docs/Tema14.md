# TEMA 14: LENGUAJE DE INTERROGACIÓN DE BASES DE DATOS. ESTÁNDAR ANSI SQL. LENGUAJE DE DEFINICIÓN DE DATOS (DDL), LENGUAJE DE MANIPULACIÓN DE DATOS (DML), LENGUAJE DE CONSULTA DE DATOS (DQL)

---

## 1. INTRODUCCIÓN AL ESTÁNDAR ANSI SQL

**SQL (Structured Query Language - Lenguaje de Consulta Estructurado)** es un lenguaje de programación declarativo diseñado para administrar y recuperar información de Sistemas de Gestión de Bases de Datos Relacionales (SGBDR).

* **Lenguaje Declarativo:** A diferencia de lenguajes procedimentales como C o Java (donde el programador detalla *cómo* hacer algo paso a paso), en SQL el usuario declara *qué* datos quiere obtener, y es el motor de la base de datos el que decide la forma más eficiente de extraerlos (plan de ejecución).
* **Estándar ANSI/ISO:** Para evitar que cada fabricante creara un lenguaje distinto, el Instituto Nacional Estadounidense de Estándares (ANSI) y la ISO estandarizaron SQL en 1986. Aunque fabricantes como Oracle (PL/SQL) o Microsoft (T-SQL) añaden sus propias extensiones y funciones propietarias, el "núcleo" de las sentencias que veremos a continuación funciona en cualquier base de datos.

---

## 2. CATEGORÍAS DEL LENGUAJE SQL

Para organizar sus cientos de comandos, SQL se divide lógicamente en varios subconjuntos según la función que realizan. Aunque el temario oficial destaca tres (DDL, DML y DQL), como Operador de Informática debes conocer las cinco categorías principales para tener una visión completa:

1. **DDL (Data Definition Language):** Define y modifica la *estructura* de la base de datos (tablas, índices, vistas).
2. **DML (Data Manipulation Language):** Modifica los *datos* (filas) que hay dentro de las estructuras.
3. **DQL (Data Query Language):** Consulta y recupera los *datos*. (A veces se agrupa dentro del DML, pero el temario lo separa explícitamente).
4. **DCL (Data Control Language):** Gestiona la seguridad, permisos y accesos (`GRANT`, `REVOKE`).
5. **TCL (Transaction Control Language):** Gestiona las transacciones (`COMMIT`, `ROLLBACK`).

---

## 3. LENGUAJE DE DEFINICIÓN DE DATOS (DDL)

El DDL se utiliza para crear, alterar o destruir los objetos físicos o lógicos de la base de datos. **Precaución:** Los comandos DDL suelen tener un efecto inmediato (autocommit) y no se pueden deshacer con un *Rollback* en la mayoría de los motores.

### 3.1. CREATE (Crear)

Se utiliza para construir nuevos objetos (tablas, bases de datos, vistas, usuarios). Al crear una tabla, es obligatorio definir el nombre de las columnas y su tipo de dato (entero, cadena de texto, fecha).

```sql
CREATE TABLE Empleados (
    ID_Empleado INT PRIMARY KEY,
    Nombre VARCHAR(50) NOT NULL,
    Consejeria VARCHAR(100),
    Fecha_Alta DATE,
    Salario DECIMAL(8,2)
);
```

### 3.2. ALTER (Modificar)

Permite modificar la estructura de un objeto ya existente sin borrar sus datos. Se usa habitualmente para añadir, renombrar o eliminar columnas de una tabla.

```sql
-- Añadir una nueva columna
ALTER TABLE Empleados ADD Email VARCHAR(100);

-- Eliminar una columna existente
ALTER TABLE Empleados DROP COLUMN Fecha_Alta;
```

### 3.3. DROP (Eliminar)

Destruye completamente un objeto de la base de datos. Si se hace un `DROP TABLE`, se elimina la estructura de la tabla y todos los datos que contiene de forma irreversible.

```sql
DROP TABLE Empleados;
```

### 3.4. TRUNCATE (Vaciar)

A nivel técnico, es un comando DDL (aunque su efecto parece DML). Borra **todas las filas** de una tabla de forma instantánea liberando el espacio, pero **mantiene la estructura** de la tabla intacta (sus columnas siguen existiendo, pero vacías). Es muchísimo más rápido que usar `DELETE` sin condiciones.

```sql
TRUNCATE TABLE Empleados;
```

---

## 4. LENGUAJE DE MANIPULACIÓN DE DATOS (DML)

El DML interactúa con el contenido (los registros o tuplas). A diferencia del DDL, las operaciones DML suelen ser transaccionales, lo que significa que el operador puede arrepentirse y ejecutar un `ROLLBACK` antes de confirmar los cambios con un `COMMIT`.

### 4.1. INSERT (Insertar)

Añade una o varias filas nuevas a una tabla.

```sql
-- Inserción especificando las columnas (Práctica recomendada)
INSERT INTO Empleados (ID_Empleado, Nombre, Consejeria, Salario) 
VALUES (1, 'Ana García', 'Educación', 1800.50);

-- Inserción omitiendo las columnas (Deben enviarse los valores en el orden exacto de la tabla)
INSERT INTO Empleados 
VALUES (2, 'Carlos Ruiz', 'Sanidad', '2023-01-15', 2100.00, 'carlos@junta.es');
```

### 4.2. UPDATE (Actualizar)

Modifica los datos de filas que ya existen en la tabla.
**¡Regla de Oro!** Un `UPDATE` siempre debe llevar la cláusula `WHERE`. Si se omite, se actualizarán *todas* las filas de la tabla.

```sql
-- Subir el salario a un empleado concreto usando su clave primaria (Seguro)
UPDATE Empleados 
SET Salario = 2000.00 
WHERE ID_Empleado = 1;

-- Actualización masiva (Ej. Subir un 5% el sueldo a todos los de Sanidad)
UPDATE Empleados 
SET Salario = Salario * 1.05 
WHERE Consejeria = 'Sanidad';
```

### 4.3. DELETE (Borrar)

Elimina una o más filas de una tabla.
Igual que el `UPDATE`, el `DELETE` requiere máxima precaución y el uso obligatorio de `WHERE` para no vaciar la tabla por accidente.

```sql
-- Despedir (borrar) al empleado con ID 2
DELETE FROM Empleados 
WHERE ID_Empleado = 2;
```

---

## 5. LENGUAJE DE CONSULTA DE DATOS (DQL)

Es el subconjunto más utilizado de SQL. Sirve exclusivamente para recuperar datos, cruzarlos y presentarlos. Su único comando es **`SELECT`**. Las consultas no modifican nunca la base de datos subyacente.

### 5.1. Estructura Básica de SELECT

* `SELECT`: Indica las columnas (campos) que queremos mostrar. El comodín `*` indica "todas las columnas".
* `FROM`: Indica la tabla (o tablas) de donde provienen los datos.

```sql
-- Extraer el nombre y el salario de todos los empleados
SELECT Nombre, Salario FROM Empleados;
```

### 5.2. Filtrado y Ordenación

* `WHERE`: Filtra los resultados cumpliendo condiciones lógicas (usando operadores como `=`, `<`, `>`, `<=`, `>=`, `<>`, `LIKE`, `IN`, `BETWEEN`).
* `ORDER BY`: Ordena el conjunto de resultados (de forma Ascendente `ASC` o Descendente `DESC`).

```sql
SELECT Nombre, Consejeria, Salario 
FROM Empleados 
WHERE Salario > 1500 AND Consejeria = 'Educación'
ORDER BY Salario DESC;
```

### 5.3. Funciones de Agregación

Permiten realizar cálculos matemáticos sobre un conjunto de filas para devolver un único valor de resumen.

* `COUNT()`: Cuenta el número de filas.
* `SUM()`: Suma los valores numéricos de una columna.
* `AVG()`: Calcula la media (promedio) aritmética.
* `MAX()` y `MIN()`: Devuelven el valor máximo o mínimo.

```sql
-- Saber cuánto gasta la Junta en salarios en total
SELECT SUM(Salario) FROM Empleados;
```

### 5.4. Agrupación (GROUP BY y HAVING)

Cuando se usan funciones de agregación junto con columnas normales, es obligatorio usar `GROUP BY` para decirle al motor cómo agrupar los resultados. `HAVING` actúa exactamente igual que el `WHERE`, pero se usa para **filtrar resultados después de haberlos agrupado**.

```sql
-- Calcular el salario medio POR Consejería, pero mostrar solo aquellas 
-- donde la media supera los 2000 euros.
SELECT Consejeria, AVG(Salario) AS Salario_Medio
FROM Empleados
GROUP BY Consejeria
HAVING AVG(Salario) > 2000;
```

### 5.5. Orden Lógico de Ejecución de una Consulta DQL

Pregunta clásica de examen: El motor de base de datos no procesa la consulta en el orden en que se escribe de arriba a abajo. El orden interno lógico es:

1. **FROM** (Ubica la tabla de origen).
2. **WHERE** (Filtra las filas base).
3. **GROUP BY** (Agrupa las filas restantes).
4. **HAVING** (Filtra los grupos creados).
5. **SELECT** (Proyecta/elige las columnas finales a mostrar).
6. **ORDER BY** (Ordena el resultado final para la presentación al usuario).
