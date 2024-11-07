# Documentación de Tablas de la Base de Datos

Esta sección describe la estructura de las tablas en la base de datos relacionadas con la gestión de alumnos y tutores. Estas tablas almacenan información personal, académica y de contacto, facilitando la administración de datos en el sistema educativo.

## Tabla `Alumno`

La tabla `Alumno` contiene la información personal y de residencia de cada alumno, además de su relación con un tutor y otros detalles relevantes para la gestión académica.

### Estructura de la Tabla

| Columna                   | Tipo de Datos | Descripción                                                                                               |
|---------------------------|---------------|-----------------------------------------------------------------------------------------------------------|
| **IdAlumno**              | INTEGER       | Identificador único del alumno. Clave primaria autoincremental.                                           |
| **IdTutor**               | INTEGER       | Identificador del tutor relacionado. Clave foránea que hace referencia a `Tutor(IdTutor)`.                |
| **Nombre**                | TEXT          | Nombre del alumno.                                                                                        |
| **Apellido**              | TEXT          | Apellido del alumno.                                                                                      |
| **DNI**                   | INTEGER       | Documento Nacional de Identidad del alumno.                                                               |
| **EstadoDNI**             | TEXT          | Estado del DNI del alumno. Puede ser "Argentino", "Extranjero" o "En proceso".                            |
| **CUIL**                  | INTEGER       | Código Único de Identificación Laboral del alumno.                                                        |
| **FechaDeNacimiento**     | DATE          | Fecha de nacimiento del alumno.                                                                           |
| **Genero**                | TEXT          | Género del alumno.                                                                                        |
| **Nacionalidad**          | TEXT          | Nacionalidad del alumno.                                                                                  |
| **ProvinciaNacimiento**   | TEXT          | Provincia de nacimiento del alumno.                                                                       |
| **DistritoNacimiento**    | TEXT          | Distrito de nacimiento del alumno.                                                                        |
| **LocalidadNacimiento**   | TEXT          | Localidad de nacimiento del alumno.                                                                       |
| **CalleResidencia**       | TEXT          | Calle de residencia del alumno.                                                                           |
| **NumeroCalleResidencia** | INTEGER       | Número de la calle de residencia.                                                                         |
| **PisoResidencia**        | INTEGER       | Piso del domicilio del alumno (si corresponde).                                                           |
| **TorreResidencia**       | TEXT          | Torre de la residencia (si corresponde).                                                                  |
| **DeptoResidencia**       | TEXT          | Departamento de la residencia (si corresponde).                                                           |
| **EntreCalle1**           | TEXT          | Primera calle de referencia para la ubicación.                                                            |
| **EntreCalle2**           | TEXT          | Segunda calle de referencia para la ubicación.                                                            |
| **ProvinciaResidencia**   | TEXT          | Provincia de residencia del alumno.                                                                       |
| **DistritoResidencia**    | TEXT          | Distrito de residencia del alumno.                                                                        |
| **LocalidadResidencia**   | TEXT          | Localidad de residencia del alumno.                                                                       |
| **Telefono**              | INTEGER       | Teléfono fijo del alumno.                                                                                 |
| **TelefonoCelular**       | INTEGER       | Teléfono celular del alumno.                                                                              |
| **OtroDatoResidencia**    | TEXT          | Información adicional sobre la residencia.                                                                |
| **CPI**                   | BOOLEAN       | Indica si el alumno pertenece a un programa de inclusión (sí o no).                                       |
| **DocumentoExtranjero**   | TEXT          | Tipo de documento extranjero (si aplica).                                                                 |
| **Aborigen**              | BOOLEAN       | Indica si el alumno se identifica como aborigen (sí o no).                                                |
| **LenguaIndigena**        | BOOLEAN       | Indica si el alumno habla una lengua indígena (sí o no).                                                  |
| **OtraLenguaHogar**       | BOOLEAN       | Indica si se habla otra lengua en el hogar (sí o no).                                                     |
| **Transporte**            | TEXT          | Medio de transporte principal utilizado por el alumno.                                                    |
| **Activo**                | BOOLEAN       | Estado de actividad del alumno en el sistema (activo o inactivo).                                         |
| **FechaCreacion**         | DATETIME      | Fecha de creación del registro en la base de datos.                                                       |
| **Hermanos**              | INTEGER       | Número de hermanos del alumno.                                                                            |
| **Lenguaje**              | TEXT          | Lenguaje principal del alumno.                                                                            |
| **PercibeAUH**            | BOOLEAN       | Indica si el alumno percibe Asignación Universal por Hijo (sí o no).                                      |
| **PercibeProgresar**      | BOOLEAN       | Indica si el alumno percibe el programa Progresar (sí o no).                                              |
| **AsistenciaSalasMaternal** | BOOLEAN    | Indica si el alumno asistió a salas maternales.                                                           |
| **Asma, Cardiaco, Diabetes, Presion, Convulsiones, Quemaduras, Alergias, Oncohematologica, FaltaOrgano, Inmunodeficiencia, Fracturas, ProblemaVision, TraumatismoCraneal, ProblemaPie, Desmayos, DolorPecho, Mareo** | BOOLEAN | Campos de estado médico del alumno (sí o no para cada condición).                   |

