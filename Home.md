Aquí tienes una versión más completa y adaptada para una Wiki de GitHub:

# Documentación del Sistema de Gestión Escolar

Esta documentación detalla las funciones del sistema de gestión escolar implementado en Python, que utiliza SQLite como base de datos. El sistema permite la gestión de alumnos, tutores, cursos y usuarios.

## Índice

- [Estructura de la Base de Datos](#estructura-de-la-base-de-datos)
- [Funciones](#funciones)
  - [1. `create_database`](#1-createdatabasepath-str-none)
  - [2. `register_user`](#2-register_useruser_name-str-password-str-email-str-rango-str-str)
  - [3. `get_user_property`](#3-get_user_propertyproperty_name-str-condition_value-str-condition_field-str-email)
  - [4. `register_student`](#4-register_studentnombre_alumno-str-apellido_alumno-str-dni_alumno-int-fecha_nacimiento-str-domicilio-str-activo-bool-nombre_tutor-str-apellido_tutor-str-dni_tutor-int-telefono_tutor-int-parentezco-str-cuil-int-genero-str-nacionalidad-str-provincia_nacimiento-str-distrito-str-localidad-str-calle-str-numero_calle-int-piso-int-torre-str-depto-str-telefono-int-telefono_celular-int-str)
  - [5. `create_course`](#5-create_coursenombre-str-turno-str-activo-bool-id_orientacion-int-str)
  - [6. `get_all_courses`](#6-get_all_courses-list)
- [Ejemplo de Uso](#ejemplo-de-uso)
- [Contribuciones](#contribuciones)

## Estructura de la Base de Datos

El sistema crea las siguientes tablas en la base de datos `escuela.db`:

1. **Alumno**
   - **IdAlumno**: Identificador único (PK)
   - **IdTutor**: Identificador del tutor (FK)
   - **Nombre**, **Apellido**, **DNI**, **CUIL**, **FechaDeNacimiento**, **Domicilio**, **Genero**, **Nacionalidad**, **ProvinciaNacimiento**, **Distrito**, **Localidad**, **Calle**, **NumeroCalle**, **Piso**, **Torre**, **Depto**, **Telefono**, **TelefonoCelular**, **Activo**, **FechaCreacion**.

2. **Tutor**
   - **IdTutor**: Identificador único (PK)
   - **Nombre**, **Apellido**, **DNI**, **Telefono**, **Parentezco**.

3. **LibroMatriz**
   - **IdLibroMatriz**: Identificador único (PK)
   - **FechaCreacion**, **IdCalificador** (FK).

4. **Calificador**
   - **IdCalificador**: Identificador único (PK)
   - **Año**, **IdAlumno** (FK), **IdCalificacionMateria** (FK).

5. **Materia**
   - **IdCalificacionMateria**: Identificador único (PK)
   - **NombreMateria**, **CalificacionMateria**.

6. **MatriculaEncabezado**
   - **IdMatricula**: Identificador único (PK)
   - **FechaMatricula**, **IdAlumno** (FK), **IdCurso** (FK).

7. **MatriculaDetalle**
   - **IdMatriculaDetalle**: Identificador único (PK)
   - **IdMatricula** (FK), **TipoMatricula**, **Analitico**, **Calificador**.

8. **Curso**
   - **IdCurso**: Identificador único (PK)
   - **Nombre**, **Turno**, **Activo**, **FechaCreacion**, **IdOrientacion** (FK).

9. **Orientacion**
   - **IdOrientacion**: Identificador único (PK)
   - **NombreOrientacion**.

10. **Users**
    - **IdUsuario**: Identificador único (PK)
    - **NombreUser**, **Password**, **Email**, **IdRango** (FK).

11. **Rangos**
    - **IdRango**: Identificador único (PK)
    - **NombreRango**.

## Funciones

### 1. `create_database(path: str) -> None`
**Descripción:**  
Crea la base de datos y las tablas necesarias para la gestión escolar.

**Parámetros:**
- `path` (str): Ruta donde se creará la base de datos.

**Detalles:**
- Crea las tablas necesarias y establece las relaciones entre ellas.
- Inserta registros iniciales en la tabla `Rangos` para definir roles de usuario (Admin, Preceptor).

**Ejemplo de uso:**
```python
create_database('escuela.db')
```

---

### 2. `register_user(user_name: str, password: str, email: str, rango: str) -> str`
**Descripción:**  
Registra un nuevo usuario en el sistema.

**Parámetros:**
- `user_name` (str): Nombre del usuario.
- `password` (str): Contraseña del usuario.
- `email` (str): Correo electrónico del usuario (debe ser único).
- `rango` (str): Rango del usuario (ej. "Admin", "Preceptor").

**Retorno:**
- (str): Mensaje que indica el resultado del registro.

**Detalles:**
- Verifica si el email ya está registrado.
- Comprueba que el rango especificado exista.

**Ejemplo de uso:**
```python
register_user('Juan', 'contraseña123', 'juan@example.com', 'Admin')
```

---

### 3. `get_user_property(property_name: str, condition_value: str, condition_field: str = 'Email') -> any`
**Descripción:**  
Obtiene una propiedad específica de un usuario según una condición.

**Parámetros:**
- `property_name` (str): Campo a obtener (ej. 'NombreUser').
- `condition_value` (str): Valor del campo condicional.
- `condition_field` (str): Campo para filtrar (default: 'Email').

**Retorno:**
- (any): Valor de la propiedad o mensaje de error si no se encuentra.

**Ejemplo de uso:**
```python
get_user_property('NombreUser', 'juan@example.com')
```

---

### 4. `register_student(...) -> str`
**Descripción:**  
Registra un nuevo alumno y su tutor en la base de datos.

**Parámetros:**
- `nombre_alumno`, `apellido_alumno`, `dni_alumno`, `fecha_nacimiento`, `domicilio`, `activo`, `nombre_tutor`, `apellido_tutor`, `dni_tutor`, `telefono_tutor`, `parentezco`, `cuil`, `genero`, `nacionalidad`, `provincia_nacimiento`, `distrito`, `localidad`, `calle`, `numero_calle`, `piso`, `torre`, `depto`, `telefono`, `telefono_celular` (todos son necesarios).

**Retorno:**
- (str): Mensaje que indica el resultado del registro.

**Detalles:**
- Verifica si el tutor ya está registrado; si no, lo registra.
- Verifica si el alumno ya existe para evitar duplicados.

**Ejemplo de uso:**
```python
register_student('Pedro', 'Gómez', 12345678, '2000-01-01', 'Calle Falsa 123', True, 'Maria', 'Gómez', 87654321, 12345678, 'madre', 20123456, 'Masculino', 'Argentina', 'Buenos Aires', 'N/A', 'Buenos Aires', 'Falsa', 123, 0, 'A', '1', 987654321, 987654321)
```

---

### 5. `create_course(nombre: str, turno: str, activo: bool, id_orientacion: int) -> str`
**Descripción:**  
Crea un nuevo curso en la base de datos.

**Parámetros:**
- `nombre` (str): Nombre del curso.
- `turno` (str): Turno del curso (ej. 'Mañana', 'Tarde').
- `activo` (bool): Estado de actividad del curso.
- `id_orientacion` (int): ID de la orientación asociada.

**Retorno:**
- (str): Mensaje que indica el resultado del registro.

**Detalles:**
- Verifica si ya existe un curso con el mismo nombre y turno para evitar duplicados.

**Ejemplo de uso:**
```python
create_course('Matemáticas', 'Mañana', True, 1)
```

---

### 6. `get_all_courses() -> list`
**Descripción:**  
Obtiene todos los cursos registrados en la base de datos.

**Retorno:**
- (list): Lista de diccionarios con información de cada curso (IdCurso, Nombre, Turno, Activo, FechaCreacion).

**Detalles:**
- En caso de error durante la consulta, devuelve una lista vacía.

**Ejemplo de uso:**
```python
cursos = get_all_courses()
```

---

## Ejemplo de Uso

```python
if __name__ == '__main__':
    create_database('escuela.db')
    print(register_user('Sex', '1', 'b@gmail.com', 'Admin'))
```

