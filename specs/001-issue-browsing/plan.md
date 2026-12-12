# Implementation Plan: Conexión y consulta de issues desde NetBeans (solo lectura)

**Branch**: `001-issue-browsing` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

> **Estado**: Fase 0 (research), Fase 1 (`data-model.md`, `contracts/`, `quickstart.md`) y
> Constitution Check posterior al diseño completados. Contexto del agente actualizado en
> `CLAUDE.md`. Siguiente paso: `/speckit-tasks`.

## Summary

Plugin NBM para NetBeans 32 que permite registrar conexiones a GitHub (github.com y GitHub
Enterprise Server), Jira Cloud y Jira Data Center/Server, y consultar issues en solo lectura:
vista combinada "Todos mis issues", vista por conexión con filtros, detalle en pestaña del editor y
asociación de proyectos (con sugerencia automática para remotes de GitHub).

Enfoque técnico (ver [research.md](./research.md)):

- **API**: SPI neutral propio; no se usa el módulo bugtracking de NetBeans (R1).
- **Proveedores**: GitHub y Jira son módulos independientes registrados con `@ServiceProvider`.
- **Red**: `java.net.http.HttpClient` con el proxy del IDE y TLS con CA adicionales, sin
  desactivar la validación (R5). El `Authenticator` es un `ProxyOnlyAuthenticator` que envuelve
  al de NetBeans y solo responde a `RequestorType.PROXY`. Un 401 del servidor no pregunta nada y
  se traduce a `AuthenticationFailedException` (FR-025).
- **Datos**: JSON con el módulo de plataforma `libs.json_simple` (R2). Solo se importa dentro de
  `core.support`; los proveedores usan únicamente `JsonReader`. Se verifica con
  `verifyRuntime=fail` y `JsonEncapsulationTest`.
- **Detalle**: HTML renderizado por el servidor y saneado con lista blanca sobre el parser del JDK
  (R3). Se prueba con fixtures de HTML real de GitHub (`body_html`) y de Jira (`renderedFields`),
  y con casos maliciosos: `script`, `on*`, `javascript:`, `data:`, `iframe`, `style`, imagen
  remota y enlaces sin protocolo.
- **Asociación**: lector mínimo de `.git/config`, solo de lectura para la 001 (R6). La estrategia
  para escribir en git (crear ramas) se decide en el plan de la spec 002.
- **Tests**: JUnit 5 + WireMock y suite de contrato compartida (R7).

## Technical Context

**Language/Version**: Java, compilado con `maven.compiler.release=21` (constitución, Restricciones técnicas)

**Primary Dependencies**:

- APIs de NetBeans `RELEASE320`: `org-openide-util`, `-util-lookup`, `-util-ui`, `-awt`,
  `-windows`, `-dialogs`, `-modules`, `-nodes`, `-explorer` (`OutlineView`/`ETable`),
  `org-netbeans-modules-keyring`, `org-netbeans-api-progress`, `-options-api`, `-projectapi`,
  `-projectuiapi`, `org-netbeans-libs-json_simple`.
- Build: `nbm-maven-plugin` 14.5.
- Sin librerías externas en tiempo de ejecución.

**Storage**:

- Credenciales: Keyring de NetBeans.
- Configuración de conexiones sin secretos: `NbPreferences`.
- Asociación proyecto ↔ conexión: preferencias del proyecto (`ProjectUtils.getPreferences`).
- CA importadas: PEM en el directorio de configuración del usuario.
- Datos de issues: solo en memoria (FR-029).

**Testing**:

- JUnit Jupiter 5.14.5 y WireMock 3.13.2 (`wiremock-standalone`), ejecutados con
  `maven-surefire-plugin`.
- Suite de contrato abstracta en `issue-tracker-contract-tests`.
- `MockServices` (nbjunit) para `Lookup`.

**Target Platform**: Apache NetBeans 32 sobre JDK 21, 25 o 27; Windows, macOS y Linux

**Project Type**: Plugin de escritorio (módulos NBM para la plataforma NetBeans)

**Performance Goals**:

- Lista de hasta 100 issues en menos de 5 s (SC-002).
- La vista combinada consulta las conexiones en paralelo.
- Tamaño de página: 50 issues (hasta 100 por petición en GitHub).

**Reglas de diseño** (detalle en [contracts/api-spi.md](./contracts/api-spi.md)):

- **API inestable**: `issue-tracker-api` usa `OpenIDE-Module-Specification-Version` 0.x hasta
  completar la spec 004. Se declara así en el Javadoc (`package-info.java`) de `api` y `spi`.
- **Errores**: todas las subclases de `TrackerException` van en el mismo paquete que
  `TrackerException` (`sealed` sin JPMS).
- **Cancelación**: todo `RequestProcessor` del plugin se crea con `interruptThread = true`;
  `CancellationInterruptsSendTest` verifica que cancelar interrumpe un `HttpClient.send()` en
  curso (WireMock con retraso).
