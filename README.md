# Consultas y Manipulacion de Datos en SQL (DML y DDL)

Este repositorio contiene scripts y ejercicios practicos de **SQL** orientados a la consulta, filtrado, ordenamiento y modificacion de datos sobre bases de datos relacionales.

## Temas Trabajados

- **Introduccion a SQL:** Diferencia entre enfoque declarativo e imperativo, sublenguajes (`DDL`, `DML`, `DCL`, `TCL`) y reglas de escritura.
- **Consultas con `SELECT`:** Seleccion de columnas, expresiones y alias (`AS`), valores unicos (`DISTINCT`) y limitacion de resultados (`LIMIT`).
- **Filtrado con `WHERE`:** Operadores de comparacion (`=`, `!=`, `<`, `>`, `<=`, `>=`), operadores logicos (`AND`, `OR`, `NOT`), rangos y listas (`BETWEEN`, `IN`), patrones (`LIKE`) y valores nulos (`IS NULL`, `IS NOT NULL`).
- **Ordenamiento con `ORDER BY`:** Orden ascendente (`ASC`) y descendente (`DESC`) por una o multiples columnas y combinacion con `LIMIT`.
- **Insercion de registros (`INSERT INTO`):** Carga de filas respetando restricciones de dominio, claves primarias, unicidad e integridad referencial.
- **Actualizacion de registros (`UPDATE`):** Modificacion controlada de columnas mediante `SET` y `WHERE`, con uso de transacciones (`BEGIN`, `COMMIT`, `ROLLBACK`).
- **Eliminacion de registros (`DELETE FROM`):** Borrado de filas respetando claves foraneas, diferenciado de `DROP TABLE` y baja logica.

## Objetivos Cumplidos

- Realizar consultas basicas sobre tablas de una base de datos.
- Filtrar y ordenar resultados segun criterios y prioridades definidas.
- Insertar nuevos registros manteniendo la integridad de los datos.
- Modificar y eliminar registros de forma segura.



CREATE DATABASE IF NOT EXISTS biblioteca_3fn;
USE biblioteca_3fn;

CREATE TABLE Editorial (
    id_editorial INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(60),
    ciudad VARCHAR(60),
    telefono VARCHAR(30)
);

CREATE TABLE Autor (
    id_Autor INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    apellido VARCHAR(80) NOT NULL,
    fecha_nacimiento DATE,
    nacionalidad VARCHAR(60)
);

CREATE TABLE Libro (
    ISBN VARCHAR(20) PRIMARY KEY,
    Titulo VARCHAR(150) NOT NULL,
    Anio_edicion INT,
    QR VARCHAR(255),
    id_editorial INT NOT NULL,
    CONSTRAINT fk_libro_editorial
        FOREIGN KEY (id_editorial) REFERENCES Editorial(id_editorial)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);

