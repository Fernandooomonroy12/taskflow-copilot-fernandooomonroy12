# Prueba directa del servidor MCP TaskFlow

El CLI de Copilot no completó sus llamadas MCP. Para validar el servidor propio, se invocó directamente su transporte MCP stdio; se registran los resultados reales.

```text
[listar_tareas_vencidas] {}
[{"id":7,"title":"Corregir bug de fechas","description":"Zona horaria en el cliente","status":"IN_PROGRESS","priority":"LOW","projectId":2,"assigneeId":2,"dueDate":"2026-12-06"}]

[listar_proyectos] {}
[{"id":1,"name":"Plataforma TaskFlow","description":"El backend REST de TaskFlow","ownerId":1,"createdAt":"2026-11-07"},{"id":2,"name":"App Móvil","description":"Cliente móvil que consume la API","ownerId":2,"createdAt":"2026-11-17"},{"id":3,"name":"Migración Legacy","description":"Aún sin tareas cargadas","ownerId":1,"createdAt":"2026-12-02"}]

[crear_tarea] {"projectId": 2, "title": "Probar el servidor MCP propio", "description": "Tarea de validación del servidor MCP local.", "priority": "MED", "dueDate": "2027-01-29"}
{"id":11,"title":"Probar el servidor MCP propio","description":"Tarea de validación del servidor MCP local.","status":"TODO","priority":"MED","projectId":2,"assigneeId":null,"dueDate":"2027-01-29"}
```
