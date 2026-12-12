# Feature Specification: Conexión y consulta de issues desde NetBeans (solo lectura)

**Feature Branch**: `001-issue-browsing`

**Created**: 2026-12-11

**Status**: Draft

**Input**: User description: "Conexión y consulta de issues desde NetBeans (solo lectura). Un
desarrollador trabaja en NetBeans con proyectos cuyos issues viven en GitHub Issues o en Jira
(Cloud o Data Center/Server). Hoy tiene que salir al navegador para ver qué le toca. Esta
funcionalidad le permite ver y consultar esos issues sin salir del IDE. Es la base para las
funcionalidades futuras (crear ramas, avanzar estados y comentar commits), que no entran en esta
spec."

## Clarifications

### Session 2026-12-11

- Q: ¿Qué vista muestra la ventana de issues al abrirse cuando hay más de una conexión? → A: La
  vista combinada "Todos mis issues" la primera vez; después, la última vista que el usuario usó.
- Q: ¿Es obligatorio elegir un proyecto o repositorio cuando el filtro de asignado es
  "cualquiera"? → A: Se usa el proyecto o repositorio asociado al proyecto de NetBeans activo; si
  no hay asociación, "cualquiera" solo se habilita después de elegir un proyecto o repositorio.
- Q: ¿Dónde se abre el detalle de un issue? → A: En una pestaña del área de editores, una por
  issue, sin duplicar si ya está abierta.
- Q: ¿Cuál es la versión mínima de Jira Data Center/Server soportada? → A: La LTS más antigua
  que Atlassian sigue soportando. Verificado el 2026-12-11: Jira Software Data Center 10.3 LTS
  (fin de soporte 31 de marzo de 2027; LTS más reciente: 11.3). Fuente: Atlassian Support End of
  Life Policy. El mínimo se revisa cada año.
- Q: ¿Qué tipos de token personal de GitHub se aceptan? → A: Ambos (*classic* y
  *fine-grained*); la prueba de conexión avisa si el token no ve todos los repositorios.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Registrar y probar una conexión (Priority: P1)

El desarrollador registra una conexión a un servidor de issues indicando el tipo de servidor
(GitHub, Jira Cloud o Jira Data Center/Server), la URL, las credenciales que corresponden a ese
tipo y un nombre visible. Antes de guardar puede probar la conexión y ver si funciona y con qué
usuario se autenticó. Al guardar, las credenciales quedan en el almacén seguro del IDE.

**Why this priority**: sin una conexión válida no hay nada que consultar; es el requisito previo
de todas las demás historias.

**Independent Test**: registrar una conexión contra un servidor de prueba, pulsar "Probar",
guardar, reiniciar el IDE y comprobar que la conexión sigue disponible sin volver a escribir las
credenciales y que estas no aparecen en ningún archivo de configuración legible.

**Acceptance Scenarios**:

1. **Given** no hay conexiones, **When** el usuario elige el tipo "GitHub", **Then** el
   formulario pide URL (con `https://github.com` propuesto y editable para GitHub Enterprise
   Server), nombre visible y token personal.
2. **Given** el usuario elige "Jira Cloud", **When** se muestra el formulario, **Then** pide URL
   del sitio, nombre visible, email y API token.
3. **Given** el usuario elige "Jira Data Center/Server", **When** se muestra el formulario,
   **Then** pide URL del servidor, nombre visible y token personal.
4. **Given** un formulario completo con credenciales válidas, **When** el usuario pulsa "Probar
   conexión", **Then** ve un mensaje de éxito con el nombre del usuario autenticado y el IDE
   sigue respondiendo mientras se realiza la prueba.
5. **Given** credenciales inválidas, **When** prueba la conexión, **Then** ve un mensaje claro
   indicando que las credenciales fueron rechazadas, sin mostrar la credencial.
6. **Given** una conexión guardada, **When** el usuario la edita, **Then** el campo de credencial
   aparece enmascarado y solo se reemplaza si escribe un valor nuevo.
7. **Given** una conexión guardada, **When** el usuario la elimina y confirma, **Then** la
   conexión y sus credenciales desaparecen del IDE y del almacén seguro.
