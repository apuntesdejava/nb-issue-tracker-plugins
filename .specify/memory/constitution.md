<!--
SYNC IMPACT REPORT (borrador temporal: eliminar antes de hacer commit de la constitución)
- Cambio de versión: (plantilla sin ratificar) → 1.0.0
- Principios: los 10 son nuevos (ratificación inicial).
  I. Abstracción por interfaz (SPI)
  II. Plataforma NetBeans y APIs públicas
  III. Dependencias mínimas
  IV. Seguridad de credenciales y del hilo de UI
  V. Operaciones de escritura explícitas
  VI. Testing sin red real y tests de contrato
  VII. Licencia Apache 2.0
  VIII. Idioma
  IX. Simplicidad y UX nativa de NetBeans
  X. Versionado semántico y desarrollo guiado por specs
- Secciones añadidas: Restricciones técnicas, Flujo de desarrollo y puertas de calidad,
  Governance.
- Secciones eliminadas: ninguna.
- Plantillas revisadas (no modificadas; leen la constitución en tiempo de ejecución):
  ✅ .specify/templates/plan-template.md ("Constitution Check" se deriva de este archivo)
  ✅ .specify/templates/spec-template.md (sin referencias que cambiar)
  ✅ .specify/templates/tasks-template.md (sin referencias que cambiar)
  ✅ .specify/templates/checklist-template.md (sin referencias que cambiar)
- TODOs diferidos: ninguno.
- Hechos verificados el 2026-12-11:
  · Página de descarga de NetBeans 32: "supports running on JDK 27, 25 or 21".
  · Maven Central: artefactos org.netbeans.api:*:RELEASE320 publicados;
    nbm-maven-plugin última versión 14.5.
  · org-openide-util RELEASE320: bytecode major 65 (Java 21), "Java > 21";
    org-openide-util-lookup, -windows, keyring, progress, options-api: "Java > 17".
-->

# nb-issue-tracker-plugins Constitution

Plugin para Apache NetBeans 32 que integra gestores de issues (GitHub Issues y Jira, extensible a
otros) para listar issues, avanzar su estado, crear ramas git desde un issue y registrar commits
como comentarios del issue.

## Core Principles — Principios fundamentales

### I. Abstracción por interfaz (SPI) (NO NEGOCIABLE)

- El IDE y la UI MUST depender exclusivamente de una API neutral: `Issue`, `IssueKey`,
  `Transition`, `Comment`, `IssueQuery`, `IssueTrackerProvider` e `IssueTrackerConnection`
  (y los tipos auxiliares que se añadan a ese mismo módulo API).
- Cada servidor (GitHub, Jira y futuros como GitLab o Redmine) MUST ser un módulo proveedor
  independiente, descubierto vía `Lookup` y registrado con `@ServiceProvider`.
- Ningún módulo fuera de un módulo proveedor MAY importar clases, DTOs o constantes específicas
  de GitHub, Jira u otro servidor. Las capacidades que no todos los servidores ofrecen se
  modelan en la API como capacidades consultables, no con `instanceof` sobre proveedores.
- El módulo API MUST exportar solo sus paquetes públicos (`publicPackages`); los paquetes de
  implementación de cada proveedor MUST permanecer privados.

**Razón**: añadir un nuevo gestor de issues debe consistir en añadir un módulo, sin tocar la UI
ni el núcleo.

### II. Plataforma NetBeans y APIs públicas

- El proyecto MUST ser Maven multi-módulo con empaquetado `nbm` mediante
  `org.apache.netbeans.utilities:nbm-maven-plugin`.
- Las dependencias de plataforma MUST usar los artefactos `org.netbeans.api:*:RELEASE320`
  (NetBeans 32), centralizados en un BOM o `dependencyManagement` del POM padre.
- Solo se permiten APIs públicas y estables de NetBeans. Dependencias "friend", de
  implementación (`impl`) o de módulos no exportados están PROHIBIDAS salvo justificación
  documentada en el `plan.md` de la spec correspondiente (sección "Complexity Tracking"),
  indicando la alternativa pública descartada y el plan de salida.

**Razón**: las APIs públicas tienen compatibilidad garantizada entre versiones del IDE; las
internas rompen el plugin en cada actualización.

### III. Dependencias mínimas

