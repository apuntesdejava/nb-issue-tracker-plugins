---
description: "Task list for 001-issue-browsing"
---

# Tasks: Conexión y consulta de issues desde NetBeans (solo lectura)

**Input**: Design documents from `specs/001-issue-browsing/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md),
[data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: obligatorios. Lo exige la constitución (principio VI) y el usuario pidió escribir el
test antes que la implementación para la suite de contrato, el mapeo de estados, el saneador, el
autenticador, la cancelación y el lector de git. Las tareas "Test" deben fallar antes de que se
complete la tarea de implementación correspondiente.

**Organization**: una fase por historia, en orden de prioridad. Cada historia se puede entregar y
verificar por separado.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: se puede ejecutar en paralelo (archivos distintos, sin dependencias pendientes).
- **[Story]**: historia de usuario (US1…US6).
- Ninguna tarea toca más de 4 archivos de producción. Los archivos de test y fixtures no cuentan.

## Path Conventions

Proyecto Maven multi-módulo (ver [plan.md](./plan.md), Project Structure). El paquete Java base es
`com.apuntesdejava.nb.issuetracker`, así que la ruta de fuentes de cada módulo es
`<módulo>/src/main/java/com/apuntesdejava/nb/issuetracker/<sub>/`. Las rutas de las tareas están
completas.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: POM padre, esqueleto de los 7 módulos y `mvn -B verify` en verde sin código.

- [ ] T001 Create parent `pom.xml`:
  - `packaging=pom`, groupId `com.apuntesdejava.nb.issuetracker`, versión `0.1.0-SNAPSHOT`, los 7 `<modules>`.
  - Propiedades `maven.compiler.release=21`, `netbeans.version=RELEASE320`, `project.build.sourceEncoding=UTF-8`.
  - `dependencyManagement` con todas las APIs `org.netbeans.api:*:${netbeans.version}` del plan (Technical Context). No existe un BOM oficial de NetBeans en Maven Central (verificado el 2026-12-11), así que la propiedad hace de BOM.
- [ ] T002 Add build plugins to `pom.xml`:
  - `nbm-maven-plugin` 14.5 (`extensions=true`, `verifyRuntime=fail`) y `maven-compiler-plugin` con `release` 21.
  - `maven-surefire-plugin` para JUnit Platform.
  - (Constitución, Restricciones técnicas; research R2.)
- [ ] T003 Add test dependency management to `pom.xml`: `org.junit:junit-bom:5.14.5` (import) y `org.wiremock:wiremock-standalone:3.13.2` en scope `test` (research R7).
- [ ] T004 Add `apache-rat-plugin` to `pom.xml`, ligado a `verify`, con exclusiones para `specs/**`, `.specify/**`, `.claude/**`, `**/*.md`, `**/src/test/resources/**/*.json` y `**/src/test/resources/**/*.html` (constitución, principio VII).
- [ ] T005 [P] Create `issue-tracker-api/pom.xml`: packaging `nbm`, `publicPackages` `com.apuntesdejava.nb.issuetracker.api` y `…spi`, y `issue-tracker-api/src/main/nbm/manifest.mf` con `OpenIDE-Module-Specification-Version: 0.1` (plan, "API inestable").
- [ ] T006 [P] Create `issue-tracker-core/pom.xml`:
  - Packaging `nbm`, `publicPackages` `…core` y `…core.support`.
  - Dependencias: api, `org-netbeans-libs-json_simple`, `org-netbeans-modules-keyring`, `org-openide-util`, `org-openide-util-lookup`, `org-netbeans-api-progress`, `org-netbeans-modules-projectapi`.
- [ ] T007 [P] Create `issue-tracker-github/pom.xml`: packaging `nbm`, sin `publicPackages`, depende de api y core. **No** declara `org-netbeans-libs-json_simple` (research R2, RK-7).
- [ ] T008 [P] Create `issue-tracker-jira/pom.xml`: packaging `nbm`, sin `publicPackages`, depende de api y core. **No** declara `org-netbeans-libs-json_simple`.
- [ ] T009 [P] Create `issue-tracker-ui/pom.xml`: packaging `nbm`, depende de api, core, `org-openide-windows`, `-awt`, `-dialogs`, `-nodes`, `-explorer`, `-util-ui`, `org-netbeans-modules-options-api`, `-projectuiapi`, `-projectapi`, `org-netbeans-api-progress`. Sin dependencias de github ni jira (principio I).
- [ ] T010 [P] Create `issue-tracker-contract-tests/pom.xml`: packaging `jar`, depende de api, `junit-jupiter` y `wiremock-standalone` en scope `compile`, porque es una librería de test que los proveedores consumen con scope `test`.
- [ ] T011 [P] Create `issue-tracker-kit/pom.xml`: packaging `nbm`, módulo kit (`moduleType` kit) con dependencias de api, core, github, jira y ui.
- [ ] T012 [P] Create the module bundles `src/main/resources/com/apuntesdejava/nb/issuetracker/<sub>/Bundle.properties` (`OpenIDE-Module-Name`, `OpenIDE-Module-Short-Description`) para api, core, github, jira y ui, con cabecera Apache 2.0.
- [ ] T013 Run `mvn -B verify` from the repository root and fix the POMs until it passes with no Java code. Pasa por RAT, por `nbm:manifest` con `verifyRuntime=fail` y genera un `.nbm` por módulo NBM.

**Checkpoint**: el build vacío pasa y queda listo el esqueleto de 7 módulos.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: API y SPI neutrales completos, suite de contrato, `core.support`, almacenamiento en
Keyring y presentación de errores. Bloquea todas las historias.

**⚠️ CRITICAL**: ninguna historia puede empezar hasta completar esta fase.

### API neutral (`issue-tracker-api`), ver [contracts/api-spi.md](./contracts/api-spi.md)

- [ ] T014 [P] Create `ConnectionId.java`, `ConnectionSettings.java`, `IssueKey.java` e `IssueContainer.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (data-model.md: `ConnectionId.value`, `IssueKey.displayKey`, `IssueContainer.id`).
- [ ] T015 [P] Create `StatusCategory.java`, `Status.java`, `Transition.java` y `Person.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (data-model.md: `Status.category`, `Transition.target`, `Person.id`).
- [ ] T016 [P] Create `Label.java`, `IssueType.java`, `Priority.java` y `RichText.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/`. Javadoc de `RichText.serverHtml`: "unsanitized" (data-model.md: `RichText.serverHtml`).
- [ ] T017 [P] Create `Comment.java`, `IssueSummary.java` e `IssueDetail.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/`, copiando las listas con `List.copyOf` (data-model.md: `IssueSummary.webUrl` obligatorio, `IssueSummary.type`, `IssueSummary.priority`, `IssueDetail.comments` en orden cronológico; FR-015, FR-017).
- [ ] T018 [P] Create `Capability.java`, `StatusFilter.java`, `AssigneeFilter.java` y `Sort.java` (con `SortField` anidado o en `SortField.java`) in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (data-model.md: `Capability`, `IssueQuery.sort`; FR-014, FR-023).
- [ ] T019 Test first: `IssueQueryTest.java` in `issue-tracker-api/src/test/java/com/apuntesdejava/nb/issuetracker/api/`. Casos:
  - `ANY` sin `containerId` lanza `IllegalArgumentException` (FR-011b).
  - `myOpenIssues()` = `OpenOnly` + `ME` + `updatedDesc` (FR-010, FR-011a).
- [ ] T020 Create `IssueQuery.java`, `PageToken.java` y `Page.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` until T019 passes (data-model.md: `IssueQuery.assignee`, `IssueQuery.containerId`, `Page.next`).
- [ ] T021 [P] Create `package-info.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` y en `…/spi/`, con el Javadoc "Unstable until spec 004" (plan, Reglas de diseño).
- [ ] T022 Create `TrackerException.java` (abstract sealed, con `connection()` y `safeDetail`), `NetworkUnavailableException.java`, `HostNotFoundException.java` y `UntrustedCertificateException.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (FR-025, FR-002a). Todas en el mismo paquete (plan, Reglas de diseño).
- [ ] T023 [P] Create `AuthenticationFailedException.java`, `PermissionDeniedException.java`, `RateLimitedException.java` y `ServerUnavailableException.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (FR-025, FR-028).
- [ ] T024 [P] Create `UnsupportedServerVersionException.java`, `IssueNotFoundException.java` y `UnexpectedResponseException.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/api/` (FR-002b, edge case "issue eliminado").
- [ ] T025 Test first: `CredentialsTest.java` in `issue-tracker-api/src/test/java/com/apuntesdejava/nb/issuetracker/spi/`. Casos: `toString()` es `Credentials[***]` y `close()` pone a cero los `char[]` (FR-007, FR-008).
- [ ] T026 Create `Credentials.java`, `CredentialField.java`, `ConnectionTestResult.java` y `ConnectionWarning.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/spi/` until T025 passes (FR-003, FR-004, FR-002c).
- [ ] T027 Create `IssueTrackerProvider.java`, `IssueTrackerConnection.java` y `GitRemoteUrl.java` in `issue-tracker-api/src/main/java/com/apuntesdejava/nb/issuetracker/spi/`, según las firmas de contracts/api-spi.md (FR-022, FR-024).
- [ ] T028 [P] Test: `ProviderIsolationTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Recorre `src/main/java` de api, core y ui y falla si alguno importa `…issuetracker.github` o `…issuetracker.jira` (principio I, FR-024).