8. **Given** un token de GitHub *fine-grained* con acceso solo a algunos repositorios, **When**
   el usuario prueba la conexión, **Then** la prueba tiene éxito y muestra una advertencia de que
   algunos issues podrían no aparecer.
9. **Given** un servidor Jira Data Center/Server con una versión anterior a la mínima soportada,
   **When** el usuario prueba la conexión, **Then** ve que la versión del servidor no está
   soportada y cuál es la mínima.

---

### User Story 2 - Ver mis issues asignados (Priority: P1)

El desarrollador abre una ventana del IDE que lista los issues asignados a él, con clave, título,
estado, tipo o labels, prioridad (si el servidor la tiene) y fecha de última actualización.

**Why this priority**: es el valor central de la funcionalidad: saber qué le toca sin salir del
IDE.

**Independent Test**: con una conexión de prueba que tiene issues asignados al usuario, abrir la
ventana y comprobar que aparecen todos con sus columnas, ordenados por fecha de actualización.

**Acceptance Scenarios**:

1. **Given** una conexión válida, **When** el usuario abre la ventana de issues por primera vez,
   **Then** ve la vista combinada "Todos mis issues" con los issues abiertos asignados a él, con
   clave, título, estado, tipo/labels, prioridad y fecha de actualización, ordenados del más
   reciente al más antiguo.
2. **Given** un servidor sin concepto de prioridad, **When** se muestra la lista, **Then** la
   columna de prioridad aparece vacía o marcada como "no disponible" sin mostrar ningún error.
3. **Given** que la consulta tarda, **When** la lista se está cargando, **Then** se muestra un
   indicador de progreso, el IDE sigue respondiendo y el usuario puede cancelar la carga.
4. **Given** que el usuario no tiene issues asignados, **When** carga la lista, **Then** ve un
   mensaje de "sin issues" en lugar de una tabla vacía sin explicación.
5. **Given** el servidor no responde, **When** se carga la lista, **Then** se informa el problema
   en la propia ventana con una opción para reintentar.
6. **Given** que el usuario cerró la ventana estando en la vista de una conexión concreta,
   **When** la vuelve a abrir, **Then** se muestra esa misma vista.
7. **Given** una carga de issues en curso, **When** el usuario cierra la ventana o el IDE,
   **Then** la carga se cancela sin errores ni diálogos pendientes.

---

### User Story 3 - Filtrar, buscar y refrescar (Priority: P2)

El desarrollador filtra la lista por texto, estado, "asignado a mí / cualquiera", y proyecto o
repositorio, y refresca la lista cuando quiere ver cambios.

**Why this priority**: con muchos issues la lista sin filtros pierde utilidad, pero la lista
básica ya aporta valor por sí sola.

**Independent Test**: con un conjunto conocido de issues de prueba, aplicar cada filtro por
separado y combinados, y comprobar que el resultado coincide con lo esperado; luego modificar un
issue en el servidor y refrescar.

**Acceptance Scenarios**:

1. **Given** la lista cargada, **When** el usuario escribe un texto de búsqueda, **Then** ve solo
   los issues cuyo título o descripción coinciden con ese texto.
2. **Given** la lista cargada, **When** filtra por un estado, **Then** ve solo issues en ese
   estado; los estados ofrecidos son los que usa el servidor.
3. **Given** el filtro "asignado a mí" activo y un proyecto o repositorio elegido (o asociado al
   proyecto de NetBeans activo), **When** lo cambia a "cualquiera", **Then** ve issues de todos
   los asignados (y sin asignar) de ese proyecto o repositorio.
4. **Given** varios proyectos o repositorios disponibles, **When** elige uno, **Then** la lista
   se limita a ese proyecto o repositorio.
5. **Given** un issue que cambió en el servidor, **When** el usuario pulsa "Refrescar", **Then**
   la lista muestra los datos actuales manteniendo los filtros aplicados.
6. **Given** un filtro que el servidor no admite, **When** se muestra la barra de filtros,
   **Then** ese filtro aparece deshabilitado con una explicación, sin producir errores.