- **Mensajes**: los mensajes al usuario se construyen en la UI a partir del tipo de excepción y
  sus datos (`Bundle.properties`). `getMessage()` es solo detalle técnico en inglés, nunca el
  texto principal.
- **Orden (FR-014)**: el servidor ordena solo por `UPDATED` y `CREATED`; el resto de columnas se
  ordena localmente, con la indicación "ordenado sobre N issues cargados".
- **Escrituras (specs 003 y 004)**: facets opcionales ligados a `Capability`
  (`<T> Optional<T> facet(Class<T>)`); diferido, no se implementa en la 001 (research,
  "Decisiones diferidas").

**Constraints**:

- Nada de red en el EDT; operaciones cancelables con `ProgressHandle`.
- Sin escrituras al servidor (FR-027).
- Sin credenciales en preferencias ni logs.
- TLS siempre validado.
- Respeto de los límites de uso (`Retry-After`, `x-ratelimit-*`).

**Scale/Scope**:

- Pocas conexiones por usuario (estimación: menos de 10).
- Cientos o miles de issues por conexión, con paginación.
- 6 historias, 29+ requisitos.
- 3 tipos de servidor: GitHub (incluye GitHub Enterprise Server), Jira Cloud y Jira DC 10.3+.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principio | Evaluación | Estado |
|---|-----------|------------|--------|
| I | Abstracción por interfaz (SPI) | La UI y el core solo dependen de `issue-tracker-api`. GitHub y Jira son módulos con `@ServiceProvider`, con paquetes privados. Las diferencias entre servidores se exponen como capacidades consultables (prioridad, transiciones, filtros), sin `instanceof`. | ✅ |
| II | Plataforma NetBeans y APIs públicas | Maven multi-módulo con `nbm-maven-plugin`, artefactos `RELEASE320`. Se descartaron `bugtracking` (API `devel` y ecosistema friend) y `libs.git` (API `devel`). Solo se usan APIs públicas y estables de NetBeans, más el módulo de librería pública `libs.json_simple`. Ninguna dependencia friend ni impl. | ✅ |
| III | Dependencias mínimas | `HttpClient` del JDK y JSON de la plataforma. Saneado HTML y lectura de git con el JDK. **Ninguna** librería externa en tiempo de ejecución, así que no hace falta ningún wrapper. Las librerías de test (JUnit 5, WireMock) son Apache 2.0. | ✅ |
| IV | Seguridad de credenciales y EDT | Credenciales solo en Keyring; cabecera `Authorization` enmascarada en logs. `RequestProcessor` + `ProgressHandle` cancelable. Proxy del IDE (`NbProxySelector`/`NbAuthenticator`). HTTPS con validación completa y CA importables. | ✅ |
| V | Operaciones de escritura explícitas | La funcionalidad es solo de lectura (FR-027). Las transiciones se muestran sin controles. No aplica la opción de commits como comentarios. | ✅ |
| VI | Testing sin red y contrato | JUnit 5 + WireMock; el build no accede a red. Suite de contrato abstracta obligatoria para cada proveedor. Regresiones con test. | ✅ |
| VII | Licencia Apache 2.0 | Cabeceras verificadas en el build con `apache-rat-plugin`. `NOTICE` sin terceros en tiempo de ejecución. | ✅ |
| VIII | Idioma | Documentación en español; código, Javadoc y commits en inglés; textos de UI en `Bundle.properties` con inglés como idioma base. | ✅ |
| IX | Simplicidad y UX nativa | Opciones en Tools → Options (`OptionsPanelController`). Lista en un `TopComponent` en modo `output`/`navigator`; detalle en un `TopComponent` del modo `editor`. Asociación en Project Properties (`ProjectCustomizer.CompositeCategoryProvider`). Acciones con `@ActionRegistration`. | ✅ |
| X | Versionado y specs | Versión inicial `0.1.0-SNAPSHOT`; `CHANGELOG.md` en `[Unreleased]`; versión de especificación por módulo; trabajo bajo `specs/001-issue-browsing`. `issue-tracker-api` se declara **inestable** (`OpenIDE-Module-Specification-Version` 0.x) hasta completar la spec 004. | ✅ |

**Resultado del gate**: **PASA**, sin violaciones ni excepciones. Las decisiones con riesgo
(json-simple sin mantenimiento, saneador propio, Jira DC v2 sin documentación legible) están en
la tabla de riesgos de [research.md](./research.md) y no requieren excepción constitucional.

### Re-evaluación tras la Fase 1 (diseño)

