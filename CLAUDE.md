# CLAUDE.md

Plugin para Apache NetBeans 32 que integra gestores de issues (GitHub, Jira). Principios y
restricciones en [.specify/memory/constitution.md](.specify/memory/constitution.md); cada
funcionalidad vive en `specs/NNN-*` (Spec Kit).

## Active Technologies

- Java con `--release 21`; Maven multi-módulo NBM (`nbm-maven-plugin` 14.5); APIs de NetBeans
  `RELEASE320`; groupId `com.apuntesdejava.nb.issuetracker` (001-issue-browsing).
- `java.net.http.HttpClient` con el proxy del IDE (`ProxyOnlyAuthenticator`) y TLS con CA
  importables; JSON con `org.netbeans.libs.json_simple`, solo dentro de `core.support`
  (001-issue-browsing).
- Tests: JUnit Jupiter 5.14.5 + WireMock 3.13.2 (`wiremock-standalone`), suite de contrato en
  `issue-tracker-contract-tests` (001-issue-browsing).
- Persistencia: Keyring (credenciales), `NbPreferences` y preferencias de proyecto (configuración);
  issues solo en memoria (001-issue-browsing).

## Project Structure

```text
issue-tracker-api/  issue-tracker-core/  issue-tracker-github/  issue-tracker-jira/
issue-tracker-ui/   issue-tracker-contract-tests/  issue-tracker-kit/
specs/001-issue-browsing/   # spec, plan, research, data-model, contracts, quickstart
```

## Commands

- `mvn -B clean verify`: build, RAT, verificación de dependencias NBM y tests (sin red real).

## Code Style

- Código, identificadores, Javadoc y commits en inglés; documentación y specs en español.
- Cabecera Apache 2.0 en cada archivo fuente.
- La UI y el core no dependen de clases de GitHub ni de Jira (principio I).

## Reglas del repositorio

- La cuenta de GitHub de este repositorio es `diegosilval` (remote
  `https://diegosilval@github.com/apuntesdejava/nb-issue-tracker-plugins.git`).
- Nunca cambiar la cuenta activa de `gh` (`gh auth switch`, `gh auth login`) ni usar tokens
  guardados de otras cuentas (`gh auth token`, `GH_TOKEN`, credential helpers alternativos).
- Ante cualquier error de autenticación o de permisos en `git push`, `git fetch` o `gh`:
  detenerse y preguntar al usuario. No intentar resolverlo por cuenta propia.
- **Fixtures de prueba**:
  - Nunca grabarlos desde instancias del trabajo o de clientes. Solo se permiten instancias propias
    (p. ej. Docker con licencia de evaluación) o fixtures escritos a mano.
  - Solo llevan datos sintéticos.
  - Al grabar, eliminar las cabeceras `Authorization` y `Cookie` antes de versionar.
