# Plantilla de Mensajes Git

Este repositorio contiene una plantilla de mensajes Git diseñada para ayudar a estandarizar y agilizar los mensajes de commit en tus proyectos. Mensajes de commit consistentes y claros son esenciales para mantener un historial de proyecto legible y mantenible. Esta plantilla proporciona una estructura simple y fácil de seguir para escribir mensajes de commit significativos. Está basada en las recomendaciones de [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Consejos para Mensajes Git

1. Separa el título de la descripción usando una línea en blanco.
2. El título no debe contener más de 50 caracteres.
3. Escribe el asunto en minúscula, después del tipo (`feat: añadir…`).
4. No termines el título con un punto.
5. Usa el modo imperativo en la línea del título.
6. La descripción no debe contener más de 72 caracteres por línea.
7. Usa la descripción para explicar qué y por qué, en lugar de cómo.

### Tipos de Títulos Recomendados

- **feat**: Nueva característica
- **fix**: Corrección de errores
- **refactor**: Refactorización del código
- **style**: Formateo, comas faltantes, etc.; sin cambios en el código
- **docs**: Cambios en la documentación
- **test**: Añadir o refactorizar pruebas; sin cambios en el código de producción
- **chore**: Cambios en el proceso de construcción o herramientas auxiliares y bibliotecas como la generación de documentación
- **perf**: Cambio de código que mejora el rendimiento
- **ci**: Cambios en los archivos y scripts de configuración de CI (por ejemplo, GitHub Actions, CircleCI)
- **build**: Cambios que afectan el sistema de construcción o dependencias externas (por ejemplo, gulp, broccoli, npm)
- **revert**: Revierte un commit anterior

No uses `wip` ni `hack`: no son tipos de Conventional Commits, y dejan en el historial
commits a medias. Si necesitas guardar algo sin terminar, hazlo en tu rama y
reescríbelo antes de fusionar.

## Estructura del Commit

### Título (Línea de Asunto)

- **Propósito**: Resume los cambios de manera concisa.
- **Formato**: `<tipo>: <asunto>`
- **Ejemplo**:

```bash
feat: añadir autenticación de usuario
```

### Cuerpo (Descripción Detallada)

- **Propósito**: Proporciona una explicación más detallada de los cambios realizados y por qué se hicieron.
- **Formato**: Usa el modo imperativo (por ejemplo, "Añadir", "Corregir", "Actualizar"). Ajusta el texto a 72 caracteres. Separa los párrafos con una línea en blanco.
- **Ejemplo**:

```bash
Corregir problema con el proceso de inicio de sesión de usuario
actualizando el método de autenticación. El método anterior
no era compatible con los nuevos requisitos de seguridad.

Esta corrección asegura que los usuarios puedan iniciar sesión
sin errores y mejora la seguridad general de la aplicación.
```

### Cambios incompatibles

- **Propósito**: Avisar de que el cambio rompe algo para quien lo usa. En Conventional Commits es lo que hace subir la versión mayor.
- **Formato**: `!` después del tipo en el título, y una línea `BREAKING CHANGE:` en el pie explicando qué se rompe y qué hacer.
- **Ejemplo**:

```bash
feat!: eliminar la API v1

BREAKING CHANGE: el endpoint /api/v1 ya no existe; usa /api/v2
```

### Pie de Página (Opcional)

- **Propósito**: Incluye cualquier información adicional, como números de problemas relacionados o referencias.
- **Formato**: Usa palabras clave como `Closes`, `Fixes`, `Refs`, seguido del número del problema.
- **Ejemplo**:

```bash
Closes #123
```

### Nota

- **Propósito**: Instrucciones especiales, pasos de prueba, tareas rake, etc.
- **Ejemplo**:

```bash
Nota:
Instrucciones especiales, pasos de prueba, tareas rake, etc.
```

### Coautoría

- **Propósito**: Incluye a todos los contribuyentes al final del mensaje del commit.
- **Formato**: `Co-authored-by: nombre <usuario@users.noreply.github.com>`. **Va en inglés y tal cual**: es una marca que GitHub lee, no texto. Si la traduces (`Coautor:`), GitHub no muestra a nadie como coautor.
- **Ejemplo**:

```bash
Co-authored-by: John Doe <john.doe@example.com>
```

## Ejemplo de Mensaje de Commit

```bash
feat: añadir autenticación de usuario

Añadir una nueva característica para la autenticación de usuario
utilizando JWT. Esta característica permite a los usuarios iniciar
sesión de forma segura y recibir un token para solicitudes posteriores.

- Implementar autenticación basada en JWT
- Añadir middleware para proteger rutas
- Actualizar modelo de usuario con métodos de autenticación

Closes #45

Nota:

- Actualiza las variables de entorno con la clave secreta.
- Aplica las migraciones de base de datos.

Co-authored-by: Jane Doe <jane.doe@example.com>
```

## Cómo Usar la Plantilla

1. Clonar el Repositorio: Clona este repositorio en tu máquina local.

```bash
git clone https://github.com/brayandiazc/gitmessage-template-es.git
```

2. Navegar al Directorio Raíz: Cambia al directorio donde clonaste el repositorio.

```bash
cd gitmessage-template-es
```

3. Copiar el Archivo de Plantilla: Copia el archivo .gitmessage a tu directorio raíz.

```bash
cp .gitmessage ~
```

4. Configurar Git: Configura la plantilla como tu plantilla de mensaje de commit predeterminada ejecutando el siguiente comando:

```bash
git config --global commit.template ~/.gitmessage
```

## Contribuir

Las contribuciones son bienvenidas. Antes de empezar, revisa:

- [Guía de Contribución](CONTRIBUTING.md) — flujo de trabajo y formato de commits.
- [Código de Conducta](CODE_OF_CONDUCT.md)
- [Política de Seguridad](SECURITY.md)
- [Changelog](CHANGELOG.md)

## Documentación

Documentación de apoyo en [`docs/`](docs/README.md): [roadmap](docs/product/roadmap.md) y [decisiones (ADRs)](docs/decisions/README.md).

## Autor

- [Brayan Diaz C](https://github.com/brayandiazc)

## Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

⌨️ con ❤️ por [Brayan Diaz C](https://github.com/brayandiazc) 😊
