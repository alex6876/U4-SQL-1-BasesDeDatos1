# Sistema de Gestion de Biblioteca - Base de Datos Relacional (0FN a 3FN y SQL)

Este repositorio contiene el diseno relacional, el proceso de normalizacion desde **Forma Normal 0 (0FN)** hasta **Tercera Forma Normal (3FN)** y el script **SQL (DDL)** para la gestion de prestamos de ejemplares en una biblioteca.

## Estructura del Proyecto

- **Modelo Normalizado (0FN a 3FN):** Descomposicion progresiva de la tabla universal de prestamos para eliminar grupos repetitivos, dependencias parciales y dependencias transitivas.
- **Script SQL (`schema.sql`):** Creacion de la base de datos `biblioteca_3fn` con sus 8 tablas normalizadas, restricciones de integridad referencial (`PK` / `FK`) y politicas de actualizacion y borrado (`ON UPDATE` / `ON DELETE`).

## Entidades del Modelo (3FN)

| Tabla | Clave Primaria (PK) | Claves Foraneas (FK) | Descripcion |
| :--- | :--- | :--- | :--- |
| `Editorial` | `id_editorial` | — | Datos de contacto y ubicacion de las editoriales. |
| `Libro` | `ISBN` | `id_editorial` | Informacion bibliografica de cada obra publicada. |
| `Autor` | `id_Autor` | — | Registro biografico de los autores. |
| `Autor_Libro` | `ISBN`, `id_Autor` | `ISBN`, `id_Autor` | Tabla intermedia para la relacion N:M entre libros y autores. |
| `Ejemplar` | `codigo_inventario` | `ISBN` | Copias fisicas disponibles en inventario y su estado. |
| `Usuario` | `Legajo` | — | Datos de alumnos, docentes y personal habilitado. |
| `Prestamo` | `id_prestamo` | `Legajo` | Cabecera de la operacion de prestamo asociada a un usuario. |
| `Detalle_Prestamo` | `id_prestamo`, `codigo_inventario` | `id_prestamo`, `codigo_inventario` | Detalle de ejemplares retirados, fechas previstas y devoluciones reales. |

## Ejecucion del Script SQL

1. Abrir un gestor compatible con MySQL o MariaDB (por ejemplo, MySQL Workbench o DBeaver).
2. Ejecutar el bloque DDL para crear la base de datos `biblioteca_3fn` y todas sus tablas en orden de dependencia.
3. Verificar las relaciones mediante el diagrama entidad-relacion generado por el motor.
