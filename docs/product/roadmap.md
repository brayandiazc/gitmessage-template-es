# Roadmap — Plantilla de Mensajes Git

> Estado y dirección del proyecto. Documento vivo.
> **Última actualización**: 2026-07-01

## Leyenda

- ✅ Hecho
- 🚧 En curso
- 📋 Planificado
- ⏸️ Diferido

## Visión

Ofrecer una plantilla de mensajes de commit en español, clara y basada en
[Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/), fácil de
adoptar en cualquier proyecto.

## Estado actual

- ✅ Plantilla `.gitmessage` en español.
- ✅ Guía de uso completa en el `README.md`.
- ✅ Archivos de comunidad (contribución, conducta, seguridad, changelog).

## Ideas / próximos pasos

- 📋 Variante en inglés de la plantilla.
- 📋 Script de instalación (`git config commit.template`) de un solo comando.
- 📋 Ejemplos adicionales de commits (breaking changes, reverts, coautoría).
- 📋 Integración opcional con hooks (`commit-msg`) para validar el formato.

## Fuera de alcance

- Herramientas de validación pesadas o dependencias de un lenguaje específico: el
  proyecto se mantiene como documentación + un archivo de plantilla.

## Cómo se actualiza este documento

- Revisar al cerrar cada versión/fase.
- Las decisiones que cambian el rumbo se registran como ADRs en [`../decisions/`](../decisions/README.md).
