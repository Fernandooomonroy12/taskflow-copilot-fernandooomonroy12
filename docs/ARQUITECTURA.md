# Arquitectura de TaskFlow

Esta guía presenta cómo se organiza TaskFlow y sigue una petición de creación de tarea desde HTTP hasta la persistencia. La aplicación arranca en `src/main/java/com/taskflow/TaskflowApiApplication.java`; el código principal está bajo `com.taskflow` y se divide en capas con responsabilidades diferenciadas.

## Capas y paquetes

- `controller`: frontera HTTP. `TaskController`, `ProjectController`, `AuthController` e `InfoController` reciben solicitudes, extraen parámetros y delegan el trabajo. Devuelven DTOs, no entidades. Sus archivos son `src/main/java/com/taskflow/controller/TaskController.java`, `src/main/java/com/taskflow/controller/ProjectController.java`, `src/main/java/com/taskflow/controller/AuthController.java` y `src/main/java/com/taskflow/controller/InfoController.java`.
- `service`: coordina los casos de uso y la interacción con repositorios. `TaskService`, `ProjectService` y `AuthService` son los servicios principales; `JpaUserDetailsService` adapta los usuarios de la base al contrato de Spring Security. `ReportService` prepara reportes y `TaskOrders` concentra el orden de tareas. Están en `src/main/java/com/taskflow/service/TaskService.java`, `src/main/java/com/taskflow/service/ProjectService.java`, `src/main/java/com/taskflow/service/AuthService.java`, `src/main/java/com/taskflow/service/JpaUserDetailsService.java`, `src/main/java/com/taskflow/service/ReportService.java` y `src/main/java/com/taskflow/service/TaskOrders.java`.
- `model`: entidades JPA y comportamiento del dominio. `Task`, `Project` y `User` representan las entidades; `TaskStatus`, `Priority` y `Role` son enumeraciones. Sus archivos son `src/main/java/com/taskflow/model/Task.java`, `src/main/java/com/taskflow/model/Project.java`, `src/main/java/com/taskflow/model/User.java`, `src/main/java/com/taskflow/model/TaskStatus.java`, `src/main/java/com/taskflow/model/Priority.java` y `src/main/java/com/taskflow/model/Role.java`.
- `dto`: contratos de entrada y salida HTTP, incluidos `TaskRequest` y `TaskResponse`, en `src/main/java/com/taskflow/dto/TaskRequest.java` y `src/main/java/com/taskflow/dto/TaskResponse.java`. Los DTOs limitan los datos que la API acepta y expone.
- `mapper`: conversiones manuales entre DTOs y entidades. `TaskMapper` transforma solicitudes y resultados de tareas; está en `src/main/java/com/taskflow/mapper/TaskMapper.java`.
- `repository`: interfaces Spring Data JPA para consultar y guardar entidades. `TaskRepository`, `ProjectRepository` y `UserRepository` están en `src/main/java/com/taskflow/repository/TaskRepository.java`, `src/main/java/com/taskflow/repository/ProjectRepository.java` y `src/main/java/com/taskflow/repository/UserRepository.java`.
- `security`: autenticación JWT y autorización basada en datos. `JwtAuthenticationFilter`, `JwtService` y `ProjectSecurity` están en `src/main/java/com/taskflow/security/JwtAuthenticationFilter.java`, `src/main/java/com/taskflow/security/JwtService.java` y `src/main/java/com/taskflow/security/ProjectSecurity.java`.
- `config`: configuración de Spring Security, OpenAPI y datos iniciales. Incluye `SecurityConfig`, `OpenApiConfig` y `DataSeeder`, en `src/main/java/com/taskflow/config/SecurityConfig.java`, `src/main/java/com/taskflow/config/OpenApiConfig.java` y `src/main/java/com/taskflow/config/DataSeeder.java`.
- `exception` y `advice`: excepciones de aplicación y su conversión a respuestas HTTP. `ProjectNotFoundException`, `TaskNotFoundException`, `TaskStateException`, `TaskValidationException` y `UsernameAlreadyExistsException` están, respectivamente, en `src/main/java/com/taskflow/exception/ProjectNotFoundException.java`, `src/main/java/com/taskflow/exception/TaskNotFoundException.java`, `src/main/java/com/taskflow/exception/TaskStateException.java`, `src/main/java/com/taskflow/exception/TaskValidationException.java` y `src/main/java/com/taskflow/exception/UsernameAlreadyExistsException.java`. `GlobalExceptionHandler`, en `src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`, produce respuestas uniformes para los errores conocidos.

El flujo general es `controller` → `service` → `repository` → base de datos. El `model` contiene las entidades y reglas que les corresponden; los mappers mantienen DTOs y entidades separados.

## Recorrido de `POST /projects/{projectId}/tasks`

1. **Entrada HTTP y validación del cuerpo.** Spring enruta la petición a `TaskController.createTask` en `src/main/java/com/taskflow/controller/TaskController.java`. El `projectId` viene de la ruta y el cuerpo se deserializa como `TaskRequest`. La anotación `@Valid` aplica las restricciones de Bean Validation declaradas en `src/main/java/com/taskflow/dto/TaskRequest.java`: el título debe estar presente y tener entre 3 y 120 caracteres, y la prioridad es obligatoria. Si falla esta validación, `GlobalExceptionHandler` responde 400; el servicio no llega a ejecutarse.

2. **Comprobación del proyecto.** Antes de crear la tarea, `TaskController` llama a `ProjectService.buscarPorId(projectId)`. `ProjectService` consulta `ProjectRepository.findById`; si el resultado está vacío, el controlador lanza `ProjectNotFoundException` y `GlobalExceptionHandler` responde 404. La comprobación ocurre antes de guardar la tarea, y `TaskService` no depende del servicio ni repositorio de proyectos.