7. **Given** ningún proyecto o repositorio elegido ni asociado al proyecto de NetBeans activo,
   **When** el usuario mira el filtro de asignado, **Then** la opción "cualquiera" aparece
   deshabilitada con la indicación de elegir primero un proyecto o repositorio.
8. **Given** una lista con más resultados de los cargados, **When** el usuario ordena por fecha de
   actualización o de creación, **Then** la lista se vuelve a consultar con ese orden en el
   servidor; **When** ordena por otra columna (por ejemplo, título o prioridad), **Then** se
   ordenan solo los issues cargados y se muestra la indicación "ordenado sobre N issues
   cargados".

---

### User Story 4 - Ver el detalle de un issue (Priority: P2)

El desarrollador abre un issue desde la lista y ve su descripción, comentarios, estado actual y
las transiciones de estado disponibles (solo informativas), además de un enlace para abrirlo en
el navegador.

**Why this priority**: permite entender un issue sin salir del IDE; depende de la lista (P1).

**Independent Test**: abrir un issue de prueba con descripción con formato, varios comentarios y
transiciones conocidas, y comprobar que todo se muestra correctamente y que el enlace abre la URL
exacta del issue en el navegador.

**Acceptance Scenarios**:

1. **Given** la lista de issues, **When** el usuario abre un issue, **Then** se abre una pestaña
   en el área de editores con clave, título, estado, tipo/labels, prioridad, asignado, autor,
   fechas, descripción y comentarios en orden cronológico.
2. **Given** el detalle abierto, **When** el usuario mira las transiciones, **Then** ve los
   estados a los que podría pasar el issue, sin ningún control que permita ejecutarlas.
3. **Given** el detalle abierto, **When** el usuario pulsa "Abrir en el navegador", **Then** se
   abre el issue en el navegador configurado en el IDE.
4. **Given** una descripción con formato del servidor (Markdown en GitHub, formato enriquecido
   en Jira), **When** se muestra, **Then** se ve legible (títulos, listas, enlaces, bloques de
   código), sin marcas de formato en crudo.
5. **Given** un servidor que no informa transiciones, **When** se muestra el detalle, **Then** la
   sección indica "no disponible para este servidor".
6. **Given** un issue ya abierto en una pestaña, **When** el usuario lo vuelve a abrir desde la
   lista, **Then** se activa la pestaña existente en lugar de abrir otra.

---

### User Story 5 - Asociar un proyecto de NetBeans con una conexión (Priority: P3)

El desarrollador asocia un proyecto abierto en NetBeans con una conexión y con un repositorio o
proyecto remoto, de modo que la ventana de issues pueda mostrar por defecto los issues de ese
proyecto. Si el proyecto es git y su remote apunta a GitHub, la asociación se le sugiere
automáticamente.

**Why this priority**: mejora la comodidad y prepara las funcionalidades futuras (ramas,
commits), pero la consulta funciona sin ella.

**Independent Test**: abrir un proyecto git cuyo remote es un repositorio de GitHub con una
conexión GitHub registrada, aceptar la sugerencia y comprobar que el filtro de repositorio queda
preseleccionado al consultar issues desde ese proyecto.

**Acceptance Scenarios**:

1. **Given** un proyecto git cuyo remote apunta a un repositorio de GitHub y existe una conexión
   GitHub para ese servidor, **When** el usuario abre las propiedades del proyecto (o la primera
   vez que consulta issues desde él), **Then** se le sugiere la asociación con esa conexión y
   repositorio, y puede aceptarla o rechazarla.
2. **Given** un proyecto sin asociación, **When** el usuario la configura manualmente, **Then**
   puede elegir una conexión y un repositorio o proyecto remoto de una lista.
3. **Given** un proyecto asociado, **When** el usuario pide ver los issues del proyecto,
   **Then** la lista se abre filtrada por ese repositorio o proyecto remoto.
4. **Given** una asociación cuya conexión fue eliminada, **When** el usuario abre el proyecto,
   **Then** la asociación se marca como rota con opción de reasignarla, sin errores.
