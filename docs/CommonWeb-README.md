Here is the comprehensive architectural analysis and production-ready `README.md` for the `Common.Web` domain, tailored for both engineering onboarding and AI agent semantic indexing.

---

# Generated `README.md` for `Common.Web/`

```markdown
# Vektor Common Web & Telemetry Ingestion Layer (`Common.Web`)

## 1. What and Why (Executive Summary)

### What
`Common.Web` is the core HTTP hosting, request orchestration, and telemetry ingestion layer of the Vektor platform. It exposes the primary synchronization endpoints (`SyncController`) and health check probes (`HealthController`), provides an extensible plugin-based processing pipeline (`IProcessingMiddleware`), and implements a high-throughput raw data sink backed by Azure Table Storage (`AzureTableLogSink`).

### Why
Neuroscience e-learning clients (such as the Vektor tablet and browser applications) capture continuous, fine-grained telemetry—including response times, interaction vectors, and exercise progression—frequently in offline or intermittent network conditions. When connectivity is restored, clients flush bulk synchronization packages. 

`Common.Web` decouples the HTTP transport and storage mechanics from domain-specific cognitive evaluation rules:
1. It ingests batch payloads securely or unauthenticated via dynamic pipeline selection.
2. It persists raw payloads immediately into Azure Table Storage to guarantee zero data loss.
3. It routes execution through a pluggable middleware pipeline (`PluginModuleBase`) for downstream domain processing (e.g., adaptive difficulty adjustments in ProblemSource).

---

## 2. Technical Architecture & Component Breakdown

```
Common.Web/
│
├── Controllers/
│   ├── HealthController.cs          # Liveness and readiness probe endpoints
│   └── SyncController.cs            # Telemetry sync gateway; claims-driven pipeline dispatcher
│
├── Services/
│   ├── AzureTableLogSink.cs         # IDataSink implementation streaming payloads to Azure Tables
│   ├── ITableClientFactory.cs       # Factory for configured Azure TableClient instances
│   └── ProcessingPipelineRepository # Thread-safe concurrent registry of active processing pipelines
│
├── Azure & Storage Helpers
│   └── AzureTableHelpers.cs         # Chunking engine for storing >32 KB payloads in Azure Tables
│
├── Middleware & Extensions
│   ├── ProcessingMiddlewareExtensions.cs # HttpRequest body stream reader
│   └── SinkProcessingMiddleware.cs       # Fallback middleware logging raw bodies to IDataSink
│
└── Configuration & Bootstrapping
    ├── ServiceConfiguration.cs      # Centralized DI, plugin, and Application Insights setup
    └── TypedConfiguration.cs        # Recursive Options pattern binder and startup validator
```

### Ingestion Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client as Vektor Client (App/Web)
    participant Sync as SyncController
    participant Repo as ProcessingPipelineRepository
    participant Pipeline as IProcessingMiddleware Pipeline
    participant Sink as AzureTableLogSink
    participant ATS as Azure Table Storage

    Client->>Sync: POST /api/sync/sync (Bearer JWT + Payload)
    Note over Sync: Extracts 'pipeline' claim (e.g., 'problemsource')
    Sync->>Repo: Get("problemsource")
    Repo-->>Sync: Return Pipeline Instance
    Sync->>Pipeline: Invoke(HttpContext, next)
    
    rect rgb(240, 248, 255)
        Note over Pipeline,Sink: Execution within Pipeline (e.g., SinkProcessingMiddleware)
        Pipeline->>Sink: Log(uuid, body)
        Sink->>Sink: Chunk payload via AzureTableHelpers (32KB blocks)
        Sink->>ATS: CreateIfNotExistsAsync & AddEntityAsync
    end

    Pipeline-->>Sync: Pipeline Completed
    Sync-->>Client: 200 OK
```

---

## 3. ASP.NET Core Implementation Details