### Suite de contrato (`issue-tracker-contract-tests`), tests escritos antes que los proveedores

- [ ] T029 Create `ProviderFixture.java` y `WireMockFixtureSupport.java` in `issue-tracker-contract-tests/src/main/java/com/apuntesdejava/nb/issuetracker/contract/`. `WireMockFixtureSupport` arranca WireMock en un puerto dinámico y carga stubs desde el classpath.
- [ ] T030 Create the abstract contract classes in `issue-tracker-contract-tests/src/main/java/com/apuntesdejava/nb/issuetracker/contract/`:
  - **`ConnectionTestContract.java`**:
    - test con credenciales válidas devuelve el usuario;
    - credenciales inválidas lanzan `AuthenticationFailed`;
    - las credenciales no aparecen en mensajes ni en `toString`.
  - **`IssueSearchContract.java`**:
    - `myOpenIssues` excluye `DONE` y ordena por `updated` desc;
    - la paginación termina con `next` vacío;
    - si falta una capacidad, el campo correspondiente está vacío;
    - un límite de uso lanza `RateLimited` con `retryAt`;
    - un 5xx lanza `ServerUnavailable`.
  - **`IssueDetailContract.java`**: comentarios en orden cronológico; issue inexistente lanza `IssueNotFound`.
  - **`RemoteMatchContract.java`**: `matchRemote` no hace peticiones HTTP.

  (Cubre FR-004, FR-007, FR-010, FR-013, FR-015, FR-023, FR-025, FR-028 y SC-004.)
- [ ] T031 Create `ReadOnlyRequestVerifier.java` in `issue-tracker-contract-tests/src/main/java/com/apuntesdejava/nb/issuetracker/contract/` and call it from an `@AfterEach` in the 4 contract classes of T030 (FR-027):
  - verifica en el journal de WireMock que el proveedor solo emitió peticiones `GET`;
  - admite una lista explícita de excepciones de solo lectura por proveedor (`ProviderFixture.readOnlyPostExceptions()`), hoy vacía, porque la búsqueda de Jira Cloud usa `GET /rest/api/3/search/jql`;
  - cualquier otro método hace fallar el test.

  La regla y la lista de excepciones están en research.md R4.

### `core.support` (`issue-tracker-core`)

