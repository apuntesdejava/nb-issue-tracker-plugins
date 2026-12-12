# Contrato: API y SPI neutral (`issue-tracker-api`)

**Feature**: [../spec.md](../spec.md) · **Modelo**: [../data-model.md](../data-model.md)

Firmas propuestas, sin implementación. El módulo exporta solo `…issuetracker.api` y
`…issuetracker.spi` (`publicPackages`). Ningún tipo de este contrato menciona GitHub ni Jira
(principio I).

Convenciones:

- Todos los tipos de valor son `record` inmutables. Las colecciones se copian con `List.copyOf` o
  `Set.copyOf` en el constructor compacto.
- Las operaciones remotas son **bloqueantes**, se ejecutan en `RequestProcessor` (nunca en el EDT)
  y declaran `throws TrackerException, InterruptedException`. Cancelar equivale a interrumpir el
  hilo (FR-026).
- Ningún `toString()`, mensaje de excepción ni log contiene credenciales (FR-007).
- **API inestable**: `issue-tracker-api` se publica con `OpenIDE-Module-Specification-Version`
  `0.x` hasta completar la spec 004 (escrituras). Mientras tanto puede cambiar de forma
  incompatible. El `package-info.java` de `api` y de `spi` lo declara en el Javadoc:

  ```java
  /**
   * Neutral issue tracker API. <strong>Unstable:</strong> this API may change incompatibly
   * until spec 004 is completed (specification version 0.x).
   */
  package com.apuntesdejava.nb.issuetracker.api;
  ```
- **Cancelación**: todo `RequestProcessor` del plugin se crea con `interruptThread = true`
  (`new RequestProcessor(name, throughput, true)`), de modo que `RequestProcessor.Task.cancel()`
  interrumpe el hilo y aborta un `HttpClient.send()` en curso. Lo verifica
  `CancellationInterruptsSendTest` (ver [../research.md](../research.md), R7).

## Paquete `com.apuntesdejava.nb.issuetracker.api`: modelo neutral

```java
// --- Identidad y configuración -------------------------------------------------------------

public record ConnectionId(String value) {
    public static ConnectionId newId();                 // UUID aleatorio
}

/** Configuración persistible de una conexión. No contiene secretos. */
public record ConnectionSettings(ConnectionId id, String providerId, String displayName, URI webUrl) {}

// --- Issues ---------------------------------------------------------------------------------

public record IssueKey(ConnectionId connectionId, String containerId, String localId, String displayKey) {}

public record IssueContainer(String id, String displayName, URI webUrl) {}

public enum StatusCategory { TODO, IN_PROGRESS, DONE }

public record Status(String id, String name, StatusCategory category) {}

public record Transition(String id, String name, Status target) {}

public record Person(String id, String displayName, Optional<String> login) {}

public record Label(String name) {}

public record IssueType(String id, String name) {}

public record Priority(String id, String name) {}

/** Cuerpo enriquecido. {@code serverHtml} viene del servidor SIN sanear. */
public record RichText(Optional<String> serverHtml, String plainText) {}

public record Comment(String id, Person author, Instant created, Instant updated, RichText body) {}

public record IssueSummary(
        IssueKey key,
        String title,
        Status status,
        List<Label> labels,
        Optional<IssueType> type,
        Optional<Priority> priority,
        List<Person> assignees,
        Instant updated,
        URI webUrl) {}

public record IssueDetail(
        IssueSummary summary,
        Person author,
        Instant created,
        RichText description,
        List<Comment> comments,          // orden cronológico ascendente
        List<Transition> transitions) {} // vacío si falta Capability.TRANSITIONS

// --- Capacidades consultables (FR-023) ------------------------------------------------------

public enum Capability {
    PRIORITY,          // IssueSummary.priority puede tener valor
    ISSUE_TYPE,        // IssueSummary.type puede tener valor
    LABELS,
    TRANSITIONS,       // IssueDetail.transitions informa transiciones del servidor
    STATUS_FILTER,     // StatusFilter.Specific y statuses(container)
    TEXT_SEARCH,       // IssueQuery.text
    ANY_ASSIGNEE,      // AssigneeFilter.ANY
    CONTAINER_FILTER   // IssueQuery.containerId
}

// --- Consulta y paginación ------------------------------------------------------------------

public sealed interface StatusFilter {
    record Any() implements StatusFilter {}
    record OpenOnly() implements StatusFilter {}                      // category != DONE
    record Specific(Set<String> statusIds) implements StatusFilter {} // requiere STATUS_FILTER
}

public enum AssigneeFilter { ME, ANY }

public enum SortField { UPDATED, CREATED }   // únicos órdenes en servidor; el resto de columnas
                                             // se ordena en la UI sobre lo cargado (FR-014)

public record Sort(SortField field, boolean descending) {
    public static Sort updatedDesc();
}

public record IssueQuery(
        Optional<String> text,
        StatusFilter status,
        AssigneeFilter assignee,
        Optional<String> containerId,
        Sort sort) {

    /** Compact constructor: ANY sin containerId -> IllegalArgumentException (FR-011b). */
    public IssueQuery {}

    /** Vista inicial / combinada: OpenOnly + ME + updated desc (FR-010, FR-011a). */
    public static IssueQuery myOpenIssues();
}

public record PageToken(String value) {}     // opaco para la UI

public record Page<T>(List<T> items, Optional<PageToken> next) {}
```