### Claims-Based Pipeline Routing
* In `SyncController`, route execution is dynamic. Rather than binding endpoints directly to static service interfaces, incoming requests are resolved to an `IProcessingMiddleware` pipeline determined by:
  1. The user's JWT claim: `User.Claims.FirstOrDefault(o => o.Type == "pipeline")?.Value`
  2. Fallback default: `"problemsource"`
  3. Query parameter override on unauthenticated endpoints: `Request.Query["pipeline"]`
* This design allows different client deployments (e.g., pilot schools, research experiments, standard clinical training) to run specialized processing pipelines without modifying controller routes.

### Custom Options Binding & Validation (`TypedConfiguration`)
* ASP.NET Core's built-in options validation can be deferred until first read. `TypedConfiguration` implements proactive startup validation:
  - Recursively traverses properties of the configuration root.
  - Registers each non-sealed configuration sub-object as a `Singleton` in `IServiceCollection`.
  - Discovers classes implementing `Microsoft.Extensions.Options.IValidateOptions<T>` across loaded assemblies and immediately executes validation upon startup, failing fast if mandatory configuration keys are missing.

### Stream Consumption
* `HttpRequestExtensions.ReadBodyAsStringAsync` inspects `HttpRequest.Body`:
  ```csharp
  if (reqBody.CanSeek) reqBody.Seek(0, SeekOrigin.Begin);
  using var stream = new StreamReader(reqBody);
  return await stream.ReadToEndAsync();
  ```
  *(See architectural recommendations below regarding request body buffering).*

---

## 4. Azure Deployment & Cloud Architecture

### Azure Table Storage Telemetry Strategy
* **Connection & Multi-Tenancy:** Handled via `TableClientFactory`. The default connection string falls back to Azurite development storage (`UseDevelopmentStorage=true`) and prefixes tables with an environment identifier (default: `"vektor"`).
* **Partition & Row Key Schema:**
  $$\text{PartitionKey} = \text{UUID (Student / Device Identifier)}$$
  $$\text{RowKey} = \text{Milliseconds since Unix Epoch (UTC)}$$
  *Design Rationale:* Partitioning by `UUID` evenly distributes I/O across storage nodes while grouping a single student's chronological interaction stream inside one partition for rapid range queries.
* **Bypassing the 32 KB Property Limit (`AzureTableHelpers`):**
  - Azure Table Storage imposes a hard limit of **32 KiB per string property**.
  - `AzureTableHelpers.SetLongString` calculates $\lceil \frac{\text{Length}}{32768} \rceil$ and splits payloads across sequential properties: `Data0`, `Data1`, `Data2`, etc.
  - `AzureTableHelpers.GetLongString` iterates sequentially until a property index is missing, rebuilding the full JSON document.

### Azure App Service Health Probes
* `HealthController.Heartbeat` (`GET /api/health/heartbeat`) returns an immediate `200 OK`.
* Configured as the primary health check path in Azure App Service to facilitate zero-downtime slot swaps and traffic shifting.

