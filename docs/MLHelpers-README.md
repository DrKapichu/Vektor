Here is the comprehensive architectural analysis and production-ready `README.md` for the `ML.Helpers` domain, structured for both developer onboarding and AI agent semantic indexing.

---

# Generated `README.md` for `ML.Helpers/`

```markdown
# Vektor Machine Learning Metadata & Contract Layer (`ML.Helpers`)

## 1. What and Why (Executive Summary)

### What
`ML.Helpers` is the lightweight, zero-dependency contract and metadata abstraction library for Machine Learning within the Vektor ecosystem. It defines declarative model attributes (`ColumnTypeAttribute`), schema descriptors (`ColumnInfo`), and the unified prediction engine interface (`IMLPredictor`).

### Why
In the Vektor platform, student interaction telemetry (such as cognitive challenge response times, error counts, and adaptive exercise sequences) must feed into machine learning models for real-time difficulty adaptation and cognitive load estimation.

Pulling the heavy ML.NET runtime (`Microsoft.ML`) into every domain assembly or microservice bloats deployment artifacts and introduces severe dependency conflicts. `ML.Helpers` solves this by providing a lightweight abstraction:
1. Domain models annotate their telemetry classes using clean, declarative metadata attributes.
2. Inference microservices (`ML.AzureFunction`) and dynamic pipelines (`ML.Dynamic`) interact strictly via `IMLPredictor` and `ColumnInfo`.
3. The core business logic remains completely decoupled from concrete machine learning framework implementations.

---

## 2. Technical Architecture & Component Breakdown

```
ML.Helpers/
│
├── Metadata & Attributes
│   ├── ColumnTypeAttribute.cs       # ColumnType enum and decoration attribute
│   └── ColumnInfo.cs                # Schema descriptor and reflection extraction factory
│
└── Contracts / Abstractions
    └── IMLPredictor.cs              # Core prediction interface for inference clients
```

### Decoupled ML Pipeline Architecture

```mermaid
flowchart TD
    subgraph Domain Models / Telemetry POCOs
        DM[StudentExerciseLog] -->|Decorated with| CTA["[ColumnType(ColumnType.Categorical)]<br/>[ColumnType(ColumnType.Label)]"]
    end

    subgraph ML.Helpers (Contracts & Metadata)
        CI[ColumnInfo.Create(Type)]
        IMP[IMLPredictor Interface]
    end

    subgraph Concrete Consumers & Implementations
        AF[ML.AzureFunction]
        DYN[ML.Dynamic / ML.NET Runtime]
    end

    CTA -->|Reflected by| CI
    CI -->|Passes schema metadata to| IMP
    IMP -.->|Implemented by| DYN
    AF -->|Consumes| IMP
```

### Core Subsystems

#### 1. Declarative Feature Tagging (`ColumnTypeAttribute`)
Defines the functional role of a property in a machine learning training or inference pipeline:
* `Label`: The target prediction variable (e.g., student response accuracy or reaction time).
* `Categorical`: Nominal or discrete variables requiring one-hot or categorical encoding (e.g., `ExerciseType`, `GradeLevel`).
* `UserId`: Identifies the student or subject for grouped cross-validation, user clustering, or longitudinal profiling.
* `Ignored`: Excludes internal database keys, timestamps, or raw vectors from model ingestion.
* `Numeric`, `Text`, `ImagePath`: Explicit markers for continuous numerical features, NLP features, or visual stimuli assets.

#### 2. Schema Extraction Engine (`ColumnInfo`)
* Models the operational schema consumed by dynamic ML pipelines:
  - `Label` (`string`): The name of the target column.
  - `UserId` (`string?`): The name of the user/subject column.
  - `Categorical` (`IEnumerable<string>?`): Collection of categorical feature property names.
  - `Ignore` (`IEnumerable<string>?`): Collection of ignored property names.
* Includes a reflection factory `ColumnInfo.Create(Type)` that inspects any C# type at runtime and extracts its annotated column metadata.

#### 3. Prediction Contract (`IMLPredictor`)
* Defines a uniform asynchronous inference contract:
  ```csharp
  Task<float?> Predict(ColumnInfo colInfo, Dictionary<string, object?> parameters);
  ```
* Enables callers to request inference dynamically using dictionary-based parameter bags rather than requiring compile-time generic types (`Predict<TIn, TOut>`).

---

## 3. ASP.NET & C# Implementation Details

### Declarative POCO Example
Domain classes across the Vektor codebase utilize `ML.Helpers` by decorating properties as follows:

```csharp
public class CognitiveChallengeFeatureLog
{
    [ColumnType(ColumnType.UserId)]
    public string StudentId { get; set; } = string.Empty;

