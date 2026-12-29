# Arquitectura y modelo de datos

Referencia: 2026-12-01; commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Descripción basada en inspección estática, sin atribuir un patrón formal.

## Arquitectura lógica

```mermaid
flowchart LR
  U[Usuario] --> F[React, TypeScript y Vite]
  T[Tauri 2: ventana de escritorio] --> F
  F --> Z[Estado React y Zustand]
  Z --> H[Servicios y cliente HTTP]
  H -->|JSON, JWT Bearer| A[API ASP.NET Core .NET 10]
  A --> I[Identity y JWT]
  A --> E[EF Core y Npgsql]
  E --> P[(PostgreSQL)]
  A --> R[Resend: confirmación de correo]
```

Entradas: [`src/main.tsx`](../src/main.tsx) elige `/confirm-email` o [`App.tsx`](../src/App.tsx); [`backend/StudyFlow.Api/Program.cs`](../backend/StudyFlow.Api/Program.cs) configura la API; [`src-tauri/src/lib.rs`](../src-tauri/src/lib.rs) inicia Tauri. No se observan comandos IPC propios en la capacidad de Tauri. [`src/stores/studyItemsStore.ts`](../src/stores/studyItemsStore.ts) conserva elementos y llama a `src/services`; [`src/lib/api/httpClient.ts`](../src/lib/api/httpClient.ts) usa la URL configurada y Bearer. El backend registra controladores, DTO, Identity, EF Core, CORS, OpenAPI en desarrollo y Resend. El procesador de automatización permanece registrado como servicio de alcance, pero el servicio alojado que lo ejecutaría no está registrado. Los contratos se detallan en [API_CONTRACTS.md](API_CONTRACTS.md).

El [`Dockerfile` de la API](../backend/StudyFlow.Api/Dockerfile) permanece en el repositorio. Un `docker-compose.yml` para PostgreSQL local se añadió en `fb3f148` y se retiró en `b467a70`; **no existe una configuración Compose vigente**. El estado operativo de Docker y PostgreSQL local no se verificó. Vercel, Railway y Supabase Cloud fueron infraestructura **planificada históricamente**. Su actividad actual es desconocida; ver [CURRENT_STATUS.md](CURRENT_STATUS.md) y [D15](DECISIONS.md#d15).

## Modelo de datos

```mermaid
erDiagram
  ApplicationUser ||--o{ StudyItem : posee
  ApplicationUser {
    uuid Id PK
    string Email
    bool EmailConfirmed
  }
  StudyItem {
    uuid Id PK
    uuid UserId FK
    string Type
    string Title
    string Subject
    string Status
    date DueDate
    string ExamType
    string ExamInstance
    datetime PrintedAt
    bool IsArchived
    datetime ArchivedAt
    datetime CreatedAt
    datetime UpdatedAt
  }
```

`ApplicationUser` hereda las tablas de Identity para usuarios, roles, claims, logins y tokens. [`ApplicationDbContext.cs`](../backend/StudyFlow.Api/Data/ApplicationDbContext.cs) define relación uno a muchos, borrado en cascada, tabla `study_items`, índices por usuario/creación y por usuario/archivo/tipo/fecha. Hay restricciones para `Type` (`task`, `material`, `practical-work`, `exam`), `Status` (`pending`, `completed`, `to-summarize`, `summarized`, `printed`) y `ExamType` (`partial`, `final`, `recovery`). Los DTO agregan validaciones según el tipo. Existen migraciones `InitialCreate` y `AddAcademicFieldsAndArchiveState` en [`Migrations`](../backend/StudyFlow.Api/Migrations); no se comprobó su aplicación en una base real.

[`StudyItemAutomationProcessor.cs`](../backend/StudyFlow.Api/Services/Automation/StudyItemAutomationProcessor.cs) conserva reglas capaces de archivar y eliminar registros. La ejecución automática está suspendida transitoriamente al no registrarse el servicio alojado; no se inicia con la API ni por intervalo. Política pendiente: [D07](DECISIONS.md#d07) y [D17](DECISIONS.md#d17).
