### Documentación de la Base de Datos para Gestión Escolar

Este proyecto utiliza una base de datos SQLite para gestionar la información de alumnos, tutores, cursos, calificaciones y otros elementos administrativos. A continuación, se detallan las tablas principales y las funciones relacionadas que permiten registrar, actualizar y consultar información en la base de datos.

---

## Estructura de la Base de Datos

### 1. **Tabla `Alumno`**

Registra la información de los estudiantes. Incluye datos personales y administrativos.
- **Columnas:**
  - `IdAlumno`: Identificador único del alumno.
  - `IdTutor`: Identificador del tutor asociado.
  - `Nombre`, `Apellido`: Nombre y apellido del alumno.
  - `DNI`, `CUIL`: Documentación del alumno (DNI y CUIL).
  - `FechaDeNacimiento`: Fecha de nacimiento.
  - `Genero`, `Nacionalidad`: Identidad de género y nacionalidad.
  - `ProvinciaNacimiento`, `Distrito`, `Localidad`, `Calle`, `NumeroCalle`, `Piso`, `Torre`, `Depto`: Información de lugar de nacimiento y dirección actual.
  - `Telefono`, `TelefonoCelular`: Contactos telefónicos.
  - `Activo`: Estado de actividad del alumno en el sistema.
  - `FechaCreacion`: Fecha de creación del registro.

### 2. **Tabla `Tutor`**

Guarda información del tutor o responsable de cada alumno.
- **Columnas:**
  - `IdTutor`: Identificador único del tutor.
  - `Nombre`, `Apellido`: Nombre y apellido del tutor.
  - `DNI`, `Telefono`: Información de contacto.
  - `Parentezco`: Relación del tutor con el alumno.

### 3. **Tabla `Curso`**

Almacena la información de los cursos ofrecidos.
- **Columnas:**
  - `IdCurso`: Identificador único del curso.
  - `Nombre`, `Turno`: Nombre del curso y turno (ej. Mañana, Tarde).
  - `Activo`: Estado de actividad del curso.
  - `FechaCreacion`: Fecha de creación del curso.
  - `IdOrientacion`: Referencia a la orientación académica del curso.

### 4. **Tabla `Calificador`, `LibroMatriz`, `Materia`, `MatriculaEncabezado`, `MatriculaDetalle`, `Orientacion`, `Users`, `Rangos`**

Contienen información adicional y administrativa, como materias, calificaciones, matrículas, orientaciones y usuarios.

---

## Funciones de Gestión

### `create_database(path: str) -> None`
Crea todas las tablas necesarias en la base de datos, si no existen. Configura las relaciones entre ellas mediante claves foráneas para garantizar la integridad de los datos.

### `register_student(...) -> str`
Registra un nuevo alumno en el sistema con toda la información proporcionada en el formulario de inscripción. Si el tutor no está registrado, también lo añade a la base de datos.

### `register_user(user_name: str, password: str, email: str, rango: str) -> str`
Registra un nuevo usuario en el sistema (e.g., Administrador o Preceptor) con contraseña encriptada. Verifica que el correo electrónico y el rango sean válidos.

### `create_course(...) -> str`
Permite registrar un nuevo curso en la base de datos, si no existe uno con el mismo nombre y turno. 

### `get_all_courses() -> list`
Obtiene una lista de todos los cursos, retornando el `IdCurso`, `Nombre`, `Turno`, `Activo`, y `FechaCreacion` de cada curso.

---

## Ejemplo de Uso

Para crear y gestionar la base de datos, ejecuta el siguiente código en la raíz del proyecto:
```python
# Configuración inicial de la base de datos
create_database('./database/escuela.db')

# Ejemplo de registro de usuario
print(register_user('Admin', 'password123', 'admin@example.com', 'Admin'))

# Ejemplo de registro de alumno
print(register_student('Juan', 'Pérez', 12345678, '2005-10-15', 'Calle Falsa 123', True, 'Carlos', 'Pérez', 87654321, 5551234, 'Padre', 20123456789, 'Masculino', 'Argentina', 'Buenos Aires', 'La Plata', 'Barrio Centro', 'Avenida Principal', 123, 1, 'Torre A', 'Dpto 2', 5556789, 5559876))
```

