# Estado actual

Línea base técnica de la auditoría: commit `8479077f80aedc1ae8bf3e051373baf22363fb37` en `main` (2026-12-01); no representa necesariamente el HEAD de futuras conversaciones. Este es el estado del **producto**, separado del avance de la documentación. No se ejecutaron servicios, pruebas ni bases durante la consolidación.

| Área | Estado | Límite |
|---|---|---|
| Frontend/API | Implementados según evidencia estática: React/Vite y .NET 10 | Funcionamiento integral no verificado |
| Actividades | Tareas, trabajos, materiales, exámenes, calendario y archivo en código | Reglas y UX no probadas; ver [FUNCTIONALITIES.md](FUNCTIONALITIES.md) |
| Autenticación/correo | Identity, JWT y Resend en código | Entrega, dominio y servicio no verificados |
| Sesión | JWT en `localStorage` | Riesgo por evaluar |
| Escritorio | Tauri 2 configurado | Build y distribución no verificados |
| Persistencia | EF Core/Npgsql y dos migraciones | Base, proveedor y estado de esquema no consultados |
| Configuración de usuario | Parcial: muestra correo | Alcance pendiente |
| Pruebas | No se encontraron pruebas automatizadas propias | Falta línea base aislada |
| Infraestructura | Vercel/Railway/Supabase Cloud históricos | Operación actual desconocida |
| Documentación | P01–P10 completados y revisados por la coordinación. P11-A: preparación del respaldo documental | No declarar respaldo publicado o integrado antes de verificarlo. P11-B: validación desde una conversación nueva, pendiente. P11-C: cierre oficial, pendiente. Actualizar esta fila al cerrar P11 |

Riesgos principales: eliminación automática sin recuperación comprobada, almacenamiento local del JWT, secretos, servicios externos no verificados y falta de pruebas. Recomendación, **sin autorización de implementación**: confirmar retención/respaldos, inventariar entornos, probar en aislamiento y después priorizar funciones. Ver [DECISIONS.md](DECISIONS.md), [ROADMAP.md](ROADMAP.md) y [SETUP.md](SETUP.md).
