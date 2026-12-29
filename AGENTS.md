# Guía de trabajo para Codex — StudyFlow

StudyFlow organiza **tareas, trabajos prácticos, materiales de estudio y exámenes**. El alcance y la evolución histórica están en [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md). Al retomar el proyecto, ofrecer un contexto breve y un roadmap actualizado, distinguiendo etapas completadas, actuales y pendientes. Consultar primero [CURRENT_STATUS.md](docs/CURRENT_STATUS.md) y luego solo los documentos pertinentes a la tarea.

## Mapa del repositorio y fuentes de contexto

- `src/`: frontend React/TypeScript, componentes, estado y servicios HTTP. `backend/StudyFlow.Api/`: API, Identity, EF Core y automatizaciones. `src-tauri/`: aplicación de escritorio. `docs/`: documentación especializada. Configuración relevante: `package.json`, `vite.config.ts`, `vercel.json`, `backend/StudyFlow.Api/Program.cs` y `src-tauri/tauri.conf.json`.
- [ARCHITECTURE.md](docs/ARCHITECTURE.md): límites y modelo de datos. [FUNCTIONALITIES.md](docs/FUNCTIONALITIES.md): reglas académicas. [API_CONTRACTS.md](docs/API_CONTRACTS.md): HTTP. [DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md): visual. [DECISIONS.md](docs/DECISIONS.md): fuente principal de decisiones. [ROADMAP.md](docs/ROADMAP.md): planificación. [SETUP.md](docs/SETUP.md): requisitos y precauciones operativas. [README.md](README.md): entrada general.

## Método y alcance

- Distinguir análisis, planificación y revisión de una autorización para implementar. Trabajar con objetivos delimitados; explicar cambios importantes cuando requieran aprobación y pedir autorización para ampliar el alcance. Ejecutar sin trabas innecesarias lo que la tarea ya autorice.
- Respetar decisiones confirmadas y dejar explícitas incertidumbres. No modificar funcionalidades ajenas a la tarea ni incorporar tecnologías o dependencias innecesarias. Explicar decisiones, resultados y limitaciones; validar en proporción al cambio.
- El usuario trabaja desde PC y notebook. Si importa el entorno, comprobar cuál se usa antes de aplicar rutas o configuración específica. Preferir rutas relativas al repositorio; no asumir que una ruta absoluta sirve en ambos equipos ni copiar secretos entre ellos.

## Arquitectura, seguridad y datos

- Preservar la separación frontend–API–persistencia: el frontend accede a datos mediante los contratos HTTP, no directamente a PostgreSQL. Mantener Identity/JWT, aislamiento por usuario, validaciones por tipo, integridad del modelo y compatibilidad web/Tauri cuando aplique. Justificar cambios estructurales dentro del alcance autorizado. No atribuir un patrón formal no acreditado.
- **La ejecución automática de archivo y borrado está suspendida transitoriamente:** el procesador permanece en código, pero el servicio alojado no está registrado al iniciar la API. Antes de iniciar servicios, verificar destino y consecuencias; no usar bases reales como comprobación rutinaria. Realizar pruebas con riesgo de cambio de datos solo en entornos aislados y autorizados. El borrado manual sigue siendo directo. La política definitiva de retención, respaldos y recuperación sigue abierta: ver [D07](docs/DECISIONS.md#d07), [D17](docs/DECISIONS.md#d17), [FUNCTIONALITIES.md](docs/FUNCTIONALITIES.md) y [SETUP.md](docs/SETUP.md). No ejecutar acciones destructivas sin autorización.
- No divulgar, versionar ni reproducir credenciales o tokens. La presencia de código no prueba su funcionamiento. Hay configuración histórica cuyo estado operativo no se conoce.

## Diseño, Git y validación

- Para trabajo visual, consultar [DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md). Conservar coherencia, componentes reutilizables, responsive, accesibilidad, movimiento reducido, estados de carga/error y consistencia de animaciones. Figma, Codex y referencias visuales futuras requieren alcance aprobado; no implican rediseño automático.
- Antes de editar, revisar Git y preservar cambios preexistentes. Evitar operaciones destructivas y sobrescribir trabajo ajeno; limitar cambios al objetivo e informar modificaciones inesperadas. Crear ramas, staging, commits, push o PR solo cuando el alcance lo autorice.
- Elegir comprobaciones proporcionales: compilación, pruebas automatizadas, contratos, aislamiento por usuario, reglas funcionales, visual/responsive y seguridad según corresponda. Actualmente no se identificaron pruebas automatizadas propias; no afirmar resultados que no se verificaron.

## Mantenimiento documental y cierre

Actualizar solo las fuentes afectadas: `docs/CURRENT_STATUS.md` para estado comprobado y continuación; `docs/ROADMAP.md` para avances/prioridades autorizadas; `docs/DECISIONS.md` para decisiones con respaldo; `docs/ARCHITECTURE.md` para estructura; `docs/API_CONTRACTS.md` para HTTP; `docs/FUNCTIONALITIES.md` para reglas; `docs/DESIGN_SYSTEM.md` para identidad visual; `docs/SETUP.md` para operación; `README.md` para entrada y enlaces. Evitar duplicaciones y no reclasificar una decisión pendiente sin evidencia.

Al cerrar una tarea técnica relevante, informar objetivo, resultado, archivos cambiados, validaciones, limitaciones, decisiones y pendientes; incluir estado de Git y próximo paso cuando corresponda. Ajustar la extensión a la tarea.