### Application Insights Bootstrapping
* `ServiceConfiguration.ConfigureApplicationInsights`:
  - Inspects `ApplicationInsights:ConnectionString`.
  - Enforces that non-development environments must supply an active instrumentation key/connection string, throwing an `ArgumentException` on missing or placeholder values (`"SECRET"`).
  - Emits an explicit `"Application start"` event and trace to verify Application Insights pipeline connectivity upon initialization.

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Critical Production Considerations & Technical Debt**
>
> 1. **Missing `EnableBuffering()` on Request Body:**
>    - In `HttpRequestExtensions.ReadBodyAsStringAsync`, the code assumes `reqBody.CanSeek` is true. In ASP.NET Core, request bodies are forward-only streams by default.
>    - If `SinkProcessingMiddleware` consumes the body first, downstream middleware or controllers attempting to read `Request.Body` will encounter an exhausted stream ($0$ bytes).
>    - **Fix:** Call `context.Request.EnableBuffering()` in early pipeline middleware to enable rewinding.
>
> 2. **Pipeline Lifetime & Scoped Service Traps:**
>    - `ProcessingPipelineRepository` stores `IProcessingMiddleware` instances in a static `ConcurrentDictionary<string, IProcessingMiddleware>` and registers them as **Singletons**.
>    - If a plugin's middleware needs access to scoped dependencies (such as an EF Core `DbContext` or per-request user state), injecting them into a singleton middleware will cause scoped service captive dependencies or concurrency bugs.
>    - **Fix:** Store pipeline *factories* (`Func<IServiceProvider, IProcessingMiddleware>`) in the repository or resolve pipelines from the current request's `HttpContext.RequestServices`.
>
> 3. **Information Disclosure in `SyncController`:**
>    - `SyncController.RunPipeline` writes `ex.Message` directly to the HTTP response if `Debugger.IsAttached`. While convenient for debugging, if remote debugging is attached in staging/production, internal stack information may be leaked.
>    - **Fix:** Use ASP.NET Core's standard `ProblemDetails` schema for error responses.
>
> 4. **Azure Table 1 MB Entity Ceiling:**
>    - `AzureTableHelpers` bypasses the 32 KB *property* limit, but Azure Table Storage enforces an absolute ceiling of **1 MiB per entity** (maximum 255 properties).
>    - If a client flushes a heavy offline synchronization bundle exceeding 1 MB, `client.AddEntityAsync` will throw `RequestFailedException`.
>    - **Recommendation:** Implement a payload size check. If the serialized string exceeds ~900 KB, spill the payload over to Azure Blob Storage and store the blob reference URI in the Table entity.
>
> 5. **Aggressive Retry Setting:**
>    - `TableClientOptions.Retry.MaxRetries = 1` in `TableClientFactory` provides minimal resilience against transient Azure network glitches. Recommend increasing to 3 with exponential backoff for production stability.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `Controllers/HealthController.cs` | `class HealthController` | Liveness probe returning HTTP 200 for Azure App Service ping. | `Microsoft.AspNetCore.Mvc` |
| `Controllers/SyncController.cs` | `class SyncController` | Synchronizes client interaction data; resolves pipelines via claims/query. | `PluginModuleBase`, `Microsoft.AspNetCore.Mvc` |
| `Services/AzureTableLogSink.cs` | `class AzureTableLogSink : IDataSink` | Persists serialized data chunks into Azure Table Storage. | `Azure.Data.Tables`, `PluginModuleBase` |
| `Services/ITableClientFactory.cs` | `interface ITableClientFactory`<br>`class TableClientFactory` | Instantiates and configures Azure `TableClient` with environment prefixes. | `Azure.Data.Tables` |
| `Services/ProcessingPipelineRepository.cs` | `class ProcessingPipelineRepository` | Thread-safe concurrent dictionary storing registered processing pipelines. | `PluginModuleBase` |
| `AzureTableHelpers.cs` | `class AzureTableHelpers` | Slices strings into 32 KB chunks to fit Azure Table property limits. | `Azure.Data.Tables` |
| `ProcessingMiddlewareExtensions.cs` | `class HttpRequestExtensions` | Asynchronously reads and decodes the HTTP request stream. | `Microsoft.AspNetCore.Http` |
| `ServiceConfiguration.cs` | `class ServiceConfiguration` | DI bootstrap extension configuring table sinks, middleware, and App Insights. | `Microsoft.Extensions.DependencyInjection`, `Microsoft.ApplicationInsights` |
| `SinkProcessingMiddleware.cs` | `class SinkProcessingMiddleware` | Fallback middleware logging unhandled request bodies into `IDataSink`. | `PluginModuleBase`, `Microsoft.AspNetCore.Http` |
| `TypedConfiguration.cs` | `class TypedConfiguration` | Deep reflection binder that binds sections and invokes `IValidateOptions`. | `Microsoft.Extensions.Configuration` |
```

---

### Ready for Next Context File
The documentation for `Common.Web` is established. Please supply the next `repomix` XML context file (e.g., domain modules, ProblemSource, or processing pipeline implementations).