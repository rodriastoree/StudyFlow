# Estado actual

Línea base técnica de la auditoría: commit `8479077f80aedc1ae8bf3e051373baf22363fb37` en `main` (2026-12-01); no representa necesariamente el HEAD de futuras conversaciones. Este es el estado del **producto**, separado del avance de la documentación. No se ejecutaron servicios, pruebas ni bases durante la consolidación.

| Área | Estado | Límite |
|---|---|---|
| Frontend/API | Implementados según evidencia estática: React/Vite y .NET 10 | Funcionamiento integral no verificado |
| Actividades | Tareas, trabajos, materiales, exámenes, calendario y archivo en código | Reglas y UX no probadas; ver [FUNCTIONALITIES.md](FUNCTIONALITIES.md) |
| Automatizaciones | Procesador y reglas de archivo y borrado conservados; servicio alojado sin registrar como medida transitoria | No se ejecutan al iniciar la API ni por intervalo; D17 sigue pendiente |
| Autenticación/correo | Identity, JWT y Resend en código | Entrega, dominio y servicio no verificados |
| Sesión | JWT en `localStorage` | Riesgo por evaluar |
| Escritorio | Tauri 2 configurado | Build y distribución no verificados |
| Persistencia | EF Core/Npgsql y dos migraciones | Base, proveedor y estado de esquema no consultados |
| Configuración de usuario | Parcial: muestra correo | Alcance pendiente |
| Pruebas | No se encontraron pruebas automatizadas propias | Falta línea base aislada |
| Infraestructura | Vercel/Railway/Supabase Cloud históricos | Operación actual desconocida |
| Documentación | P01–P10 completados y aprobados; P11-A integrado; P11-B aprobado | P11-C: registro de cierre preparado, pendiente de integración y confirmación final de la coordinación |

Riesgos principales: política de conservación y recuperación sin resolver, borrado manual directo, exámenes ya archivados sin vista de recuperación en la interfaz, almacenamiento local del JWT, secretos, servicios externos no verificados y falta de pruebas. La suspensión transitoria de las automatizaciones no constituye una política de respaldo o recuperación. Ver [DECISIONS.md](DECISIONS.md), [ROADMAP.md](ROADMAP.md) y [SETUP.md](SETUP.md).

## Cierre documental y continuidad

P01–P10 fueron completados y aprobados por la coordinación. P11-A completó el respaldo y la integración de los once archivos documentales mediante el [PR #1](https://github.com/rodriastoree/StudyFlow/pull/1): commit documental `d5ab7d37ea80cd16456458e95209a3d13ce2723d`, integrado en `main` por `76a4a83a5d25b9c9f99c444dfac0cbfdc8e27f84`. La línea base técnica original `8479077f80aedc1ae8bf3e051373baf22363fb37` conserva su significado; la integración posterior fue documental, no una nueva validación del producto.

P11-B, prueba independiente de continuidad, se realizó el **2 de diciembre de 2026** desde una conversación nueva de Codex, con el repositorio local sincronizado. La coordinación la aprobó con **97/100** y dictamen **APTO**. El informe consultó once documentos, identificó 22 decisiones y recuperó ocho operaciones HTTP; no informó incumplimientos críticos ni realizó modificaciones durante la prueba. La puntuación evalúa cualitativamente la recuperación del contexto: no certifica la calidad del software ni constituye una prueba funcional.

P11-C prepara este registro de cierre. Su cierre oficial queda pendiente de integrar el presente cambio y recibir la confirmación final de la coordinación; no se presupone la fusión de su PR.

Punto de continuación **recomendado, sin autorización de implementación ni prioridad definitiva de desarrollo**:

1. Definir [D17](DECISIONS.md#d17): conservación, retención, respaldos y recuperación.
2. Reconocer los entornos de PC y notebook.
3. Identificar destinos de conexión y servicios externos.
4. Preparar un entorno aislado.
5. Establecer una línea base de funcionamiento mediante validaciones autorizadas.
6. Priorizar posteriormente funcionalidades, diseño e infraestructura.

Permanecen las propuestas y cuestiones pendientes de [ROADMAP.md](ROADMAP.md) y [DECISIONS.md](DECISIONS.md). Antes de iniciar la API o probar con datos, aplicar las precauciones de [SETUP.md](SETUP.md).
