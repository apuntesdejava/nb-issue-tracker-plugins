# Research: Conexión y consulta de issues desde NetBeans (solo lectura)

**Feature**: [spec.md](./spec.md) · **Plan**: [plan.md](./plan.md)
**Fecha de verificación de todas las fuentes**: 2026-12-11

Convenciones: "Verificado" significa que se leyó la fuente citada (documentación, código fuente
de Apache NetBeans, manifiestos de los JAR `RELEASE320` de Maven Central o metadatos de Maven
Central). "Pendiente" señala lo que no se pudo confirmar y cómo se confirmará.

---

## R1. Módulo bugtracking de NetBeans 32 frente a un SPI propio

**Decisión**: SPI propio (`issue-tracker-api`), sin depender de `org.netbeans.modules.bugtracking`.

**Hechos verificados**:

- `org-netbeans-modules-bugtracking-RELEASE320.jar` exporta `org.netbeans.modules.bugtracking.api.*`
  y `org.netbeans.modules.bugtracking.spi.*` como paquetes públicos (no friend), versión de
  especificación 1.143.
- Su `arch.xml` declara ambas APIs con `category="devel"` (`BugrackingSPI`, `BugrackingAPI`), es
  decir, "en desarrollo": pueden cambiar de forma incompatible entre versiones. No es `stable`.
  Fuente: `apache/netbeans` · `ide/bugtracking/arch.xml` (rama `master`).
- El SPI (`BugtrackingConnector`, `RepositoryProvider`, `IssueProvider`, `QueryProvider`,
  `IssueController`, `QueryController`, `RepositoryController`, etc.) obliga a cada conector a
  entregar sus propios componentes Swing (`*Controller`), por lo que la UI la define cada conector.
- Depende de `org.netbeans.modules.team.commons`, cuyas utilidades para conectores
  (`org.netbeans.modules.bugtracking.commons.*`, `team.spi.*`) son **friend** de una lista
  cerrada (`org.netbeans.modules.bugzilla`, `org.netbeans.modules.jira`, …). Un conector de
  terceros no puede usarlas. Fuente: manifiesto de `org-netbeans-modules-team-commons-RELEASE320`.

**Razones**:

- Principio I: la UI debe depender solo de la API neutral del proyecto. Con bugtracking, cada
  conector aporta su UI (`IssueController`), lo que contradice FR-022 (experiencia uniforme).
- Principio II: la API es `devel` y su ecosistema útil es friend, así que no hay garantía de
  estabilidad.
- El modelo (repositorio → query guardada → issue con UI propia) es el de la ventana Tasks clásica
  pensada para Bugzilla; no modela capacidades consultables ni la vista combinada (FR-011a).

**Alternativas descartadas**:

- *Construir sobre bugtracking* (ventana Tasks, Find Issues, hooks de VCS): ahorraría la ventana
  y los hooks, pero ata el proyecto a una API `devel` y a componentes por conector.
- *Puente opcional futuro*: un módulo adaptador `issue-tracker-bugtracking-bridge` que publique
  nuestras conexiones en la ventana Tasks podría evaluarse en una spec posterior, sin que el núcleo
  dependa de él.

---

## R2. Parser JSON

**Decisión**: usar el módulo de plataforma `org.netbeans.libs.json_simple` (json-simple 1.1.1),
y solo dentro de los módulos proveedores.

**Hechos verificados**:

- `org-netbeans-libs-json_simple-RELEASE320` exporta `org.json.simple.*` y
  `org.json.simple.parser.*` como paquetes públicos, sin lista friend. Envuelve
  `com.googlecode.json-simple:json-simple:1.1.1` (Apache 2.0). Fuente: manifiesto del JAR y
  `ide/libs.json_simple/external/binaries-list`.
- Versiones actuales de las alternativas en Maven Central: Gson 2.15.0 (Apache-2.0), Jackson
  databind 2.23.0 y Jackson 3 (`tools.jackson.core`) 3.3.0 (Apache 2.0).

**Razones**: el principio III pide usar el JDK o la plataforma NetBeans antes que librerías
externas. json-simple ya viene con el IDE, así que no hace falta módulo wrapper. Basta con un
parser a `Map`/`List` porque solo se leen respuestas y se convierten al modelo neutral dentro de
cada proveedor.

