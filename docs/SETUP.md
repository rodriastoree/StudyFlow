# Preparación de entornos

Referencia: 2026-12-01, commit `8479077f80aedc1ae8bf3e051373baf22363fb37`. Los comandos siguientes se infieren de manifiestos y configuraciones; **no se ejecutaron ni validaron operativamente** durante la consolidación. Son una guía para una etapa futura autorizada.

> **Atención:** el servicio alojado de automatización no está registrado: iniciar la API no ejecuta el archivo ni el borrado automáticos, tampoco se ejecutan por intervalo. El procesador y sus reglas permanecen en código como medida transitoria. El borrado manual sigue siendo directo. No usar una base real como comprobación rutinaria; antes de arrancar la API, confirmar destino y aislamiento. La política de retención, respaldo y recuperación sigue pendiente ([D07](DECISIONS.md#d07) y [D17](DECISIONS.md#d17)).

## Requisitos previos y evidencia

| Capa | Requisito declarado | Versión observada históricamente en PC (P02); límite |
|---|---|---|
| Frontend | Node.js y npm; [`package.json`](../package.json) y `package-lock.json` | Node `v24.19.0`, npm `11.17.0`; ejecución no probada |
| Backend | SDK .NET 10; [`StudyFlow.Api.csproj`](../backend/StudyFlow.Api/StudyFlow.Api.csproj) apunta a `net10.0` | SDK `10.0.400`; arranque no probado |
| Base | PostgreSQL mediante Npgsql/EF Core | Cliente `psql 18.6`; servidor y esquema no comprobados |
| Docker | [`Dockerfile` de API](../backend/StudyFlow.Api/Dockerfile) | CLI observada; daemon no verificado |
| Escritorio | Rust/Cargo, Tauri 2 y CLI declarado en `package.json` | Rust/Cargo `1.97.1`; build no probado |

Estas versiones observadas no son versiones mínimas declaradas del proyecto. `src-tauri/Cargo.toml` declara además `rust-version = "1.77.2"`.

## Frontend

Desde la **raíz del repositorio**, el lockfile respalda `npm ci` para instalar dependencias. [`package.json`](../package.json) declara `npm run dev` (Vite), `npm run build` (`tsc -b && vite build`), `npm run lint` (Oxlint) y `npm run preview` (Vite preview). No se ejecutó ninguno en esta etapa. Configurar `VITE_API_BASE_URL=<URL_DE_API_AISLADA>` antes de usar el cliente HTTP; ver [`.env.example`](../.env.example) y [`httpClient.ts`](../src/lib/api/httpClient.ts). Confirmar el origen permitido por CORS en la API.

## Backend y servicios externos

El proyecto es [`backend/StudyFlow.Api/StudyFlow.Api.csproj`](../backend/StudyFlow.Api/StudyFlow.Api.csproj). Desde la raíz, `dotnet restore backend/StudyFlow.Api/StudyFlow.Api.csproj` y `dotnet build backend/StudyFlow.Api/StudyFlow.Api.csproj` son comandos estándar **identificados estáticamente**, no probados durante la consolidación. `dotnet run --project backend/StudyFlow.Api/StudyFlow.Api.csproj` no registra el servicio alojado de automatización en el estado actual; reservar el arranque para un entorno aislado y autorizado después de completar la secuencia segura de abajo.

[`Program.cs`](../backend/StudyFlow.Api/Program.cs) requiere conexión `ConnectionStrings:DefaultConnection`, opciones `Jwt` y `StudyItemAutomation`; configura `Cors:AllowedOrigins`, `App:FrontendBaseUrl` y `Resend`. El registro por correo requiere Resend configurado y accesible; no se verificó cuenta, dominio ni entrega. Para configuración externa de ASP.NET Core, ejemplos de **nombres con marcadores** son `ConnectionStrings__DefaultConnection=<CADENA_DE_BASE_AISLADA>` y `Jwt__Key=<CLAVE_DE_PRUEBA>`; no son credenciales ni valores listos para usar. Confirmar el resto de claves y orígenes por entorno sin publicar secretos. `DataProtection:KeysPath` permite persistir claves en producción cuando se configura.

## PostgreSQL y Docker

EF Core/Npgsql persiste usuarios Identity y `study_items` en PostgreSQL. Las migraciones existen en `backend/StudyFlow.Api/Migrations`, pero **no se aplicaron durante esta consolidación** ni se comprobó el estado de la base de destino. Preparar primero una base desechable, aislada de cualquier dato real; evaluar las migraciones allí antes de una ejecución autorizada.

El Dockerfile de la API sigue vigente. `docker-compose.yml` se añadió en `fb3f148` y se eliminó en `b467a70`: **no hay configuración Compose vigente para PostgreSQL local**. No se proporciona un comando Compose ni se presume un daemon o servidor local operativo. La configuración de base aislada queda pendiente de verificación operativa.

## Tauri y distribución

[`src-tauri/Cargo.toml`](../src-tauri/Cargo.toml) y [`tauri.conf.json`](../src-tauri/tauri.conf.json) declaran Tauri 2. La CLI de Tauri figura en `package.json`, por lo que `npx tauri dev` y `npx tauri build`, desde la raíz y después de instalar dependencias, son comandos identificables **no ejecutados**. Tauri usa `npm run dev`/Vite durante desarrollo y `npm run build` más `dist` al empaquetar. La configuración declara bundle para todos los destinos; la prioridad histórica era Windows. Requisitos nativos, build, instalador y canal de distribución permanecen sin validar.

## Orden seguro y estado de verificación

1. Confirmar equipo (PC o notebook), destino de cada configuración y servicios actuales. No copiar secretos entre equipos ni a Git.
2. Resolver la política de retención/recuperación y preparar una base aislada y desechable; comprobar que la conexión de la API apunte a ella.
3. Preparar variables, CORS, JWT, correo y zona/intervalo académicos sin valores reales en documentación.
4. En una etapa autorizada, instalar dependencias, restaurar y compilar. Evaluar migraciones solo sobre el entorno aislado. **No arrancar la API contra datos valiosos.**
5. Recién entonces validar frontend, API, contratos y Tauri; documentar resultados reales y distribución por entorno.

Los scripts npm, proyecto .NET, Dockerfile y configuración Tauri son **declarados por el repositorio**; los comandos .NET y de CLI son **identificados por inspección estática**. Las versiones de herramientas son **evidencia histórica del PC**. Todos los procedimientos anteriores están **sin ejecutar durante P10** y pendientes de validación operativa. Vercel, Railway y Supabase Cloud fueron infraestructura planificada históricamente, no servicios actualmente confirmados. Ver [ARCHITECTURE.md](ARCHITECTURE.md) y [CURRENT_STATUS.md](CURRENT_STATUS.md).
