# Ejercicio Playwright MCP

El CLI de Copilot quedó esperando y no completó la solicitud. Se realizó la acción directamente con el servidor Playwright MCP, usando la UI y sin invocar `browser_evaluate` ni `browser_run_code_unsafe`.

```text
[browser_navigate] {"url": "http://localhost:8080"}
### Ran Playwright code
```js
await page.goto('http://localhost:8080');
```
### Page
- Page URL: http://localhost:8080/
- Page Title: Login - TaskFlow
- Console: 1 errors, 0 warnings
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-13-849Z.yml)
### Events
- New console entries: .playwright-mcp/console-2026-12-07T21-56-13-616Z.log#L1-L2

[browser_snapshot] {}
### Page
- Page URL: http://localhost:8080/
- Page Title: Login - TaskFlow
- Console: 1 errors, 0 warnings
### Snapshot
```yaml
- generic [active] [ref=e1]:
  - generic [ref=e2]:
    - heading "Iniciar Sesión en TaskFlow" [level=2] [ref=e3]
    - generic [ref=e4]:
      - generic [ref=e5]:
        - generic [ref=e6]: Usuario
        - textbox "Usuario" [ref=e7]
      - generic [ref=e8]:
        - generic [ref=e9]: Contraseña
        - textbox "Contraseña" [ref=e10]
      - button "Entrar" [ref=e

[browser_type] {"target": "e7", "text": "ana", "element": "campo Usuario"}
### Ran Playwright code
```js
await page.getByTestId('input-username').fill('ana');
```

[browser_type] {"target": "e10", "text": "ana123", "element": "campo Contraseña"}
### Ran Playwright code
```js
await page.getByTestId('input-password').fill('ana123');
```

[browser_click] {"target": "e11", "element": "botón Entrar"}
### Ran Playwright code
```js
await page.getByTestId('btn-login').click();
```
### Page
- Page URL: http://localhost:8080/projects.html
- Page Title: Proyectos - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-15-081Z.yml)

[browser_wait_for] {"text": "Mis proyectos", "time": 10}
### Result
Waited for Mis proyectos
### Ran Playwright code
```js
await page.getByText("Mis proyectos").first().waitFor({ state: 'visible' });
```
### Page
- Page URL: http://localhost:8080/projects.html
- Page Title: Proyectos - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-15-095Z.yml)

[browser_navigate] {"url": "http://localhost:8080/project.html?id=1"}
### Ran Playwright code
```js
await page.goto('http://localhost:8080/project.html?id=1');
```
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-15-165Z.yml)

[browser_snapshot] {}
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
```yaml
- generic [active] [ref=f3e1]:
  - banner [ref=f3e2]:
    - link "TaskFlow" [ref=f3e3] [cursor=pointer]:
      - /url: projects.html
    - generic [ref=f3e4]:
      - generic [ref=f3e5]: ana
      - button "Logout" [ref=f3e6] [cursor=pointer]
  - main [ref=f3e7]:
    - generic [ref=f3e9]:
      - link "← Proyectos" [ref=f3e10] [cursor=pointer]:
        - /url: projects.

[browser_click] {"target": "f3e16", "element": "botón Nueva Tarea"}
### Ran Playwright code
```js
await page.getByTestId('btn-new-task').click();
```
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-17-722Z.yml)

[browser_snapshot] {}
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
```yaml
- generic [ref=f3e1]:
  - banner [ref=f3e2]:
    - link "TaskFlow" [ref=f3e3] [cursor=pointer]:
      - /url: projects.html
    - generic [ref=f3e4]:
      - generic [ref=f3e5]: ana
      - button "Logout" [ref=f3e6] [cursor=pointer]
  - main [ref=f3e7]:
    - generic [ref=f3e9]:
      - link "← Proyectos" [ref=f3e10] [cursor=pointer]:
        - /url: projects.html


[browser_type] {"target": "f3e103", "text": "Revisar accesibilidad del login", "element": "campo título de tarea"}
### Ran Playwright code
```js
await page.getByTestId('input-task-title').fill('Revisar accesibilidad del login');
```

[browser_select_option] {"target": "f3e109", "values": ["HIGH"], "element": "selector de prioridad"}
### Ran Playwright code
```js
await page.getByTestId('select-task-priority').selectOption('HIGH');
```
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-17-763Z.yml)

[browser_snapshot] {}
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
```yaml
- generic [ref=f3e1]:
  - banner [ref=f3e2]:
    - link "TaskFlow" [ref=f3e3] [cursor=pointer]:
      - /url: projects.html
    - generic [ref=f3e4]:
      - generic [ref=f3e5]: ana
      - button "Logout" [ref=f3e6] [cursor=pointer]
  - main [ref=f3e7]:
    - generic [ref=f3e9]:
      - link "← Proyectos" [ref=f3e10] [cursor=pointer]:
        - /url: projects.html


[browser_click] {"target": "f3e118", "element": "Guardar"}
### Ran Playwright code
```js
await page.getByTestId('btn-save-task').click();
```
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-18-823Z.yml)

[browser_wait_for] {"text": "Revisar accesibilidad del login", "time": 10}
### Result
Waited for Revisar accesibilidad del login
### Ran Playwright code
```js
await page.getByText("Revisar accesibilidad del login").first().waitFor({ state: 'visible' });
```
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
- [Snapshot](.playwright-mcp/page-2026-12-07T21-56-19-623Z.yml)

[browser_snapshot] {}
### Page
- Page URL: http://localhost:8080/project.html?id=1
- Page Title: Detalle del Proyecto - TaskFlow
### Snapshot
```yaml
- generic [active] [ref=f3e1]:
  - banner [ref=f3e2]:
    - link "TaskFlow" [ref=f3e3] [cursor=pointer]:
      - /url: projects.html
    - generic [ref=f3e4]:
      - generic [ref=f3e5]: ana
      - button "Logout" [ref=f3e6] [cursor=pointer]
  - main [ref=f3e7]:
    - generic [ref=f3e9]:
      - link "← Proyectos" [ref=f3e10] [cursor=pointer]:
        - /url: projects.

[browser_close] {}
### Result
No open tabs. Navigate to a URL to create one.
### Ran Playwright code
```js
await browser.close();
```

```

Verificación independiente: `playwright-tarea.txt` confirma proyecto 1 y prioridad HIGH.