**Riesgos y mitigación**: json-simple no se mantiene desde 2012 y es poco tipado. Se encapsula en
una clase utilitaria pequeña de lectura segura (`JsonReader` en `issue-tracker-core`, paquete de
soporte para proveedores) para poder cambiar de librería sin tocar la API neutral.

**Regla de encapsulación**: `org.json.simple` solo puede importarse dentro de
`com.apuntesdejava.nb.issuetracker.core.support`. Los proveedores usan únicamente `JsonReader` (y
sus tipos `JsonObject`/`JsonArray` propios, inmutables). Se verifica en el build de dos maneras
baratas, sin dependencias nuevas:

1. **Proveedores**: `issue-tracker-github` e `issue-tracker-jira` **no** declaran dependencia de
   `org-netbeans-libs-json_simple`. Por la verificación de dependencias de `nbm-maven-plugin`
   (`verifyRuntime=fail`), un módulo que use clases de una dependencia transitiva no declarada
   falla el build, porque esas clases no serían visibles en tiempo de ejecución. Verificado en el
   `plugin.xml` de `nbm-maven-plugin` 14.5: el valor por defecto de `verifyRuntime` es `fail`
   (propiedad `maven.nbm.verify`); el POM padre lo fija explícitamente.
2. **Dentro de core**: un test JUnit en `issue-tracker-core` (`JsonEncapsulationTest`) recorre
   `src/main/java` y falla si encuentra `import org.json.simple` fuera del paquete `core.support`.
   No requiere ArchUnit.

Si el punto 1 no resulta fiable con la versión del plugin, se añade el mismo test de recorrido de
fuentes a cada proveedor. En el peor caso, queda como regla de revisión de código (constitución,
"Flujo de desarrollo").

**Alternativas descartadas**:

- *Gson en módulo wrapper*: es tipado y popular, pero añade una dependencia que el principio III
  no justifica por ahora. Queda como plan B si json-simple resulta insuficiente.
- *Jackson*: varios JAR y más superficie; desproporcionado para lectura simple.
- *Parser propio*: reinventa algo que la plataforma ya trae.

---

## R3. Contenido enriquecido del detalle

**Decisión**: pedir al servidor el HTML ya renderizado, sanearlo con una lista blanca propia basada
en el parser HTML del JDK y mostrarlo en un `JEditorPane` de solo lectura.

**Hechos verificados**:

- **GitHub**: con el media type `application/vnd.github.html+json`, los endpoints de issues
  devuelven `body_html` ("Returns HTML rendered from the body's markdown"). Fuente:
  docs.github.com/en/rest/issues/issues. Para comentarios hay evidencia indirecta (esquema con
  `body_html`); se confirmará con fixtures.
