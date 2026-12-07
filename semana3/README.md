# Proyecto final · Semana 3 · GitHub Copilot

**Alumno:** Fernando Monroy · **Usuario de GitHub:** `Fernandooomonroy12`

## 1. Qué construí

| | Feature | Especificación |
|---|---|---|
| [x] | `GET /tasks/search?q=` — buscar tareas por título | [`specs/search.md`](../specs/search.md) |

## 2. El pull request

- **URL del PR:** [#5 — búsqueda de tareas por título](https://github.com/Fernandooomonroy12/taskflow-copilot-fernandooomonroy12/pull/5) (abierta, con revisión final de Copilot).
- **Commit del merge en `main`:** no aplica; la guía entrega la feature como pull request y queda sin fusionar.
- **Copilot code review:** 1 observación corregida; revisión final: aprobación recomendada, cero problemas abiertos.

## 3. Cómo lo hice

| Paso | Qué hice | Evidencia |
|---|---|---|
| Rama y spec | Creé `feature/search` y copié la especificación de la academia a `specs/search.md`. | `git log --oneline main..feature/search` |
| Implementación | Ejecuté `/crear-endpoint-taskflow` con GPT-6 Luna. Implementó el endpoint y los tests nuevos. | [`sesion-implementacion.md`](sesion-implementacion.md) · [`implementacion-usage.json`](implementacion-usage.json) |
| Revisión | El agente `revisor` revisó `proyecto-final.diff` en dos pasadas. | [`revision.md`](revision.md) · [`revision-final.md`](revision-final.md) |
| Tests | `mvn -q test`: 84 pruebas, 0 fallos, 0 errores. | [`maven-tests.txt`](maven-tests.txt) |
| Comprobación REST | La app real pasó los casos previos y los seis casos de `search`; el script la apagó al terminar. | [`verificacion-rest.txt`](verificacion-rest.txt) |
| Code review | Copilot detectó que el verificador podía aceptar `{}` o `null` como lista vacía. Corregí la comprobación con el JSON original; la segunda revisión reportó cero problemas abiertos. | [`revision-copilot.md`](revision-copilot.md) · [PR #5](https://github.com/Fernandooomonroy12/taskflow-copilot-fernandooomonroy12/pull/5) |

## 4. Qué hizo el agente y qué corregí yo

| # | Qué hizo mal el agente (archivo) | Quién lo detectó | Cómo quedó corregido |
|---|---|---|---|
| 1 | El primer test slice simulaba `List<TaskResponse>` aunque el servicio devuelve `List<Task>`. | Maven, durante `testCompile`. | Copilot cambió el test para usar tareas reales; la ejecución completa pasó. |
| 2 | La verificación `anyString()` no detectaba una posible llamada al repositorio con argumento `null`. | Agente `revisor`. | Cambié la aserción a `verifyNoInteractions(repository)` y repetí las 84 pruebas. |
| 3 | El revisor marcó `specs/search.md` y `.vscode/mcp.json` como fuera de alcance. | Agente `revisor`; lo contrasté con los materiales del viernes. | Falso positivo: la plantilla de entrega pide copiar la spec a `specs/<feature>.md`; el material del día 5 incluye `.vscode/mcp.json` para que VS Code cargue los servidores MCP. Conservé ambos. |
| 4 | El caso REST de `q=zzz` podía aceptar `{}` o `null` como si fueran una lista vacía. | Copilot code review. | Cambié ese caso para conservar el cuerpo JSON original y exigir un arreglo vacío `[]`; repetí REST y pasó `14/14`. |

**Lo que el agente hizo bien a la primera:** la lógica usa `findByTitleContainingIgnoreCase`, recorta `q`, valida el parámetro con `TaskValidationException`, ordena con `TaskOrders.POR_TITULO` y mapea las entidades con `TaskMapper.aResponse`.

## 5. Comprobaciones REST

```text
Repositorio: /Users/fernandomonroy/taskflow-copilot-fernandooomonroy12
URL de la app: http://127.0.0.1:8080
Empaquetando con Maven (mvn -q package -DskipTests), tarda unos segundos...
App arrancando (PID 18490). Esperando a que /info responda...
App lista en 4 s.
[OK]    GET /tasks/overdue devuelve solo la tarea 7
[OK]    GET /tasks/unassigned devuelve las tareas 4 y 6
[OK]    GET /projects/1/summary
[OK]    GET /projects/2/summary
[OK]    GET /projects/3/summary
[OK]    GET /projects/99/summary responde 404
[OK]    GET /projects/1/summary sin token responde 401
[OK]    GET /tasks/search?q=api devuelve 9 y 5, en ese orden
[OK]    GET /tasks/search?q=API devuelve lo mismo (no distingue mayúsculas)
[OK]    GET /tasks/search?q=zzz devuelve 200 con []
[OK]    GET /tasks/search?q=(espacios) responde 400 con el mensaje de la spec
[OK]    GET /tasks/search sin q responde 400 con el mensaje de la spec
[OK]    GET /tasks/search sin token responde 401
App detenida (PID 18490).
[OK]    App apagada: el puerto 8080 ya no responde
RESULTADO: 14/14 OK
```

## 6. Créditos de la semana

| Qué | AI credits |
|---|---:|
| Usados en diciembre según github.com | Pendiente de consultar en Billing |
| Implementación con la skill | 0.95 |
| Revisiones del agente `revisor` (dos pasadas) | 1.45 |
| Correcciones del PF-4 y del PF-6 | 0.00 |