5. **Given** que el usuario rechazó una sugerencia, **When** vuelve a abrir el proyecto,
   **Then** no se le vuelve a sugerir la misma asociación.
6. **Given** un proyecto git con remotes `origin` y `upstream` de GitHub, y `origin` apunta a una
   conexión registrada, **When** se sugiere la asociación, **Then** se propone el repositorio de
   `origin`.
7. **Given** un proyecto git sin `origin` coincidente y con varios remotes de GitHub, **When** se
   sugiere la asociación, **Then** el usuario elige el remote antes de aceptar.

---

### User Story 6 - Gestionar varias conexiones (Priority: P3)

El desarrollador mantiene varias conexiones a la vez (por ejemplo, GitHub personal y el Jira del
trabajo) y elige con cuál trabajar en la ventana de issues.

**Why this priority**: es habitual, pero una sola conexión ya cubre el caso principal.

**Independent Test**: registrar una conexión GitHub y una Jira, y comprobar que ambas se listan,
que se puede consultar cada una y que un fallo en una no afecta a la otra.

**Acceptance Scenarios**:

1. **Given** dos o más conexiones, **When** el usuario abre la configuración, **Then** ve todas
   con su nombre visible, tipo, URL y estado de la última prueba.
2. **Given** dos conexiones, **When** el usuario usa la ventana de issues, **Then** puede elegir
   entre la vista de una conexión concreta o la vista combinada "Todos mis issues".
3. **Given** la vista combinada "Todos mis issues", **When** se muestra la lista, **Then**
   contiene los issues asignados al usuario en todas las conexiones, cada fila indica de qué
   conexión viene, y los únicos filtros disponibles son "asignado a mí" y texto.
4. **Given** la vista combinada, **When** el usuario quiere filtrar por estado, **Then** el filtro
   de estado aparece deshabilitado con la indicación de que solo está disponible en la vista de
   una conexión.
5. **Given** una conexión con credenciales vencidas y otra válida, **When** el usuario consulta,
   **Then** la conexión válida funciona normalmente y la vencida muestra un aviso para actualizar
   sus credenciales; en la vista combinada, los issues de la conexión válida se siguen mostrando.
6. **Given** dos conexiones con el mismo nombre visible, **When** el usuario intenta guardar la
   segunda, **Then** se le pide un nombre distinto.

---

### Edge Cases

- **Sin red**: cualquier consulta informa "sin conexión de red" con opción de reintentar; el IDE
  no se bloquea ni muestra trazas técnicas.
- **Credenciales vencidas o revocadas** después de guardadas: la conexión se marca como "requiere
  credenciales" y se ofrece un acceso directo a editarla.
- **Límite de uso (rate limit)** alcanzado: se informa que el servidor limitó las consultas y,
  si el servidor lo indica, cuándo se podrá volver a consultar; no se reintenta automáticamente
  en bucle.
- **Servidor caído o con error interno**: mensaje claro con el nombre de la conexión afectada y
  opción de reintentar.
- **Permisos insuficientes** (el token no tiene acceso a un repositorio o proyecto): se indica
  qué recurso no es accesible, sin ocultar el resto de resultados.
- **URL mal escrita o certificado no confiable**: la prueba de conexión indica el problema
  concreto (servidor no encontrado, certificado no válido) antes de guardar.
- **Gran cantidad de issues** (cientos o miles): la lista se carga por páginas y permite pedir
  más resultados sin congelar la ventana.
- **Issue eliminado o movido** mientras se ve su detalle: al refrescar se informa que ya no
  existe o se movió. Seguir la clave nueva queda fuera de alcance (ver Out of Scope).
- **Pull requests de GitHub**: no aparecen en la lista de issues (ver Assumptions).
- **Proyecto git con varios remotes**: se prioriza `origin` si apunta a una conexión GitHub
  registrada; si no existe o no coincide y hay varios remotes de GitHub, el usuario elige cuál
  asociar. Si ningún remote es de GitHub, no se sugiere asociación automática.
- **Cerrar la ventana o el IDE durante una carga**: la operación se cancela sin errores ni
  diálogos pendientes.