3. **Creación del objeto de dominio.** Si el proyecto existe, el controlador llama a `TaskService.crear(request, projectId)`. El servicio delega la conversión a `TaskMapper.aEntidadNueva`, que pasa al `projectId` de la ruta —no a un identificador suministrado en el cuerpo— y llama a `Task.crear`. Esta fábrica inicia la tarea en `TODO` y valida las reglas de creación: título válido, proyecto asociado y fecha límite no pasada. `TaskRequest` no permite al cliente establecer el estado ni el proyecto.

4. **Persistencia.** `TaskService` entrega la nueva entidad a `TaskRepository.save`. `TaskRepository` extiende `JpaRepository<Task, Long>`; Spring Data JPA proporciona la implementación en tiempo de ejecución. Hibernate convierte la entidad `Task` en una fila de la tabla `tasks`. El identificador se genera en la base de datos, y `projectId` se guarda como `project_id`.

5. **Respuesta.** El repositorio devuelve la entidad persistida con su identificador. `TaskMapper.aResponse` la convierte a `TaskResponse`; `TaskController` responde `201 Created`, incluye `Location` apuntando a `/tasks/{id}` y devuelve el DTO en el cuerpo. La entidad JPA no cruza la frontera HTTP.

Los errores siguen el mismo recorrido de vuelta a HTTP: `TaskValidationException` al crear se convierte en 400, una petición inválida por Bean Validation también en 400, y un proyecto ausente en 404 mediante `GlobalExceptionHandler`.

## Dónde viven las reglas de negocio

Las reglas propias de una entidad viven junto a sus datos, principalmente en `Task`, no en el controlador. `Task.crear` establece el estado inicial `TODO` y rechaza fechas pasadas; el constructor de rehidratación valida las invariantes del título y del proyecto, pero permite volver a cargar tareas cuya fecha ya venció. `Task.estaVencida` determina si una tarea está vencida. `Task.setStatus` impide pasar a `DONE` sin responsable.

`TaskService` coordina esas reglas con la persistencia: crea mediante el mapper, carga entidades y guarda cambios. Al cambiar el estado, traduce la `TaskValidationException` de `Task.setStatus` a `TaskStateException`, que `GlobalExceptionHandler` convierte en 422. La validación de forma del request permanece en `TaskRequest`; así se distingue un cuerpo mal formado (400) de una transición que viola el estado del dominio (422).

La existencia del proyecto para esta operación se comprueba en el controlador usando `ProjectService`. Otras reglas que requieren coordinación o contexto viven en el servicio correspondiente. Por ejemplo, el permiso de borrar un proyecto se aplica con `@PreAuthorize` en `ProjectController` y `ProjectSecurity`, no se confunde con la regla de propiedad de una tarea.

## Seguridad con JWT

`SecurityConfig`, en `src/main/java/com/taskflow/config/SecurityConfig.java`, configura Spring Security sin sesiones (`STATELESS`). Permite sin autenticación `/auth/**`, `/info`, la documentación OpenAPI, la consola H2 y las rutas GET de recursos estáticos indicadas en la configuración; las demás solicitudes requieren autenticación. Por tanto, `POST /projects/{projectId}/tasks` requiere token.

El cliente obtiene un token con `POST /auth/login` y lo envía en `Authorization: Bearer <token>`. `AuthService.login` delega la verificación de credenciales en `AuthenticationManager`, que consulta los datos mediante `JpaUserDetailsService` y valida la contraseña con BCrypt. Si las credenciales son correctas, `JwtService` genera un token firmado cuyo sujeto es el nombre de usuario y que incluye una fecha de expiración.

En cada petición, `JwtAuthenticationFilter` busca el encabezado Bearer antes de que la solicitud llegue al controlador. `JwtService` verifica la firma y la vigencia; el filtro carga los detalles y roles del usuario y establece la autenticación en el contexto de Spring Security. Un token inválido o expirado produce 401. Sin token, las rutas públicas continúan y las protegidas responden 401; un usuario autenticado sin permiso recibe 403.

La autorización que depende del dueño del proyecto es adicional a la autenticación: `ProjectController.deleteProject` usa `@PreAuthorize` y el bean `ProjectSecurity` para permitir al dueño o a un `ADMIN`. No se aplica esa regla al endpoint de creación de tareas descrito arriba.

## Organización de los tests

Los tests están en `src/test/java/com/taskflow/` y se agrupan por alcance:

- `unit`: pruebas sin contexto Spring, con JUnit y Mockito. `src/test/java/com/taskflow/unit/TaskServiceTest.java` comprueba la coordinación del servicio con el repositorio simulado; `src/test/java/com/taskflow/unit/TaskValidationTest.java` prueba reglas de creación de `Task`.
- `slice`: pruebas enfocadas en una capa. `src/test/java/com/taskflow/slice/TaskControllerTest.java` usa `@WebMvcTest` y `MockMvc` para rutas, validación y respuestas HTTP, con servicios simulados. `src/test/java/com/taskflow/slice/TaskRepositoryTest.java` usa `@DataJpaTest` para probar consultas y mapeo JPA con H2.
- `integration`: pruebas con contexto Spring y componentes conectados. `src/test/java/com/taskflow/integration/FlujoCompletoE2ETest.java` recorre registro, login, creación y lectura con `MockMvc`; `src/test/java/com/taskflow/integration/SecurityRulesTest.java` verifica el filtro JWT y las respuestas 401/403. `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java` prueba el repositorio contra PostgreSQL con Testcontainers y requiere Docker; está condicionada a la propiedad `docker.tests`.

La suite habitual se ejecuta desde la raíz con `mvn -q test`. Las pruebas de integración con Testcontainers no forman parte de esa ejecución normal y no deben activarse si no se dispone de Docker.
