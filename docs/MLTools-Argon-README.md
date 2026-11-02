Viewed MLTools.csproj
Viewed ML.Dynamic.csproj:1-16

I have analyzed `MLTools_context.xml` and [`ML.Dynamic.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/ML.Dynamic.csproj). Below is the complete, structured `README.md` for the `MLTools` directory (`MLTools/ML.Dynamic.csproj`), designed for both human developers and AI agents.

---

# `MLTools` (`ML.Dynamic`) — Schema-Driven Dynamic ML.NET Inference Engine

## 1. What and Why (Executive Summary)

### What
`MLTools` (project file [`ML.Dynamic.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/ML.Dynamic.csproj), namespace `ML.Dynamic`, targeting `.NET 9.0`) is a specialized runtime inference bridge for `Microsoft.ML`. It contains [`MLDynamicPredict`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs), which enables Vektor to execute ML.NET predictions against serialized model archives (such as `JuliaMLModel_Reg.zip`) **without requiring compile-time C# input or output DTO classes**.

By combining ML.NET's `DataViewSchema` inspection with IL-emitted runtime types from [`Common.DynamicTypeFactory`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs) and column metadata from [`ML.Helpers.ColumnInfo`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs), `MLDynamicPredict` dynamically synthesizes the `TSrc` and `TDst` types required by `MLContext.Model.CreatePredictionEngine<TSrc, TDst>` via reflection at runtime.

### Why
Standard ML.NET inference (`CreatePredictionEngine<TSrc, TDst>`) enforces a rigid compile-time contract: every feature column in the trained `IDataView` pipeline must map to a strongly-typed C# property on `TSrc` with matching `System.Single` (`float`) or `VectorDataViewType` types, and the output must map to `TDst`. In Vektor's neuroscience research workflow, this creates friction:
- **Evolving Feature Sets**: Cognitive feature definitions (such as `MLFeaturesJulia` in `ProblemSource`, which computes dozens of Day 1–5 accuracy, response-time, and working-memory level trajectories) frequently evolve during offline experimentation in `Tools`.
- **Untyped / Dictionary Payloads Across Service Boundaries**: When `ML.AzureFunction` receives a JSON payload (`Dictionary<string, object?>`) over HTTP, or when `ProblemSource` / `Tools` evaluates an arbitrary `.zip` model whose feature schema is embedded inside the model archive itself, `MLDynamicPredict` inspects the model's `DataViewSchema` at runtime, emits a matching IL class on the fly, populates its properties from a dictionary or domain object, and extracts the predicted `"Score"` value.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
MLTools/
├── ML.Dynamic.csproj         # .NET 9.0 Class Library referencing Common, ML.Helpers, and Microsoft.ML
└── MLDynamicPredict.cs       # Dynamic schema-to-IL type generator and reflection-based PredictionEngine invoker
```

### Runtime Inference Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Caller (ML.AzureFunction / Tools)
    participant MDP as MLDynamicPredict
    participant ML as Microsoft.ML (MLContext)
    participant DTF as Common.DynamicTypeFactory (IL Emit)

    Caller->>MDP: PredictFromModel(modelPath, colInfo, valuesDict)
    MDP->>ML: ctx.Model.Load(modelPath, out DataViewSchema schema)
    MDP->>MDP: CreateType(schema)
    MDP->>DTF: DynamicTypeFactory.CreateType(propTypes)
    DTF-->>MDP: Runtime Input Type (TSrc)
    MDP->>DTF: DynamicTypeFactory.CreateInstance(TSrc, valuesDict)
    DTF-->>MDP: Populated TSrc Instance

    MDP->>MDP: Predict(instance, scoreColumn: "Score")
    MDP->>DTF: DynamicTypeFactory.CreateType(["Score"], [schema[colInfo.Label].Type.RawType])
    DTF-->>MDP: Runtime Output Type (TDst)

    MDP->>ML: Reflection: CreatePredictionEngine<TSrc, TDst>(model, schema)
    ML-->>MDP: PredictionEngine<TSrc, TDst>
    MDP->>ML: Reflection: engine.Predict(TSrc instance)
    ML-->>MDP: TDst predictionResult
    MDP-->>Caller: predictionType.GetProperty("Score").GetValue(predictionResult)
```