## Requirements *(mandatory)*

### Functional Requirements

**Conexiones**

- **FR-001**: El sistema MUST permitir registrar una conexión con: tipo de servidor, URL, nombre
  visible único y las credenciales que exige el tipo elegido.
- **FR-002**: El sistema MUST soportar en esta versión los tipos GitHub (token personal), Jira
  Cloud (email + API token) y Jira Data Center/Server (token personal). El tipo GitHub MUST
  proponer la URL `https://github.com` por defecto y permitir cambiarla para GitHub Enterprise
  Server.
- **FR-002a**: Los servidores con certificados internos (GitHub Enterprise Server y Jira Data
  Center/Server) MUST tratarse igual: si el certificado no es confiable para el IDE, la prueba
  de conexión lo informa como "certificado no válido" antes de guardar.
- **FR-002b**: El tipo Jira Data Center/Server MUST soportar como mínimo Jira Software Data Center
  10.3 LTS, la LTS más antigua con soporte de Atlassian al 2026-12-11. Con una versión anterior,
  la prueba de conexión MUST avisar que la versión no está soportada. Este mínimo MUST revisarse
  al menos una vez al año (y cuando la versión mínima pierda soporte) y actualizarse a la LTS
  más antigua soportada en ese momento.
- **FR-002c**: El tipo GitHub MUST aceptar tokens personales *classic* y *fine-grained*. Si el
  token no tiene acceso a todos los repositorios del usuario, la prueba de conexión MUST
  informarlo como advertencia (no como error), indicando que algunos issues podrían no aparecer.
- **FR-003**: El formulario de conexión MUST mostrar solo los campos de credenciales que
  corresponden al tipo seleccionado.
- **FR-004**: El usuario MUST poder probar una conexión antes de guardarla; el resultado indica
  éxito (con el usuario autenticado) o la causa concreta del fallo.
- **FR-005**: Los usuarios MUST poder editar y eliminar conexiones; eliminar requiere
  confirmación y borra también sus credenciales.
- **FR-006**: El sistema MUST permitir varias conexiones simultáneas, de cualquier combinación
  de tipos, y elegir con cuál consultar.
- **FR-007**: Las credenciales MUST guardarse solo en el almacén seguro de credenciales del IDE;
  nunca en texto plano en archivos de configuración, registros, mensajes de error ni pantallas.
- **FR-008**: Los campos de credencial MUST mostrarse siempre enmascarados.

**Lista de issues**

- **FR-009**: El sistema MUST ofrecer una ventana del IDE que liste issues con: clave, título,
  estado, tipo y/o labels, prioridad (si existe) y fecha de última actualización.
- **FR-010**: La primera vez que se abre, la ventana MUST mostrar la vista combinada "Todos mis
  issues" (issues abiertos asignados al usuario autenticado en cada conexión, ordenados por fecha
  de actualización descendente); en aperturas posteriores MUST mostrar la última vista que el
  usuario usó (combinada o de una conexión concreta).
- **FR-011**: En la vista de una conexión, el usuario MUST poder filtrar por texto, estado,
  asignado (a mí / cualquiera) y proyecto o repositorio, y combinar los filtros.
- **FR-011b**: El filtro de asignado "cualquiera" MUST aplicarse siempre a un único proyecto o
  repositorio: el asociado al proyecto de NetBeans activo si existe; si no, "cualquiera" MUST
  permanecer deshabilitado hasta que el usuario elija un proyecto o repositorio.
- **FR-011a**: El sistema MUST ofrecer una vista combinada "Todos mis issues" con los issues
  asignados al usuario en todas sus conexiones. En ella solo se puede filtrar por "asignado a mí"
  y por texto; cada fila MUST indicar la conexión de origen. Los filtros por estado (y por
  proyecto o repositorio) solo están disponibles en la vista de una conexión.
- **FR-012**: El usuario MUST poder refrescar la lista manualmente conservando los filtros
  activos.
