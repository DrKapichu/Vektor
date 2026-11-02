Viewed Common.Web.csproj:1-18

I have analyzed `Common.Web_context.xml` and [`Common.Web.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Common.Web.csproj). Below is the complete, structured `README.md` for the `Common.Web` project (`Common.Web/Common.Web.csproj`), designed for both human developers and AI agents.

---

# `Common.Web` — Shared ASP.NET Core Host Infrastructure, Pipeline Router & Azure Table Telemetry Sink

## 1. What and Why (Executive Summary)

### What
`Common.Web` is the shared ASP.NET Core infrastructure library (`TargetFramework: net9.0`) that implements the contracts defined in [`PluginModuleBase`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/PluginModuleBase.csproj) and provides common web hosting services for `ProblemSource` and `Web`. Its responsibilities span four core areas:
1. **Dynamic Sync Pipeline Routing ([`SyncController.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/SyncController.cs), [`ProcessingPipelineRepository.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ProcessingPipelineRepository.cs), [`SinkProcessingMiddleware.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/SinkProcessingMiddleware.cs))**: Exposes the `/api/Sync/*` endpoints (`Sync`, `SyncUnauthorized`, `Ping`, `DeleteData`), extracts the target pipeline key from the caller's JWT `"pipeline"` claim (or query string), resolves the corresponding [`IProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs) from `ProcessingPipelineRepository` (falling back to `"default"` -> `SinkProcessingMiddleware`), and invokes it on the active `HttpContext`.
2. **Azure Table Storage Client Factory & 32KB Property Chunking ([`ITableClientFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs), [`AzureTableHelpers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/AzureTableHelpers.cs), [`AzureTableLogSink.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs))**: Centralizes `Azure.Data.Tables.TableClient` creation with automatic table-prefixing (`"vektor"`), implements `AzureTableLogSink` (`IDataSink`), and provides `AzureTableHelpers.SetLongString` / `GetLongString` to split large JSON payloads across `Data0`, `Data1`, ..., `DataN` columns in 32 KB (32,768-character) chunks.
3. **Eager Recursive Configuration Binding & Startup Validation ([`TypedConfiguration.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs))**: Binds hierarchical `appsettings.json` sections into strongly-typed C# configuration graphs, registers every nested configuration object as a direct DI singleton, and immediately executes any `IValidateOptions<T>` validators in the assembly at startup.
4. **Plugin Bootstrap & Application Insights Telemetry ([`ServiceConfiguration.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ServiceConfiguration.cs), [`HealthController.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/HealthController.cs))**: Wires `IPluginModule` registrations into `IServiceCollection` and `IApplicationBuilder`, validates `ApplicationInsights:ConnectionString` in non-development environments, and exposes `/api/Health/Heartbeat` for Azure App Service health probes.

