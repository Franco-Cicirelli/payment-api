# Guía de desarrollo (.NET) para Agentes

Este archivo define los comandos, estándares de código y límites operativos para trabajar en este repositorio.

## 1. Comandos de compilación y verificación
Ejecuta siempre estos comandos para validar cualquier cambio antes de dar una tarea por terminada:

- **Restaurar dependencias:** `dotnet restore`
- **Compilar solución:** `dotnet build --no-restore --configuration Release`
- **Ejecutar todos los tests:** `dotnet test --no-build --configuration Release --verbosity minimal`
- **Ejecutar un test específico:** `dotnet test --no-build --filter "FullyQualifiedName~NombreDelTest"`
- **Verificar formato:** `dotnet format --verify-no-changes`
- **Aplicar formato:** `dotnet format`

## 2. Arquitectura y organización
- Respeta la separación de responsabilidades del proyecto: la lógica de negocio y dominio no debe depender de detalles de infraestructura ni frameworks web.
- Mantén los endpoints/controladores delgados: valida la entrada, delega al caso de uso o servicio correspondiente y devuelve una respuesta HTTP adecuada.
- Reutiliza servicios, extensiones y abstracciones existentes antes de crear implementaciones paralelas.

## 3. Estándares de código C#
- **C# moderno:** Utiliza características actuales del lenguaje cuando mejoren la legibilidad (`file-scoped namespaces`, `primary constructors`, `collection expressions`, `record` para DTOs y objetos inmutables).
- **Nullability estricto:** `Nullable` está habilitado. Evita el operador null-forgiving (`!`) salvo casos debidamente justificados y maneja explícitamente los valores nulos.
- **Asincronía:** Toda operación de I/O (base de datos, HTTP, archivos) debe ser `async`/`await`. Propaga `CancellationToken` en toda la cadena de llamadas. Prohibido usar `async void` (salvo manejadores de eventos de UI) o bloquear hilos con `.Result` / `.Wait()`.
- **Nomenclatura:**
  - `PascalCase` para clases, registros, interfaces (prefijo `I`), métodos y propiedades públicas.
  - `camelCase` para parámetros y variables locales; `_camelCase` para campos privados `readonly`.
- **Inyección de dependencias:** Registra servicios con el ciclo de vida adecuado (`Scoped` para servicios ligados a request/DbContext, `Singleton` solo para servicios sin estado o thread-safe).

## 4. Acceso a datos y rendimiento (EF Core / Dapper)
- Usa `.AsNoTracking()` en consultas de solo lectura con Entity Framework Core.
- Evita problemas de consultas *N+1* cargando relaciones explícitamente o proyectando directamente a DTOs con `.Select(...)`.
- No expongas entidades de persistencia directamente en las respuestas de la API; mapea siempre a modelos de contrato/DTO.

## 5. Manejo de errores y seguridad
- Valida todas las entradas externas en la frontera de la API/aplicación antes de procesarlas.
- No uses excepciones para controlar el flujo normal de negocio; resérvalas para fallos excepcionales o utiliza patrones de resultado (`Result<T>`) si el proyecto ya los emplea.
- **Cero secretos en código:** Nunca escribas cadenas de conexión, API keys o contraseñas en código fuente ni en archivos `appsettings.json` versionados. Usa `IConfiguration`, el patrón `IOptions<T>` o variables de entorno.

## 6. Pruebas (Testing)
- Todo cambio de lógica o corrección de bug debe incluir o actualizar sus pruebas unitarias o de integración correspondientes.
- Sigue el patrón **Arrange / Act / Assert** con nombres descriptivos (`Metodo_Escenario_ResultadoEsperado`).
- Nunca borres ni comentes un test que falla para hacer pasar la suite; corrige el código o actualiza el test solo si el requisito cambió.

## 7. Límites operativos (Qué hacer y qué evitar)
- **Siempre:** Compilar y correr `dotnet test` tras modificar código; mantener cambios acotados a la tarea solicitada.
- **Preguntar antes:** Agregar nuevos paquetes NuGet, modificar archivos de CI/CD, alterar esquemas de base de datos en producción o cambiar contratos públicos de la API.
- **Nunca:** Editar manualmente migraciones generadas por EF Core (usar `dotnet ef migrations add`), tocar carpetas `bin/` u `obj/`, ni deshabilitar reglas de analizadores con `#pragma warning disable` sin explicación.