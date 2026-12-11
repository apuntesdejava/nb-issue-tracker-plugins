# nb-issue-tracker-plugins

Plugin para Apache NetBeans que integra gestores de issues (GitHub Issues y Jira, extensible a
otros como GitLab o Redmine) en el IDE. Permite:

- Listar y filtrar issues.
- Avanzar el estado de un issue.
- Crear ramas git a partir de un issue.
- Registrar commits como comentarios del issue (activable por repositorio).

## Estado

🚧 **En desarrollo.** Todavía no hay versiones publicadas.

## Requisitos

- Apache NetBeans 32
- JDK 21 o superior para ejecutar el IDE (NetBeans 32 soporta JDK 21, 25 y 27)

## Desarrollo

Este proyecto usa [Spec Kit](https://github.com/github/spec-kit) para el desarrollo guiado por
especificaciones. Los principios y restricciones del proyecto están en la
[constitución](.specify/memory/constitution.md), y cada funcionalidad tiene su propia spec en
`specs/`.

## Licencia

Distribuido bajo [Apache License 2.0](LICENSE). Consulta también el archivo [NOTICE](NOTICE).
