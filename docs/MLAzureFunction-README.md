Here is the comprehensive architectural analysis and production-ready `README.md` for the `ML.AzureFunction` domain, structured for engineering onboarding and AI agent semantic indexing.

---

# Generated `README.md` for `ML.AzureFunction/`

```markdown
# Vektor Machine Learning Inference Microservice (`ML.AzureFunction`)

## 1. What and Why (Executive Summary)

### What
`ML.AzureFunction` is a serverless, HTTP-triggered microservice built on the **Azure Functions .NET Isolated Worker model**. It exposes an inference endpoint that executes trained ML.NET regression models (such as `JuliaMLModel_Reg.zip`) against dynamic feature sets to predict cognitive telemetry outcomes.

### Why
In the Vektor platform, adaptive training algorithms frequently require real-time cognitive predictions—such as estimating a student's working memory ceiling, predicting reaction-time degradation (cognitive fatigue), or forecasting problem difficulty thresholds. 

Hosting ML inference in an isolated serverless function provides three key benefits:
1. **Compute Isolation:** Prevents computationally intensive ML.NET matrix transformations from starving the main ASP.NET synchronization API of CPU cycles and thread pool workers.
2. **Independent Scaling:** Scales to zero during off-peak hours (e.g., nighttime school closures) and dynamically scales out during peak classroom hours.
3. **Decoupled Model Delivery:** Allows data science pipelines to retrain and update models independently of the core web application deployment cycle.

---

## 2. Technical Architecture & Component Breakdown

```
ML.AzureFunction/
│
├── Program.cs                       # Isolated worker host bootstrap and entry point
├── Function1.cs                     # HTTP trigger endpoint, request schema, and MLPredictor adapter
│
└── Resources/Models/ (Referenced)
    └── JuliaMLModel_Reg.zip         # Pre-trained ML.NET serialized regression pipeline
```

### Inference Flow

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Vektor Processing Pipeline / API
    participant Func as Function1 (Azure Function)
    participant Pred as MLPredictor (IMLPredictor)
    participant Dyn as MLDynamicPredict (ML.Dynamic)
    participant Model as JuliaMLModel_Reg.zip

    Caller->>Func: POST /api/Function1 (Function Key + JSON Payload)
    Note over Func: Reads body & parses ColumnInfo + Parameters
    Func->>Pred: Predict(columnInfo, parameters)
    Pred->>Dyn: PredictFromModel(path, columnInfo, parameters)
    Dyn->>Model: Load / Transform / Predict
    Model-->>Dyn: float prediction
    Dyn-->>Pred: Prediction Result
    Pred-->>Func: Task<float?>
    Func-->>Caller: 200 OK { "Predicted": 0.842 }
```

### Core Subsystems

#### 1. Host Bootstrap (`Program.cs`)
* Configured using `Microsoft.Extensions.Hosting.HostBuilder`.
* Utilizes the modern **Azure Functions Isolated Worker** runtime (`Microsoft.Azure.Functions.Worker`), decoupling the function execution process from the underlying Azure Functions runtime host.

#### 2. HTTP Trigger & Request Parsing (`Function1.cs`)
* Bound to `[Function("Function1")]` with `[HttpTrigger(AuthorizationLevel.Function, "get", "post")]`.
* Requires an Azure Function host/key token for authorized invocation.
* Accepts a dynamic JSON schema (`Body`) decoupling the caller from strict C# compile-time POCO classes:
  - `ColumnInfo`: Metadata describing the target label and data column types.
  - `Parameters`: Key-value dictionary of dynamic student features (e.g., prior scores, stimulus display duration, error counts).

#### 3. Dynamic Model Predictor (`MLPredictor`)
* Implements `IMLPredictor` from `ML.Helpers`.
* Delegates dynamic feature mapping and inference execution to `MLDynamicPredict.PredictFromModel(localModelPath, colInfo, parameters)` (packaged in `ML.Dynamic`).

---

## 3. ASP.NET & Azure Functions Implementation Details

### Request Contract & Dynamic Feature Extraction
Instead of binding against a fixed class (e.g., `class StudentTrainingInput`), the function uses a generic schema:

```json
{
  "ColumnInfo": {
    "Label": "TargetScore"
  },
  "Parameters": {
    "InterStimulusIntervalMs": 450,
    "ConsecutiveErrors": 2,
    "CurrentTier": 5
  }
}
```

This dynamic approach allows the underlying model (`JuliaMLModel_Reg.zip`) to adjust its input feature schema without requiring a recompilation or deployment of the Azure Function.