### Core Methods & Responsibilities

1. **[`PredictFromModel(string modelPath, ColumnInfo colInfo, Dictionary<string, object?> values)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L24-L36)**:
   - Stateless one-shot entry point used by [`ML.AzureFunction.Function1`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.AzureFunction/Function1.cs).
   - Loads the `.zip` model and its `DataViewSchema` from disk, generates the runtime `TSrc` type from the schema, instantiates and populates it from `values` via `DynamicTypeFactory.CreateInstance`, and returns the scalar prediction (`object?`).
2. **[`CreateType(DataViewSchema dataViewSchema)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L82-L86)**:
   - Projects every column in ML.NET's `DataViewSchema` into a `Dictionary<string, Type>` (`o.Name` $\rightarrow$ `o.Type.RawType`) and delegates to `DynamicTypeFactory.CreateType(propTypes)` to emit a dynamic assembly class with matching read/write properties.
3. **[`Predict(IEnumerable<object> inputObjects, string scoreColumn = "Score")`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L38-L50) & [`Predict(object inputObject, ...)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L52-L53)**:
   - Instance methods used for batch or repeated predictions (e.g., [`OldDbMLFeatures.CreatePredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs) and [`TrainingStatsTools.CachedPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs#L322-L342)).
   - Synthesizes a single-property output type (`TDst`) containing the property `Score` (or custom `scoreColumn`) whose CLR type matches `schema[colInfo.Label].Type.RawType`.
4. **[`CreateGenericPrediction(...)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L55-L80)**:
   - Uses `Type.GetMethod("CreatePredictionEngine", new[] { typeof(ITransformer), typeof(DataViewSchema) })` and `MakeGenericMethod(inputType, predictionType)` to instantiate `PredictionEngine<TSrc, TDst>` at runtime, then maps across `inputObjects` lazily via `.Select(...)`.

---

## 3. ASP.NET & C# Implementation Details

### Bridging Closed Generic ML.NET APIs with Runtime `Type` Instances
Because `ModelOperationsCatalog.CreatePredictionEngine<TSrc, TDst>(ITransformer, DataViewSchema)` is a generic method with `where TSrc : class` and `where TDst : class, new()`, C# cannot call it directly when `TSrc` and `TDst` are only known as `System.Type` variables at runtime. [`CreateGenericPrediction`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L58-L75) bridges this gap using reflection:
```csharp
var genericPredictionMethod = mlContext.Model.GetType()
    .GetMethod("CreatePredictionEngine", new[] { typeof(ITransformer), typeof(DataViewSchema) });
var predictionMethod = genericPredictionMethod!.MakeGenericMethod(inputType, predictionType);
dynamic? dynamicPredictionEngine = predictionMethod.Invoke(mlContext.Model, new object[] { model, dataViewSchema });
var predictMethod = dynamicPredictionEngine.GetType().GetMethod("Predict", new[] { inputType });
```

### Deferred Execution (`IEnumerable.Select`) Characteristic
Notice that [`CreateGenericPrediction`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L75-L79) returns an unmaterialized `inputObjects.Select(...)` iterator. The `PredictionEngine<TSrc, TDst>` is created eagerly when `Predict(...)` is called, while the per-item `predictMethod.Invoke(...)` calls execute lazily as the caller enumerates the result.

---

## 4. Azure Deployment & Cloud Architecture

