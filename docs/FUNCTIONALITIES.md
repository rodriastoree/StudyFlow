# Funcionalidades de StudyFlow

Referencia: 2026-12-01, commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Comportamientos observados estáticamente; ninguno probado mediante ejecución actual.

| Función | Conducta observada y responsable | Límite |
|---|---|---|
| Registro y confirmación | `src/App.tsx` llama a `AuthController`; Identity crea la cuenta y Resend envía enlace; `ConfirmEmailPage.tsx` confirma | Entrega real desconocida; si el envío falla, la API intenta revertir el alta |
| Inicio y cierre | JWT tras verificar correo; `authStorage.ts` lo guarda en `localStorage`; cierre limpia sesión/store | No se observó revocación de JWT en servidor |
| Tareas y trabajos | Tableros, creación, cambios `pending`/`completed`, fecha opcional, CRUD API | La regla de archivo de pendientes vencidos permanece en código, con ejecución suspendida |
| Materiales e impresión | Estados `to-summarize`, `summarized`, `printed`; la API registra `PrintedAt` | Significado funcional de impresión pendiente de confirmar |
| Exámenes | Tipos `partial`, `final`, `recovery`; fecha obligatoria; estado técnico `pending` | Se muestran en calendario y sección propia; prioridad abierta ([D03](DECISIONS.md#d03)) |
| Calendario | `CalendarSection.tsx` muestra elementos con fecha y detalle | Sin persistencia separada observada |
| Archivo y restauración | `App.tsx` y `StudyItemsController.cs` actualizan `IsArchived`/`ArchivedAt`; archivo por módulo | Restaurar no recupera un registro eliminado; los exámenes ya archivados carecen de vista de recuperación en la interfaz |
| Eliminación manual | Diálogo y `DELETE` directo de elemento | Permanece activa; no equivale a eliminación de cuenta |
| Configuración | Vista muestra correo | Parcial; [D19](DECISIONS.md#d19) abierta |
| Escritorio | Tauri aloja frontend, sin IPC propio observado | Build y distribución no comprobados |

## Automatizaciones y conservación

[`StudyItemAutomationProcessor.cs`](../backend/StudyFlow.Api/Services/Automation/StudyItemAutomationProcessor.cs) conserva las reglas para archivar tareas, trabajos y exámenes con fecha anterior a la fecha académica actual, incluso actividades pendientes; los que no tienen fecha quedan fuera. También conserva las reglas para archivar materiales `printed` cuyo `PrintedAt` tenga al menos cinco días y eliminar elementos con `IsArchived` y `ArchivedAt` de al menos siete días, incluidos los archivados manualmente. Excluye de la eliminación en esa misma pasada los recién archivados. [`StudyItemAutomationBackgroundService.cs`](../backend/StudyFlow.Api/Services/Automation/StudyItemAutomationBackgroundService.cs) conserva el arranque y el intervalo en código, pero no está registrado en `Program.cs`: el archivo y el borrado automáticos están suspendidos transitoriamente.

El roadmap histórico menciona los plazos, pero la política definitiva de retención, respaldos y recuperación permanece abierta ([D07](DECISIONS.md#d07) y [D17](DECISIONS.md#d17)). Si se reactivan, estas reglas pueden modificar y borrar datos. La suspensión no proporciona respaldos ni recuperación; la eliminación manual sigue disponible. La eliminación de cuenta no es funcionalidad actual ([D18](DECISIONS.md#d18)). Ver [API_CONTRACTS.md](API_CONTRACTS.md).
