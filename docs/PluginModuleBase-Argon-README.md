Viewed PluginModuleBase.csproj:1-12

I have analyzed `PluginModuleBase_context.xml` and [`PluginModuleBase.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/PluginModuleBase.csproj). Below is the complete, structured `README.md` for the `PluginModuleBase` project (`PluginModuleBase/PluginModuleBase.csproj`), designed for both human developers and AI agents.

---

# `PluginModuleBase` — Modular ASP.NET Pipeline, Telemetry Sink & Plugin Abstractions

## 1. What and Why (Executive Summary)

### What
`PluginModuleBase` is a lightweight architectural contract library (`TargetFramework: net9.0`) that defines the core interfaces for Vektor's modular web host (`Common.Web` / `Web`) and domain plugins (`ProblemSource`). It exposes five foundational types:
1. **[`IPluginModule`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IPluginModule.cs)**: Standardized two-phase ASP.NET Core module bootstrap contract (`ConfigureServices(IServiceCollection)` and `Configure(IApplicationBuilder)`).
2. **[`IDataSink`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IDataSink.cs)**: Append-only telemetry ingestion interface (`Task Log(string uuid, object data)`) used to persist raw client sync payloads before or alongside domain processing.
3. **[`IProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs)**: Pluggable HTTP request processing contract (`Task Invoke(HttpContext context, RequestDelegate next)`) for tenant- or training-plan-specific sync pipelines.
4. **[`IProcessingMiddlewarePipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddlewarePipelineRepository.cs)**: Keyed registry (`Register(string key, IProcessingMiddleware)` and `Get(string? key)`) mapping training plans or routing keys to their corresponding `IProcessingMiddleware` instances.
5. **[`SemVerHelper`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs)**: Client semantic-version validation stub (`AssertClientVersion`) intended to enforce minimum/maximum mobile app version gates per training plan.

### Why
Vektor's backend (`WebProcessor`) was originally designed as a host-agnostic "Web Processor" capable of routing incoming client synchronization batches (`SyncController` in `Common.Web`) through dynamically selected processing pipelines while unconditionally recording raw events to a durable data sink (`AzureTableLogSink`):
- **Dependency Inversion Between Web Host and Domain**: By placing `IDataSink`, `IProcessingMiddleware`, and `IPluginModule` in `PluginModuleBase`, the shared web infrastructure (`Common.Web`) can orchestrate request logging, health checks, and dynamic middleware dispatch without taking a circular compile-time dependency on `ProblemSource`.
- **Multi-Pipeline Routing**: Different neuroscience studies or training plans can register specialized middleware pipelines by key in `IProcessingMiddlewarePipelineRepository`, allowing the host to dynamically resolve and invoke the right processor for each incoming student session.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
PluginModuleBase/
├── PluginModuleBase.csproj                    # .NET 9.0 Class Library (Http.Abstractions, DI.Abstractions)
├── IPluginModule.cs                           # Modular DI & IApplicationBuilder registration contract
├── IDataSink.cs                               # Append-only raw event logging contract (Log(uuid, data))
├── IProcessingMiddleware.cs                   # Pluggable HTTP middleware execution contract
├── IProcessingMiddlewarePipelineRepository.cs # Keyed registry for IProcessingMiddleware pipelines
└── SemVerHelper.cs                            # Client app version compatibility check stub
```

### Architectural Integration Diagram

```mermaid
classDiagram
    direction TB

    namespace PluginModuleBase {
        class IPluginModule {
            <<interface>>
            +ConfigureServices(IServiceCollection services) void
            +Configure(IApplicationBuilder app) void
        }
        class IDataSink {
            <<interface>>
            +Log(string uuid, object data) Task
        }
        class IProcessingMiddleware {
            <<interface>>
            +Invoke(HttpContext context, RequestDelegate next) Task
        }
        class IProcessingMiddlewarePipelineRepository {
            <<interface>>
            +Register(string key, IProcessingMiddleware pipeline) void
            +Get(string? key) Task~IProcessingMiddleware?~
        }
        class SemVerHelper {
            +AssertClientVersion(string? clientVersion, string? minVersion, string? maxVersion)$ void
        }
    }

    namespace Common_Web {
        class AzureTableLogSink {
            +Log(string uuid, object data) Task
        }
        class SinkProcessingMiddleware {
            +Invoke(HttpContext context, RequestDelegate next) Task
        }
        class ProcessingPipelineRepository {
            +Register(string key, IProcessingMiddleware pipeline) void
            +Get(string? key) Task~IProcessingMiddleware?~
        }
        class SyncController {
            +Get(string? key) Task
        }
    }

    namespace ProblemSource {
        class ProblemSourceProcessingMiddleware {
            +Invoke(HttpContext context, RequestDelegate next) Task
        }
    }

    IDataSink <|.. AzureTableLogSink : implements
    IProcessingMiddleware <|.. SinkProcessingMiddleware : implements
    IProcessingMiddleware <|.. ProblemSourceProcessingMiddleware : implements
    IProcessingMiddlewarePipelineRepository <|.. ProcessingPipelineRepository : implements
    SyncController --> IProcessingMiddlewarePipelineRepository : resolves pipeline by key
    SinkProcessingMiddleware --> IDataSink : forwards payload
```

### Core Interfaces & Responsibilities

1. **[`IPluginModule`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IPluginModule.cs#L6-L10)**:
   - Mirrors the classic ASP.NET Core `Startup` pattern (`ConfigureServices` + `Configure`) so domain feature modules (like `ProblemSourceModule`) can be plugged into any host (`Web`, `Tools`, or test harnesses).
2. **[`IDataSink`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IDataSink.cs#L3-L6)**:
   - Implemented in `Common.Web` by `AzureTableLogSink` (writing to the `vektorUserLogs` Azure Table) and in `ProblemSource` by `NullDataSink`.
   - Guarantees that raw client telemetry keyed by user/session `uuid` can be persisted independently of downstream domain validation.
3. **[`IProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs#L5-L11)**:
   - Defines `Task Invoke(HttpContext context, RequestDelegate next)`.
   - Implemented by `SinkProcessingMiddleware` (in `Common.Web`) and `ProblemSourceProcessingMiddleware` (in `ProblemSource`).
4. **[`IProcessingMiddlewarePipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddlewarePipelineRepository.cs#L3-L7)**:
   - Implemented by `ProcessingPipelineRepository` (in `Common.Web`), enabling `SyncController` to look up an `IProcessingMiddleware` by route/query key (`Get(string? key)`) and execute it on the current `HttpContext`.
5. **[`SemVerHelper`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs#L3-L14)**:
   - Static utility (`AssertClientVersion`) intended to compare the mobile/web client's semantic version against `minVersion` and `maxVersion` constraints on a training plan. Currently a no-op stub with commented-out validation logic.

---

## 3. ASP.NET & C# Implementation Details

### Why `IProcessingMiddleware` Exists Alongside `Microsoft.AspNetCore.Http.IMiddleware`
ASP.NET Core provides `Microsoft.AspNetCore.Http.IMiddleware` (`InvokeAsync(HttpContext context, RequestDelegate next)`), which is designed for the global HTTP pipeline (`app.UseMiddleware<T>()`). By contrast, [`IProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs#L5-L11) is designed for **late-bound, controller-dispatched sub-pipelines** resolved dynamically per request from [`IProcessingMiddlewarePipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddlewarePipelineRepository.cs) inside `Common.Web.Controllers.SyncController`.

---

## 4. Azure Deployment & Cloud Architecture

### Cloud-Agnostic Contract Layer
`PluginModuleBase` is a pure interface/abstraction assembly with zero Azure SDK dependencies. In production on **Azure App Service**:
- **`IDataSink`** abstracts **Azure Table Storage** (`vektorUserLogs` table via `AzureTableLogSink`), allowing local development or unit tests to swap in `NullDataSink` or file-based sinks without altering controller or middleware code.

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Silent No-Op in `SemVerHelper.AssertClientVersion`**
> [`SemVerHelper.AssertClientVersion`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs#L5-L12) has its entire body commented out (`//if (trainingPlan.clientRequirements.Version.Min != null ...)`). Any caller invoking `SemVerHelper.AssertClientVersion(...)` expecting incompatible mobile clients to be rejected will silently allow all client versions through.
> - **Recommendation**: Implement version parsing using `System.Version.TryParse` (or `NuGet.Versioning.SemanticVersion`) and throw a typed domain exception (e.g., `ClientVersionNotSupportedException`) when `clientVersion < minVersion` or `clientVersion > maxVersion`.

> [!WARNING]
> **Deprecated `Microsoft.AspNetCore.Http.Abstractions` Package & `.NET 9.0` Target Mismatch**
> 1. [`PluginModuleBase.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/PluginModuleBase.csproj#L8) references the legacy `<PackageReference Include="Microsoft.AspNetCore.Http.Abstractions" />` package (which Microsoft deprecated in .NET 3.0+) instead of `<FrameworkReference Include="Microsoft.AspNetCore.App" />`.
> 2. `PluginModuleBase.csproj` targets `net9.0`, whereas `Common.Web` and `ProblemSource` (which depend on `PluginModuleBase`) target `net8.0`.
> - **Recommendation**: Replace `Microsoft.AspNetCore.Http.Abstractions` with `<FrameworkReference Include="Microsoft.AspNetCore.App" />` and align `<TargetFramework>` across all projects in the solution (or use `Directory.Build.props`).

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`IPluginModule.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IPluginModule.cs) | [`IPluginModule`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IPluginModule.cs#L6-L10) | Defines `ConfigureServices(IServiceCollection)` and `Configure(IApplicationBuilder)` for modular plugin registration. | `Microsoft.Extensions.DependencyInjection`, `Microsoft.AspNetCore.Builder` |
| [`IDataSink.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IDataSink.cs) | [`IDataSink`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IDataSink.cs#L3-L6) | Defines `Task Log(string uuid, object data)` for append-only telemetry/event sinks. | None |
| [`IProcessingMiddleware.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs) | [`IProcessingMiddleware`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddleware.cs#L5-L11) | Defines `Task Invoke(HttpContext context, RequestDelegate next)` for dynamically dispatched sync pipelines. | `Microsoft.AspNetCore.Http` |
| [`IProcessingMiddlewarePipelineRepository.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddlewarePipelineRepository.cs) | [`IProcessingMiddlewarePipelineRepository`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/IProcessingMiddlewarePipelineRepository.cs#L3-L7) | Keyed registry (`Register`, `Get`) mapping route/plan keys to `IProcessingMiddleware` instances. | `IProcessingMiddleware` |
| [`SemVerHelper.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs) | [`SemVerHelper`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs#L3-L14) | Static helper stub (`AssertClientVersion`) for validating client app semantic versions against min/max bounds. | None |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to synthesize the top-level **Main `README.md`**!