## Paquete `com.apuntesdejava.nb.issuetracker.api`: errores (FR-025)

**Reglas**:

- **Mismo paquete**: todas las subclases de `TrackerException` se declaran en el mismo paquete
  que ella (`com.apuntesdejava.nb.issuetracker.api`). Sin JPMS (los módulos NBM no son módulos
  con nombre), una clase `sealed` solo puede permitir subclases de su propio paquete; además, así
  la jerarquía queda cerrada y visible en un solo lugar. Añadir un tipo de error es un cambio de
  la API.
- **Mensajes**: `getMessage()` es **solo detalle técnico, en inglés**, saneado (sin credenciales)
  y pensado para el log. **Nunca** se muestra como texto principal al usuario. La UI construye el
  mensaje visible a partir del **tipo** de la excepción y de sus datos (`connection()`, `host()`,
  `retryAt()`, `resource()`, `found()`/`minimum()`, `key()`) con textos de `Bundle.properties`
  (ver [ui-contract.md](./ui-contract.md)). El detalle técnico solo aparece en el log o en un
  "Detalles" desplegable.

```java
/** Raíz sellada. getMessage(): detalle técnico en inglés, sin credenciales; nunca es el texto visible. */
public abstract sealed class TrackerException extends Exception
        permits NetworkUnavailableException, HostNotFoundException, UntrustedCertificateException,
                AuthenticationFailedException, PermissionDeniedException, RateLimitedException,
                ServerUnavailableException, UnsupportedServerVersionException,
                IssueNotFoundException, UnexpectedResponseException {

    protected TrackerException(ConnectionId connection, String safeDetail, Throwable cause);

    public ConnectionId connection();
}

public final class NetworkUnavailableException extends TrackerException {}   // sin red, timeout, conexión rechazada

public final class HostNotFoundException extends TrackerException {
    public String host();
}

public final class UntrustedCertificateException extends TrackerException {
    public List<X509Certificate> serverChain();   // para ofrecer "importar CA" (FR-002a)
}

public final class AuthenticationFailedException extends TrackerException {}  // 401: inválidas o vencidas

public final class PermissionDeniedException extends TrackerException {
    public Optional<String> resource();           // p. ej. "owner/repo" o "PROJ"
}

public final class RateLimitedException extends TrackerException {
    public Optional<Instant> retryAt();           // de Retry-After / x-ratelimit-reset (FR-028)
}

public final class ServerUnavailableException extends TrackerException {
    public int httpStatus();                      // 5xx
}

public final class UnsupportedServerVersionException extends TrackerException {
    public String found();
    public String minimum();                      // FR-002b
}

public final class IssueNotFoundException extends TrackerException {
    public IssueKey key();                        // issue eliminado o movido
}

public final class UnexpectedResponseException extends TrackerException {}    // respuesta no interpretable
```

La cancelación **no** es un `TrackerException`: es `InterruptedException`, y la UI la ignora
en silencio.

## Paquete `com.apuntesdejava.nb.issuetracker.spi`: lo que implementa cada proveedor

```java
/** Registrado con @ServiceProvider(service = IssueTrackerProvider.class). Sin estado. */
public interface IssueTrackerProvider {

    String id();                                  // estable, p. ej. "github", "jira-cloud", "jira-dc"

    String displayName();                         // localizado

    Optional<URI> defaultWebUrl();                // GitHub: https://github.com (FR-002)

    List<CredentialField> credentialFields();     // define el formulario (FR-003)

    /** Prueba de conexión (FR-004). Valida versión mínima y advierte de accesos parciales. */
    ConnectionTestResult test(ConnectionSettings settings, Credentials credentials)
            throws TrackerException, InterruptedException;

    /** Abre una conexión de trabajo. No hace red hasta la primera operación. */
    IssueTrackerConnection open(ConnectionSettings settings, Credentials credentials);
}

public record CredentialField(String id, String label, Kind kind) {
    public enum Kind { TEXT, EMAIL, SECRET }      // SECRET: siempre enmascarado (FR-008)
}

/** Contenedor de secretos. toString() enmascarado; close() borra los char[]. */
public final class Credentials implements AutoCloseable {
    public static Credentials of(Map<String, char[]> valuesByFieldId);
    public char[] get(String fieldId);
    @Override public void close();
    @Override public String toString();          // "Credentials[***]"
}

public record ConnectionTestResult(Person user, Optional<String> serverVersion, List<ConnectionWarning> warnings) {}

public record ConnectionWarning(Kind kind, String message) {
    public enum Kind { PARTIAL_REPOSITORY_ACCESS } // FR-002c
}

/** URL de un remote git ya normalizada por core (GitRemoteReader). */
public record GitRemoteUrl(String remoteName, String host, int port, String path) {}  // remoteName: "origin", "upstream"…

public interface IssueTrackerConnection extends AutoCloseable {

    ConnectionSettings settings();

    Set<Capability> capabilities();               // constante durante la vida de la conexión

    Person currentUser() throws TrackerException, InterruptedException;

    Page<IssueContainer> containers(Optional<String> nameFilter, Optional<PageToken> page)
            throws TrackerException, InterruptedException;

    /** Estados que ofrece el servidor para un contenedor. Requiere STATUS_FILTER. */
    List<Status> statuses(String containerId) throws TrackerException, InterruptedException;

    Page<IssueSummary> search(IssueQuery query, Optional<PageToken> page, int pageSize)
            throws TrackerException, InterruptedException;

    IssueDetail issue(IssueKey key) throws TrackerException, InterruptedException;

    /** Local, sin red: ¿este remote pertenece a esta conexión? (FR-020). */
    Optional<IssueContainer> matchRemote(GitRemoteUrl remote);

    @Override void close();                       // sin excepciones comprobadas
}
```