CREATE TABLE Autor_Libro (
    ISBN VARCHAR(20) NOT NULL,
    id_Autor INT NOT NULL,
    PRIMARY KEY (ISBN, id_Autor),
    CONSTRAINT fk_autorlibro_libro
        FOREIGN KEY (ISBN) REFERENCES Libro(ISBN)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT fk_autorlibro_autor
        FOREIGN KEY (id_Autor) REFERENCES Autor(id_Autor)
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

CREATE TABLE Ejemplar (
    codigo_inventario INT PRIMARY KEY,
    ISBN VARCHAR(20) NOT NULL,
    ubicacion VARCHAR(100),
    estado_conservacion VARCHAR(50),
    estado_disponibilidad VARCHAR(50),
    CONSTRAINT fk_ejemplar_libro
        FOREIGN KEY (ISBN) REFERENCES Libro(ISBN)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);

CREATE TABLE Usuario (
    Legajo INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    tipo_usuario VARCHAR(40),
    email VARCHAR(120) UNIQUE,
    telefono VARCHAR(30)
);

CREATE TABLE Prestamo (
    id_prestamo INT AUTO_INCREMENT PRIMARY KEY,
    Legajo INT NOT NULL,
    Costo DECIMAL(10, 2) DEFAULT 0.00,
    CONSTRAINT fk_prestamo_usuario
        FOREIGN KEY (Legajo) REFERENCES Usuario(Legajo)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);

CREATE TABLE Detalle_Prestamo (
    id_prestamo INT NOT NULL,
    codigo_inventario INT NOT NULL,
    fecha_prestamo DATE NOT NULL,
    fecha_devolucion DATE,
    fecha_prevista DATE NOT NULL,
    fecha_real_devolucion DATE,
    PRIMARY KEY (id_prestamo, codigo_inventario),
    CONSTRAINT fk_detalle_prestamo
        FOREIGN KEY (id_prestamo) REFERENCES Prestamo(id_prestamo)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT fk_detalle_ejemplar
        FOREIGN KEY (codigo_inventario) REFERENCES Ejemplar(codigo_inventario)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
);


INSERT INTO Editorial (id_editorial, nombre, pais, ciudad, telefono) VALUES
    (1, 'Alfa', 'Argentina', 'Buenos Aires', '011-4000-1001'),
    (2, 'Beta', 'Argentina', 'Mendoza', '261-4000-1002'),
    (3, 'Gamma', 'México', 'Ciudad de México', '55-4000-1003');

INSERT INTO Autor (id_Autor, nombre, apellido, fecha_nacimiento, nacionalidad) VALUES
    (1, 'Juan', 'Pérez', '1980-05-12', 'Argentina'),
    (2, 'María', 'Díaz', '1985-09-23', 'Argentina'),
    (3, 'Pedro', 'Ruiz', '1978-02-14', 'Chile');

INSERT INTO Libro (ISBN, Titulo, Anio_edicion, QR, id_editorial) VALUES
    ('123', 'Programación', 2023, 'QR-123-PROG', 1),
    ('376', 'Base de datos', 2024, 'QR-376-BD', 2),
    ('510', 'Sistemas Operativos', 2022, 'QR-510-SO', 1);

INSERT INTO Autor_Libro (ISBN, id_Autor) VALUES
    ('123', 1),
    ('123', 2),
    ('376', 3),
    ('510', 1);

INSERT INTO Ejemplar (codigo_inventario, ISBN, ubicacion, estado_conservacion, estado_disponibilidad) VALUES
    (101, '123', 'Estante A1', 'Bueno', 'Prestado'),
    (102, '123', 'Estante A1', 'Bueno', 'Prestado'),
    (103, '376', 'Estante B2', 'Regular', 'Prestado'),
    (104, '510', 'Estante C1', 'Excelente', 'Disponible');

INSERT INTO Usuario (Legajo, nombre, tipo_usuario, email, telefono) VALUES
    (5001, 'Juan Pérez', 'Alumno', 'juan.perez@uch.edu.ar', '261-501-0001'),
    (5002, 'Ana Gómez', 'Docente', 'ana.gomez@uch.edu.ar', '261-501-0002'),
    (5003, 'Lucas Sosa', 'Alumno', NULL, '261-501-0003');

INSERT INTO Prestamo (id_prestamo, Legajo, Costo) VALUES
    (1, 5001, 1500.00),
    (2, 5002, 2000.00);

INSERT INTO Detalle_Prestamo (
    id_prestamo, codigo_inventario, fecha_prestamo, fecha_devolucion, fecha_prevista, fecha_real_devolucion
) VALUES
    (1, 101, '2026-12-01', '2026-12-10', '2026-12-10', NULL),
    (1, 102, '2026-12-01', '2026-12-10', '2026-12-10', NULL),
    (2, 103, '2026-12-02', '2026-12-12', '2026-12-12', '2026-12-11');

-- ============================================================================
-- 3. CONSULTA DE DATOS (SELECT)
-- ============================================================================
-- Todas las columnas de Libro
SELECT * FROM Libro;

-- Columnas seleccionadas, expresión y alias
SELECT
    Legajo,
    nombre AS nombre_usuario,
    tipo_usuario AS rol
FROM Usuario;

-- Valores únicos sin duplicados
SELECT DISTINCT tipo_usuario
FROM Usuario;

-- ============================================================================
-- 4. FILTRADO DE INFORMACIÓN (WHERE)
-- ============================================================================
-- Comparación exacta y operadores lógicos
SELECT ISBN, Titulo, Anio_edicion
FROM Libro
WHERE Anio_edicion >= 2023 AND id_editorial = 1;

-- Búsqueda por patrón (LIKE) y lista (IN)
SELECT Legajo, nombre, email
FROM Usuario
WHERE email LIKE '%@uch.edu.ar' AND tipo_usuario IN ('Alumno', 'Docente');

-- Valores nulos (IS NULL / IS NOT NULL)
SELECT Legajo, nombre, email
FROM Usuario
WHERE email IS NULL;

SELECT id_prestamo, codigo_inventario, fecha_prevista
FROM Detalle_Prestamo
WHERE fecha_real_devolucion IS NULL;

-- ============================================================================
-- 5. ORDENAMIENTO DE RESULTADOS (ORDER BY)
-- ============================================================================
-- Orden ascendente y descendente por múltiples columnas
SELECT codigo_inventario, ISBN, estado_conservacion, estado_disponibilidad
FROM Ejemplar
ORDER BY estado_disponibilidad ASC, codigo_inventario DESC;

SELECT id_prestamo, Legajo, Costo
FROM Prestamo
ORDER BY Costo DESC, Legajo ASC;

-- ============================================================================
-- 6. ACTUALIZACIÓN DE REGISTROS (UPDATE)
-- ============================================================================
-- Actualizar el costo de un préstamo puntual usando su PK
UPDATE Prestamo
SET Costo = 1800.00
WHERE id_prestamo = 1;

-- Registrar la devolución real de un ejemplar y liberar su disponibilidad
UPDATE Detalle_Prestamo
SET fecha_real_devolucion = '2026-12-10'
WHERE id_prestamo = 1 AND codigo_inventario = 101;

UPDATE Ejemplar
SET estado_disponibilidad = 'Disponible'
WHERE codigo_inventario = 101;

-- ============================================================================
-- 7. ELIMINACIÓN DE REGISTROS (DELETE)
-- ============================================================================
-- Eliminar primero una fila hija y luego una fila padre sin referencias
DELETE FROM Detalle_Prestamo
WHERE id_prestamo = 1 AND codigo_inventario = 102;

DELETE FROM Usuario
WHERE Legajo = 5003;