### Role in `ML.AzureFunction` and Offline Batch Jobs
`ML.Dynamic` sits directly in the critical path of two environments:
1. **Serverless Real-Time Inference (`ML.AzureFunction`)**: When the training backend (`ProblemSource`) requests a Day-5 student outcome prediction (`EndLevel` on Day 35), `ML.AzureFunction` calls `MLDynamicPredict.PredictFromModel("JuliaMLModel_Reg.zip", ...)` to score the student's early trajectory and determine whether to adaptively modify their exercise curriculum (`numberline_mod` / `weight_mod`).
2. **Offline Evaluation & Karolinska Institutet Exports (`Tools`)**: Used by `OldDbMLFeatures` to compute decile accuracy tables and by `TrainingStatsTools.CachedPredictor` to enrich hundreds of thousands of student phase records with predicted outcomes.

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Severe Performance & Memory Overhead in `PredictFromModel` and `CreateGenericPrediction`**
> Every call to [`MLDynamicPredict.PredictFromModel`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L24-L36) performs the following expensive operations on **every single HTTP request**:
> 1. Reads and deserializes `JuliaMLModel_Reg.zip` from disk (`ctx.Model.Load`).
> 2. Emits **two new dynamic IL assemblies/types** into the AppDomain (`DynamicTypeFactory.CreateType` does not cache emitted types, and `AssemblyBuilderAccess.Run` types cannot be unloaded without a custom collectible `AssemblyLoadContext`). Under sustained traffic in `ML.AzureFunction`, this causes **unbounded metadata memory growth (memory leak)**.
> 3. Reflectively constructs a new `PredictionEngine<TSrc, TDst>` (which compiles expression trees internally in ML.NET) for a single prediction.
> - **Recommendation**:
>   - Cache emitted `Type` objects inside `DynamicTypeFactory` (or `MLDynamicPredict`) keyed by a structural hash of `(Name, Type)` property pairs.
>   - Cache the `ITransformer model`, `DataViewSchema`, and reflection `MethodInfo` delegates as singletons, or integrate `Microsoft.Extensions.ML`'s thread-safe `PredictionEnginePool`.

> [!WARNING]
> **Multi-Class Classification `Score` Column Type Mismatch (Noted in Code Comment)**
> As noted in the inline comment on [line 69 of `MLDynamicPredict.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L69):
> ```csharp
> // InvalidOperationException: Can't bind the IDataView column 'Score' of type 'Vector<Single, 6>' to field or property 'Score' of type 'System.UInt32'.
> ```
> In [`Predict`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L44-L46), the output property type for `scoreColumn` (`"Score"`) is assumed to be `schema[colInfo.Label].Type.RawType`:
> - For **Regression**, `Label` is `Single` (`float`) and ML.NET's output `Score` column is also `Single` (`float`), so this works.
> - For **Multi-Class Classification**, ML.NET's `Score` column is a float vector (`VBuffer<float>` / `float[]`) of class probabilities, whereas the predicted class is output in the `"PredictedLabel"` column! Binding `"Score"` to the scalar `Label` type throws `InvalidOperationException`.
> - **Recommendation**: For multi-class classification models, default `scoreColumn` to `"PredictedLabel"` (or inspect the output schema of `model.GetOutputSchema(schema)` directly to obtain the exact CLR type of `scoreColumn` rather than guessing from `schema[colInfo.Label]`).

> [!NOTE]
> **Unused NuGet Package & Target Framework Alignment**
> - [`ML.Dynamic.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/ML.Dynamic.csproj#L9-L10) includes `<PackageReference Include="Newtonsoft.Json" />` and `<PackageReference Include="System.IdentityModel.Tokens.Jwt" />`, neither of which is used in `MLDynamicPredict.cs`. Removing them trims the dependency graph.
> - Like `Organization`, `ML.Dynamic.csproj` targets `net9.0`, whereas `ML.AzureFunction` and `ProblemSource` target `net8.0`. Aligning or multi-targeting (`net8.0;net9.0`) ensures clean builds across the solution.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`MLDynamicPredict.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs) | [`ML.Dynamic.MLDynamicPredict`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/MLDynamicPredict.cs#L8-L87) | Loads ML.NET models and executes schema-driven predictions using runtime IL-emitted input/output types (`CreateType`, `PredictFromModel`, `Predict`). | `Microsoft.ML`, `Common.DynamicTypeFactory`, `ML.Helpers.ColumnInfo` |
| [`ML.Dynamic.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/MLTools/ML.Dynamic.csproj) | Project Definition (`ML.Dynamic`) | Defines `.NET 9.0` class library linking `Common`, `ML.Helpers`, and `Microsoft.ML`. | `Common.csproj`, `ML.Helpers.csproj`, `Microsoft.ML` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to generate the overarching **Main `README.md`**!