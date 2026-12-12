# Contrato: mapeo de cada proveedor al modelo neutral

**Feature**: [../spec.md](../spec.md) · **Endpoints y fuentes**: [../research.md](../research.md) (R4)

Este documento define qué deben producir `issue-tracker-github` e `issue-tracker-jira`. La suite de
contrato verifica las reglas neutrales; los tests propios de cada proveedor verifican las tablas
de mapeo con fixtures WireMock.

## 1. Proveedores y capacidades

| `id()` | Nombre visible | URL web por defecto | Credenciales (`CredentialField`) | Capacidades |
|--------|----------------|---------------------|----------------------------------|-------------|
| `github` | GitHub | `https://github.com` (editable para GitHub Enterprise Server) | `token` (SECRET) | `LABELS`, `TRANSITIONS`¹, `TEXT_SEARCH`, `ANY_ASSIGNEE`, `CONTAINER_FILTER`, `STATUS_FILTER`² |
| `jira-cloud` | Jira Cloud | ninguna | `email` (EMAIL), `apiToken` (SECRET) | todas |
| `jira-dc` | Jira Data Center/Server | ninguna | `token` (SECRET) | todas |

¹ GitHub: las transiciones se calculan localmente (abrir ↔ cerrar); el servidor no las informa.
² GitHub: el filtro de estado ofrece solo "abierto" y "cerrado".
GitHub **no** declara `PRIORITY` ni `ISSUE_TYPE` en la spec 001 (ver Assumptions de la spec).

URL de API derivada:

- **GitHub**: `https://github.com` → `https://api.github.com`; cualquier otra → `<webUrl>/api/v3`.
- **Jira**: la URL web es la base REST.

## 2. Estados → `Status` / `StatusCategory`

### Jira (Cloud y Data Center)

Jira ya agrupa cada estado en una categoría (`fields.status.statusCategory.key`):

| `statusCategory.key` | `StatusCategory` | `Status` |
|----------------------|------------------|----------|
| `new` | `TODO` | `id` = `status.id`, `name` = `status.name` (tal cual, localizado por el servidor) |
| `indeterminate` | `IN_PROGRESS` | ídem |
| `done` | `DONE` | ídem |
| `undefined` u otro | `TODO` | ídem, y se registra un aviso en el log (sin datos sensibles) |

- **Transiciones**: `GET …/issue/{key}/transitions` → `Transition(id, name, target=Status(to.id,
  to.name, categoría de to.statusCategory))`.
- **"Abiertos"** (`OpenOnly`): JQL `statusCategory != Done`.
- **`StatusFilter.Specific`**: JQL `status in (<ids>)`.

### GitHub (solo lectura, spec 001)

| `state` | `state_reason` | `Status.id` | `Status.name` | `StatusCategory` |
|---------|----------------|-------------|---------------|------------------|
| `open` | `null` o `reopened` | `open` | Open | `TODO` |
| `closed` | `completed` o `null` | `closed` | Closed | `DONE` |
| `closed` | `not_planned` | `closed:not_planned` | Closed (not planned) | `DONE` |
| `closed` | `duplicate` | `closed:duplicate` | Closed (duplicate) | `DONE` |

- GitHub **nunca** produce `IN_PROGRESS` en la spec 001. El modelo de estados con Projects v2 y
  labels se definirá en la spec 003.
- **Transiciones** (informativas, calculadas localmente):
  - `open` → `[Transition("close", "Close", closed)]`.
  - `closed*` → `[Transition("reopen", "Reopen", open)]`.
- **Filtro de estado**: `OpenOnly` → `state=open`; `Specific({open})` → `state=open`;
  `Specific({closed*})` → `state=closed`; `Any` → `state=all`.
- Los valores de `state_reason` se validarán con fixtures (no se confirmaron en la documentación
  leída).

## 3. Campos → `IssueSummary` / `IssueDetail`