| # | Comprobación sobre el diseño | Resultado |
|---|------------------------------|-----------|
| I | Las firmas de [contracts/api-spi.md](./contracts/api-spi.md) no mencionan GitHub ni Jira. Las diferencias se expresan con `Capability`, `StatusCategory` y `PageToken` opaco. `ConnectionManager` y `HtmlSanitizer` (core) solo usan tipos neutrales. | ✅ |
| II | Las APIs de NetBeans del diseño (`OptionsPanelController`, `TopComponent`, `ProjectCustomizer`, `ProjectUtils`, `Keyring`, `ProgressHandle`, `HtmlBrowser.URLDisplayer`, `OutlineView`) son públicas; ninguna es friend. | ✅ |
| III | Sin librerías externas en tiempo de ejecución. `org.json.simple` está encapsulado en `core.support` con verificación en el build (`verifyRuntime=fail`, `JsonEncapsulationTest`). | ✅ |
| IV | `Credentials` borra sus `char[]` y enmascara `toString()`. Las excepciones solo llevan `safeDetail`. `ProxyOnlyAuthenticator` evita diálogos ante 401 (RK-6). Operaciones bloqueantes fuera del EDT, cancelables por interrupción. | ✅ |
| V | El SPI no tiene ningún método de escritura. Las transiciones son datos, sin operación asociada. | ✅ |
| VI | Las 4 clases de contrato (`ConnectionTestContract`, `IssueSearchContract`, `IssueDetailContract`, `RemoteMatchContract`), `ReadOnlyRequestVerifier` y `ProviderFixture` (WireMock) son obligatorias para los 3 proveedores. Hay tests de sanitizador, autenticador, lector de git y encapsulación JSON. | ✅ |
| VII–X | Sin cambios respecto a la evaluación inicial. | ✅ |

**Resultado**: **PASA** tras el diseño, sin violaciones.

## Project Structure

### Documentation (this feature)

```text
specs/001-issue-browsing/
├── spec.md              # Especificación (con Clarifications)
├── plan.md              # Este archivo
├── research.md          # Fase 0 (generado)
├── data-model.md        # Fase 1: modelo neutral y configuración persistida
├── quickstart.md        # Fase 1: validación automática y 18 escenarios manuales
├── contracts/           # Fase 1
│   ├── api-spi.md           # firmas del API/SPI, errores y suite de contrato
│   ├── provider-mapping.md  # mapeo GitHub/Jira → modelo neutral, consultas y errores HTTP
│   └── ui-contract.md       # registro en NetBeans, ventanas, mensajes de error
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

groupId `com.apuntesdejava.nb.issuetracker`. Cada módulo tiene como *code name base* el
groupId más un sufijo (p. ej. `com.apuntesdejava.nb.issuetracker.api`).

```text
pom.xml                                  # Padre (packaging pom): propiedad netbeans.version=RELEASE320
                                         # (no existe un BOM oficial), RAT, release=21
issue-tracker-api/                       # NBM · API y SPI neutral (paquetes públicos)
├── src/main/java/com/apuntesdejava/nb/issuetracker/api/   # Issue, IssueKey, Comment, Transition,
│                                                          # IssueQuery, Capability, TrackerException…
└── src/main/java/com/apuntesdejava/nb/issuetracker/spi/   # IssueTrackerProvider, IssueTrackerConnection,
                                                           # CredentialField (descriptor de formulario)
issue-tracker-core/                      # NBM · implementación neutral
├── src/main/java/.../core/              # ConnectionManager, CredentialStore (Keyring), ProjectAssociations,
│                                        # GitRemoteReader (solo lectura), HtmlSanitizer
└── src/main/java/.../core/support/      # Paquete público para proveedores: HttpSupport (HttpClient + proxy + TLS),
                                         # ProxyOnlyAuthenticator, RateLimitPolicy, JsonReader (único
                                         # punto que importa org.json.simple), ErrorMapper
issue-tracker-github/                    # NBM · proveedor GitHub y GitHub Enterprise Server (paquetes privados)
issue-tracker-jira/                      # NBM · proveedores Jira Cloud (v3) y Jira DC (v2) (paquetes privados)
issue-tracker-ui/                        # NBM · TopComponent de lista, detalle en editor, Options, customizer, acciones
issue-tracker-contract-tests/            # jar · suite de contrato abstracta (JUnit 5) + utilidades WireMock
issue-tracker-kit/                       # NBM kit · agrupa los módulos para instalación / update center
```

Dependencias entre módulos:

- `api` ← `core`; `core` ← `ui`.
- `api` + `core.support` ← `github`, `jira`.
- `contract-tests` → `api` (scope test en `github` y `jira`).
- `kit` → todos los NBM.
- `ui` nunca depende de `github` ni de `jira`.

**Structure Decision**: se mantienen los 7 módulos propuestos, con dos ajustes que justifica la
investigación:

- **Jira Cloud y Jira Data Center comparten `issue-tracker-jira`**: comparten el modelo de JQL y
  la mayor parte del mapeo, y difieren en versión de API, autenticación y formato del cuerpo. El
  módulo registra **dos** `IssueTrackerProvider`.
- **`issue-tracker-core` expone un paquete público `support`** (HTTP, JSON, límites de uso,
  errores) para que los proveedores no dupliquen la infraestructura de seguridad (principio IV).
  No contiene nada específico de ningún servidor.

No se crea un módulo wrapper porque no hay librerías externas en tiempo de ejecución.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

Sin violaciones: no aplica.