- [ ] T032 [P] Test first: `JsonReaderTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`. Lectura tipada segura (string, número, booleano, `null`, anidados, arrays) y `UnexpectedResponseException` ante JSON inválido.
- [ ] T033 Create `JsonReader.java`, `JsonObject.java` y `JsonArray.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/support/`, únicos que importan `org.json.simple`, until T032 passes (research R2).
- [ ] T034 [P] Test: `JsonEncapsulationTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Falla si hay `import org.json.simple` fuera de `core/support/` (research R2, RK-7).
- [ ] T035 [P] Test first: `ProxyOnlyAuthenticatorTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`. Con `RequestorType.SERVER` devuelve `null`; con `PROXY` delega en el autenticador envuelto (RK-6a).
- [ ] T036 Create `ProxyOnlyAuthenticator.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/support/` until T035 passes (research R5).
- [ ] T037 [P] Test first: `CompositeTrustManagerTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`, con certificados de test generados en `src/test/resources/certs/`. Casos (FR-002a, research R5):
  - acepta una cadena firmada por una CA PEM importada;
  - rechaza una CA desconocida;
  - nunca acepta un certificado autofirmado sin importar.
- [ ] T038 Create `CompositeTrustManager.java` (JDK + almacén del sistema + PEM importadas) and `ImportedCertificates.java` (lee y escribe `<userdir>/config/issue-tracker/certs/*.pem`) in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/support/` until T037 passes (data-model.md: CA importadas).
- [ ] T039 [P] Test first: `ErrorMapperTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`. Cubre la tabla §5 de contracts/provider-mapping.md: excepciones de red, DNS, TLS y códigos 401/403/404/429/5xx a su `TrackerException`. `safeDetail` nunca contiene la cabecera `Authorization` (FR-025, FR-007).
- [ ] T040 [P] Test first: `RateLimitPolicyTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`. Prioridad para `retryAt`: `retry-after`, luego `x-ratelimit-reset`, luego ahora + 60 s. Detecta 403 con `x-ratelimit-remaining: 0`. Nunca reintenta (FR-028).
- [ ] T041 Create `ErrorMapper.java` and `RateLimitPolicy.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/support/` until T039 and T040 pass.
- [ ] T042 [P] Test first: `HttpSupportTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`, con WireMock. Casos (RK-6b, RK-6c, FR-007):
  - un 401 da `AuthenticationFailedException` sin invocar al autenticador;
  - un proxy WireMock que exige 407 se completa con las credenciales de proxy;
  - el log nunca contiene el valor de `Authorization`.
- [ ] T043 [P] Test first: `CancellationInterruptsSendTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/support/`. Escenario (RK-8, FR-026):
  1. WireMock con `withFixedDelay(10_000)`.
  2. Tarea en `RequestProcessor(…, true)`, cancelada a los 200 ms.
  3. `send()` termina con `InterruptedException` en menos de 1 s y no hay `TrackerException`.
- [ ] T044 Create `HttpSupport.java` (un `HttpClient` por conexión con proxy por defecto, `ProxyOnlyAuthenticator`, `SSLContext` con `CompositeTrustManager`, timeouts, cabecera de autorización preventiva y log enmascarado) and `RequestProcessors.java` (factoría con `interruptThread=true`) in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/support/` until T042 and T043 pass (research R5, plan, Reglas de diseño).

### Credenciales y conexiones (`issue-tracker-core`)

- [ ] T045 [P] Test first: `CredentialStoreTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`, con un `KeyringProvider` falso registrado vía `MockServices`. Casos (FR-007, FR-005; data-model.md: Credenciales):
  - guarda y lee con la clave `com.apuntesdejava.nb.issuetracker/<uuid>/<fieldId>`;
  - `delete` borra todos los campos;
  - no se escribe nada en `NbPreferences`.
- [ ] T046 Create `CredentialStore.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T045 passes. Implementa la entidad `Credenciales` de data-model.md §2 campo por campo:
  - `Credenciales.Clave` = `com.apuntesdejava.nb.issuetracker/<uuid>/<fieldId>` → `char[]`, guardado solo en el Keyring y nunca en preferencias (FR-007);
  - se borran al eliminar la conexión (FR-005).

### Presentación de errores (`issue-tracker-ui`, compartida por todas las historias)

- [ ] T047 [P] Test first: `ErrorPresenterTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/`. Cada subtipo de `TrackerException` produce el mensaje de `Bundle` y la acción de la tabla de contracts/ui-contract.md, nunca `getMessage()` como texto principal (FR-025, SC-004, plan "Mensajes").
- [ ] T048 Create `ErrorPresenter.java` (switch sellado sobre `TrackerException`) and `ErrorBanner.java` (banner con acción y "Detalles" desplegable) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/`, más sus claves en `issue-tracker-ui/src/main/resources/com/apuntesdejava/nb/issuetracker/ui/Bundle.properties`, until T047 passes.

**Checkpoint**: la base está lista y las historias pueden empezar.

---

## Phase 3: User Story 1 - Registrar y probar una conexión (Priority: P1) 🎯 MVP

**Goal**: el usuario registra conexiones de GitHub (también GitHub Enterprise Server), Jira Cloud
y Jira DC, las prueba y las guarda con las credenciales en el Keyring.

**Independent Test**: registrar una conexión contra WireMock (automático) o un servidor real
(quickstart, escenarios 1 a 5), probarla, reiniciar el IDE y comprobar que sigue disponible sin
credenciales en disco.

### Tests for User Story 1 ⚠️ (escribir primero; deben fallar)

- [ ] T049 [P] [US1] Create the GitHub fixtures in `issue-tracker-github/src/test/resources/github/user/`:
  - `user.json` para `/user`;
  - respuesta 401;
  - variantes con token *classic* (`ghp_`) y *fine-grained* (`github_pat_`).
  También `GitHubFixture.java` (implementa `ProviderFixture`) in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`.
- [ ] T050 [P] [US1] Create the Jira fixtures in `issue-tracker-jira/src/test/resources/jira/`:
  - `myself.json` (Cloud y DC);
  - `serverInfo` 10.3.x, 11.3.x y 9.12.x (no soportado);
  - respuesta 401.
  También `JiraCloudFixture.java` y `JiraDcFixture.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`.
  - Los fixtures de DC se escriben a mano a partir de la documentación y se marcan como **no verificados** en `issue-tracker-jira/src/test/resources/jira/dc/UNVERIFIED.md` hasta completar la tarea opcional de grabación de la fase Polish.
  - Solo llevan datos sintéticos.
- [ ] T051 [P] [US1] Test: `GitHubProviderTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`. Casos:
  - la URL de API se deriva bien (`https://github.com` → `https://api.github.com`; `https://ghe.local` → `https://ghe.local/api/v3`) (FR-002);
  - `credentialFields()` = `token` (SECRET) (FR-003);
  - un token `github_pat_` produce `PARTIAL_REPOSITORY_ACCESS` (FR-002c).
- [ ] T052 [P] [US1] Test: `JiraProvidersTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`. Casos:
  - Cloud envía `Basic` email:token y DC envía `Bearer` (research R4);
  - DC 9.12 lanza `UnsupportedServerVersionException(found, minimum=10.3)` (FR-002b);
  - campos de credenciales por tipo (FR-003).
- [ ] T053 [P] [US1] Test: `GitHubConnectionTestContractTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/` y `JiraCloudConnectionTestContractTest.java` / `JiraDcConnectionTestContractTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`, que extienden `ConnectionTestContract` (FR-004, SC-004).
- [ ] T054 [P] [US1] Test: `ConnectionManagerTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Casos (FR-001, FR-005, FR-006, FR-007; US6 esc. 6):
  - guarda la configuración sin secretos en `NbPreferences` (`connections/<uuid>`);
  - `displayName` único sin distinguir mayúsculas;
  - normaliza `webUrl`;
  - `delete` borra preferencias y Keyring;
  - transiciones de estado `UNTESTED`/`OK`/`NEEDS_CREDENTIALS`.

  (data-model.md: `ConnectionSettings.displayName`, `ConnectionSettings.webUrl`, `ConnectionSettings.lastTest`; ciclo de vida del estado.)

### Implementation for User Story 1

- [ ] T055 [P] [US1] Create `GitHubProvider.java` (`@ServiceProvider`; `id`, `displayName`, `defaultWebUrl`, `credentialFields`, `test`) and `GitHubEndpoints.java` (deriva la URL de API) in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/`, más `Bundle.properties`, until T051 passes (FR-002, FR-002c, FR-004).
- [ ] T056 [P] [US1] Create `GitHubConnection.java` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/`:
  - capacidades según contracts/provider-mapping.md §1;
  - `currentUser()` vía `/user`;
  - el resto de operaciones lanza `UnsupportedOperationException` hasta US2, US4 y US5.
- [ ] T057 [P] [US1] Create `JiraCloudProvider.java`, `JiraDcProvider.java` (ambos `@ServiceProvider`) and `JiraAuth.java` (Basic o Bearer) in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/`, más `Bundle.properties`, until T052 passes (FR-002, FR-003, FR-004).
- [ ] T058 [P] [US1] Create `JiraVersionCheck.java` (lee `/rest/api/2/serverInfo` y compara con el mínimo 10.3) and `JiraConnection.java` in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/`. `JiraConnection` es la base común con `currentUser()` y las capacidades de §1 (FR-002b).
- [ ] T059 [US1] Create `ConnectionManager.java` and `ConnectionState.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T054 passes (FR-001, FR-005, FR-006). Implementa, citando data-model.md §2 campo por campo:
  - `ConnectionSettings.id`: UUID inmutable (§1 `ConnectionId.value`);
  - `ConnectionSettings.providerId`;
  - `ConnectionSettings.displayName`: único sin distinguir mayúsculas;
  - `ConnectionSettings.webUrl`: normalizada sin `/` final;
  - `ConnectionSettings.lastTest`: `OK`/`FAILED`/`NEVER` + fecha;
  - ciclo de vida `UNTESTED` → `OK` ↔ `NEEDS_CREDENTIALS` (data-model.md §1, "Ciclo de vida del estado de una conexión").
- [ ] T060 [US1] Run T053 contract tests until they pass for the 3 providers (FR-004, SC-004).
- [ ] T061 [US1] Create `IssueTrackersOptionsPanelController.java` (`@OptionsPanelController.SubRegistration(location = "Team")`) and `IssueTrackersPanel.java` (lista con nombre, tipo, URL y última prueba; Añadir, Editar, Eliminar con confirmación) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/options/` (FR-001, FR-005; contracts/ui-contract.md).
- [ ] T062 [US1] Create `ConnectionEditorPanel.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/options/` (FR-001, FR-002, FR-003, FR-008):
  - selector de tipo y URL propuesta con `defaultWebUrl()`;
  - nombre visible;
  - campos dinámicos desde `credentialFields()`: `SECRET` como `JPasswordField`, vacío al editar, y solo se reemplaza si se escribe.
- [ ] T063 [US1] Create `TestConnectionAction.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/options/` (FR-004, FR-026, FR-002a, FR-002c; SC-001, SC-003):
  - ejecuta `test()` con `RequestProcessors` y un `ProgressHandle` cancelable;
  - muestra el usuario, la versión y los `ConnectionWarning`;
  - muestra los errores con `ErrorBanner`, incluida la oferta "Importar CA…" de `ImportedCertificates`.
- [ ] T064 [US1] Add the US1 UI strings to `issue-tracker-ui/src/main/resources/com/apuntesdejava/nb/issuetracker/ui/options/Bundle.properties`, with English as the base language (principio VIII).

**Checkpoint**: US1 es funcional y verificable con los escenarios 1 a 5 de quickstart.md.

---

## Phase 4: User Story 2 - Ver mis issues asignados (Priority: P1) 🎯 MVP

**Goal**: ventana del IDE con los issues abiertos asignados al usuario: vista combinada "Todos mis
issues" la primera vez y después la última vista usada.

**Independent Test**: con conexiones contra WireMock con issues asignados, abrir Window → Issues y
ver clave, título, estado, tipo/labels, prioridad y fecha, ordenados por actualización
(quickstart, escenarios 6, 7 y 12).

### Tests for User Story 2 ⚠️

- [ ] T065 [P] [US2] Create the GitHub fixtures in `issue-tracker-github/src/test/resources/github/issues/`:
  - `/issues` en 2 páginas (cabecera `Link`), mezclando issues y PR (`pull_request`);
  - estados `open` y `closed` con cada `state_reason`;
  - respuestas 429, 403 con `x-ratelimit-remaining: 0` y 502.
- [ ] T066 [P] [US2] Test first: `GitHubStatusMapperTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`. Cubre la tabla GitHub de contracts/provider-mapping.md §2: `open` → `TODO`; `closed` con `completed`, `not_planned` o `duplicate` → `DONE` con su id; nunca `IN_PROGRESS`.
- [ ] T067 [P] [US2] Test first: `GitHubIssueMapperTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`. Campos de §3, exclusión de PR, `priority` y `type` vacíos, `displayKey` `owner/repo#n` (FR-009, FR-023).
- [ ] T068 [P] [US2] Create the Jira fixtures in `issue-tracker-jira/src/test/resources/jira/search/`:
  - Cloud: `/rest/api/3/search/jql`, 2 páginas con `nextPageToken`;
  - DC: `/rest/api/2/search`, 2 páginas con `startAt`, en `issue-tracker-jira/src/test/resources/jira/dc/search/`, sintéticos y **no verificados** (ver `UNVERIFIED.md`);
  - las 3 `statusCategory`, más 429 con `Retry-After` y 503.
- [ ] T069 [P] [US2] Test first: `JiraStatusMapperTest.java` and `JqlBuilderTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`. Casos (FR-010):
  - `new`/`indeterminate`/`done`/`undefined` a su categoría;
  - JQL de `myOpenIssues` = `assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`;
  - escapado de comillas y barras invertidas.
- [ ] T070 [P] [US2] Test first: `JiraIssueMapperTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`. Campos de §3: `issuetype`, `priority` nulo y `assignee` Cloud (`accountId`) frente a DC (`key`) (FR-009).
- [ ] T071 [P] [US2] Test: `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/GitHubIssueSearchContractTest.java`, `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraCloudIssueSearchContractTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraDcIssueSearchContractTest.java`, que extienden `IssueSearchContract` (FR-010, FR-013, FR-023, FR-025, FR-027, FR-028).
- [ ] T072 [P] [US2] Test first: `CombinedSearchTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Casos (FR-011a; US6 esc. 5):
  - consulta las conexiones en paralelo;
  - mezcla los resultados por `updated` desc;
  - un fallo en una conexión queda en `failures` sin anular las demás;
  - es cancelable.
- [ ] T073 [P] [US2] Test first: `IssueTableModelTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/issues/`. Casos (FR-009, FR-011a, FR-013, FR-023):
  - columnas;
  - columna "conexión" solo en la vista combinada;
  - "—" con tooltip si falta `PRIORITY`;
  - fila "Cargar más" mientras `next` no esté vacío.

### Implementation for User Story 2

- [ ] T074 [P] [US2] Create `GitHubStatusMapper.java` and `GitHubIssueMapper.java` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/` until T066 and T067 pass.
- [ ] T075 [US2] Implement `search()` for `myOpenIssues` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/GitHubConnection.java`:
  - `GET /issues?filter=assigned&state=open&sort=updated`;
  - `PageToken` con el número de página;
  - `per_page` ≤ 100.

  (FR-010, FR-013; research R4.)
- [ ] T076 [P] [US2] Create `JiraStatusMapper.java`, `JqlBuilder.java`, `JiraIssueMapper.java` and `AdfText.java` (texto plano de un documento ADF) in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/` until T069 and T070 pass.
- [ ] T077 [US2] Create `JiraCloudConnection.java` (`search` con `/rest/api/3/search/jql` y `nextPageToken`) and `JiraDcConnection.java` (`search` con `/rest/api/2/search` y `startAt`) in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/`, extendiendo `JiraConnection` (FR-010, FR-013; research R4).
- [ ] T078 [US2] Run T071 contract tests until they pass for the 3 providers.
- [ ] T079 [P] [US2] Test: `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/GitHubSearchPerformanceTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraSearchPerformanceTest.java` (SC-002, parte del proveedor):
  - fixtures sintéticos de 100 issues en `issue-tracker-github/src/test/resources/github/perf/` e `issue-tracker-jira/src/test/resources/jira/perf/`;
  - mide `search(myOpenIssues, pageSize=100)`, incluido el mapeo, contra WireMock local sin retraso;
  - debe tardar menos de 1 s tras una ejecución de calentamiento, sin contar la UI.

  La parte de UI de SC-002 sigue en T127.
- [ ] T080 [P] [US2] Test first: `LoadCancellationOnCloseTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/issues/`. Con una carga en curso (WireMock con retraso), `componentClosed()` de la ventana y el hook de cierre del IDE cancelan las tareas: hilo interrumpido, sin errores ni diálogos (FR-026; edge case "cerrar la ventana o el IDE durante una carga"; US2 esc. 7).
- [ ] T081 [US2] Implement load cancellation (FR-026) until T080 passes:
  - registrar las tareas activas y cancelarlas en `componentClosed()` de `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/IssuesTopComponent.java`;
  - crear `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/LoadRegistry.java`, registro de tareas en curso;
  - crear `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/CancelLoadsOnShutdown.java` (`@OnStop`), que cancela todas las tareas al cerrar el IDE.
- [ ] T082 [US2] Create `CombinedSearch.java` and `CombinedResult.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T072 passes.
- [ ] T083 [US2] Create `IssuesTopComponent.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/`:
  - registro `@TopComponent.Registration(mode = "output")`, `@ActionReference(path = "Menu/Window")`;
  - selector de vista "Todos mis issues" más una entrada por conexión;
  - carga en `RequestProcessors` con `ProgressHandle` cancelable;
  - estados vacío y error con `ErrorBanner` y Reintentar.

  (FR-009, FR-010, FR-026; SC-002, SC-003.)
- [ ] T084 [US2] Create `IssueTableModel.java` and `IssueTable.java` (`OutlineView`/`ETable` con orden local) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/` until T073 passes (FR-009, FR-013, FR-023).
- [ ] T085 [US2] Create `ViewState.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/`. Persiste `lastView` en `NbPreferences` (`COMBINED` la primera vez) y la aplica al abrir (data-model.md: `ViewState.lastView`; FR-010).

**Checkpoint**: 🎯 **FIN DEL MVP (historias P1: US1 + US2)**. Se pueden registrar conexiones y ver
los issues asignados sin salir del IDE. Validar con los escenarios 1 a 7 y 12 de quickstart.md antes
de seguir.

---

## Phase 5: User Story 3 - Filtrar, buscar y refrescar (Priority: P2)

**Goal**: filtros por texto, estado, asignado y proyecto o repositorio; refresco manual; orden por
columna con indicación de N cargados.

**Independent Test**: con un conjunto conocido de issues en WireMock, aplicar cada filtro solo y
combinado y comparar el resultado; refrescar tras cambiar un stub (quickstart, escenarios 8 y 9).

### Tests for User Story 3 ⚠️

- [ ] T086 [P] [US3] Test first: `GitHubQueryTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`, con fixtures in `issue-tracker-github/src/test/resources/github/filters/`. Casos (FR-011, FR-011b):
  - con contenedor: `/repos/{o}/{r}/issues` con `assignee=<login>|*` y `state`;
  - con texto: `/search/issues?q=<text> is:issue repo:… assignee:@me state:open`;
  - `Specific({closed})` → `state=closed`;
  - incluye el caso de la documentación "Only open issues will be listed" (research R4).
- [ ] T087 [P] [US3] Test first: extend `JqlBuilderTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/` con texto (`text ~ "…"`), `status in (…)`, `project = …` y `ANY` sin asignado (FR-011).
- [ ] T088 [P] [US3] Test first: `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/GitHubContainersAndStatusesTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraContainersAndStatusesTest.java` (FR-011):
  - `containers()` paginado: repositorios accesibles en GitHub, proyectos en Jira;
  - `statuses(container)`: `open`/`closed` en GitHub y estados del proyecto en Jira.
  - Antes de grabar los fixtures, verificar los endpoints en la documentación oficial y anotarlos en research.md R4. No se verificaron en el research: GitHub `GET /user/repos`, Jira `GET /rest/api/3/project/search`, `/rest/api/3/project/{key}/statuses` y sus equivalentes v2.
- [ ] T089 [P] [US3] Test first: `FilterBarModelTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/issues/`. Casos (FR-011a, FR-011b, FR-012, FR-023):
  - estado deshabilitado en la vista combinada;
  - `cualquiera` deshabilitado sin contenedor;
  - filtros sin capacidad deshabilitados con explicación;
  - refrescar conserva los filtros.
- [ ] T090 [P] [US3] Test first: `SortControllerTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/issues/` (FR-014; US3 esc. 8):
  - las columnas de actualización y creación vuelven a consultar con `Sort(UPDATED|CREATED)`;
  - las demás ordenan localmente y muestran "Ordenado sobre N issues cargados".

### Implementation for User Story 3

- [ ] T091 [US3] Extend `GitHubConnection.java` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/` con `search()` para contenedor, texto, `ANY` y estado, `containers()` y `statuses()`, y create `GitHubSearchQuery.java` until T086 and T088 pass.
- [ ] T092 [US3] Extend `JqlBuilder.java`, `JiraCloudConnection.java` and `JiraDcConnection.java` in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/` con filtros, `containers()` y `statuses()` until T087 and T088 pass.
- [ ] T093 [US3] Create `FilterBar.java` and `FilterBarModel.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/`:
  - controles de texto, estado, asignado y contenedor;
  - botón Refrescar;
  - integración en `IssuesTopComponent.java`.

  Until T089 passes (FR-011, FR-011a, FR-011b, FR-012, FR-023).
- [ ] T094 [US3] Create `SortController.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/issues/` and wire it into `IssueTable.java` with the "Ordenado sobre N issues cargados" indicator until T090 passes (FR-014).

**Checkpoint**: US1, US2 y US3 funcionan de forma independiente.

---

## Phase 6: User Story 4 - Ver el detalle de un issue (Priority: P2)

**Goal**: detalle en una pestaña del editor (una por issue) con la descripción y los comentarios
saneados, las transiciones de solo lectura y el enlace al navegador.

**Independent Test**: abrir un issue de WireMock con formato, comentarios y transiciones; volver a
abrirlo reutiliza la pestaña; "Abrir en el navegador" usa la URL exacta (quickstart, escenarios 10
y 11).

### Tests for User Story 4 ⚠️

- [ ] T095 [P] [US4] Create the HTML fixtures in `issue-tracker-core/src/test/resources/html/`:
  - reales y anonimizados: `body_html` de GitHub; `renderedFields` y `renderedBody` de Jira Cloud y de DC 10.3;
  - maliciosos: `script`, `on*`, `javascript:` (también ofuscado), `data:`, `iframe`/`object`/`embed`/`form`, `style`, imagen remota (incluido el píxel 1×1), enlaces sin protocolo y HTML mal formado;
  - cada uno con su `.expected.html` (research R3).
- [ ] T096 [US4] Test first: `HtmlSanitizerTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Para cada fixture de T095, la salida coincide con la esperada, no contiene nada fuera de la lista blanca y conserva el texto visible (FR-018; RK-5).
- [ ] T097 [P] [US4] Test first: `GitHubDetailTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`, con fixtures in `issue-tracker-github/src/test/resources/github/detail/`. Casos (FR-015, FR-016, FR-018):
  - `Accept: application/vnd.github.html+json`;
  - `body_html` y `body` en `RichText`;
  - comentarios en orden;
  - transiciones locales: `open` → Close, `closed` → Reopen.
- [ ] T098 [P] [US4] Test first: `JiraDetailTest.java` in `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/`, con fixtures in `issue-tracker-jira/src/test/resources/jira/detail/` (los de DC, sintéticos y **no verificados**). Casos (FR-015, FR-016, FR-018):
  - `expand=renderedFields,transitions`;
  - comentarios con `renderedBody`;
  - texto ADF de respaldo cuando falta `renderedFields`;
  - las transiciones del endpoint pasan a `Transition`.
- [ ] T099 [P] [US4] Test: `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/GitHubIssueDetailContractTest.java`, `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraCloudIssueDetailContractTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraDcIssueDetailContractTest.java`, que extienden `IssueDetailContract` (FR-015, FR-027; edge case "issue eliminado").

### Implementation for User Story 4

- [ ] T100 [US4] Create `HtmlSanitizer.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T096 passes. Usa `ParserDelegator` del JDK con una lista blanca, solo `href` http/https, enlaces relativos resueltos contra `baseUri` y sin imágenes remotas (research R3).
- [ ] T101 [P] [US4] Implement `issue()` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/GitHubConnection.java` and create `GitHubTransitions.java` until T097 passes.
- [ ] T102 [P] [US4] Implement `issue()` in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/JiraCloudConnection.java` and `JiraDcConnection.java` (detalle, comentarios y transiciones) until T098 passes.
- [ ] T103 [US4] Run T099 contract tests until they pass for the 3 providers.
- [ ] T104 [US4] Create `IssueDetailTopComponent.java` (modo `editor`, una instancia por `IssueKey`, reutiliza la abierta; registra su carga en `LoadRegistry` y la cancela en `componentClosed()`) and `IssueDetailOpener.java` (abre desde la tabla) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/detail/` (FR-015, FR-015a, FR-026; US4 esc. 6).
- [ ] T105 [US4] Create `RichTextPane.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/detail/`:
  - `JEditorPane` de solo lectura con el HTML de `HtmlSanitizer`;
  - `HyperlinkListener` con `HtmlBrowser.URLDisplayer`, solo http/https;
  - respaldo de texto plano.

  (FR-018; research R3.)
- [ ] T106 [US4] Create `TransitionsPanel.java` (solo lectura, sin botones; "no disponible para este servidor" si falta `TRANSITIONS`) and `OpenInBrowserAction.java` (botón del detalle y menú contextual de la fila de la tabla) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/detail/` (FR-016, FR-017, FR-023).

**Checkpoint**: US1 a US4 funcionan de forma independiente.

---

## Phase 7: User Story 5 - Asociar un proyecto de NetBeans con una conexión (Priority: P3)

**Goal**: asociar un proyecto con una conexión y un contenedor, sugerir la asociación cuando el
remote git es de GitHub y abrir la lista filtrada desde el proyecto.

**Independent Test**: proyecto git con remote a un repositorio de GitHub y conexión registrada: se
sugiere la asociación, se acepta y "Show Issues" abre la lista filtrada (quickstart, escenarios 13
y 14).

### Tests for User Story 5 ⚠️

- [ ] T107 [P] [US5] Test first: `GitRemoteReaderTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`, con repositorios de prueba en `issue-tracker-core/src/test/resources/git/`. Casos (FR-020; research R6):
  - `.git/config` con remotes https, scp (`git@host:o/r.git`) y `ssh://host:port/o/r.git`;
  - `.git` como archivo con `gitdir:` y `commondir` (*worktree*);
  - remote que no es de GitHub;
  - sin `.git`;
  - varios remotes: devuelve todos, con `origin` primero si existe.
- [ ] T108 [P] [US5] Test first: `GitHubMatchRemoteTest.java` in `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/`. Casos (FR-020):
  - el host coincide con la conexión github.com o GitHub Enterprise Server y devuelve `owner/repo`;
  - con otro host devuelve vacío.

  Más `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/GitHubRemoteMatchContractTest.java`, `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraCloudRemoteMatchContractTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/JiraDcRemoteMatchContractTest.java`, que extienden `RemoteMatchContract`.
- [ ] T109 [P] [US5] Test first: `ProjectAssociationsTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`, con un `Project` de prueba. Casos (FR-019, FR-020; US5 esc. 4 y 5):
  - guardar y quitar la asociación (preferencias compartidas);
  - rechazo recordado (preferencias privadas);
  - detección de asociación rota.

  (data-model.md: `ProjectAssociation.connectionId`, `ProjectAssociation.containerId`, sugerencia rechazada.)

- [ ] T110 [P] [US5] Create multi-remote test repositories in `issue-tracker-core/src/test/resources/git/multi-remote/`: `origin` + `upstream` de GitHub; dos remotes de GitHub sin `origin`; `origin` que no es de GitHub + `upstream` de GitHub.
- [ ] T111 [US5] Test first: `AssociationSuggesterTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`, con los repositorios de T110. Casos (FR-020; US5 esc. 6 y 7):
  - si `origin` coincide con una conexión, se sugiere `origin`;
  - si no hay `origin` coincidente y hay varios remotes de GitHub, el resultado es "elegir" con la lista de candidatos;
  - un único candidato se sugiere directamente.

### Implementation for User Story 5

- [ ] T112 [US5] Create `GitRemoteReader.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T107 passes. Es de solo lectura y produce una lista de `GitRemoteUrl` con el nombre del remote, con `origin` primero.
- [ ] T113 [P] [US5] Implement `matchRemote()` in `issue-tracker-github/src/main/java/com/apuntesdejava/nb/issuetracker/github/GitHubConnection.java` and return empty in `issue-tracker-jira/src/main/java/com/apuntesdejava/nb/issuetracker/jira/JiraConnection.java` until T108 passes.
- [ ] T114 [US5] Create `ProjectAssociations.java` and `AssociationSuggester.java` in `issue-tracker-core/src/main/java/com/apuntesdejava/nb/issuetracker/core/` until T109 and T111 pass. `AssociationSuggester` lee los remotes, pregunta a cada conexión con `matchRemote` y descarta los rechazos. Implementa, citando data-model.md §2 campo por campo:
  - `ProjectAssociation.connectionId` y `ProjectAssociation.containerId` en `ProjectUtils.getPreferences(project, …, true)` (compartidas); un `connectionId` inexistente marca la asociación como rota;
  - `Sugerencia rechazada.rejected` (`connectionId` + `containerId`) en `ProjectUtils.getPreferences(project, …, false)` (privadas).
- [ ] T115 [US5] Create `IssueTrackerCustomizerProvider.java` (`ProjectCustomizer.CompositeCategoryProvider.Registration(projectType = "*")`) and `AssociationPanel.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/project/`. Elegir conexión y contenedor, quitar la asociación, aviso de asociación rota con reasignación y sugerencia con Aceptar/Rechazar (FR-019, FR-020).
- [ ] T116 [US5] Create `RemoteChooserPanel.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/project/`. Cuando `AssociationSuggester` devuelve "elegir", lista los remotes de GitHub candidatos (nombre y URL) para que el usuario elija antes de aceptar la sugerencia (FR-020; US5 esc. 7).
- [ ] T117 [US5] Create `ShowProjectIssuesAction.java` (`@ActionReference(path = "Projects/Actions")`) in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/project/`. Abre `IssuesTopComponent` filtrado por el contenedor asociado y ofrece la sugerencia la primera vez si no hay asociación (FR-020, FR-021, FR-011b).

**Checkpoint**: US1 a US5 funcionan de forma independiente.

---

## Phase 8: User Story 6 - Gestionar varias conexiones (Priority: P3)

**Goal**: varias conexiones a la vez, con selección de vista, aislamiento de fallos y
recuperación de credenciales vencidas.

**Independent Test**: una conexión GitHub y una Jira en WireMock, con una de ellas devolviendo
401. La otra sigue funcionando y la vencida ofrece actualizar sus credenciales (quickstart,
escenario 16).

### Tests for User Story 6 ⚠️

- [ ] T118 [P] [US6] Test first: `MultiConnectionViewTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/issues/`. Casos (FR-006, FR-011a; US6 esc. 2 a 5):
  - el selector lista la vista combinada y cada conexión;
  - en la vista combinada, un 401 en una conexión muestra su banner y conserva los issues de las demás;
  - la conexión fallida pasa a `NEEDS_CREDENTIALS`.

### Implementation for User Story 6

- [ ] T119 [US6] Update `IssuesTopComponent.java` and `ErrorBanner.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/` para mostrar un banner por cada conexión fallida en la vista combinada, con la acción "Actualizar credenciales" que abre `ConnectionEditorPanel` until T118 passes (FR-006, FR-025; edge case "credenciales vencidas").
- [ ] T120 [US6] Update `IssueTrackersPanel.java` in `issue-tracker-ui/src/main/java/com/apuntesdejava/nb/issuetracker/ui/options/` para mostrar el estado `NEEDS_CREDENTIALS` y refrescar el selector de vistas al añadir o eliminar conexiones (`ConnectionManager` change listener) (US6 esc. 1; FR-006).

**Checkpoint**: las 6 historias funcionan de forma independiente.

---

## Phase 9: Polish & Cross-Cutting Concerns

- [ ] T121 [P] Test: `BundleCompletenessTest.java` in `issue-tracker-ui/src/test/java/com/apuntesdejava/nb/issuetracker/ui/`. Ningún literal visible en el código de UI; todas las claves usadas existen en `Bundle.properties` (principio VIII).
- [ ] T122 [P] Test: `LogMaskingTest.java` in `issue-tracker-core/src/test/java/com/apuntesdejava/nb/issuetracker/core/`. Ejecuta una prueba de conexión y una búsqueda con todos los proveedores (vía los fixtures) y busca los valores de los tokens en el log capturado (FR-007, SC-005).
- [ ] T123 Test: `issue-tracker-github/src/test/java/com/apuntesdejava/nb/issuetracker/github/IssueDataNotPersistedTest.java` e `issue-tracker-jira/src/test/java/com/apuntesdejava/nb/issuetracker/jira/IssueDataNotPersistedTest.java` (FR-029; data-model.md §2: los datos de issues no se persisten):
  1. Con `netbeans.user` apuntando a un directorio temporal, `ConnectionManager` y `CombinedSearch` reales y el proveedor contra WireMock, se listan issues (`search`) y se abre su detalle (`issue`).
  2. Se recorren todos los archivos del userdir de test y todos los nodos y valores de `NbPreferences`.
  3. El test falla si aparece cualquier título, descripción o texto de comentario de los fixtures.
- [ ] T124 (Opcional) Grabar fixtures reales de Jira DC (RK-1, U2) desde una instancia **propia**, por ejemplo la imagen Docker oficial de Jira Software 10.3 y 11.3 con licencia de evaluación, poblada solo con datos inventados:
  - guardarlos en `issue-tracker-jira/src/test/resources/jira/dc/`;
  - eliminar las cabeceras `Authorization` y `Cookie` antes de versionar;
  - quitar la marca "no verificados" de `issue-tracker-jira/src/test/resources/jira/dc/UNVERIFIED.md`.

  Regla de CLAUDE.md y research.md: nunca grabar desde instancias del trabajo o de clientes.
- [ ] T125 [P] Update `CHANGELOG.md` `[Unreleased]` → Added (conexiones, ventana de issues, filtros, detalle, asociación de proyectos) and `README.md` (uso básico y requisitos) at the repository root (principio X).
- [ ] T126 Run `mvn -B clean verify` and `mvn -o verify` (sin red) from the repository root; fix any RAT, `verifyRuntime` or test failure (quickstart §2; SC-003, SC-004).
- [ ] T127 Run the 18 manual scenarios of `specs/001-issue-browsing/quickstart.md` §4 in NetBeans 32 and record results and SC-001/SC-002/SC-006/SC-007 measurements in `specs/001-issue-browsing/checklists/quickstart-results.md`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (fase 1)**: sin dependencias.
- **Foundational (fase 2)**: depende de Setup y bloquea todas las historias.
- **US1 y US2 (fases 3 y 4, P1)**: dependen de Foundational. US2 no depende de US1 para sus tests,
  que usan conexiones creadas en el código del test. Para el uso real en el IDE hace falta poder
  registrar una conexión (US1). Por eso el MVP son las dos historias juntas.
- **US3 y US4 (P2)**: dependen de Foundational y de la ventana de US2 (`IssuesTopComponent`,
  `IssueTable`). Son independientes entre sí.
- **US5 y US6 (P3)**: dependen de Foundational. US5 reutiliza `IssuesTopComponent` (US2) para
  "Show Issues"; US6 extiende la ventana (US2) y el panel de opciones (US1).
- **Polish**: al final.

### Within Each User Story

- Los fixtures y tests van antes que la implementación; cada implementación indica qué test debe
  pasar ("until T0xx passes").
- Proveedores → core → UI.
- Los contract tests de cada proveedor se ejecutan después de su implementación (T060, T078, T103).

### Parallel Opportunities

- **Setup**: T005 a T012.
- **Foundational**: los grupos de records T014 a T018; los tests T032, T034, T035, T037, T039,
  T040, T042, T043 y T045; y el núcleo de errores T022, más T023 y T024 en paralelo.
- **Cada historia**: los fixtures y tests marcados [P]. GitHub y Jira son módulos distintos y
  avanzan en paralelo (p. ej. T055 y T056 ∥ T057 y T058; T074 ∥ T076).

---

## Parallel Example: User Story 2

```text
# Fixtures y tests en paralelo:
Task: "T065 GitHub issue fixtures in issue-tracker-github/src/test/resources/github/issues/"
Task: "T068 Jira search fixtures in issue-tracker-jira/src/test/resources/jira/search/"
Task: "T066 GitHubStatusMapperTest"     Task: "T069 JiraStatusMapperTest + JqlBuilderTest"
Task: "T072 CombinedSearchTest"         Task: "T073 IssueTableModelTest"

# Implementación de proveedores en paralelo:
Task: "T074 GitHubStatusMapper + GitHubIssueMapper"
Task: "T076 JiraStatusMapper + JqlBuilder + JiraIssueMapper + AdfText"
```

---

## Implementation Strategy

### MVP First (historias P1: US1 + US2)

1. Fase 1 (Setup) → `mvn -B verify` en verde vacío.
2. Fase 2 (Foundational): API y SPI, contrato, `core.support`, Keyring y errores.
3. Fase 3 (US1): conexiones.
4. Fase 4 (US2): ventana "Todos mis issues".
5. **🎯 FIN DEL MVP**: validar con los escenarios 1 a 7 y 12 de quickstart.md.

### Incremental Delivery

6. US3 (filtros) → US4 (detalle) → US5 (asociación) → US6 (varias conexiones) → Polish. Cada
   historia se valida con sus escenarios de quickstart.md antes de seguir.

---

## Notes

- Cada tarea de implementación nombra el test que debe pasar.
- Commit tras cada tarea o grupo lógico, en inglés (principio VIII).
- Ninguna tarea añade escrituras al servidor (FR-027) ni persiste datos de issues (FR-029).