- Para HTTP MUST usarse `java.net.http.HttpClient`; para el resto, APIs del JDK o de la
  plataforma NetBeans antes que librerías externas.
- Toda librería externa MUST: (a) justificarse en el plan de la spec que la introduce,
  (b) tener licencia compatible con Apache 2.0 (categoría A de la ASF), y (c) empaquetarse como
  módulo wrapper propio, nunca embebida dentro de un módulo funcional.
- Las dependencias solo de test (JUnit, WireMock) quedan fuera de esta restricción de
  empaquetado, pero MUST seguir siendo compatibles con Apache 2.0.

**Razón**: menos dependencias reduce conflictos de classpath en el IDE, tamaño del NBM y
superficie de ataque.

### IV. Seguridad de credenciales y del hilo de UI (NO NEGOCIABLE)

- Tokens, contraseñas y cualquier credencial MUST almacenarse únicamente mediante la Keyring API
  de NetBeans (`org.netbeans.api.keyring.Keyring`).
- Las credenciales MUST NOT aparecer en `NbPreferences`, archivos de configuración, logs,
  mensajes de excepción, diálogos de error ni en la salida de tests. Las cabeceras de
  autorización MUST enmascararse en cualquier traza.
- Ninguna operación de red o de E/S lenta MAY ejecutarse en el EDT de Swing. MUST usarse
  `RequestProcessor` y mostrarse progreso con `ProgressHandle` en operaciones visibles para el
  usuario; la actualización de componentes vuelve al EDT.
- Las conexiones MUST usar HTTPS salvo configuración explícita del usuario para servidores
  internos, y MUST respetar la configuración de proxy del IDE.

**Razón**: el plugin maneja tokens con permisos de escritura sobre repositorios y proyectos;
un IDE congelado o un token filtrado son fallos inaceptables.

### V. Operaciones de escritura explícitas

- Avanzar el estado de un issue, comentar un issue y crear ramas git MUST ocurrir solo como
  resultado de una acción explícita del usuario o tras su confirmación.
- Registrar commits como comentarios del issue MUST poder activarse o desactivarse por
  repositorio, y MUST estar desactivado por defecto.
- Ninguna operación de escritura MAY reintentarse automáticamente de forma que pueda duplicar
  comentarios o transiciones.

**Razón**: el plugin actúa sobre sistemas compartidos por equipos; el usuario debe controlar
cada efecto visible para otros.

### VI. Testing sin red real y tests de contrato

- Los tests MUST usar JUnit 5 (Jupiter).
- Los conectores MUST probarse contra servidores HTTP simulados (WireMock o equivalente). El
  build MUST NOT acceder a red real ni a servidores GitHub/Jira reales.
- La API neutral MUST incluir una suite de tests de contrato reutilizable que todo proveedor
  MUST ejecutar y superar antes de considerarse completo.
- Todo bug corregido en un conector MUST acompañarse de un test que lo reproduzca.

**Razón**: builds deterministas y reproducibles, y garantía de que todos los proveedores se
comportan igual ante la UI.

### VII. Licencia Apache 2.0

- El proyecto se distribuye bajo Apache License 2.0, con archivos `LICENSE` y `NOTICE` en la
  raíz.
- Cada archivo fuente (Java, XML, properties, scripts) MUST incluir la cabecera de licencia
  Apache 2.0; su presencia SHOULD verificarse automáticamente en el build (p. ej. Apache RAT o
  license-maven-plugin).
- Las atribuciones requeridas por dependencias empaquetadas MUST reflejarse en `NOTICE`.

### VIII. Idioma

- Specs, planes, checklists y documentación de usuario MUST redactarse en español.
- Código, identificadores, Javadoc, comentarios de código y mensajes de commit MUST estar en
  inglés.
- Los textos visibles en la UI MUST residir en `Bundle.properties` (o `@NbBundle.Messages`)
  para permitir localización; el idioma base es inglés.

### IX. Simplicidad y UX nativa de NetBeans

- Las funcionalidades MAY inspirarse en IntelliJ (Tasks & Contexts) pero MUST NOT clonar su UI
  ni su terminología cuando NetBeans tenga un equivalente propio.