### Why
- **Bypassing Azure Table Storage's 64 KB Property Limit**: A single Azure Table Storage `Edm.String` property is capped at 64 KB (32,768 UTF-16 characters). Because a student's synchronization batch or `UserGeneratedState` JSON frequently exceeds 32 KB (up to Azure Table's 1 MB total entity limit), `AzureTableHelpers.SetLongString` and `GetLongString` transparently stripe strings across up to ~15 properties (`Data0`..`Data14`) on a single `TableEntity`.
- **Fail-Fast Configuration Validation**: Standard ASP.NET Core `IOptions<T>` defers binding errors until a service first resolves `IOptions<T>.Value` (or requires explicit `.ValidateOnStart()` per option type). `TypedConfiguration.ConfigureTypedConfiguration<T>` recursively walks an entire nested configuration class hierarchy at startup, registers the concrete POCOs directly into DI (avoiding `IOptions<T>` ceremony in constructors), and fails immediately if any `IValidateOptions<T>` check fails.
- **Resilient Fallback Telemetry Capture**: Even if a client sends a request for an unrecognized pipeline key, `SyncController.GetPipeline` falls back to `"default"` (`SinkProcessingMiddleware`), ensuring the raw request body is still captured into `AzureTableLogSink` (`IDataSink`) rather than lost.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
Common.Web/
├── Common.Web.csproj                       # .NET 9.0 Library (Azure.Data.Tables, JwtBearer, ApplicationInsights)
├── AzureTableHelpers.cs                    # 32KB property chunking (SetLongString / GetLongString) for TableEntity
├── ProcessingMiddlewareExtensions.cs       # HttpRequestExtensions.ReadBodyAsStringAsync
├── ServiceConfiguration.cs                 # Plugin module bootstrapper & Application Insights startup initializer
├── SinkProcessingMiddleware.cs             # Default fallback IProcessingMiddleware writing raw bodies to IDataSink
├── TypedConfiguration.cs                   # Recursive configuration binder, DI singleton registrar & IValidateOptions runner
├── Controllers/
│   ├── HealthController.cs                 # GET /api/Health/Heartbeat (200 OK health check probe)
│   └── SyncController.cs                   # POST /api/Sync/{Sync,SyncUnauthorized,Ping} & GET DeleteData
└── Services/
    ├── AzureTableLogSink.cs                # IDataSink implementation writing chunked JSON to Azure Table Storage
    ├── ITableClientFactory.cs              # TableClientFactory with "vektor" prefixing and MaxRetries = 1
    └── ProcessingPipelineRepository.cs     # Thread-safe ConcurrentDictionary registry of IProcessingMiddleware pipelines
```

### Request Routing & Telemetry Sink Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Client as Vektor Client / Mobile App
    participant Sync as SyncController (/api/Sync/*)
    participant Repo as ProcessingPipelineRepository
    participant Pipe as IProcessingMiddleware<br/>(ProblemSource or SinkProcessingMiddleware)
    participant Sink as AzureTableLogSink (IDataSink)
    participant Helper as AzureTableHelpers (32KB Chunker)
    participant AzTable as Azure Table Storage

    Client->>Sync: POST /api/Sync/Sync (Bearer JWT with claim "pipeline")
    Sync->>Sync: Extract claim "pipeline" (default: "problemsource")
    Sync->>Repo: Get(pipelineName)
    alt Pipeline Registered (e.g. "problemsource")
        Repo-->>Sync: ProblemSourceProcessingMiddleware
    else Unknown Pipeline Key
        Sync->>Repo: Get("default")
        Repo-->>Sync: SinkProcessingMiddleware
    end

    Sync->>Pipe: Invoke(HttpContext, next)
    Pipe->>Sink: Log(uuid, payload)
    Sink->>Helper: SetLongString(entity, json, prefix: "Data")
    Note over Helper: Splits string into 32KB chunks:<br/>Data0, Data1, ..., DataN
    Sink->>AzTable: AddEntityAsync(TableEntity[PartitionKey=uuid, RowKey=epochMs])
    Pipe-->>Sync: HTTP Response Written
    Sync-->>Client: 200 OK (or 400/500 on Exception)
```

### Core Subsystems

#### 1. Sync Pipeline Dispatcher ([`SyncController.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/SyncController.cs) & [`ProcessingPipelineRepository.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ProcessingPipelineRepository.cs))
- **[`SyncController`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/SyncController.cs#L11-L91)**:
  - `[Authorize] POST /api/Sync/Sync` and `[Authorize] POST /api/Sync/Ping`: Reads the `"pipeline"` claim from `HttpContext.User` (defaulting to `"problemsource"`) and executes `RunPipeline(pipelineName)`.
  - `POST /api/Sync/SyncUnauthorized`: Reads `?pipeline=` from the query string and executes `RunPipeline` without requiring a JWT.
  - `[Authorize] GET /api/Sync/DeleteData?uuid=...`: Backward-compatibility GDPR/data-deletion endpoint routed through the active pipeline.
  - **Exception Handling**: Catches `ArgumentException` as `400 Bad Request` and all other exceptions as `500 Internal Server Error`, returning the full exception message only when `Debugger.IsAttached == true` (otherwise returning `"Exception in sync pipeline"`).
- **[`ProcessingPipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ProcessingPipelineRepository.cs#L6-L25)**: Stores case-insensitive (`key.ToLower()`) mappings from pipeline names to `IProcessingMiddleware` instances inside a `static readonly ConcurrentDictionary<string, IProcessingMiddleware>`.

#### 2. Azure Table Storage Factory & 32KB Chunker ([`ITableClientFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs), [`AzureTableHelpers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/AzureTableHelpers.cs), [`AzureTableLogSink.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs))
- **[`TableClientFactory`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs#L11-L36)**:
  - Defaults `connectionString` to `"UseDevelopmentStorage=true"` (Azurite / Azure Storage Emulator) if null/empty, prefixes every table name with `tablePrefix` (default `"vektor"`, e.g. `CreateClient("Phases")` $\rightarrow$ `"vektorPhases"`), and configures `tableClientOptions.Retry.MaxRetries = 1`.
- **[`AzureTableHelpers`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/AzureTableHelpers.cs#L10-L36)**:
  - `SetLongString(TableEntity entity, string str, string prefix = "Data")`: Slices `str` into `32 * 1024` (32,768) character segments and adds properties `Data0`, `Data1`, etc.
  - `GetLongString(TableEntity entity, string prefix = "Data")`: Reassembles `Data0`, `Data1`, ... sequentially using a `StringBuilder` until `entity.TryGetValue($"Data{i}", ...)` returns `false`.
- **[`AzureTableLogSink`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs#L6-L31)**:
  - Calls `factory.CreateClient("")` (targeting the `"vektor"` table), keys each log entry by `PartitionKey = uuid` and `RowKey = <UTC epoch milliseconds>`, serializes `data` with `System.Text.Json`, chunks it via `AzureTableHelpers.SetLongString`, and inserts it with `AddEntityAsync`.

#### 3. Recursive Configuration Binder ([`TypedConfiguration.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs))
- **[`ConfigureTypedConfiguration<T>(IServiceCollection services, IConfiguration config, string sectionKey)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs#L15-L36)**:
  - Instantiates `new T()`, binds `config.GetSection(sectionKey)` onto it, and registers `T` as a singleton in `IServiceCollection`.
  - Calls `RecurseBind` to traverse all non-sealed public instance properties on `T` (note: in C#, `string` and value types like `int`/`bool` are `IsSealed == true`, whereas custom nested configuration classes are `IsSealed == false`), registering each nested configuration object as its own singleton and executing any matching `IValidateOptions<TSubConfig>` validator in the assembly.

---

## 3. ASP.NET & C# Implementation Details

### Clever Use of `!o.PropertyType.IsSealed` in `TypedConfiguration.RecurseBind`
In [`TypedConfiguration.cs` line 41](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs#L39-L41):
```csharp
var props = appSettings.GetType()
    .GetProperties(System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.Public)
    .Where(o => !o.PropertyType.IsSealed);
```
Why does `!o.PropertyType.IsSealed` distinguish nested configuration POCOs from leaf scalar properties? In the .NET BCL, `System.String`, all primitive/struct value types (`int`, `bool`, `double`, `DateTime`, `Guid`), enums, arrays, and delegates have `Type.IsSealed == true`, whereas standard C# classes (`public class SubConfig`) have `IsSealed == false` unless explicitly marked `sealed`. (See Section 5 for edge cases with this heuristic.)

---

## 4. Azure Deployment & Cloud Architecture

### Azure App Service, Application Insights & Azure Table Storage
1. **Azure App Service Health Check (`/api/Health/Heartbeat`)**: [`HealthController.Heartbeat()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/HealthController.cs#L13-L17) provides an unauthenticated `200 OK` endpoint for Azure App Service's **Health check** feature to monitor instance liveness and auto-heal unhealthy workers.
2. **Application Insights Production Gate**: [`ServiceConfiguration.ConfigureApplicationInsights`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ServiceConfiguration.cs#L32-L51) enforces that when `isDevelopment == false`, `ApplicationInsights:ConnectionString` cannot be empty or `"SECRET"`—throwing an immediate `ArgumentException("InstrumentationKey not set")` on startup if misconfigured in Azure App Service, and emitting `"Application start"` startup telemetry when valid.
3. **Azure Table Storage Naming & Retry Policy**: `TableClientFactory` sets `Retry.MaxRetries = 1` so transient storage hiccups fail fast rather than tying up ASP.NET request threads for minutes.

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **RowKey Collision Risk & Redundant `CreateIfNotExistsAsync()` on Every Log Write in `AzureTableLogSink`**
> Look at [`AzureTableLogSink.Log`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs#L16-L30):
> ```csharp
> if (!inited)
> {
>     await client.CreateIfNotExistsAsync();
>     inited = true;
> }
> var entity = new TableEntity(uuid, ((long)(DateTime.UtcNow - new DateTime(1970, 1, 1, 0, 0, 0, 0, DateTimeKind.Utc)).TotalMilliseconds).ToString());
> AzureTableHelpers.SetLongString(entity, System.Text.Json.JsonSerializer.Serialize(data));
>
> await client.CreateIfNotExistsAsync(); // <-- Called AGAIN on every single Log() call!
> await client.AddEntityAsync(entity);
> ```
> 1. **Double `CreateIfNotExistsAsync()` Call**: Line 28 calls `await client.CreateIfNotExistsAsync()` unconditionally outside the `if (!inited)` block, doubling the number of HTTP round-trips to Azure Table Storage on every single log write!
> 2. **Millisecond `RowKey` Collision (`409 EntityAlreadyExists`)**: Because `RowKey` is millisecond-resolution Unix epoch time and `AddEntityAsync` (not `UpsertEntityAsync`) is used, if the same `uuid` emits two log events within the same millisecond, `AddEntityAsync` throws `RequestFailedException (409 EntityAlreadyExists)`.
> - **Recommendation**: Remove the second `CreateIfNotExistsAsync()` on line 28, and append a short uniqueness suffix to `RowKey` (e.g., `$"{DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()}_{Guid.NewGuid():N}"`) or use `UpsertEntityAsync`.

> [!WARNING]
> **Request Stream Disposal Bug in `HttpRequestExtensions.ReadBodyAsStringAsync`**
> In [`ProcessingMiddlewareExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ProcessingMiddlewareExtensions.cs#L13-L26):
> ```csharp
> using (var stream = new StreamReader(reqBody))
> {
>     return await stream.ReadToEndAsync();
> }
> ```
> Wrapping `request.Body` in `using (var stream = new StreamReader(reqBody))` without passing `leaveOpen: true` **disposes the underlying `HttpContext.Request.Body` stream** when the `using` block exits! Furthermore, in ASP.NET Core, `request.Body.CanSeek` is `false` by default unless `request.EnableBuffering()` is called first. If `SinkProcessingMiddleware` reads `request.Body` and then invokes `await next.Invoke(context)`, any downstream middleware attempting to read `request.Body` will read an empty/disposed stream.
> - **Recommendation**: Call `request.EnableBuffering();`, pass `leaveOpen: true` to `new StreamReader(reqBody, Encoding.UTF8, detectEncodingFromByteOrderMarks: true, bufferSize: 1024, leaveOpen: true)`, and reset `reqBody.Position = 0;` after reading.

> [!WARNING]
> **Fragile `!o.PropertyType.IsSealed` Heuristic in `TypedConfiguration.RecurseBind`**
> In [`TypedConfiguration.cs` line 41](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs#L41):
> - If a configuration class contains a `List<string>` or `Dictionary<string, string>` property, `List<T>` and `Dictionary<TKey, TValue>` are **not sealed** (`IsSealed == false`)! `RecurseBind` will register `List<string>` as a singleton in DI and recursively reflect over `List<string>.Capacity` and `Count`.
> - Conversely, if a developer marks a nested config class `public sealed class AzureTableConfig`, `RecurseBind` will skip it entirely!
> - **Recommendation**: Replace `!o.PropertyType.IsSealed` with `o.PropertyType.IsClass && o.PropertyType != typeof(string) && !typeof(System.Collections.IEnumerable).IsAssignableFrom(o.PropertyType)`.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Controllers/SyncController.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/SyncController.cs) | [`SyncController`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/SyncController.cs#L11-L91) (`Sync`, `SyncUnauthorized`, `Ping`, `DeleteData`) | Routes `/api/Sync/*` requests to the `IProcessingMiddleware` matching the caller's `"pipeline"` JWT claim or query parameter. | `IProcessingMiddlewarePipelineRepository`, `ILogger<SyncController>` |
| [`Controllers/HealthController.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/HealthController.cs) | [`HealthController`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Controllers/HealthController.cs#L6-L18) (`Heartbeat`) | Exposes `GET /api/Health/Heartbeat` returning `200 OK` for cloud load-balancer health probes. | `Microsoft.AspNetCore.Mvc` |
| [`Services/ITableClientFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs) | [`ITableClientFactory`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs#L5-L9) / [`TableClientFactory`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ITableClientFactory.cs#L11-L36) | Creates `Azure.Data.Tables.TableClient` instances with `"vektor"` table prefixing and `MaxRetries = 1`. | `Azure.Data.Tables` |
| [`Services/AzureTableLogSink.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs) | [`AzureTableLogSink`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs#L6-L31) (`Log`) | Implements `IDataSink` by serializing payloads to JSON, chunking via `AzureTableHelpers`, and writing to Azure Table Storage. | `ITableClientFactory`, `AzureTableHelpers`, `IDataSink` |
| [`Services/ProcessingPipelineRepository.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ProcessingPipelineRepository.cs) | [`ProcessingPipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/ProcessingPipelineRepository.cs#L6-L25) (`Get`, `Register`) | Thread-safe `ConcurrentDictionary` registry mapping lowercase pipeline keys to `IProcessingMiddleware` instances. | `IProcessingMiddlewarePipelineRepository` |
| [`AzureTableHelpers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/AzureTableHelpers.cs) | [`AzureTableHelpers`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/AzureTableHelpers.cs#L10-L36) (`SetLongString`, `GetLongString`) | Splits and reassembles strings $> 32\text{ KB}$ across `Data0`..`DataN` properties on an Azure `TableEntity`. | `Azure.Data.Tables.TableEntity` |
| [`SinkProcessingMiddleware.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/SinkProcessingMiddleware.cs) | [`SinkProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/SinkProcessingMiddleware.cs#L7-L26) (`Invoke`) | Default fallback `IProcessingMiddleware` that reads the raw HTTP request body and writes it to `IDataSink` under `"unknown"`. | `IDataSink`, `HttpRequestExtensions` |
| [`ProcessingMiddlewareExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ProcessingMiddlewareExtensions.cs) | [`HttpRequestExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ProcessingMiddlewareExtensions.cs#L11-L27) (`ReadBodyAsStringAsync`) | Extension method to rewind (if seekable) and read `HttpRequest.Body` as a string. | `Microsoft.AspNetCore.Http` |
| [`TypedConfiguration.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs) | [`TypedConfiguration`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs#L6-L73) (`Bind`, `ConfigureTypedConfiguration`) | Binds `IConfiguration` sections to POCOs, recursively registers nested config singletons, and runs `IValidateOptions<T>`. | `Microsoft.Extensions.Configuration`, `Microsoft.Extensions.Options` |
| [`ServiceConfiguration.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ServiceConfiguration.cs) | [`ServiceConfiguration`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ServiceConfiguration.cs#L10-L52) (`ConfigureProcessingPipelineServices`, `ConfigurePlugins`, `ConfigureApplicationInsights`) | Bootstraps shared web services, invokes `IPluginModule` hooks, and configures Application Insights telemetry. | `IPluginModule`, `Microsoft.ApplicationInsights` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to synthesize the overarching **Main `README.md`**!