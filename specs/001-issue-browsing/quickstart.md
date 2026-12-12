# Quickstart: validar la funcionalidad 001 (consulta de issues, solo lectura)

**Feature**: [spec.md](./spec.md) · **Contratos**: [contracts/](./contracts/) · **Modelo**: [data-model.md](./data-model.md)

Guía para comprobar de punta a punta que la funcionalidad cumple la spec. No contiene código de
implementación.

## 1. Requisitos previos

- JDK 21 (o 25/27) en el `PATH`; el build usa `--release 21`.
- Maven 3.9 o superior, con acceso a Maven Central.
- Apache NetBeans 32 instalado (solo para la validación manual).
- Validación manual opcional contra servidores reales:
  - un token de GitHub (*classic* y *fine-grained* para el escenario de advertencia);
  - un sitio Jira Cloud con email y API token;
  - un Jira Software Data Center 10.3+ con token personal (puede ser una instancia de evaluación).

## 2. Validación automática (sin red real)

```text
mvn -B clean verify
```

Resultado esperado:

- Compilan los 7 módulos; los NBM quedan en `*/target/*.nbm`.
- **Verificaciones del build**:
  - `apache-rat` sin archivos sin cabecera de licencia.
  - `nbm-maven-plugin` con `verifyRuntime=fail` sin errores (comprueba que los proveedores no
    usan `org.json.simple`).
- **Tests JUnit 5**, todos en verde:

  | Conjunto | Qué valida |
  |----------|------------|
  | Contrato: `ConnectionTestContract`, `IssueSearchContract`, `IssueDetailContract`, `RemoteMatchContract` | Ejecutadas por `github`, `jira-cloud` y `jira-dc` contra WireMock: identidad, paginación, filtros, capacidades, errores y ausencia de credenciales en excepciones. Además, `ReadOnlyRequestVerifier` comprueba que solo se emiten peticiones `GET` (FR-027). |
  | Rendimiento del proveedor | Búsqueda y mapeo de 100 issues contra WireMock en menos de 1 s, sin UI (SC-002). |
  | `IssueDataNotPersistedTest` | Tras listar y abrir issues, ni el userdir de test ni `NbPreferences` contienen texto de issues (FR-029). |
  | `LoadCancellationOnCloseTest` | Cerrar la ventana o el IDE cancela las cargas en curso (FR-026). |
  | `AssociationSuggesterTest` | Varios remotes: prioridad de `origin`; si no hay coincidencia, el usuario elige (FR-020). |
  | Mapeo por proveedor | Tablas de [contracts/provider-mapping.md](./contracts/provider-mapping.md): estados, campos, exclusión de PR, escapado de JQL, cálculo de `retryAt`. |
  | `HtmlSanitizer` | Fixtures reales de GitHub y Jira, y casos maliciosos (research R3). |
  | `ProxyOnlyAuthenticator` | RK-6: el 401 del servidor no pide credenciales; el 407 del proxy sí se resuelve. |
  | `CancellationInterruptsSendTest` | RK-8: cancelar una tarea interrumpe un `HttpClient.send()` en curso (WireMock con retraso). |
  | `GitRemoteReader` | URLs https/scp/ssh, *worktrees* (`gitdir:`), remotes que no son GitHub. |
  | `JsonEncapsulationTest` | `org.json.simple` solo dentro de `core.support`. |
  | `CredentialStore` | Guardar, leer y borrar en un Keyring simulado; nada en preferencias. |

- **Sin red real**: el build no hace peticiones a `github.com` ni `atlassian.net`. Para
  comprobarlo, se puede ejecutar sin red una vez descargadas las dependencias: `mvn -o verify`.

## 3. Ejecutar el IDE con el plugin

```text
mvn -B install nbm:cluster
mvn -pl issue-tracker-kit nbm:run-ide -Dnetbeans.installation=<ruta de NetBeans 32>
```

Los goals `cluster` y `run-ide` y la propiedad `netbeans.installation` existen en
`nbm-maven-plugin` 14.5. La invocación exacta se confirmará cuando exista el POM padre.

Otra opción: instalar los `.nbm` desde Tools → Plugins → Downloaded en un NetBeans 32.

## 4. Escenarios de validación manual

Cada escenario indica la historia o requisito que valida y el resultado esperado.

| # | Escenario | Valida | Resultado esperado |
|---|-----------|--------|--------------------|
| 1 | Tools → Options → Team → Issue Trackers → Añadir GitHub; URL propuesta `https://github.com`; token válido; Probar | US1, FR-004 | Éxito con el login del usuario; el IDE sigue respondiendo. |
| 2 | Igual que el 1, con un token *fine-grained* limitado a un repo | FR-002c | Éxito más advertencia de acceso parcial. |
| 3 | Añadir Jira Cloud (email + API token) y Jira DC (token) | US1, FR-002 | El formulario muestra solo los campos de cada tipo; Probar informa el usuario y la versión. |
| 4 | Probar con un token inválido | US1 esc. 5 | "Credenciales rechazadas", sin mostrar el token. |
| 5 | Guardar, reiniciar el IDE y buscar el token en `<userdir>/config` | FR-007, SC-005 | La conexión sigue disponible y el token no aparece en ningún archivo. |
| 6 | Window → Issues (primera vez) | FR-010, US2 | Vista "Todos mis issues" con issues abiertos de todas las conexiones, columna de conexión y orden por actualización. |
| 7 | Cambiar a la vista de una conexión, cerrar y reabrir la ventana | FR-010 | Se reabre esa misma vista. |
| 8 | En la vista de Jira, filtrar por estado y por texto; en la combinada, intentar filtrar por estado | FR-011, FR-011a | Filtros correctos; en la combinada el estado está deshabilitado con explicación. |
| 9 | "Asignado: cualquiera" sin repositorio elegido | FR-011b | Opción deshabilitada hasta elegir un repositorio o proyecto. |
| 10 | Abrir un issue con Markdown o tablas y comentarios; abrirlo otra vez | US4, FR-015a, FR-018 | Pestaña en el editor con formato legible y comentarios en orden; la segunda vez reutiliza la pestaña. |
| 11 | "Abrir en el navegador" | FR-017 | Se abre la URL exacta del issue. |
| 12 | Columna de prioridad en una conexión GitHub | FR-023 | "—" con el tooltip "no disponible", sin errores. |
| 13 | Abrir un proyecto git con remote de GitHub y conexión GitHub registrada | US5, FR-020 | Se sugiere la asociación; si se rechaza, no vuelve a sugerirse. |
| 14 | "Show Issues" en un proyecto asociado | FR-021 | La lista se abre filtrada por ese repositorio o proyecto. |
| 15 | Desconectar la red y refrescar | Edge cases, SC-003 | Mensaje "sin conexión de red" con Reintentar; el IDE no se congela. |
| 16 | Revocar el token en el servidor y refrescar | Edge cases | La conexión pasa a "requiere credenciales" con acceso a editarla; las demás conexiones siguen funcionando. |
| 17 | Servidor con certificado de una CA interna | FR-002a | "Certificado no válido" más "Importar CA…"; tras importar, la prueba tiene éxito sin desactivar TLS. |
| 18 | Proxy configurado en Tools → Options → General | R5 | Las consultas salen por el proxy del IDE. |

## 5. Criterio de aceptación de la funcionalidad

- `mvn -B clean verify` en verde.
- Los 18 escenarios manuales con el resultado esperado.
- Las métricas SC-001 a SC-006 comprobadas durante los escenarios 1, 6 y 15.
