Viewed ML.AzureFunction.csproj:1-40

I have analyzed `ML.AzureFunction_context.xml` and [`ML.AzureFunction.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/ML.AzureFunction.csproj). Below is the complete, structured `README.md` for the `ML.AzureFunction` project (`ML.AzureFunction/ML.AzureFunction.csproj`), designed for both human developers and AI agents.

---

# `ML.AzureFunction` — Serverless ML.NET / LightGBM Cognitive Outcome Prediction Endpoint

## 1. What and Why (Executive Summary)

### What
`ML.AzureFunction` is an **Azure Functions v4 (.NET 9.0 Isolated Worker)** serverless microservice (`OutputType: Exe`) that hosts Vektor's trained machine-learning regression model (`Resources/Models/JuliaMLModel_Reg.zip`) behind an HTTP trigger (`[Function("Function1")]`).
- **Input**: Accepts a JSON HTTP `POST` (or `GET`) request containing a `Body` payload with `ColumnInfo` (identifying the target label, e.g., `"EndLevel"`) and `Parameters` (`Dictionary<string, object?>` representing a student's Day 1–5 cognitive telemetry features from `MLFeaturesJulia`).
- **Execution**: Delegates inference to [`ML.Dynamic.MLDynamicPredict.PredictFromModel`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L24-L36), loading the bundled LightGBM/ML.NET `.zip` archive (`Microsoft.ML.LightGbm`) and computing the predicted long-term outcome.
- **Output**: Returns `{ "Predicted": <float> }` as `application/json; charset=utf-8`.

### Why
In Vektor's adaptive neuroscience curriculum (`ProblemSource`), once a student completes their first 5 training days, the platform predicts their expected Day-35 mastery level (`EndLevel`) to decide whether to dynamically intervene (e.g., adjusting exercise time allocations via `weight_mod` or modifying Numberline scaffolding via `numberline_mod`):
- **Isolating Native C++ ML Dependencies (`LightGBM`)**: The winning AutoML regression model (`JuliaMLModel_Reg.zip`) uses **LightGBM** (`Microsoft.ML.LightGbm`), which depends on native unmanaged C++ binaries (`lib_lightgbm.dll` / `lib_lightgbm.so`). Hosting ML.NET + LightGBM inside an isolated Azure Function keeps native binary dependencies, memory spikes, and model-artifact deployments decoupled from the core `ProblemSource` / `Web` ASP.NET Core App Service.
- **On-Demand Serverless Scaling**: Because student Day-5 milestone transitions occur sporadically at the end of a student's fifth session rather than on every problem/answer event, a consumption-plan HTTP Azure Function scales to zero when idle and bursts on demand.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
ML.AzureFunction/
├── ML.AzureFunction.csproj              # .NET 9.0 Azure Functions v4 Isolated Worker project
├── Program.cs                           # HostBuilder entry point (Isolated Worker bootstrap)
├── Function1.cs                         # HTTP Trigger ("Function1"), Body DTO, and local MLPredictor wrapper
├── host.json                            # Azure Functions host runtime configuration
└── Resources/
    └── Models/
        └── JuliaMLModel_Reg.zip         # Serialized ML.NET + LightGBM regression pipeline (copied to output)
```

### Serverless Inference Architecture Diagram

```mermaid
sequenceDiagram
    autonumber
    participant PS as ProblemSource<br/>(AzureFunctionPredictor)
    participant Func as ML.AzureFunction<br/>(Function1.Run)
    participant Pred as internal MLPredictor<br/>(: IMLPredictor)
    participant Dyn as MLTools<br/>(MLDynamicPredict)
    participant Model as Resources/Models/<br/>JuliaMLModel_Reg.zip

    PS->>Func: POST /api/Function1?code=<FunctionKey><br/>{ ColumnInfo: { Label: "EndLevel" }, Parameters: { ... } }
    Func->>Func: JsonConvert.DeserializeObject<Body>(req.ReadAsString())
    Func->>Pred: predictor.Predict(body.ColumnInfo, body.Parameters)
    Pred->>Dyn: MLDynamicPredict.PredictFromModel("Resources/Models/JuliaMLModel_Reg.zip", colInfo, parameters)
    Dyn->>Model: MLContext.Model.Load(modelPath, out schema)
    Note over Dyn,Model: Emits dynamic TSrc & TDst IL types,<br/>runs LightGBM regression pipeline
    Dyn-->>Pred: object? score (float)
    Pred-->>Func: float? result
    Func-->>PS: 200 OK {"Predicted": 14.32}
```

### Core Components

1. **[`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Program.cs#L1-L8)**:
   - Entry point for the out-of-process `.NET Isolated` Azure Functions worker (`HostBuilder`). *(Note: `.ConfigureFunctionsWorkerDefaults()` / `.ConfigureFunctionsWebApplication()` is currently commented out—see Section 5!)*
2. **[`Function1`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L11-L58)**:
   - Decorated with `[Function("Function1")]` and `[HttpTrigger(AuthorizationLevel.Function, "get", "post")]`.
   - Reads the raw request string (`req.ReadAsString()`), deserializes it into [`Body`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L60-L64) via `Newtonsoft.Json.JsonConvert`, invokes `predictor.Predict(body.ColumnInfo, body.Parameters)`, and writes `{"Predicted": result}` to `HttpResponseData`.
3. **[`MLPredictor` (internal)](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L66-L78)**:
   - Implements [`ML.Helpers.IMLPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/IMLPredictor.cs) by wrapping `MLDynamicPredict.PredictFromModel(localModelPath, colInfo, parameters)` where `localModelPath = "Resources/Models/JuliaMLModel_Reg.zip"`.

---

## 3. ASP.NET & C# Implementation Details

### Bundling the Model Artifact (`JuliaMLModel_Reg.zip`)
In [`ML.AzureFunction.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/ML.AzureFunction.csproj#L12-L16), the pre-trained model archive is included as build content so it is automatically copied to `bin/` and published alongside the function worker:
```xml
<ItemGroup>
    <Content Include="Resources\Models\JuliaMLModel_Reg.zip">
        <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
</ItemGroup>
```
And because `JuliaMLModel_Reg.zip` was trained using AutoML's LightGBM trainer (`Tools.OldDbMLFeatures`), [`ML.AzureFunction.csproj` line 21](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/ML.AzureFunction.csproj#L21) explicitly includes `<PackageReference Include="Microsoft.ML.LightGbm" />` so the ML.NET assembly loader can resolve `LightGbmRegressionModelParameters` at runtime when `ctx.Model.Load` deserializes the `.zip` pipeline.

---

## 4. Azure Deployment & Cloud Architecture

### Authentication & Caller Contract (`ProblemSource.AzureFunctionPredictor`)
- **Authorization Level**: `AuthorizationLevel.Function` requires callers to pass the Azure Function host/function key either via the `?code=<key>` query parameter or the `x-functions-key` HTTP header.
- **Integration with `ProblemSource`**: In `ProblemSource/Services/MLPredictor.cs`, `AzureFunctionPredictor` posts `{ ColumnInfo, Parameters }` to the configured Function URL and deserializes the `{ "Predicted": <float?> }` response.

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Critical Startup Bug in `Program.cs`: `.ConfigureFunctionsWorkerDefaults()` / `.ConfigureFunctionsWebApplication()` Is Commented Out!**
> Look at [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Program.cs#L1-L8):
> ```csharp
> var host = new HostBuilder()
>     .ConfigureAppConfiguration(cb => { })
>     //.ConfigureFunctionsWebApplication()
>     .Build();
>
> host.Run();
> ```
> In an Azure Functions .NET Isolated Worker project (`Microsoft.Azure.Functions.Worker`), if neither `.ConfigureFunctionsWorkerDefaults()` nor `.ConfigureFunctionsWebApplication()` is called on `HostBuilder`, the Azure Functions gRPC worker runtime services are **never registered**! Starting the function app will fail to connect to the Azure Functions Host (`AzureFunctionsJobHost`).
> - **Recommendation**: Uncomment `.ConfigureFunctionsWorkerDefaults()` (for standard `HttpRequestData`/`HttpResponseData` bindings used in `Function1.cs`).

> [!WARNING]
> **Relative Working-Directory Path (`"Resources/Models/JuliaMLModel_Reg.zip"`) Can Fail in Azure Functions**
> In [`Function1.cs` line 21](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L21):
> ```csharp
> var pathToMLModel = "Resources/Models/JuliaMLModel_Reg.zip";
> ```
> Relying on the process's current working directory (`Directory.GetCurrentDirectory()`) in Azure Functions is brittle across Windows/Linux Consumption plans and local `func start` invocations, where the working directory may not be the bin/publish folder.
> - **Recommendation**: Resolve the model path relative to the executing assembly's directory:
>   ```csharp
>   var pathToMLModel = Path.Combine(AppContext.BaseDirectory, "Resources", "Models", "JuliaMLModel_Reg.zip");
>   ```

> [!WARNING]
> **Synchronous I/O (`req.ReadAsString()`, `.Result`, `response.WriteString()`) & Per-Request Model Reloading**
> 1. **Sync-Over-Async**: `Function1.Run` is synchronous (`public HttpResponseData Run(...)`), calling `req.ReadAsString()`, `predictor.Predict(...).Result`, and `response.WriteString(...)`. Converting `Run` to `public async Task<HttpResponseData> Run(...)` with `await req.ReadAsStringAsync()` and `await response.WriteStringAsync(...)` prevents thread-pool starvation.
> 2. **Per-Request `.zip` Deserialization & IL Emission**: Because `Function1` instantiates `new MLPredictor(pathToMLModel)` which calls `MLDynamicPredict.PredictFromModel` on every HTTP trigger, the `.zip` archive is loaded from disk and two dynamic IL assemblies are emitted on every single HTTP request. Loading the `ITransformer` and `DataViewSchema` once as a singleton at startup will reduce inference latency from hundreds of milliseconds to sub-millisecond.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Program.cs) | `HostBuilder` Entry Point | Bootstraps the .NET Isolated Azure Functions host process. | `Microsoft.Extensions.Hosting`, `Microsoft.Azure.Functions.Worker` |
| [`Function1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs) | [`Function1`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L11-L58) / [`Body`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L60-L64) / [`MLPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs#L66-L78) | HTTP Trigger (`[Function("Function1")]`) that deserializes `{ ColumnInfo, Parameters }`, scores `JuliaMLModel_Reg.zip` via `MLDynamicPredict`, and returns `{ Predicted }`. | `Microsoft.Azure.Functions.Worker.Http`, `ML.Dynamic.MLDynamicPredict`, `ML.Helpers`, `Newtonsoft.Json` |
| [`ML.AzureFunction.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/ML.AzureFunction.csproj) | Project & Asset Configuration | Configures `.NET 9.0` Azure Functions v4 worker, references `Microsoft.ML.LightGbm` and `ML.Dynamic`, and bundles `Resources/Models/JuliaMLModel_Reg.zip`. | `Microsoft.ML.LightGbm`, `ML.Dynamic.csproj` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to synthesize the overarching **Main `README.md`**!