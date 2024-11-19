
# Documentación para `Elbase.py`

El archivo `Elbase.py` es un módulo de Python que administra la base de datos de una escuela. Proporciona las estructuras y funciones necesarias para registrar y gestionar información de alumnos, tutores, usuarios y otros datos relacionados con el ámbito educativo.

## Tabla de Contenidos

1. [Estructura General](#estructura-general)  
2. [Configuración de la Base de Datos](#configuración-de-la-base-de-datos)  
3. [Funciones Principales](#funciones-principales)  
   - [Función enroll_student_in_course](#enroll_student_in_course)  
   - [Función register_user](#función-register_user)  
   - [Función register_student_and_tutor](#función-register_student_and_tutor)  
   - [Función register_legal_data](#función-register_legal_data)  
   - [Función register_inscription](#función-register_inscription)  
   - [Función get_user_property](#función-get_user_property)  
   - [Función create_course](#función-create_course)  
   - [Función get_all_courses](#función-get_all_courses)  
   - [Función get_curso_property](#función-get_curso_property)  
   - [Función get_total_cursos](#función-get_total_cursos)  
   - [Función asign_course](#función-asign_course)  
   - [Función get_course_with_least_students](#función-get_course_with_least_students)  
   - [Función obtain_course_details](#función-obtain_course_details)  
   - [Función delete_student_of_course](#función-delete_student_of_course)  
   - [Función get_student_data](#función-get_student_data)  
   - [Función obtain_student_count](#función-obtain_student_count)  

---

## Estructura General

Este archivo utiliza `sqlite3`, una biblioteca de Python para bases de datos SQL, y almacena datos en un archivo `.db` local. Se definen tablas como `Alumno`, `Tutor`, `Legal`, `Inscripcion`, entre otras, junto con las funciones que permiten registrar y consultar la información almacenada.

> **Nota:** Para usar este archivo en tu proyecto, asegúrate de tener Python y `sqlite3` instalados.

## Configuración de la Base de Datos

La función `create_database` inicializa la base de datos, creando las tablas necesarias si aún no existen. Se incluyen tablas como `Alumno`, `Tutor`, `Legal`, `Inscripcion`, y más.

```python
def create_database(path: str) -> None:
    """
    Crea la base de datos y las tablas necesarias para almacenar información sobre alumnos, tutores, inscripciones, datos legales y más.
    """
```

### Tablas

1. **Tabla `Alumno`**: Registra la información personal de los alumnos.
2. **Tabla `Tutor`**: Almacena los datos de contacto y la relación con los alumnos.
3. **Tabla `Legal`**: Contiene datos legales relevantes para los alumnos.
4. **Tabla `Inscripcion`**: Incluye detalles de inscripción del alumno en los cursos.
5. **Otras tablas**: `LibroMatriz`, `Calificador`, `Materia`, `MatriculaEncabezado`, `MatriculaDetalle`, `Curso`, `Users`, `Rangos`.

Cada tabla se configura con relaciones adecuadas para permitir un acceso y manipulación de datos coherente en el contexto escolar.

## Funciones Principales
---
### Función `enroll_student_in_course`

Inscribe a un alumno en un curso, verificando que el curso cumpla con las condiciones de año, turno y especialidad, y que no se haya superado el límite de estudiantes.

- **Parámetros**:
  - `student_id` (int): El identificador único del estudiante a inscribir.
  - `year` (int): El año en el que se realiza la inscripción al curso.
  - `turno` (str): El turno del curso (puede ser "mañana", "tarde" o "noche").
  - `specialty` (str): La especialidad del curso (por ejemplo, "Matemáticas", "Ciencias").

- **Retorno**: Un mensaje que indica si la inscripción fue exitosa o el motivo de fracaso, como no existir el alumno, no haber cursos disponibles o haber alcanzado el límite de alumnos en el curso.

- **Comportamiento**:
  - Verifica que el alumno exista en la base de datos.
  - Verifica que haya un curso activo con las condiciones de especialidad, turno y año proporcionados.
  - Asegura que el curso no haya alcanzado el máximo de 30 alumnos.
  - Inscribe al alumno en el curso si todas las condiciones se cumplen.

- **Ejemplo de uso**:
  ```python
  result = enroll_student_in_course(student_id=101, year=2024, turno="mañana", specialty="Matemáticas")
  print(result)  # "Alumno inscrito correctamente en el curso" o mensaje de error.
  ```
---
### Función `asign_course`

Asigna un alumno a un curso, asegurándose de que cumpla con las condiciones necesarias, como la existencia del curso y el alumno en la base de datos y que el curso no exceda su capacidad máxima.

- **Parámetros**:
  - `student_id` (int): ID único del alumno que se va a inscribir en el curso.
  - `course_id` (int): ID único del curso en el que se desea inscribir al alumno.

- **Retorno**: Un mensaje en texto indicando el éxito de la inscripción o una razón de error si el proceso falla.

- **Comportamiento**:
  - Verifica que ambos IDs, `student_id` y `course_id`, existan en la base de datos.
  - Comprueba que el curso no tenga más de 30 alumnos inscritos.
  - Evita duplicaciones, impidiendo inscribir a un alumno que ya esté registrado en el curso.

- **Ejemplo de uso**:
  ```python
  result = asign_course(student_id=15, course_id=3)
  print(result)  # "Alumno inscrito exitosamente en el curso" o mensaje de error.
  ```

---

### Función `get_student_data`

Recupera los datos completos de un alumno de la base de datos, con base en su ID.

- **Parámetros**:
  - `student_id` (int): ID único del alumno cuyo perfil se desea obtener.

- **Retorno**: Un diccionario con los datos del alumno, incluyendo su nombre, fecha de nacimiento, grado y cualquier otro detalle almacenado en la tabla `Alumno`.

- **Ejemplo de uso**:
  ```python
  student_data = get_student_data(student_id=15)
  print(student_data)
  # Ejemplo de salida:
  # {
  #     "id": 15,
  #     "nombre": "Juan Perez",
  #     "fecha_nacimiento": "2005-08-15",
  #     "grado": "3er año",
  #     "email": "juan.perez@escuela.com"
  # }
  ```

---
### Función `obtain_student_count`

Obtiene el número total de estudiantes registrados en la base de datos.

- **Descripción**:  
  Esta función se conecta a la base de datos SQLite y ejecuta una consulta para contar el número de entradas en la tabla `Alumno`. Es útil para obtener un resumen rápido de la cantidad total de estudiantes registrados.

- **Parámetros**:  
  - Ninguno.

- **Retorno**:  
  - `int`: El número total de estudiantes en la base de datos.  
  - `0`: En caso de error al conectarse a la base de datos o ejecutar la consulta.

- **Excepciones**:  
  - `sqlite3.Error`: Si ocurre un error al intentar conectarse o realizar la consulta.

- **Ejemplo de Uso**:  
  ```python
  student_count = obtain_student_count()
  print(f"Hay {student_count} estudiantes registrados.")
  ```
---
### Función `register_user`

Registra un nuevo usuario en la base de datos. Este usuario puede tener un rango específico, como "Admin" o "Preceptor".

- **Parámetros**:
  - `user_name` (str): Nombre del usuario.
  - `password` (str): Contraseña del usuario.
  - `email` (str): Correo electrónico del usuario.
  - `rango` (str): Rango del usuario.

- **Retorno**: Un mensaje indicando si el usuario fue registrado con éxito o si hubo un error.

- **Ejemplo de uso**:
  ```python
  register_user("JuanPerez", "miContraseñaSegura", "juanperez@escuela.com", "Admin")
  ```
---
### Función asign_course

Asigna un curso a un alumno si el curso tiene menos de 30 alumnos.

- **Parámetros**:
  - student_id (int): ID del alumno.
  - course_id (int): ID del curso.

- **Retorno**: Un mensaje indicando el éxito o fracaso de la asignación.

- **Ejemplo de uso**:
  ```python
  asign_course(1, 101)
  ```
---
### Función get_course_with_least_students

Obtiene el ID del curso con menos alumnos entre una lista de cursos.

- **Parámetros**:
  - course_ids (list): Lista de IDs de cursos a verificar.

- **Retorno**: Tupla con el ID del curso con menos alumnos y el número de alumnos en ese curso.

- **Ejemplo de uso**:
  ```python
  get_course_with_least_students([101, 102, 103])
  ```
---
### Función obtain_course_details

Recupera los detalles de un curso específico.

- **Parámetros**:
  - course_id (int): ID del curso.

- **Retorno**: Tupla con los detalles del curso o un mensaje de error.

- **Ejemplo de uso**:
  ```python
  obtain_course_details(101)
  ```
---
### Función delete_student_of_course

Elimina a un alumno de un curso específico.

- **Parámetros**:
  - student_id (int): ID del alumno.
  - course_id (int): ID del curso.

- **Retorno**: Un mensaje que indica el resultado de la eliminación.

- **Ejemplo de uso**:
  ```python
  delete_student_of_course(1, 101)
  ```
---
### Función `register_student_and_tutor`

Registra a un alumno y su tutor. Si el tutor ya existe, evita duplicados.

- **Parámetros**:
  - `student_data` (dict): Datos del alumno.
  - `tutor_data` (dict): Datos del tutor.

- **Estructura de `student_data`**:
  ```python
    {
    "nombre": "Carlos",
    "apellido": "Gomez",
    "dni": 12345678,
    "estado_dni": "Argentino",
    "cuil": 20345678901,
    "fecha_nacimiento": "2005-08-15",
    "genero": "Masculino",
    "nacionalidad": "Argentina",
    "provincia_nacimiento": "Buenos Aires",
    "distrito_nacimiento": "La Plata",
    "localidad_nacimiento": "La Plata",
    "calle_residencia": "Av. Principal",
    "numero_calle_residencia": 123,
    "piso_residencia": 2,
    "torre_residencia": "B",
    "depto_residencia": "3A",
    "entre_calle_1": "Calle A",
    "entre_calle_2": "Calle B",
    "provincia_residencia": "Buenos Aires",
    "distrito_residencia": "La Plata",
    "localidad_residencia": "La Plata",
    "telefono": 1123456789,
    "telefono_celular": 1198765432,
    "otro_dato_residencia": "Frente a la plaza",
    "cpi": True,
    "documento_extranjero": "Pasaporte",
    "aborigen": False,
    "lengua_indigena": False,
    "otra_lengua_hogar": True,
    "transporte": "Colectivo",
    "activo": True,
    "hermanos": 2,
    "percibe_auh": True,
    "percibe_progresar": False,
    "hijos": False,
    "asistencia_salas_maternal": False,
    "asma": False,
    "cardiaco": False,
    "diabetes": False,
    "presion": False,
    "convulsiones": False,
    "sanguineas": False,
    "quemaduras": False,
    "falta_organo": False,
    "oncohematologica": False,
    "inmunodeficiencia": False,
    "fracturas": True,
    "otro_problema_huesos": False,
    "traumatismo_craneal": False,
    "problema_piel": True,
    "desmayos": False,
    "dolor_pecho": False,
    "mareo": False,
    "mayor_cansancio": False,
    "palpitaciones": False,
    "dificultad_respirar": False,
    "sala_comun": False,
    "internacion_intensiva": False,
    "sala_comun_veces": 1,
    "internacion_intensiva_veces": 0,
    "sala_comun_diagnostico": "Fractura",
    "internacion_intensiva_diagnostico": "",
    "alergias": True,
    "medicamentos": False,
    "vacunas": True,
    "alimento": False,
    "picadura_insectos": False,
    "alergias_estacionales": True,
    "otras_alergias": False,
    "medicamentos_requirio_internacion": False,
    "vacunas_requirio_internacion": False,
    "alimento_requirio_internacion": False,
    "picadura_insectos_requirio_internacion": False,
    "alergias_estacionales_requirio_internacion": False,
    "otras_alergias_requirio_internacion": False,
    "disminucion_auditiva": False,
    "disminucion_visual": True,
    "medicacion_habitual": False,
    "operacion": False,
    "disminucion_auditiva_audifonos": False,
    "disminucion_visual_lentes": True,
    "medicacion_habitual_tipo": "",
    "motivo_operacion": "",
    "muerte_subita": False,
    "problemas_cardiacos": False,
    "tos_cronica": False,
    "celiaquia": False,
    "distrito_establecimiento": "La Plata",
    "nombre_establecimiento": "Escuela N° 1",
    "numero_establecimiento": 1,
    "sector_gestion": True,
    "clave_provincial": "12345",
    "cue": "123456789",
    "pais_establecimiento_procedencia": "Argentina",
    "provincia_establecimiento_procedencia": "Buenos Aires",
    "nivel_modalidad": "Primaria",
    "distrito_establecimiento_procedencia": "La Plata",
    "gestion_establecimiento_procedencia": True,
    "dependencia_establecimiento": False,
    "nombre_escuela_procedencia": "Escuela N° 2"
    }
  ```

- **Estructura de `tutor_data`**:
  ```python
    {
    "nombre": "Ana",
    "apellido": "Perez",
    "dni": 87654321,
    "estado_dni": "Argentino",
    "cuil": 20345678902,
    "correo": "ana.perez@dominio.com",
    "telefono": 1123456789,
    "telefono_celular": 1198765432,
    "calle": "Av. Principal",
    "numero_calle": 123,
    "piso": 2,
    "torre": "B",
    "depto": "3A",
    "entre_calle_1": "Calle A",
    "entre_calle_2": "Calle B",
    "provincia": "Buenos Aires",
    "distrito": "La Plata",
    "localidad": "La Plata",
    "nivel_educacion_maximo": "Universitario",
    "completado": True,
    "actividad": "Profesora",
    "parentezco": "Madre",
    "cpi": True,
    "asistencia_educativa": True,
    "condicion_actividad": "Activa"
    }

  ```

- **Retorno**: Un mensaje de éxito o error en caso de duplicado.

- **Ejemplo de uso**:
  ```python
  register_student_and_tutor(student_data, tutor_data)
  ```
---
### Función `register_legal_data`

Registra datos legales para un alumno.

- **Parámetros**:
  - `legal_data` (dict): Contiene los datos legales del alumno.

- **Estructura de `legal_data`**:
  ```python
    {
    "id_alumno": 1,
    "apellido_legal": "Gomez",
    "tipo_documento_legal": "DNI",
    "numero_documento_legal": 12345678,
    "nombre_legal": "Carlos",
    "restriccion": "Sin restricciones",
    "num_legajo": 1001,
    "num_matriz": 500,
    "num_folio": 250,
    "firma_responsable": "Ana Perez",
    "fecha_inscripcion": "2024-01-01",
    "aclaracion": "Ninguna",
    "firma_directivo": "Director"
    }

  ```

- **Retorno**: Un mensaje indicando si los datos legales fueron registrados correctamente.

- **Ejemplo de uso**:
  ```python
  register_legal_data(legal_data)
  ```
---
### Función `register_inscription`

Registra los datos de inscripción de un alumno en la base de datos.

- **Parámetros**:
  - `inscription_data` (dict): Detalles de la inscripción.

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
    "maestria_inclusiva": False,
    "escuela_especial": False,
    "escuela_contraturno_cec": False,
    "escuela_contraturno_cef": False,
    "escuela_contraturno_eee": False,
    "alimento_escolar": True
    }

  ```

- **Retorno**: Un mensaje de éxito tras registrar la inscripción.

- **Ejemplo de uso**:
  ```python
  register_inscription(inscription_data)
  ```
---
### Función `get_user_property`

Obtiene un campo específico de un usuario con una condición dada.

- **Parámetros**:
  - `property_name` (str): Nombre del campo a obtener.
  - `condition_value` (str): Valor que debe cumplir el campo condicional.
  - `condition_field` (str): Campo por el cual se filtra (por defecto es `'Email'`).

- **Retorno**: El valor de la propiedad o un mensaje de error.

- **Ejemplo de uso**:
  ```python
  get_user_property('NombreUser', 'juanperez@escuela.com', 'Email')
  ```
---
### Función `create_course`

Crea un nuevo curso en la base de datos.

- **Parámetros**:
  - `nombre` (str): Nombre del curso.
  - `turno` (str): Turno del curso.
  - `activo` (bool): Estado del curso (activo o inactivo).
  - `orientacion` (str): Orientación del curso.

- **Retorno**: Un mensaje de éxito o error en caso de duplicado.

- **Ejemplo de uso**:
  ```python
  create_course("Matemáticas", "Mañana", True, "Ciencias")
  ```
---
### Función `get_all_courses`

Obtiene todos los cursos registrados en la base de datos.

- **Retorno**: Lista de diccionarios con información de cada curso.

- **Ejemplo de uso**:
  ```python
  courses = get_all_courses()
  ```
---
### Función `get_curso_property`

Obtiene un campo específico de un curso con una condición dada.

- **Parámetros**:
  - `property_name` (str): Nombre de la propiedad del curso a obtener.
  - `condition_value` (str): Valor condicional.
  - `condition_field` (str): Campo para filtrar (por defecto `'IdCurso'`).

- **Retorno**: Valor de la propiedad o mensaje de error.

- **Ejemplo de uso**:
  ```python
  get_curso_property('Nombre', 1, 'IdCurso')
  ```
---
### Función `get_total_cursos`

Obtiene el número total de cursos registrados.

- **Retorno**: Entero con la cantidad de cursos.

- **Ejemplo de uso**:
  ```python
  total_courses = get_total_cursos()
  ```

## Ejemplo de Uso Completo

```python
from Elbase import create_database, register_user, register_student_and_tutor, register_legal_data, register_inscription, create_course

# 1. Crear la base de datos
create_database("./database/escuela.db")

# 2. Registrar un usuario
register_user("JuanPerez", "miContraseñaSegura", "juanperez@escuela.com", "Admin")

# 3. Datos del alumno
student_data = {
    "nombre": "Carlos",
    "apellido": "Gomez",
    "dni": 12345678,
    ...
}

# 4. Datos del tutor
tutor_data = {
    "nombre": "Ana",
    "apellido": "Perez",
    "dni": 87654321,
    ...
}

# 5. Registrar alumno y tutor
register_student_and_tutor(student_data, tutor_data)

# 6. Registrar datos legales del alumno
legal_data = {
    "id_alumno": 1,
    "apellido_legal": "Gomez",
    ...
}
register_legal_data(legal_data)

# 7. Registrar inscripción
inscription_data = {
    "id_alumno": 1,


    "tipo_inscripcion": "Ciclo Básico",
    ...
}
register_inscription(inscription_data)
```

Este archivo `Elbase.py` ofrece una estructura eficiente para gestionar información educativa en una base de datos, facilitando futuras consultas y mantenimiento de los datos.