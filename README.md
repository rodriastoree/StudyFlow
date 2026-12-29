# StudyFlow

StudyFlow es un organizador académico para tareas, trabajos prácticos, materiales de estudio y exámenes. Incluye tableros, calendario, archivo, cuentas con confirmación por correo y una aplicación de escritorio basada en Tauri.

El frontend usa React, TypeScript, Vite y Zustand. Una API ASP.NET Core .NET 10 gestiona identidad con JWT y elementos; conserva reglas de automatización cuya ejecución está suspendida transitoriamente. EF Core/Npgsql accede a PostgreSQL. Resend participa en la confirmación de correo. La existencia de código **no implica funcionamiento validado** ni confirma que los despliegues históricos sigan activos.

## Estado

Referencia documental: commit `8479077f80aedc1ae8bf3e051373baf22363fb37` (2026-12-01). No se realizó una verificación integral mediante ejecución. El archivo y el borrado automáticos no se ejecutan al iniciar la API ni por intervalo; consultar [SETUP](docs/SETUP.md). El borrado manual sigue siendo directo y la política definitiva de conservación y recuperación sigue abierta.

## Documentación

- [Contexto e historia](docs/PROJECT_CONTEXT.md)
- [Arquitectura y datos](docs/ARCHITECTURE.md)
- [Funcionalidades](docs/FUNCTIONALITIES.md)
- [Contratos HTTP](docs/API_CONTRACTS.md)
- [Sistema visual](docs/DESIGN_SYSTEM.md)
- [Decisiones y cuestiones abiertas](docs/DECISIONS.md)
- [Estado actual](docs/CURRENT_STATUS.md)
- [Roadmap histórico y propuestas](docs/ROADMAP.md)
- [Preparación de entornos](docs/SETUP.md)

La [guía persistente de Codex](AGENTS.md) orienta el trabajo con este repositorio.
