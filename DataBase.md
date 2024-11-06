# Documentación para `Elbase.py`

El archivo `Elbase.py` es un módulo de Python que administra la base de datos de una escuela. Contiene la estructura de la base de datos y funciones para registrar y gestionar información sobre alumnos, tutores, usuarios y otros datos relacionados con el proceso educativo.

## Tabla de Contenidos

1. [Estructura General](#estructura-general)
2. [Configuración de la Base de Datos](#configuración-de-la-base-de-datos)
3. [Funciones Principales](#funciones-principales)
   - [Función `register_user`](#función-register_user)
   - [Función `register_student_and_tutor`](#función-register_student_and_tutor)
   - [Función `register_legal_data`](#función-register_legal_data)
   - [Función `register_inscription`](#función-register_inscription)
   - [Función `get_user_property`](#función-get_user_property)
4. [Ejemplo de Uso](#ejemplo-de-uso)

## Estructura General

Este archivo utiliza `sqlite3`, una biblioteca para bases de datos en Python que permite guardar información de manera local en un archivo `.db`. El archivo define:
- **Tablas de la base de datos**: como `Alumno`, `Tutor`, `Legal` e `Inscripcion`.
- **Funciones de registro** para añadir usuarios, alumnos, tutores, datos legales e inscripciones.

> **Nota:** Para usar este archivo en tu proyecto, asegúrate de tener Python instalado y de importar la biblioteca `sqlite3`.

## Configuración de la Base de Datos

El archivo incluye una función llamada `create_database` que inicializa la base de datos. Esta función crea todas las tablas necesarias si aún no existen en el archivo de base de datos.

### Función `get_user_property`

La función `get_user_property` permite obtener un campo específico de un usuario, basado en una condición. Es útil para consultar información de un usuario de manera personalizada.

- **Parámetros**:
  - `property_name` (str): El nombre del campo que se desea obtener (por ejemplo, `'NombreUser'`, `'Email'`, `'IdRango'`).
  - `condition_value` (str): El valor que debe cumplir el campo condicional para la consulta (por ejemplo, un correo electrónico o un nombre de usuario).
  - `condition_field` (str): El campo por el cual se va a filtrar (por defecto es `'Email'`).

- **Retorno**:
  - El valor de la propiedad solicitada si se encuentra el usuario, o un mensaje de error en caso contrario.

- **Ejemplo de uso**:
  ```python
  get_user_property('NombreUser', 'juanperez@escuela.com', 'Email')
  ```

Esta función es muy útil cuando se necesita obtener información específica de un usuario sin cargar todos los datos de la tabla. Facilita la consulta de campos personalizados y mejora la eficiencia en la recuperación de datos.

### Función `create_database`

Esta función crea la estructura inicial de la base de datos. Crea las tablas necesarias para gestionar:
- **Alumnos**
- **Tutores**
- **Datos Legales** asociados a alumnos
- **Inscripciones** de alumnos en cursos y programas

```python
def create_database(path: str) -> None:
    conn = sqlite3.connect(path)
    cursor = conn.cursor()
    
    # Aquí se crean las tablas (Alumno, Tutor, Legal, Inscripcion)

    conn.commit()
    conn.close()
```

#### Tablas

1. **Tabla `Alumno`**: Almacena datos personales y de contacto de cada alumno.
2. **Tabla `Tutor`**: Registra información de los tutores, con campos detallados de contacto y relación con el alumno.
3. **Tabla `Legal`**: Incluye información legal asociada al alumno, como restricciones judiciales.
4. **Tabla `Inscripcion`**: Almacena detalles de inscripción del alumno en cursos específicos, como el turno y la jornada.

> Estas tablas están vinculadas entre sí. Por ejemplo, la tabla `Alumno` incluye una referencia a la tabla `Tutor` a través de la columna `IdTutor`.

## Funciones Principales

### Función `register_user`

Registra un nuevo usuario en la base de datos. Este usuario puede ser un administrador o un preceptor, de acuerdo con el rango especificado.

- **Parámetros**:
  - `user_name` (str): Nombre del usuario.
  - `password` (str): Contraseña del usuario.
  - `email` (str): Correo electrónico del usuario (debe ser único).
  - `rango` (str): Rango del usuario (debe ser "Admin" o "Preceptor").

- **Ejemplo de uso**:
  ```python
  register_user("JuanPerez", "miContraseñaSegura", "juanperez@escuela.com", "Admin")
  ```

### Función `register_student_and_tutor`

Registra un alumno y su tutor. Verifica si el tutor ya existe en la base de datos para evitar duplicados.

- **Parámetros**:
  - `student_data` (dict): Datos del alumno, en formato de diccionario.
  - `tutor_data` (dict): Datos del tutor, en formato de diccionario.

- **Estructura de `student_data`**:
  ```python
  {
      "nombre": "Carlos",
      "apellido": "Gomez",
      "dni": 12345678,
      "fecha_nacimiento": "2005-08-15",
      "genero": "Masculino",
      "nacionalidad": "Argentina",
      ...
  }
  ```

- **Estructura de `tutor_data`**:
  ```python
  {
      "nombre": "Ana",
      "apellido": "Perez",
      "dni": 87654321,
      "telefono": 123456789,
      "parentezco": "Madre",
      "calle": "Avenida Siempre Viva",
      "numero_calle": 123,
      ...
  }
  ```

- **Ejemplo de uso**:
  ```python
  student_data = {
      "nombre": "Carlos",
      "apellido": "Gomez",
      "dni": 12345678,
      "fecha_nacimiento": "2005-08-15",
      ...
  }
  tutor_data = {
      "nombre": "Ana",
      "apellido": "Perez",
      "dni": 87654321,
      "telefono": 123456789,
      "parentezco": "Madre",
      ...
  }
  register_student_and_tutor(student_data, tutor_data)
  ```

### Función `register_legal_data`

Registra datos legales asociados a un alumno, como restricciones o requerimientos legales.

- **Parámetros**:
  - `legal_data` (dict): Diccionario con los datos legales del alumno.

- **Estructura de `legal_data`**:
  ```python
  {
      "id_alumno": 1,
      "apellido_legal": "Gomez",
      "tipo_documento_legal": "DNI",
      "numero_documento_legal": 12345678,
      "nombre_legal": "Carlos",
      "restriccion": "Sin restricciones",
      ...
  }
  ```

- **Ejemplo de uso**:
  ```python
  legal_data = {
      "id_alumno": 1,
      "apellido_legal": "Gomez",
      "tipo_documento_legal": "DNI",
      "numero_documento_legal": 12345678,
      "nombre_legal": "Carlos",
      "restriccion": "Sin restricciones",
      ...
  }
  register_legal_data(legal_data)
  ```

### Función `register_inscription`

Registra una inscripción del alumno, incluyendo tipo de inscripción, turno, jornada, y si es inclusiva.

- **Parámetros**:
  - `inscription_data` (dict): Diccionario con los detalles de la inscripción.

- **Estructura de `inscription_data`**:
  ```python
  {
      "id_alumno": 1,
      "tipo_inscripcion": "Ciclo Básico",
      "orientacion": "Ciencias Sociales",
      "anio": 2024,
      "turno": "Mañana",
      "jornada": "Completa",
      "condicion_inscripcion": "Ingresante",
      "inclusivo": True,
      "asistente_externo": False,
      "escuela_contraturno": False,
      "maestria_inclusiva": False
  }
  ```

- **Ejemplo de uso**:
  ```python
  inscription_data = {
      "id_alumno": 1,
      "tipo_inscripcion": "Ciclo Básico",
      "orientacion": "Ciencias Sociales",
      "anio": 2024,
      "turno": "Mañana",
      "jornada": "Completa",
      "condicion_inscripcion": "Ingresante",
      "inclusivo": True,
      ...
  }
  register_inscription(inscription_data)
  ```

## Ejemplo de Uso

A continuación, te mostramos un ejemplo de cómo usar `Elbase.py` para crear la base de datos, y luego registrar un alumno, su tutor, sus datos legales, y su inscripción.

```python
from Elbase import create_database, register_student_and_tutor, register_legal_data, register_inscription

# 1. Crear la base de datos
create_database("./database/escuela.db")

# 2. Datos del alumno
student_data = {
    "nombre": "Carlos",
    "apellido": "Gomez",
    "dni": 12345678,
    "fecha_nacimiento": "2005-08-15",
    "genero": "Masculino",
    "nacionalidad": "Argentina",
    ...
}

# 3. Datos del tutor
tutor_data = {
    "nombre": "Ana",
    "apellido": "Perez",
    "dni": 87654321,
    "telefono": 123456789,
    "parentezco": "Madre",
    ...
}

# 4. Registrar alumno y tutor
register_student_and_tutor(student_data, tutor_data)

# 5. Datos legales del alumno
legal_data = {
    "id_alumno": 1,
    "apellido_legal": "Gomez",
    "tipo_documento_legal": "DNI",
    "numero_documento_legal": 12345678,
    "nombre_legal": "Carlos",
    "

restriccion": "Sin restricciones",
    ...
}

# 6. Registrar datos legales
register_legal_data(legal_data)

# 7. Datos de inscripción del alumno
inscription_data = {
    "id_alumno": 1,
    "tipo_inscripcion": "Ciclo Básico",
    "orientacion": "Ciencias Sociales",
    "anio": 2024,
    "turno": "Mañana",
    "jornada": "Completa",
    "condicion_inscripcion": "Ingresante",
    "inclusivo": True,
    ...
}

# 8. Registrar inscripción
register_inscription(inscription_data)
```

Este archivo `Elbase.py` y sus funciones te permiten gestionar toda la información educativa de los alumnos, tutores y detalles legales en una base de datos estructurada de manera eficiente y accesible para futuras consultas y análisis.