- **FR-013**: La lista MUST cargarse por páginas y permitir solicitar más resultados.
- **FR-014**: La lista MUST permitir ordenar por cualquiera de sus columnas. El orden por fecha de
  actualización y por fecha de creación lo aplica el servidor sobre todos los resultados. El
  resto de columnas se ordena solo sobre los issues ya cargados, y la lista MUST indicar de forma
  visible que ese orden se aplica sobre los N issues cargados (por ejemplo, "Ordenado sobre 50
  issues cargados").

**Detalle de issue**

- **FR-015**: El usuario MUST poder abrir el detalle de un issue con: clave, título, estado,
  tipo/labels, prioridad, asignado, autor, fechas de creación y actualización, descripción y
  comentarios en orden cronológico.
- **FR-015a**: El detalle MUST abrirse en una pestaña del área de editores del IDE, una por
  issue; abrir un issue que ya tiene pestaña MUST activar esa pestaña en lugar de duplicarla.
- **FR-016**: El detalle MUST mostrar las transiciones de estado disponibles en modo solo
  lectura, sin controles que las ejecuten.
- **FR-017**: El detalle MUST ofrecer una acción para abrir el issue en el navegador.
- **FR-018**: La descripción y los comentarios MUST mostrarse con su formato interpretado de
  forma legible; si un elemento no se puede interpretar, se muestra como texto sin perder
  contenido.

**Asociación con proyectos**

- **FR-019**: El usuario MUST poder asociar un proyecto de NetBeans con una conexión y un
  repositorio o proyecto remoto, y quitar esa asociación.
- **FR-020**: Si un proyecto es git y algún remote apunta a un repositorio del servidor de una
  conexión GitHub registrada, el sistema MUST sugerir la asociación; el usuario puede aceptarla
  o rechazarla, y un rechazo se recuerda.
- **FR-021**: Al consultar issues desde un proyecto asociado, la lista MUST abrirse filtrada por
  su repositorio o proyecto remoto.

**Experiencia uniforme y errores**

- **FR-022**: Todas las pantallas y acciones de esta funcionalidad MUST ser las mismas para
  cualquier tipo de servidor; las diferencias se limitan a los campos de credenciales y a las
  capacidades que un servidor no soporte.
- **FR-023**: Cuando un servidor no soporta un dato, filtro o sección, el sistema MUST mostrarlo
  como "no disponible" (deshabilitado o vacío con explicación), nunca como error.
- **FR-024**: Incorporar un nuevo tipo de servidor en el futuro MUST NOT requerir cambios en los
  flujos de usuario descritos en esta spec.
- **FR-025**: El sistema MUST distinguir e informar con mensajes claros y accionables: sin red,
  servidor no encontrado, certificado no válido, credenciales inválidas o vencidas, permisos
  insuficientes, límite de uso alcanzado (con el momento de reintento si se conoce) y servidor
  no disponible.
- **FR-026**: Las consultas MUST NOT bloquear el IDE; toda operación que tarde muestra progreso y
  se puede cancelar.
- **FR-027**: El sistema MUST NOT realizar ninguna operación de escritura sobre el servidor
  (crear, editar, comentar, cambiar estado) en esta funcionalidad.
- **FR-028**: El sistema MUST NOT reintentar automáticamente una consulta rechazada por límite de
  uso antes del momento indicado por el servidor.
- **FR-029**: Los datos de issues consultados (listas, detalles y comentarios) MUST mantenerse
  solo en memoria mientras el IDE está abierto; MUST NOT escribirse en disco. Sin red, el usuario
  ve el aviso de error correspondiente en lugar de datos anteriores.

### Key Entities *(include if feature involves data)*

- **Conexión**: un servidor de issues configurado por el usuario. Atributos: nombre visible
  (único), tipo de servidor, URL, referencia a sus credenciales en el almacén seguro, usuario
  autenticado y resultado de la última prueba.
- **Tipo de servidor**: describe un gestor soportado (GitHub, Jira Cloud, Jira Data
  Center/Server): qué credenciales pide y qué capacidades ofrece (prioridad, transiciones,
  tipos de issue, etc.).
- **Repositorio / proyecto remoto**: contenedor de issues dentro de una conexión (un repositorio
  de GitHub, un proyecto de Jira).
- **Issue**: elemento de trabajo. Atributos: clave, título, estado, tipo y/o labels, prioridad
  (opcional), asignado, autor, fechas de creación y actualización, descripción, URL web.
- **Comentario**: texto asociado a un issue con autor y fecha.
- **Transición**: cambio de estado posible desde el estado actual de un issue (solo lectura en
  esta spec).
- **Consulta de issues**: combinación de filtros (texto, estado, asignado, proyecto o
  repositorio) y orden aplicada a una conexión.
- **Asociación de proyecto**: vínculo entre un proyecto de NetBeans, una conexión y un
  repositorio o proyecto remoto, incluido si fue sugerido automáticamente o rechazado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un usuario que ya tiene su token puede registrar y probar una conexión en menos de
  2 minutos, sin consultar documentación externa.
- **SC-002**: Con una conexión normal, la lista de issues asignados (hasta 100 issues) se muestra
  en menos de 5 segundos desde que se abre la ventana.
- **SC-003**: El IDE sigue respondiendo a la interacción del usuario durante el 100 % de las
  consultas, incluidas las que fallan o se agotan por tiempo.
- **SC-004**: El 100 % de los escenarios de error listados (sin red, credenciales inválidas o
  vencidas, permisos, límite de uso, servidor caído, URL o certificado incorrectos) muestran un
  mensaje que identifica la causa y la acción sugerida, sin trazas técnicas.
- **SC-005**: Una inspección de los archivos de configuración y registros del IDE tras usar la
  funcionalidad no encuentra ninguna credencial en texto plano.
- **SC-006**: Los flujos de las historias 1 a 4 se completan con los mismos pasos en GitHub, Jira
  Cloud y Jira Data Center/Server; las únicas diferencias observables son los campos de
  credenciales y las capacidades marcadas como "no disponible".
- **SC-007**: En pruebas con usuarios, al menos 9 de cada 10 desarrolladores encuentran sus
  issues asignados y abren uno en el primer intento, sin ayuda.
- **SC-008**: Los desarrolladores dejan de necesitar el navegador para la consulta diaria de sus
  issues asignados (verificable comparando las tareas de las historias 2 a 4 realizadas solo
  dentro del IDE).

## Out of Scope

- Crear o editar issues.
- Cambiar estados (ejecutar transiciones).
- Comentar issues.
- Crear ramas desde un issue.
- Notificaciones.
- Caché persistente de issues (posible spec futura).
- Seguir la clave nueva de un issue movido.

## Assumptions

- Esta funcionalidad es estrictamente de solo lectura; lo listado en Out of Scope tendrá sus
  propias specs.
- Las conexiones se configuran a nivel del IDE (disponibles para todos los proyectos) en la
  sección de opciones del IDE; las asociaciones se guardan por proyecto.
- En GitHub, "issues" excluye los pull requests.
- En GitHub, la prioridad no existe como campo propio: la columna se muestra como "no
  disponible"; los labels cumplen el papel de tipo. Las transiciones se limitan a
  abrir/cerrar. Aplica solo a esta spec de solo lectura; el modelo de estados de GitHub
  (Projects v2 / labels) se definirá en la spec 003.
- "Asignado a mí" usa la identidad del usuario autenticado de cada conexión.
- La vista inicial muestra solo issues abiertos o no resueltos; los cerrados se ven cambiando
  el filtro de estado.
- La búsqueda por texto se resuelve en el servidor y cubre al menos el título y la descripción.
- La sugerencia automática de asociación aplica solo a remotes de GitHub, como pide la
  descripción; para Jira la asociación es manual.
- Jira Data Center/Server se soporta desde la versión 10.3 LTS (ver FR-002b); todas las versiones
  soportadas ofrecen tokens personales de acceso.
- Las conexiones respetan la configuración de proxy del IDE.
- La lista carga por páginas de un tamaño razonable (por ejemplo, 50 issues) con opción de
  cargar más.
- La interfaz se presenta en inglés como idioma base, preparada para traducciones, según la
  constitución del proyecto.
- El refresco es manual en esta versión; no hay sondeo periódico automático.