> **Relaciones**: La columna `IdTutor` en `Alumno` está relacionada con `Tutor(IdTutor)`, lo cual establece una relación entre el alumno y su tutor.

---

## Tabla `Tutor`

La tabla `Tutor` almacena la información de los tutores, incluyendo sus datos de contacto y su relación con el alumno. Cada tutor puede estar asociado a uno o varios alumnos.

### Estructura de la Tabla

| Columna                 | Tipo de Datos   | Descripción                                                                                               |
|-------------------------|-----------------|-----------------------------------------------------------------------------------------------------------|
| **IdTutor**             | INTEGER         | Identificador único del tutor. Clave primaria autoincremental.                                            |
| **Nombre**              | TEXT            | Nombre del tutor.                                                                                         |
| **Apellido**            | TEXT            | Apellido del tutor.                                                                                       |
| **DNI**                 | INTEGER         | Documento Nacional de Identidad del tutor.                                                                |
| **EstadoDNI**           | TEXT            | Estado del DNI del tutor (`Argentino`, `Extranjero` o `En proceso`).                                      |
| **CUIL**                | INTEGER         | Código Único de Identificación Laboral del tutor.                                                         |
| **CorreoElectronico**   | TEXT            | Correo electrónico del tutor.                                                                             |
| **Telefono**            | INTEGER         | Teléfono fijo del tutor.                                                                                  |
| **TelefonoCelular**     | INTEGER         | Teléfono celular del tutor.                                                                               |
| **Calle**               | TEXT            | Calle de residencia del tutor.                                                                            |
| **NumeroCalle**         | INTEGER         | Número de la calle de residencia del tutor.                                                               |
| **Piso**                | INTEGER         | Piso de la residencia (si corresponde).                                                                   |
| **Torre**               | TEXT            | Torre de la residencia (si corresponde).                                                                  |
| **Depto**               | TEXT            | Departamento de la residencia (si corresponde).                                                           |
| **EntreCalle1**         | TEXT            | Primera calle de referencia para la ubicación.                                                            |
| **EntreCalle2**         | TEXT            | Segunda calle de referencia para la ubicación.                                                            |
| **Provincia**           | TEXT            | Provincia de residencia del tutor.                                                                        |
| **Distrito**            | TEXT            | Distrito de residencia del tutor.                                                                         |
| **Localidad**           | TEXT            | Localidad de residencia del tutor.                                                                        |
| **NivelEducacionMaximo** | TEXT          | Nivel educativo máximo alcanzado por el tutor.                                                            |
| **Completado**          | BOOLEAN         | Indica si el nivel educativo especificado está completado (sí o no).                                      |
| **Actividad**           | TEXT            | Actividad actual del tutor (por ejemplo, Trabaja, Estudia).                                               |
| **Parentezco**          | TEXT            | Relación del tutor con el alumno (por ejemplo, Madre, Padre, Tutor).                                      |
| **CPI, AsistenciaEducativa** | BOOLEAN   | Indica si participa en programas de inclusión o asistencia educativa.                                     |
| **CondicionActividad**  | TEXT            | Describe la condición de actividad del tutor.                                                             |

> **Relaciones**: La tabla `Tutor` está relacionada con `Alumno` a través de la columna `IdTutor`, que permite asociar a cada alumno con su tutor respectivo.