- **Jira Cloud v3**: `GET /rest/api/3/issue/{key}` y `GET /rest/api/3/search/jql` aceptan
  `expand=renderedFields` ("Returns field values rendered in HTML format").
  `GET /rest/api/3/issue/{key}/comment` acepta `expand=renderedBody` ("returns the comment body
  rendered in HTML"). Fuente: especificación OpenAPI oficial
  `developer.atlassian.com/cloud/jira/platform/swagger-v3.v3.json`.
- **Jira Data Center v2**: `expand=renderedFields` es el mecanismo equivalente para wiki markup.
  **Pendiente**: la documentación REST de Data Center (última versión listada: `v12000`) se
  renderiza con JavaScript y no se pudo leer como texto. Se confirmará con fixtures grabados
  contra Jira Software DC 10.3 LTS (riesgo RK-1).

**Razones**: renderizar nosotros exigiría tres motores (Markdown de GitHub, ADF de Jira Cloud y
wiki markup de Data Center). Los dos últimos no tienen librería en la plataforma. El HTML del
servidor es fiel a lo que el usuario ve en la web y mantiene la experiencia uniforme (FR-018).

**Visualización segura en Swing**:

- **Saneado**: `javax.swing.text.html.parser.ParserDelegator` (JDK) recorre el HTML y se reconstruye
  solo con una lista blanca: `p, br, h1–h6, ul, ol, li, pre, code, blockquote, em, strong, b, i,
  a, table, tr, td, th, hr`. Se descartan `script`, `style`, `iframe`, `object`, `form`, eventos
  `on*` y atributos `style`. En `a` solo se admite `href` con `http`/`https`.
- **Imágenes**: no se cargan imágenes remotas, para evitar seguimiento y peticiones con
  credenciales. Se sustituyen por un enlace con su texto alternativo.
- **Enlaces**: un `HyperlinkListener` abre los enlaces con `HtmlBrowser.URLDisplayer`
  (`openide.awt`), nunca dentro del panel.
- **Respaldo**: si falta el HTML renderizado, se muestra el texto plano del cuerpo (FR-018).

**Fixtures de prueba del saneador** (`issue-tracker-core/src/test/resources/html/`):

- **HTML real**:
  - `body_html` de GitHub: títulos, listas de tareas, tablas, bloques de código con resaltado,
    menciones, enlaces relativos e imágenes de `user-images.githubusercontent.com`.
  - `renderedFields.description` y `renderedBody` de Jira Cloud (desde ADF) y de Jira DC 10.3
    (desde wiki markup): paneles, macros `{code}`, tablas, menciones de usuario, emoticonos.
  - Se obtienen de instancias de prueba y se anonimizan antes de versionarlos.
- **Casos maliciosos**, cada uno con su salida esperada:
  - `<script>` en línea y externo.
  - Atributos `on*` (`onclick`, `onerror`, `onload`).
  - `href="javascript:…"`, también ofuscado con mayúsculas, entidades o espacios.
  - `data:` en `href` y en `src`.
  - `<iframe>`, `<object>`, `<embed>`, `<form>` e `<input>`.
  - `<style>` y atributos `style`.
  - `<img>` remota, incluido el píxel de seguimiento 1×1.
  - Enlaces sin protocolo (`//host/ruta`, `www.ejemplo.com`, rutas relativas): se resuelven contra
    la URL web del issue o se muestran como texto, nunca como enlace activo sin esquema `http`/`https`.
  - HTML mal formado (etiquetas sin cerrar, anidamiento inválido).

Criterio: ninguna salida contiene elementos o atributos fuera de la lista blanca, y el texto
visible se conserva.

**Alternativas descartadas**:

- *Render propio* (flexmark para Markdown, más conversores ADF y wiki): son tres motores. flexmark
  sí está en la plataforma (`org.netbeans.libs.flexmark` 0.64.8), pero ADF y wiki markup no.
- *jsoup `Safelist` para sanear*: la plataforma lo reexporta solo a través de `libs.flexmark`
  (jsoup 1.15.4), lo que acopla el proyecto a un detalle de otro módulo y a una versión antigua.
  Un wrapper propio de jsoup 1.24.1 (MIT, compatible con Apache 2.0) queda como plan B si el
  saneador del JDK resulta insuficiente en los tests.
- *WebView de JavaFX*: no forma parte del JDK ni de NetBeans 32 por defecto; es demasiado pesado.

---

## R4. Endpoints vigentes

### Jira Cloud (REST v3), verificado en la especificación OpenAPI oficial

| Uso | Endpoint | Notas |
|-----|----------|-------|
| Búsqueda / lista | `GET /rest/api/3/search/jql` | Paginación con `nextPageToken` (sin token en la primera página; la última no lo incluye). `maxResults`, `fields`, `expand=renderedFields`. |
| Detalle | `GET /rest/api/3/issue/{key}?expand=renderedFields,transitions` | |
| Comentarios | `GET /rest/api/3/issue/{key}/comment?expand=renderedBody` | `startAt`/`maxResults`, `orderBy`. |
| Transiciones | `GET /rest/api/3/issue/{key}/transitions` | Solo lectura en esta spec. |
| Usuario actual / prueba | `GET /rest/api/3/myself` | |

- `GET/POST /rest/api/3/search` está marcado `deprecated: true` con el texto "Currently being
  removed" y enlace a CHANGE-2046. **No se usará.**
- Autenticación: `Authorization: Basic base64(email:api_token)`. Fuente:
  developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/.
- Límite de uso: HTTP 429 con cabecera `Retry-After` (segundos). Fuente:
  developer.atlassian.com/cloud/jira/platform/rate-limiting/.

### Jira Data Center/Server (REST v2), mínimo 10.3 LTS

| Uso | Endpoint |
|-----|----------|
| Versión (FR-002b) | `GET /rest/api/2/serverInfo` |
| Búsqueda / lista | `GET /rest/api/2/search` (`jql`, `startAt`, `maxResults`, `expand=renderedFields`) |
| Detalle | `GET /rest/api/2/issue/{key}?expand=renderedFields,transitions` |
| Usuario actual | `GET /rest/api/2/myself` |

- Autenticación con token personal: `Authorization: Bearer <token>`, disponible desde Jira 8.14.
  Verificado en confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html.
- **Pendiente (RK-1)**: el detalle de parámetros de v2 no se pudo leer en la documentación
  (renderizada con JavaScript). Se validará con fixtures grabados contra Jira Software DC 10.3 y
  11.3 antes de cerrar el proveedor.

### GitHub REST (github.com y GitHub Enterprise Server), verificado en docs.github.com

| Uso | Endpoint | Notas |
|-----|----------|-------|
| Mis issues (todas las conexiones/repos) | `GET /issues?filter=assigned&state=open&sort=updated&per_page=100` | Incluye PR: se excluyen los elementos con clave `pull_request`. |
| Issues de un repo | `GET /repos/{owner}/{repo}/issues?assignee=*\|none\|{login}&state=…` | La doc dice "Only open issues will be listed", en conflicto con `state`: se cubrirá con un test. |
| Búsqueda por texto | `GET /search/issues?q=<texto> is:issue repo:{o}/{r} assignee:@me` | Vigente; 30 peticiones/min autenticado; tope de 1.000 resultados. |
| Detalle | `GET /repos/{o}/{r}/issues/{n}` y `/comments` con `Accept: application/vnd.github.html+json` | `body_html`. |
| Usuario actual / prueba | `GET /user` | |
| Transiciones | Sin endpoint: abierto ↔ cerrado (supuesto de la spec, solo lectura). | |

- URL base de GitHub Enterprise Server: `https://HOSTNAME/api/v3`. Para github.com:
  `https://api.github.com`. El usuario introduce la URL web (`https://github.com` o
  `https://HOSTNAME`) y el proveedor deriva la de la API.
- Límites: cabeceras `x-ratelimit-remaining` y `x-ratelimit-reset` (epoch UTC); al superarlos,
  403 o 429 con `x-ratelimit-remaining: 0`. Si llega `retry-after`, se espera ese tiempo; si es un
  límite secundario sin cabeceras, se espera al menos un minuto (FR-028).
- Tokens *fine-grained*: no se pudo confirmar que `GET /issues` devuelva todos los repos. Por eso
  (FR-002c), si el token es *fine-grained* (prefijo `github_pat_`), la prueba de conexión siempre
  muestra la advertencia. La cabecera `X-Accepted-GitHub-Permissions` sirve de diagnóstico.
- Cabecera `X-GitHub-Api-Version`: la documentación muestra `2026-03-10` y `2022-11-28`. Se
  fijará explícitamente la versión que validen los fixtures.

### Regla de solo lectura (FR-027)

Todos los endpoints de la 001 se consumen con `GET`, incluida la búsqueda de Jira Cloud
(`GET /rest/api/3/search/jql`). La suite de contrato (`ReadOnlyRequestVerifier`) falla si un
proveedor emite otro método. Si en el futuro un endpoint de lectura solo existiera como `POST`
(p. ej. la variante `POST /rest/api/3/search/jql` para JQL muy largos), se declararía como
**excepción de solo lectura** en `ProviderFixture.readOnlyPostExceptions()` y en esta sección.
Hoy la lista está vacía.

### Fixtures de prueba: origen y datos

- **Nunca** se graban fixtures desde instancias del trabajo o de clientes. Solo se usan
  instancias propias (por ejemplo, la imagen Docker de Jira Software con licencia de evaluación) o
  respuestas escritas a mano a partir de la documentación.
- Los fixtures solo llevan **datos sintéticos** (usuarios, proyectos, textos y URLs inventados).
- Al grabar, se eliminan las cabeceras `Authorization` y `Cookie` (y cualquier token) antes de
  versionar.
- Mientras no exista una grabación propia de Jira DC 10.3 y 11.3, los fixtures de Jira DC están
  escritos a mano y marcados como **no verificados**
  (`issue-tracker-jira/src/test/resources/jira/dc/UNVERIFIED.md`); ver RK-1.

---

## R5. Proxy y certificados con `java.net.http.HttpClient`

**Decisión**: un `HttpClient` por conexión, creado en `issue-tracker-core`, con:

- `proxy(ProxySelector.getDefault())` y `authenticator(Authenticator.getDefault())`.
- `SSLContext` propio con un `X509TrustManager` compuesto: los certificados de confianza del JDK,
  más el almacén del sistema operativo donde exista (`Windows-ROOT` en Windows, `KeychainStore`
  en macOS), más las CA que el usuario importe (PEM).
- Verificación de nombre de host siempre activa.

**Hechos verificados**:

- NetBeans registra `NbProxySelector` (`@ServiceProvider(service = ProxySelector.class)`), que
  respeta los modos de proxy del IDE (directo, autodetección, manual, PAC), y `CoreBridgeImpl` lo
  instala globalmente: `ProxySelector.setDefault(selector)`. Fuente: `apache/netbeans` ·
  `platform/core.network/.../NbProxySelector.java` y `platform/o.n.core/.../CoreBridgeImpl.java`
  (líneas 185–188).
- NetBeans instala `NbAuthenticator` con `Authenticator.setDefault` (desde `GuiRunLevel`), que
  responde a peticiones de tipo `PROXY` con las credenciales de proxy del IDE. Fuente:
  `platform/o.n.core/.../NbAuthenticator.java` y `GuiRunLevel.java`.
- Javadoc de `HttpClient.Builder` (JDK 21): "If this method is not invoked prior to building, then
  newly built clients will use the default proxy selector".

**Notas**:

- **`ProxyOnlyAuthenticator`**: el `Authenticator` que se pasa a `HttpClient` envuelve al
  autenticador por defecto de NetBeans (`Authenticator.getDefault()`, es decir, `NbAuthenticator`)
  y **solo** delega cuando `getRequestorType() == RequestorType.PROXY`. Para `SERVER` devuelve
  `null`. Así un 401 del servidor de issues nunca abre un diálogo de usuario/contraseña ni
  reutiliza credenciales del IDE: se traduce a `AuthenticationFailedException` (FR-025, mensaje
  "credenciales inválidas o vencidas"). Se pasa de forma explícita porque `HttpClient` no usa el
  autenticador global si no se le indica; este comportamiento del JDK lo confirman los tests
  (RK-6).
- La autenticación Basic de proxy en túneles HTTPS está deshabilitada por defecto en el JDK
  (`jdk.http.auth.tunneling.disabledSchemes`). Queda documentado como limitación conocida.
- Las credenciales del servidor de issues se envían como cabecera `Authorization` preventiva,
  nunca mediante el `Authenticator`.

**Certificados**: nunca se desactiva la validación TLS. Si falla, la prueba de conexión muestra
"certificado no válido" (FR-002a) y ofrece importar la CA (archivo PEM), que se guarda en el
directorio de configuración del usuario (son certificados públicos, no credenciales). Se trata
igual para GitHub Enterprise Server y Jira Data Center.

**Alternativas descartadas**:

- *Confiar en todo / desactivar la verificación de nombre de host*: prohibido por seguridad
  (principio IV).
- *Exigir al usuario que modifique el `cacerts` del JDK*: frágil y requiere permisos de
  administrador.
- *Usar `HttpURLConnection`*: API antigua; el principio III prefiere `HttpClient`.

---

## R6. Lectura del remote de git (historia 5)

**Decisión**: lector mínimo propio de la configuración de git, solo con el JDK, en
`issue-tracker-core`.

**Alcance**: este lector cubre **solo la lectura** que necesita la spec 001 (detectar el remote
para sugerir la asociación). No escribe en el repositorio. La estrategia para operaciones de
escritura en git (crear ramas desde un issue) **se decidirá en el plan de la spec 002**: allí se
reevaluarán `libs.git`, las APIs del módulo git del IDE y la ejecución de `git`. Esta decisión no
compromete esa elección.

**Funcionamiento**:

1. Sube desde el directorio del proyecto hasta encontrar `.git`. Si `.git` es un archivo
   (*worktrees*, submódulos), sigue `gitdir:` y, si existe, `commondir`.
2. Lee `config` y extrae `[remote "…"] url`.
3. Reconoce las formas `https://host/owner/repo(.git)`, `git@host:owner/repo(.git)` y
   `ssh://git@host[:port]/owner/repo(.git)`.
4. Compara `host` con el de cada conexión GitHub registrada (github.com o GitHub Enterprise
   Server) para sugerir la asociación (FR-020).
5. **Varios remotes**: devuelve todos con su nombre, con `origin` primero. Si `origin` coincide
   con una conexión, se sugiere `origin`. Si no y hay varios remotes de GitHub, el usuario elige;
   con un único candidato, se sugiere directamente.

**Hechos verificados**:

- `org.netbeans.libs.git` exporta `org.netbeans.libs.git.*` como paquete público, pero su
  `arch.xml` declara `GitlibraryAPI` con `category="devel"`. Además arrastra JGit y Apache SSHD.
  Fuente: manifiesto `RELEASE320` y `ide/libs.git/arch.xml`.

**Razones**: es lo más simple que cumple los principios II y III: sin APIs `devel`, sin librerías
nuevas, y en solo lectura sobre un formato estable. Solo se necesita la URL del remote.

**Limitaciones aceptadas**: no se resuelven `include.path` ni `url.<base>.insteadOf`. Si el remote
no se reconoce, no se sugiere nada y el usuario asocia a mano (US5, escenario 2).

**Alternativas descartadas**:

- *`libs.git`*: API `devel` y pesada para leer una URL.
- *JGit directo*: dependencia grande con su propio wrapper.
- *Ejecutar `git config`*: depende de que git esté instalado y en el PATH.

---

## R7. Tests: JUnit 5, módulos NBM y WireMock

**Decisión**:

- **Versiones**: JUnit Jupiter 5.14.5 (última GA de la línea 5; el principio VI exige JUnit 5) y
  WireMock 3.13.2 (última versión estable, Apache 2.0), ejecutados con `maven-surefire-plugin`
  sobre el classpath de test, fuera del sistema de módulos.
- **Contrato**: la suite de contrato es un artefacto `jar` (no NBM) en
  `issue-tracker-contract-tests`, con clases de test abstractas en Jupiter. Cada proveedor la
  extiende y aporta un *fixture* que configura WireMock con respuestas grabadas de su servidor.
- **Lookup en tests**: para lo que necesite `Lookup`, se usa `MockServices.setServices(...)` de
  `org-netbeans-modules-nbjunit`. Es una utilidad estática que funciona desde Jupiter sin el runner
  de JUnit 4. No se usa `NbTestCase` ni `NbModuleSuite`.
- **UI y EDT**: los tests de UI se limitan a modelos (TableModel, filtros), sin abrir ventanas.
- **Cancelación** (FR-026): todo `RequestProcessor` del plugin se crea con
  `interruptThread = true`, para que `Task.cancel()` interrumpa el hilo de trabajo.
  `CancellationInterruptsSendTest` (en `issue-tracker-core`) lo confirma:
  1. WireMock responde con un retraso fijo (`withFixedDelay(10_000)`).
  2. Se lanza `HttpClient.send()` dentro de una tarea de un `RequestProcessor(…, true)`.
  3. Se cancela la tarea a los 200 ms.
  4. Se comprueba que `send()` termina con `InterruptedException` en menos de 1 s y que la
     operación no produce `TrackerException`.

  El test también protege ante cambios del JDK en cómo `HttpClient` atiende la interrupción.

**Hechos verificados**:

- `junit-bom` en Maven Central: última GA de la línea 5 = 5.14.5. Existe JUnit 6 (6.1.3 GA).
- WireMock: `<release>` = 4.0.0-beta.44 (beta); última estable = 3.13.2; licencia "The Apache
  Software License, Version 2.0" (POM). Admite `@WireMockTest` y `WireMockExtension` para Jupiter
  (wiremock.org/docs/junit-jupiter/).
- NetBeans 32 trae `org.netbeans.libs.junit5` (Jupiter en el IDE) y `nbjunit`, basado en JUnit 4.
  No se necesita `nbjunit` salvo por `MockServices`.
- Para evitar conflictos de Jetty y Jackson en el classpath de test se usa
  `org.wiremock:wiremock-standalone`.

**Alternativas descartadas**:

- *`NbTestCase` / `NbModuleSuite`*: JUnit 4. Solo se considerarían si hiciera falta probar el
  arranque real de módulos.
- *JUnit 6*: requiere una enmienda de la constitución (principio VI dice "JUnit 5"). Se propone
  evaluarlo en una enmienda futura.
- *MockWebServer (OkHttp)*: arrastra Kotlin y OkHttp; WireMock es el estándar que ya cita la
  constitución.

---

## Decisiones diferidas

- **Escrituras (specs 003 y 004)**: probablemente se modelarán como **facets opcionales** ligados
  a `Capability`, obtenidos desde la conexión con un método genérico, por ejemplo:

  ```java
  <T> Optional<T> facet(Class<T> type);   // p. ej. facet(IssueTransitioner.class), facet(IssueCommenter.class)
  ```

  Un proveedor que soporte la operación declara la `Capability` correspondiente y devuelve el
  facet; si no, devuelve `Optional.empty()` y la UI muestra "no disponible". Así se mantiene el
  principio I sin `instanceof` ni métodos de escritura obligatorios en `IssueTrackerConnection`.
  **No se implementa en la 001**: el SPI de la 001 no tiene `facet()` ni ningún método de
  escritura. Por eso la API se declara inestable (`0.x`) hasta la 004.
- **Escritura en git (spec 002)**: ver R6.

## Riesgos abiertos

| ID | Riesgo | Mitigación |
|----|--------|------------|
| RK-1 | Parámetros de Jira DC v2 (`search`, `renderedFields`) no leídos en la documentación oficial. | Fixtures grabados contra Jira Software DC 10.3 y 11.3; el proveedor no se cierra sin ellos. |
| RK-2 | Comportamiento de tokens *fine-grained* con `GET /issues` no documentado. | Advertencia siempre visible para tokens `github_pat_` (FR-002c) y prueba manual documentada. |
| RK-3 | json-simple 1.1.1 no tiene mantenimiento. | Encapsulado tras `JsonReader`; plan B: wrapper de Gson. |
| RK-4 | `HttpClient` no aplica Basic en túneles de proxy HTTPS por defecto. | Documentar la limitación; evaluar instrucciones para el usuario si aparece en la práctica. |
| RK-5 | Saneador HTML propio insuficiente ante HTML complejo. | Fixtures con HTML real de los tres servidores y casos maliciosos (R3); plan B: wrapper de jsoup 1.24.1. |
| RK-6 | `HttpClient` sin `Authenticator` explícito no autentica el proxy; con el de NetBeans sin filtrar, podría responder a un 401 del servidor. | `ProxyOnlyAuthenticator`. Tests: (a) unitario: con `RequestorType.SERVER` devuelve `null` y con `PROXY` delega; (b) integración con WireMock: un 401 del servidor produce `AuthenticationFailedException`, sin reintento ni llamada al autenticador; (c) integración con WireMock como proxy que exige 407: la petición se completa con las credenciales del autenticador de proxy. |
| RK-7 | Un proveedor importa `org.json.simple` directamente. | `verifyRuntime=fail` de `nbm-maven-plugin` y `JsonEncapsulationTest` (R2). |
| RK-8 | Cancelar no aborta una petición HTTP en curso (el IDE sigue esperando). | `RequestProcessor` con `interruptThread=true` y `CancellationInterruptsSendTest` (R7). |