- La UX MUST seguir las convenciones nativas de NetBeans: configuración en Tools → Options
  (`OptionsPanelController`), vistas en `TopComponent`, acciones registradas con
  `@ActionRegistration`/`@ActionReference` en menús y menús contextuales.
- Se implementa lo mínimo necesario para la spec en curso (YAGNI); toda complejidad adicional
  MUST justificarse en el plan.

### X. Versionado semántico y desarrollo guiado por specs

- El proyecto MUST usar versionado semántico (MAJOR.MINOR.PATCH) y mantener un `CHANGELOG.md`
  (formato Keep a Changelog) actualizado en cada cambio visible.
- La versión de especificación de cada módulo NBM (`OpenIDE-Module-Specification-Version`)
  MUST incrementarse cuando cambie su API pública.
- Cada funcionalidad MUST entrar por su propia spec en `specs/` (flujo Spec Kit: specify →
  plan → tasks → implement); no se aceptan funcionalidades sin spec.

## Restricciones técnicas

- **IDE objetivo**: Apache NetBeans 32 (publicado en noviembre de 2026). Artefactos Maven
  `org.netbeans.api:*:RELEASE320`, verificados en Maven Central el 2026-12-11.
- **JDK mínimo para ejecutar NetBeans 32**: JDK 21. La página oficial de descarga indica que
  NetBeans 32 "supports running on JDK 27, 25 or 21"; se recomienda la última actualización
  disponible de cualquiera de ellos.
- **Bytecode de los módulos**: MUST compilarse con `maven.compiler.release=21` (class file
  major 65). Justificación: 21 es el JDK mínimo de ejecución del IDE y `org-openide-util`
  RELEASE320 ya está compilado para Java 21 (`OpenIDE-Module-Java-Dependencies: Java > 21`);
  otros APIs (Lookup, Windows, Keyring, Progress, Options) declaran `Java > 17`. Un `release`
  superior a 21 MUST NOT usarse mientras NetBeans soporte ejecutarse sobre JDK 21.
- **JDK de build**: JDK 21 o superior, siempre con `--release 21`.
- **Empaquetado**: `nbm-maven-plugin` (última versión verificada: 14.5); cada módulo declara
  dependencias de módulo explícitas y sus `publicPackages`.
- **Estructura de módulos esperada**: módulo API neutral, módulos proveedores (uno por
  servidor), módulo(s) de UI/integración con git, módulos wrapper para librerías externas y un
  módulo de tests de contrato reutilizable.

## Flujo de desarrollo y puertas de calidad

- Todo `plan.md` MUST incluir un "Constitution Check" que verifique, como mínimo: aislamiento
  SPI (I), uso exclusivo de APIs públicas (II), justificación de dependencias (III), Keyring y
  ausencia de red en EDT (IV), confirmación de escrituras (V) y estrategia de tests sin red (VI).
- Un cambio MUST NOT integrarse si el build Maven (`mvn verify`) falla, si faltan cabeceras de
  licencia o si algún proveedor no supera la suite de contrato.
- Las revisiones de código MUST verificar que no se registran credenciales y que no hay
  dependencias de proveedor fuera de su módulo.

## Governance

- Esta constitución prevalece sobre cualquier otra práctica o guía del proyecto. En caso de
  conflicto, se aplica la constitución.
- **Enmiendas**: se proponen mediante un cambio a `.specify/memory/constitution.md` (vía
  `/speckit-constitution`) que incluya la motivación, el impacto sobre specs/planes existentes
  y, si aplica, un plan de migración. La enmienda se aprueba por revisión del mantenedor del
  proyecto y se registra en el historial de git y en `CHANGELOG.md`.
- **Versionado de la constitución**: MAJOR para eliminar o redefinir de forma incompatible un
  principio o regla de gobernanza; MINOR para añadir un principio o sección, o ampliar
  materialmente una guía; PATCH para aclaraciones y correcciones de redacción.
- **Cumplimiento**: cada spec, plan y revisión MUST comprobar el cumplimiento de esta
  constitución. Toda excepción MUST documentarse en el "Complexity Tracking" del plan
  correspondiente con su justificación; las excepciones no documentadas son defectos.
- **Revisión periódica**: las Restricciones técnicas MUST revisarse al adoptar una nueva
  versión mayor de NetBeans (cambio de `RELEASE3xx` o de JDK mínimo de ejecución).

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