| Neutral | GitHub | Jira Cloud (v3) | Jira DC (v2) |
|---------|--------|-----------------|--------------|
| `key.containerId` | `owner/repo` (de `repository_url`) | `fields.project.key` | ídem |
| `key.localId` / `displayKey` | `number` / `owner/repo#number` | `key` / `key` | ídem |
| `title` | `title` | `fields.summary` | ídem |
| `labels` | `labels[].name` | `fields.labels[]` | ídem |
| `type` | vacío | `fields.issuetype` (`id`, `name`) | ídem |
| `priority` | vacío | `fields.priority` (`id`, `name`); vacío si `null` | ídem |
| `assignees` | `assignees[]` (`id`, `login`, `login`) | `[fields.assignee]` (`accountId`, `displayName`) | `[fields.assignee]` (`key` o `name`, `displayName`) |
| `updated` / `created` | `updated_at` / `created_at` | `fields.updated` / `fields.created` | ídem |
| `webUrl` | `html_url` | `<webUrl>/browse/<key>` | ídem |
| `author` | `user` | `fields.reporter` (respaldo: `creator`) | ídem |
| `description` | `body_html` + `body` | `renderedFields.description` + texto plano extraído del ADF | `renderedFields.description` + `fields.description` (wiki) |
| `comments[].body` | `body_html` + `body` (`/comments`) | `renderedBody` + texto del ADF | `renderedBody` + `body` |

- **Exclusión de pull requests en GitHub**: se descarta todo elemento con la clave
  `pull_request` (FR, Assumptions).
- **Texto plano del ADF**: se extrae recorriendo los nodos `text` del documento ADF, de forma
  recursiva, solo como respaldo cuando falta `renderedFields`.

## 4. Consulta → petición

| `IssueQuery` | GitHub | Jira Cloud | Jira DC |
|--------------|--------|------------|---------|
| `myOpenIssues()` sin contenedor | `GET /issues?filter=assigned&state=open&sort=updated&direction=desc&per_page=N` | `GET /rest/api/3/search/jql?jql=assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC` | `GET /rest/api/2/search?jql=…` (mismo JQL) |
| con `containerId` | `GET /repos/{o}/{r}/issues?assignee=<login>\|*&state=…` | `project = <key> AND …` | ídem |
| con `text` | `GET /search/issues?q=<text> is:issue repo:{o}/{r} [assignee:@me] [state:open]` | `text ~ "<text>" AND …` (JQL escapado) | ídem |
| paginación (`PageToken`) | número de página (`page`) | `nextPageToken` | `startAt` |
| `fields` pedidos | n/a | `summary,status,labels,issuetype,priority,assignee,updated,project` | ídem |

- **Escapado de JQL**: el texto del usuario se escapa siempre (comillas y barras invertidas). Nunca
  se concatena sin escapar.

## 5. Respuestas HTTP → errores neutrales (FR-025)

| Condición | GitHub | Jira Cloud / DC | Excepción neutral |
|-----------|--------|-----------------|-------------------|
| Sin red, timeout, conexión rechazada | `ConnectException`, `HttpTimeoutException` | ídem | `NetworkUnavailableException` |
| DNS | `UnresolvedAddressException` / `UnknownHostException` | ídem | `HostNotFoundException` |
| TLS no confiable | `SSLHandshakeException` (causa `CertPathBuilderException`) | ídem | `UntrustedCertificateException` |
| Credenciales | `401` | `401` | `AuthenticationFailedException` → estado `NEEDS_CREDENTIALS` |
| Límite de uso | `429`, o `403` con `x-ratelimit-remaining: 0`, o `403` de límite secundario | `429` | `RateLimitedException(retryAt)`: `retry-after`, si no `x-ratelimit-reset`, si no ahora + 60 s |
| Permisos | `403` (no de límite) o `404` en un contenedor | `403` | `PermissionDeniedException(resource)` |
| Issue inexistente | `404` / `410` en `/issues/{n}` | `404` en `/issue/{key}` | `IssueNotFoundException` |
| Servidor | `5xx` | `5xx` | `ServerUnavailableException(status)` |
| Versión de Jira DC < 10.3 | n/a | `serverInfo.versionNumbers` < `[10,3]` | `UnsupportedServerVersionException` (solo en `test()`) |
| JSON inesperado | — | — | `UnexpectedResponseException` |

- **Proxy**: un 407 nunca llega al proveedor, porque lo resuelve `ProxyOnlyAuthenticator`.
- **Reintentos**: ningún proveedor reintenta por su cuenta un `RateLimitedException` (FR-028).
