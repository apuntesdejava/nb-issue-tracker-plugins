# Data Model: Conexión y consulta de issues (solo lectura)

**Feature**: [spec.md](./spec.md) · **Plan**: [plan.md](./plan.md) · **Firmas**: [contracts/api-spi.md](./contracts/api-spi.md)

El modelo tiene dos partes:

- **Modelo neutral**, en `issue-tracker-api`: lo que ven la UI y el core. Son tipos inmutables y
  no se persisten.
- **Modelo de configuración**, en `issue-tracker-core`: lo que se persiste, sin secretos.

## 1. Modelo neutral (en memoria)

| Entidad (spec) | Tipo | Campos principales | Reglas |
|----------------|------|--------------------|--------|
| Conexión (identidad) | `ConnectionId` | `value` (UUID) | Generado al crear la conexión; inmutable. |
| Repositorio / proyecto remoto | `IssueContainer` | `id`, `displayName`, `webUrl` | GitHub: `id = "owner/repo"`. Jira: `id = project key`. |
| Issue (resumen para lista) | `IssueSummary` | `key`, `title`, `status`, `labels`, `type?`, `priority?`, `assignees`, `updated`, `webUrl` | `type` y `priority` vacíos si el servidor no tiene la capacidad (FR-023). |
| Issue (detalle) | `IssueDetail` | `summary`, `author`, `created`, `description`, `comments`, `transitions` | `comments` en orden cronológico ascendente (FR-015). |
| Clave | `IssueKey` | `connectionId`, `containerId`, `localId`, `displayKey` | GitHub: `localId = "42"` y `displayKey = "owner/repo#42"`. Jira: `localId = displayKey = "PROJ-123"`. Única por conexión. |
| Estado | `Status` | `id`, `name`, `category` | `category` ∈ `TODO`, `IN_PROGRESS`, `DONE` (ver mapeo en [contracts/provider-mapping.md](./contracts/provider-mapping.md)). |
| Transición | `Transition` | `id`, `name`, `target: Status` | Solo informativa en esta spec (FR-016). |
| Comentario | `Comment` | `id`, `author`, `created`, `updated`, `body` | |
| Persona | `Person` | `id`, `displayName`, `login?` | `id` es el identificador estable del servidor (GitHub `id`, Jira `accountId` o `key`). |
| Etiqueta / tipo / prioridad | `Label`, `IssueType`, `Priority` | `name` (+ `id` en tipo y prioridad) | |
| Contenido enriquecido | `RichText` | `serverHtml?`, `plainText` | `serverHtml` **no está saneado**: la UI siempre lo pasa por `HtmlSanitizer` (core). |
| Consulta de issues | `IssueQuery` | `text?`, `status: StatusFilter`, `assignee: AssigneeFilter`, `container?`, `sort` | `assignee = ANY` exige `container` (FR-011b): validación en el constructor. |
| Página | `Page<T>` | `items`, `next?: PageToken` | `PageToken` opaco: cada proveedor guarda `nextPageToken`, `startAt` o un número de página. |
| Capacidades | `Capability` (enum) | `PRIORITY`, `ISSUE_TYPE`, `LABELS`, `TRANSITIONS`, `STATUS_FILTER`, `TEXT_SEARCH`, `ANY_ASSIGNEE`, `CONTAINER_FILTER` | Lo que no está en `capabilities()` se muestra como "no disponible" (FR-023). |

### Reglas de validación derivadas de la spec

- `IssueQuery`: `assignee == ANY && container.isEmpty()` → `IllegalArgumentException` (FR-011b).
  La UI deshabilita la opción antes de llegar a este caso.
- `IssueQuery.status` distinto de `AnyStatus`/`OpenOnly` solo se admite si la conexión declara
  `STATUS_FILTER`. La vista combinada solo usa `OpenOnly` (FR-011a).
- La vista inicial y la combinada usan `StatusFilter.OpenOnly` (category ≠ `DONE`) y
  `AssigneeFilter.ME`, ordenadas por `updated` descendente (FR-010).
- Orden (FR-014): `Sort` solo admite `UPDATED` y `CREATED`, que aplica el servidor. El orden por
  otras columnas es estado de la UI sobre los issues cargados, no forma parte de `IssueQuery`.
- `IssueSummary.webUrl` y `IssueDetail` son obligatorios: la acción "Abrir en el navegador" no
  puede fallar por falta de URL (FR-017).

### Ciclo de vida del estado de una conexión (en memoria, `ConnectionManager`)

```text
UNTESTED ──probar──▶ OK
   │                  │ 401 / token vencido
   │                  ▼
   └──probar fallo──▶ NEEDS_CREDENTIALS ──editar credenciales + probar OK──▶ OK
OK ──error de red/servidor──▶ OK (el error se muestra en la vista; el estado no cambia)
```

Solo `AuthenticationFailedException` cambia el estado a `NEEDS_CREDENTIALS` (edge case
"credenciales vencidas"). El resto de errores son transitorios.

## 2. Modelo de configuración (persistido, sin secretos)

| Entidad | Dónde | Campos | Reglas |
|---------|-------|--------|--------|
| `ConnectionSettings` | `NbPreferences` del módulo core, nodo `connections/<uuid>` | `id`, `providerId`, `displayName`, `webUrl`, `lastTest` (`OK`/`FAILED`/`NEVER` + fecha) | `displayName` único, sin distinguir mayúsculas (US6, esc. 6). `webUrl` normalizada (sin `/` final). |
| Credenciales | Keyring de NetBeans | Clave `com.apuntesdejava.nb.issuetracker/<uuid>/<fieldId>` → `char[]` | **Nunca** en preferencias (FR-007). Se borran al eliminar la conexión (US1, esc. 7). |
| `ProjectAssociation` | `ProjectUtils.getPreferences(project, …, true)` (compartible con el proyecto) | `connectionId`, `containerId` | Si `connectionId` no existe → asociación rota (US5, esc. 4). |
| Sugerencia rechazada | `ProjectUtils.getPreferences(project, …, false)` (privada) | `rejected = connectionId + containerId` | No se vuelve a sugerir lo mismo (US5, esc. 5). |
| `ViewState` | `NbPreferences` del módulo UI | `lastView = COMBINED \| connection:<uuid>` | Ausente la primera vez → `COMBINED` (FR-010). |
| CA importadas | `<userdir>/config/issue-tracker/certs/*.pem` | Certificado X.509 | Son públicas; se cargan en el `TrustManager` compuesto (R5). |

Los datos de issues (listas, detalles, comentarios) **no** aparecen en esta tabla: viven solo en
memoria (FR-029).
