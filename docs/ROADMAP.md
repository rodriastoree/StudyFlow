# Roadmap histórico y propuesto

Referencia: 2026-12-01, commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Las propuestas futuras no están aprobadas para implementación. Ver [DECISIONS.md](DECISIONS.md).

## Roadmap histórico recuperado

La coordinación informó que al 2026-09-05 se contemplaban Vercel web, Railway API, Supabase Cloud PostgreSQL, Tauri Windows y Resend. Dominio, correo definitivo, configuración de usuario y etapa **11.3.9** PC–notebook figuraban pendientes entonces. Su vigencia actual es desconocida. No se recuperó la numeración ni el contenido de otras etapas.

## Hitos respaldados por Git

| Fecha | Cambios en repositorio |
|---|---|
| 2026-08-17 | Inicio React (`ffaaa20`) y Supabase (`919c74e`) |
| 2026-08-18–22 | API .NET/Identity/EF Core/PostgreSQL; frontend API/JWT, retiro cliente Supabase (`fd2e380`) |
| 2026-08-22–23 | Modelo académico, archivo, calendario y sección de exámenes (`717ad39`, `271dc3c`, `4b221da`) |
| 2026-08-26–28 | Automatizaciones, Zustand, Motion, Tauri (`0ab6d58`, `65c88c0`, `f1d4e4b`, `1d2c4ea`) |
| 2026-08-30–09-07 | Docker, producción, Resend y Tauri (`af9cb0d` a `b467a70`) |

Los commits no demuestran funcionamiento ni despliegue activo.

## Propuesta futura sin prioridades aprobadas

| Etapa | Objetivo y dependencia | Criterio propuesto |
|---|---|---|
| A. Estabilización | Entornos, servicios y línea base; requiere inventario seguro | Verificaciones reproducibles en aislamiento |
| B. Seguridad/datos | Secretos, sesiones, retención, respaldos; requiere decisión [D17](DECISIONS.md#d17) | Política aprobada y recuperación comprobable |
| C. Funciones | Configuración, eliminación de cuenta si se aprueba, otras prioridades; depende de A/B | Alcance y pruebas acordados |
| D. Diseño | Evaluación visual, Figma/Codex, prototipos, responsive, accesibilidad y animaciones; depende de objetivos aprobados | Propuesta revisable antes de rediseñar |
| E. Infraestructura | Web, API, DB, correo, dominio, Windows y PC–notebook; depende de A | Procedimientos verificables por entorno |

Resolver riesgos de eliminación automática **antes de cualquier prueba con datos reales**. No se asignan fechas. Ver [CURRENT_STATUS.md](CURRENT_STATUS.md).