### Serialization Strategy
* The function uses `Newtonsoft.Json` for deserializing `Body` and emitting the `{ Predicted = result }` response envelope.
* Returns `application/json; charset=utf-8` with explicit HTTP 200 OK responses.

---

## 4. Azure Deployment & Cloud Architecture

### Hosting Model & Infrastructure
* **Target Runtime:** .NET Isolated Worker Process (Linux or Windows App Service Plan / Consumption Plan).
* **Model Asset Packaging:** `JuliaMLModel_Reg.zip` must be marked with `<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>` in `ML.AzureFunction.csproj` so it resolves correctly relative to the working directory.
* **Cold Starts & Memory Considerations:**
  - On the Azure Consumption Plan (Y1), idle functions deallocate. Cold-starting a .NET isolated worker *and* loading an ML.NET model from a `.zip` file on disk introduces an initial latency penalty (typically 2–5 seconds).
  - For low-latency pedagogical workflows, host on an **Azure App Service Plan (Basic/Standard with 'Always On' enabled)** or **Azure Functions Premium (EP1)** to eliminate cold starts.

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Critical Production Hazards & Technical Debt**
>
> 1. **Sync-Over-Async (`.Result`):**
>    - `var result = predictor.Predict(body.ColumnInfo, body.Parameters).Result;`
>    - The function signature is synchronous (`HttpResponseData Run(...)`) and synchronously blocks on a `Task`.
>    - **Fix:** Make the trigger asynchronous:
>      ```csharp
>      [Function("PredictCognitiveScore")]
>      public async Task<HttpResponseData> Run(
>          [HttpTrigger(AuthorizationLevel.Function, "post")] HttpRequestData req)
>      ```
>
> 2. **Dependency Injection Bypass:**
>    - The `MLPredictor` instance is created inside the function constructor via `new MLPredictor(pathToMLModel)`.
>    - **Fix:** Register the predictor as a `Singleton` in `Program.cs`:
>      ```csharp
>      var host = new HostBuilder()
>          .ConfigureFunctionsWorkerDefaults()
>          .ConfigureServices(services => {
>              var modelPath = Path.Combine(AppContext.BaseDirectory, "Resources/Models/JuliaMLModel_Reg.zip");
>              services.AddSingleton<IMLPredictor>(new MLPredictor(modelPath));
>          })
>          .Build();
>      ```
>
> 3. **Model Loading & Disk I/O Performance (`MLDynamicPredict`):**
>    - If `MLDynamicPredict.PredictFromModel` opens and deserializes `JuliaMLModel_Reg.zip` on **every incoming HTTP request**, throughput will degrade significantly under concurrent load.
>    - **Fix:** Pre-load the ML.NET `ITransformer` model once upon startup into an in-memory `PredictionEnginePool` (from `Microsoft.Extensions.ML`), which provides thread-safe, low-latency prediction instances.
>
> 4. **Relative Path Resolution in Azure:**
>    - `var pathToMLModel = "Resources/Models/JuliaMLModel_Reg.zip";` relies on the current execution directory. In Azure Linux environments, the current working directory might not match the application base directory.
>    - **Fix:** Anchor the path to `AppContext.BaseDirectory`:
>      ```csharp
>      Path.Combine(AppContext.BaseDirectory, "Resources", "Models", "JuliaMLModel_Reg.zip")
>      ```
>
> 5. **Scaffolding Naming Debt:**
>    - `Function1.cs`, `Function1`, and generic `Body` class are default template artifacts.
>    - **Action:** Rename to semantic identifiers: `CognitivePredictionFunction.cs`, `Predict()`, and `PredictionRequestDto`.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `Program.cs` | Top-Level Statements | Configures and starts the Azure Functions isolated worker host. | `Microsoft.Extensions.Hosting` |
| `Function1.cs` | `class Function1` | HTTP trigger processing incoming inference requests. | `Microsoft.Azure.Functions.Worker.Http`, `Newtonsoft.Json` |
| `Function1.cs` | `class Body` | DTO encapsulating target column metadata and input feature dictionaries. | None |
| `Function1.cs` | `class MLPredictor : IMLPredictor` | Adapter invoking `MLDynamicPredict` against a local model file. | `ML.Dynamic`, `ML.Helpers` |
```

---

### Ready for Next Context File
The documentation for `ML.AzureFunction` is established. Please provide the next `repomix` XML context file (e.g., `ML.Dynamic`, `ML.Helpers`, or another core domain project).