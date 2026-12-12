# Contrato: superficie de UI en NetBeans (`issue-tracker-ui`)

**Feature**: [../spec.md](../spec.md)

Lo que el usuario ve y cómo se registra en la plataforma (principio IX). Los textos visibles van
en `Bundle.properties` (inglés como idioma base). Aquí se citan en español solo para describirlos.

## Registro en la plataforma

| Elemento | Registro | Requisitos |
|----------|----------|-----------|
| Panel de conexiones | `@OptionsPanelController.SubRegistration(location = "Team", displayName = "Issue Trackers")` | FR-001–FR-008, US6 |
| Ventana de issues | `@TopComponent.Description(preferredID = "IssuesTopComponent", persistenceType = ALWAYS)` + `@TopComponent.Registration(mode = "output", openAtStartup = false)` + `@ActionReference(path = "Menu/Window")` | FR-009–FR-014, FR-010 |
| Detalle de issue | `TopComponent` en modo `editor`, uno por `IssueKey`; reutiliza la pestaña existente | FR-015, FR-015a |
| Asociación de proyecto | `ProjectCustomizer.CompositeCategoryProvider.Registration(projectType = "*")`, categoría "Issue Tracker" | FR-019–FR-021 |
| Acción "Show Issues" en el proyecto | `@ActionReference(path = "Projects/Actions")` | FR-021 |
| Acción "Open in Browser" | menú contextual de la fila y botón del detalle; `HtmlBrowser.URLDisplayer` | FR-017 |

## Ventana de issues

- **Selector de vista**: "Todos mis issues" más una entrada por conexión. La primera vez se abre
  la vista combinada; después, la última usada (`ViewState`).
- **Barra de filtros**:
  - Texto.
  - Estado: deshabilitado en la vista combinada, con un tooltip que explica que solo está
    disponible en la vista de una conexión.
  - Asignado (`a mí` / `cualquiera`): `cualquiera` está deshabilitado sin contenedor (FR-011b).
  - Proyecto o repositorio.
  - Botón "Refrescar".
- **Tabla** (`OutlineView`/`ETable`): clave, título, estado, tipo/labels, prioridad, fecha de
  actualización. En la vista combinada se añade la columna "conexión".
  - Orden (FR-014): las columnas de actualización y creación vuelven a consultar el servidor con
    `Sort(UPDATED|CREATED, …)`. Las demás columnas se ordenan localmente sobre lo cargado, y la
    barra de estado de la tabla muestra "Ordenado sobre N issues cargados" mientras ese orden
    esté activo.
  - Si falta la capacidad `PRIORITY`, la celda muestra "—" y el tooltip "no disponible para este
    servidor".
  - Al final hay una fila "Cargar más" mientras `Page.next` no esté vacío (FR-013).
- **Estados de la vista**:
  - Cargando: `ProgressHandle` cancelable y la tabla actual se mantiene.
  - Vacío: mensaje "sin issues".
  - Error: banner en la ventana con el mensaje y acciones (ver tabla siguiente).
  - Parcial en la vista combinada: issues de las conexiones que respondieron, más un banner por
    cada conexión que falló.

## Errores → mensaje y acción (FR-025, FR-028)

La UI construye cada mensaje a partir del **tipo** de excepción y de sus datos, con textos de
`Bundle.properties`. `getMessage()` (detalle técnico en inglés) nunca es el texto principal: solo
va al log o a un "Detalles" desplegable.

| Excepción | Mensaje (resumen) | Acción ofrecida |
|-----------|-------------------|-----------------|
| `NetworkUnavailableException` | "Sin conexión de red con «{conexión}»." | Reintentar |
| `HostNotFoundException` | "No se encontró el servidor {host}." | Editar conexión |
| `UntrustedCertificateException` | "El certificado de {host} no es de confianza." | Importar certificado de CA… / Editar conexión |
| `AuthenticationFailedException` | "Las credenciales de «{conexión}» fueron rechazadas o vencieron." | Actualizar credenciales |
| `PermissionDeniedException` | "Sin permisos para {recurso}." | (ninguna; el resto de resultados se mantiene) |
| `RateLimitedException` | "«{conexión}» limitó las consultas. Podrás reintentar a las {hora}." | Reintentar, deshabilitado hasta `retryAt` |
| `ServerUnavailableException` | "«{conexión}» no está disponible ({status})." | Reintentar |
| `UnsupportedServerVersionException` | "Jira {found} no está soportado; versión mínima {minimum}." | Editar conexión |
| `IssueNotFoundException` | "El issue {key} ya no existe o se movió." | Cerrar pestaña |
| `UnexpectedResponseException` | "Respuesta inesperada de «{conexión}»." | Reintentar; detalle técnico en el log |

- **Sin trazas en la UI**: no se muestran *stack traces* (SC-004). El log incluye el
  `safeDetail`, siempre sin credenciales.

## Panel de conexiones (Options)

- **Lista**: nombre visible, tipo, URL y resultado de la última prueba.
- **Botones**: Añadir, Editar, Eliminar (con confirmación) y Probar.
- **Formulario**:
  - Tipo (`IssueTrackerProvider.displayName()`).
  - URL (con `defaultWebUrl()` propuesta).
  - Nombre visible.
  - Campos dinámicos desde `credentialFields()`: `SECRET` como `JPasswordField`, que al editar
    queda vacío y solo reemplaza la credencial si se escribe un valor.
- **Resultado de "Probar"**:
  - Usuario autenticado y versión del servidor.
  - Advertencias (`ConnectionWarning`), por ejemplo el acceso parcial de un token *fine-grained*.
  - Errores de la tabla anterior.
