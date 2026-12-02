# Contratos HTTP de la API

Referencia: 2026-12-01; commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Inventario obtenido por **inspección estática**; no se validó mediante ejecución. Rutas relativas a la base configurada en `VITE_API_BASE_URL`. En la tabla, **E** indica respuesta explícita del controlador, **V** validación automática de `[ApiController]` (400), y **A** autenticación JWT mediante `[Authorize]` (401). No se enumeran errores inesperados de infraestructura.

| Método y ruta | Finalidad; autenticación | Entrada → salida | Validaciones y respuestas observables | Responsable; consumidor |
|---|---|---|---|---|
| `POST /api/auth/register` | Crear cuenta; anónima | `RegisterRequest` → `AuthenticationResponse` | Correo/contraseña requeridos; Identity: 201 E, 400 E, 400 V o 503 E si falla correo | `AuthController`; `authService`/`App` |
| `POST /api/auth/confirm-email` | Confirmar cuenta; anónima | `ConfirmEmailRequest` → `MessageResponse` | Usuario/token requeridos; 200 E, 400 E para enlace inválido/expirado, 400 V | `AuthController`; `authService`/`ConfirmEmailPage` |
| `POST /api/auth/login` | Emitir JWT; anónima | `LoginRequest` → `AuthenticationResponse` | Correo/contraseña requeridos; 200 E, 401 E por credenciales o confirmación, 400 V | `AuthController`; `authService`/`App` |
| `GET /api/studyitems` | Listar elementos del usuario; JWT | Sin cuerpo → lista de `StudyItemResponse` | 200 E; 401 A o E si no se identifica usuario | `StudyItemsController`; `studyItemsService`/store |
| `GET /api/studyitems/{id}` | Detalle propio; JWT | UUID → `StudyItemResponse` | 200 E, 404 E si no existe elemento propio; 401 A o E | `StudyItemsController`; función en `studyItemsService`, sin uso observado en store |
| `POST /api/studyitems` | Crear elemento; JWT | `CreateStudyItemRequest` → `StudyItemResponse` | Reglas por tipo; 201 E, **400 V** por DTO inválido, 401 A o E | `StudyItemsController`; servicio/store |
| `PUT /api/studyitems/{id}` | Actualizar datos/estado/archivo; JWT | `UpdateStudyItemRequest` → `StudyItemResponse` | 200 E, 400 V por DTO o 400 E por archivo inválido, 404 E, 401 A o E | `StudyItemsController`; servicio/store |
| `DELETE /api/studyitems/{id}` | Borrar elemento propio; JWT | UUID → sin cuerpo | 204 E, 404 E, 401 A o E | `StudyItemsController`; servicio/store |

La API filtra elementos por `UserId` obtenido del JWT. Los DTO usan anotaciones y [`StudyItemRequestValidation.cs`](../backend/StudyFlow.Api/Dtos/StudyItems/StudyItemRequestValidation.cs): tareas/trabajos aceptan `pending` o `completed`; materiales aceptan `to-summarize`, `summarized` o `printed` y no admiten fecha; exámenes requieren fecha y tipo, y usan `pending` técnico. El controlador valida además cuándo se permite archivar manualmente. Los errores no previstos no se caracterizaron por ejecución.

Fuentes: [`AuthController.cs`](../backend/StudyFlow.Api/Controllers/AuthController.cs), [`StudyItemsController.cs`](../backend/StudyFlow.Api/Controllers/StudyItemsController.cs), [`Dtos`](../backend/StudyFlow.Api/Dtos), [`src/services`](../src/services). Ver [ARCHITECTURE.md](ARCHITECTURE.md) y [FUNCTIONALITIES.md](FUNCTIONALITIES.md).
