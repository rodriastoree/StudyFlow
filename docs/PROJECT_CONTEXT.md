# Contexto de StudyFlow

Referencia: 2026-12-01; commit `8479077f80aedc1ae8bf3e051373baf22363fb37`.

StudyFlow nació como organizador académico inicialmente personal para reunir tareas, trabajos prácticos, materiales de estudio y exámenes. El alcance histórico priorizaba tecnologías gratuitas o accesibles. El estado de las decisiones se conserva en [DECISIONS.md](DECISIONS.md); este documento no sustituye esa fuente.

## Evolución recuperable

| Fecha | Hito respaldado por Git |
|---|---|
| 2026-08-17 | Proyecto React (`ffaaa20`) e integración inicial Supabase (`919c74e`). El mensaje inicial menciona trabajo desde PC y notebook. |
| 2026-08-18–22 | API .NET, EF Core, Identity/JWT, PostgreSQL y CRUD; frontend migra a API propia y retira el cliente Supabase (`fd2e380`). |
| 2026-08-22–23 | Modelo académico, tableros, archivo, calendario y sección de exámenes. |
| 2026-08-26–28 | Automatizaciones, Zustand, Motion y Tauri 2. |
| 2026-08-30–09-07 | Docker/PostgreSQL local, configuración de producción, confirmación con Resend y ajustes Tauri. |
| 2026-11-30 | `.env.docker` pasa a estar ignorado por Git. |

Un roadmap comunicado por la coordinación el 2026-09-05 contemplaba web en Vercel, API en Railway, PostgreSQL en Supabase Cloud y escritorio Windows con Tauri. Es **histórico**, no prueba de que esos servicios operen hoy. Las conversaciones originales y el roadmap completo no están disponibles en el repositorio. La eliminación de cuenta, la jerarquía de exámenes y la política de conservación siguen abiertas.

## Mapa documental

- [DECISIONS.md](DECISIONS.md): fuente principal de decisiones.
- [ARCHITECTURE.md](ARCHITECTURE.md): componentes y datos.
- [FUNCTIONALITIES.md](FUNCTIONALITIES.md) y [API_CONTRACTS.md](API_CONTRACTS.md): conducta y contratos estáticos.
- [CURRENT_STATUS.md](CURRENT_STATUS.md): estado y límites de verificación.
- [ROADMAP.md](ROADMAP.md): historia y propuestas separadas.
- [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md): apariencia observable.
- [SETUP.md](SETUP.md): requisitos y procedimientos aún por verificar.

El trabajo continúa con ChatGPT y Codex. Esta documentación consolida evidencia; no afirma pruebas de funcionamiento actual.