    [ColumnType(ColumnType.Categorical)]
    public string StimulusType { get; set; } = string.Empty;

    [ColumnType(ColumnType.Numeric)]
    public float InterStimulusIntervalMs { get; set; }

    [ColumnType(ColumnType.Ignored)]
    public DateTime CreatedAt { get; set; }

    [ColumnType(ColumnType.Label)]
    public float PredictedFatigueIndex { get; set; }
}
```

### Reflection Inspection Mechanics
`ColumnInfo.Create(Type)` scans public instance properties via reflection:
```csharp
var columnTypePerProperty = type
    .GetProperties(BindingFlags.Public | BindingFlags.Instance)
    .ToDictionary(
        o => o.Name, 
        o => (Attribute.GetCustomAttribute(o, typeof(ColumnTypeAttribute)) as ColumnTypeAttribute)?.Type
    );
```
It isolates columns based on their assigned `ColumnType`, identifying features, grouping keys, and target labels without requiring external mapping files or fluent configuration classes.

---

## 4. Azure Deployment & Cloud Architecture

* **Zero External Dependencies:** Built solely against base .NET runtime types (`System`, `System.Reflection`).
* **Universal Portability:** Runs identically across all compute boundaries:
  - In serverless Azure Functions (`ML.AzureFunction`).
  - Inside long-running background processors and batch training jobs.
  - In containerized web APIs (Linux/Windows containers).
* **Minimal Memory Overhead:** Because it contains no heavy binaries or ML models, referencing `ML.Helpers` adds negligible footprint to consuming assemblies.

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Technical Debt & Recommended Refactorings**
>
> 1. **Un-cached Reflection in `ColumnInfo.Create(Type)`:**
>    - Every invocation of `ColumnInfo.Create(Type)` performs runtime reflection (`GetProperties` and `GetCustomAttribute`).
>    - In high-throughput ingestion pipelines (such as real-time sync batches), repeated reflection degrades performance and causes GC pressure.
>    - **Action:** Add a static thread-safe cache:
>      ```csharp
>      private static readonly ConcurrentDictionary<Type, ColumnInfo> _cache = new();
>      public static ColumnInfo Create(Type type) => _cache.GetOrAdd(type, ExtractFromType);
>      ```
>
> 2. **Fragile LINQ `.Single()` Assertions:**
>    - `Label = columnTypePerProperty.Single(o => o.Value == ColumnType.Label).Key;`
>    - If a developer passes a POCO that accidentally omits `[ColumnType(ColumnType.Label)]` or defines two labels, this throws an unhandled `InvalidOperationException: Sequence contains no matching element`.
>    - **Action:** Validate explicitly and throw a descriptive domain exception (e.g., `ModelSchemaException: Type '{type.Name}' must declare exactly one [ColumnType(ColumnType.Label)] attribute`).
>
> 3. **Unused Enum Values in Schema:**
>    - `ColumnType.Numeric`, `ColumnType.Text`, and `ColumnType.ImagePath` exist in the enum, but `ColumnInfo` does not collect them into explicit properties (they are treated implicitly as unassigned feature columns).
>    - **Recommendation:** Expand `ColumnInfo` to include `NumericColumns` and `TextColumns` so downstream pipelines in `ML.Dynamic` can apply text featurization (`FeaturizeText`) and numerical normalization explicitly.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `ColumnTypeAttribute.cs` | `enum ColumnType` | Enumerates feature categories (`Numeric`, `Text`, `Categorical`, `Label`, etc.). | None |
| `ColumnTypeAttribute.cs` | `class ColumnTypeAttribute : Attribute` | Decorator for marking POCO properties with their ML role. | None |
| `ColumnInfo.cs` | `class ColumnInfo` | Encapsulates ML schema definition (Label, UserId, Categorical, Ignore). | `System.Reflection` |
| `IMLPredictor.cs` | `interface IMLPredictor` | Asynchronous contract for dynamic ML inference engines. | `System.Threading.Tasks` |
```

---

### Ready for Next Context File
The documentation for `ML.Helpers` is established. Please supply the next `repomix` XML context file (e.g., `ML.Dynamic`, `ML.ModelTraining`, or a domain-specific pipeline).