## Tipos de `issue-tracker-core` que usa la UI (no forman parte del SPI)

```java
package com.apuntesdejava.nb.issuetracker.core;

public final class ConnectionManager {               // en Lookup.getDefault()
    public static ConnectionManager getDefault();
    public List<ConnectionSettings> connections();
    public List<IssueTrackerProvider> providers();
    public ConnectionState state(ConnectionId id);   // UNTESTED, OK, NEEDS_CREDENTIALS
    public IssueTrackerConnection connection(ConnectionId id) throws TrackerException;
    public ConnectionSettings save(ConnectionSettings s, Credentials c);   // Keyring + NbPreferences
    public void delete(ConnectionId id);                                  // borra también el Keyring
    public void addChangeListener(ChangeListener l);
    public void removeChangeListener(ChangeListener l);
}

/** Vista combinada (FR-011a): consulta en paralelo; un fallo por conexión no anula las demás. */
public record CombinedResult(List<IssueSummary> issues, Map<ConnectionId, TrackerException> failures) {}

public final class HtmlSanitizer {
    public static String sanitize(String serverHtml, URI baseUri);   // lista blanca (research R3)
}
```

## Suite de contrato (`issue-tracker-contract-tests`)

```java
package com.apuntesdejava.nb.issuetracker.contract;

// Cuatro clases abstractas, una por historia, para que cada proveedor las vaya cumpliendo por
// fases (tasks.md T030). Cada proveedor extiende las cuatro con su fixture WireMock.

/** US1: prueba de conexión. */
public abstract class ConnectionTestContract {
    protected abstract ProviderFixture fixture();
    //  testWithValidCredentialsReturnsUser
    //  testWithInvalidCredentialsThrowsAuthenticationFailed
    //  credentialsNeverAppearInExceptionsOrToString
}

/** US2/US3: búsqueda y paginación. */
public abstract class IssueSearchContract {
    protected abstract ProviderFixture fixture();
    //  myOpenIssuesExcludesDoneAndIsSortedByUpdatedDesc
    //  searchPaginatesUntilNextIsEmpty
    //  anyAssigneeWithoutContainerIsRejected
    //  capabilityAbsentMeansFieldAlwaysEmpty         (p. ej. sin PRIORITY → priority vacío)
    //  rateLimitResponseThrowsRateLimitedWithRetryAt
    //  serverErrorThrowsServerUnavailable
}

/** US4: detalle. */
public abstract class IssueDetailContract {
    protected abstract ProviderFixture fixture();
    //  issueDetailCommentsAreChronological
    //  missingIssueThrowsIssueNotFound
}

/** US5: asociación con remotes git. */
public abstract class RemoteMatchContract {
    protected abstract ProviderFixture fixture();
    //  matchRemoteIsLocalAndDoesNotCallServer
}

/**
 * FR-027 (solo lectura): las cuatro clases lo invocan en @AfterEach. Falla si el journal de
 * WireMock contiene métodos distintos de GET, salvo las excepciones declaradas por el fixture.
 */
public final class ReadOnlyRequestVerifier {
    public static void assertOnlyReadRequests(WireMockServer server, Set<String> readOnlyPostExceptions);
}

public interface ProviderFixture extends AutoCloseable {
    IssueTrackerProvider provider();
    ConnectionSettings settings();          // apunta al WireMock local
    Credentials validCredentials();
    Credentials invalidCredentials();
    IssueKey existingIssue();
    IssueKey missingIssue();
    void stubRateLimited(Duration retryAfter);
    void stubServerError(int status);
    WireMockServer server();
    /** Rutas POST de solo lectura admitidas (p. ej. una búsqueda que solo exista por POST). Hoy: vacío. */
    default Set<String> readOnlyPostExceptions() { return Set.of(); }
}
```
