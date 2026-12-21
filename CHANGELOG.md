# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

## [1.1.0] - 2026-12-21

### Added

- Estructura de documentación adoptada desde `project-starter-template-es`:
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`,
  `.editorconfig`, `.gitignore`, plantillas de issues/PR y carpeta `docs/`.

### Changed

- **`.gitmessage` al nivel de la versión en inglés**: ejemplo de cuerpo, ámbito opcional
  y una línea por tipo.
- **Cambios incompatibles explicados** (`feat!:` y `BREAKING CHANGE:`).

### Removed

- **Los tipos `wip` y `hack`.** No son de Conventional Commits y dejan commits a medias
  en el historial.

### Fixed

- **La coautoría se escribe `Co-authored-by:`**, en inglés. La plantilla enseñaba
  `Coautor:`, que GitHub no reconoce: el coautor no aparecía en ningún sitio.
- **El README clonaba `template-gitmessage`**, el nombre antiguo del repositorio.
- **El asunto va en minúscula.** El consejo de capitalizarlo contradecía sus propios
  ejemplos (`feat: añadir…`).

## [1.0.0] - 2026-07-01

### Added

- Archivo `.gitmessage` con la plantilla de mensajes de commit en español.
- `README.md` con la guía completa: consejos, tipos, estructura y ejemplos.
- `LICENSE` (MIT).
- Archivos de comunidad: código de conducta, guía de contribución y `FUNDING.yml`.

<!--
Enlaces de comparación entre versiones:
[Unreleased]: https://github.com/brayandiazc/gitmessage-template-es/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/brayandiazc/gitmessage-template-es/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/brayandiazc/gitmessage-template-es/releases/tag/v1.0.0
-->
