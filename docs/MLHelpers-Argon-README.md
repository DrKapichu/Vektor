Viewed ML.Helpers.csproj:1-7

I have analyzed `ML.Helpers_context.xml` and [`ML.Helpers.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ML.Helpers.csproj). Below is the complete, structured `README.md` for the `ML.Helpers` project (`ML.Helpers/ML.Helpers.csproj`), designed for both human developers and AI agents.

---

# `ML.Helpers` — Declarative Feature Schema Metadata & ML Inference Contracts

## 1. What and Why (Executive Summary)

### What
`ML.Helpers` is a zero-dependency shared contract library (`TargetFramework: net9.0`) that defines the schema metadata and prediction interfaces shared across Vektor's entire machine-learning ecosystem (`ProblemSource`, `MLTools` / `ML.Dynamic`, `ML.AzureFunction`, and `Tools`). It consists of three lightweight types:
1. **[`ColumnTypeAttribute`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs) & [`ColumnType`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L3-L12)**: A custom C# attribute used to decorate properties on cognitive feature DTOs (such as `MLFeaturesJulia`), classifying each property's role in ML.NET pipelines (`Numeric`, `Text`, `Categorical`, `Ignored`, `ImagePath`, `Label`, or `UserId`).
2. **[`ColumnInfo`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs)**: A serializable schema descriptor (`Label`, `UserId`, `Categorical`, `Ignore`) equipped with a reflection factory ([`ColumnInfo.Create(Type)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L10-L24)) that inspects `[ColumnType]` attributes on any C# class and extracts its column roles.
3. **[`IMLPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/IMLPredictor.cs)**: The asynchronous inference abstraction (`Task<float?> Predict(ColumnInfo colInfo, Dictionary<string, object?> parameters)`) that decouples the domain training engine (`ProblemSource`) from the underlying ML execution strategy (in-process `MLDynamicPredict` vs. remote HTTP `AzureFunctionPredictor`).

### Why
In Vektor's neuroscience adaptive-learning loop, a student's early performance (Days 1–5) is converted into a feature vector (`MLFeaturesJulia`) to predict their long-term trajectory (Day 35 `EndLevel`). However:
- **Preventing Dependency Bloat in the Domain Layer**: `ProblemSource` needs to define feature records (`MLFeaturesJulia`) and request predictions (`IMLPredictor`), but should not be forced to depend on heavy `Microsoft.ML.AutoML` training packages.
- **Single Source of Truth for Feature Roles**: When training models in `Tools.MLDynamic` or running inference in `ML.AzureFunction`, the pipeline must know which column is the target `Label` (e.g., `EndLevel`), which column is the grouping `UserId` (`Id`), and which columns must be `Ignored` (`HighestLevel`, `AccountUuid`, etc.) so target leakage is prevented. Defining `[ColumnType(...)]` attributes on the C# feature class and extracting a portable `ColumnInfo` object guarantees that offline AutoML training and online serverless inference use identical column semantics.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
ML.Helpers/
├── ML.Helpers.csproj        # Zero-dependency .NET 9.0 Class Library
├── ColumnTypeAttribute.cs   # ColumnType enum and [ColumnType] attribute
├── ColumnInfo.cs            # Reflection-based schema extractor and serializable DTO
└── IMLPredictor.cs          # Async prediction contract (Predict(ColumnInfo, Dictionary<string, object?>))
```

### Cross-Project Architectural Role

```mermaid
flowchart TD
    subgraph ProblemSource["ProblemSource (Domain Engine)"]
        Feat["MLFeaturesJulia<br/>[ColumnType(ColumnType.Label)] EndLevel<br/>[ColumnType(ColumnType.Ignored)] HighestLevel"]
        Mod["ModStrategy /Trigger<br/>(Adaptive Curriculum Engine)"]
        HttpPred["AzureFunctionPredictor : IMLPredictor"]
    end

    subgraph MLHelpers["ML.Helpers (Shared Contracts)"]
        Attr["[ColumnTypeAttribute]<br/>(Enum: Numeric, Categorical, Ignored, Label, UserId)"]
        CI["ColumnInfo<br/>(Create(Type) via Reflection)"]
        IPred["IMLPredictor<br/>Task&lt;float?&gt; Predict(colInfo, parameters)"]
    end

    subgraph Consumers["Training & Inference Consumers"]
        AutoML["Tools / MLDynamic<br/>(Configures AutoML ColumnInformation)"]
        DynPred["MLTools / MLDynamicPredict<br/>(Resolves schema[colInfo.Label] for Score)"]
        AzFunc["ML.AzureFunction<br/>(Serverless HTTP Inference Endpoint)"]
    end

    Feat -.->|Decorated with| Attr
    CI -->|Reflects over| Feat
    HttpPred -.->|Implements| IPred
    Mod -->|Calls| IPred
    CI -->|Passed to| AutoML
    CI -->|Passed to| DynPred
    CI -->|Constructed in| AzFunc
```

### Core Types & Responsibilities

1. **[`ColumnType`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L3-L12) & [`ColumnTypeAttribute`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L14-L22)**:
   - Enumerates 7 semantic column roles: `Numeric` (default for unannotated numeric features), `Text`, `Categorical`, `Ignored` (excluded from feature vector to prevent target leakage or ID memorization), `ImagePath`, `Label` (the supervised prediction target), and `UserId` (used for group-keyed splitting in AutoML).
2. **[`ColumnInfo`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L3-L25)**:
   - Holds `Label` (`string`), `UserId` (`string?`), `Categorical` (`IEnumerable<string>?`), and `Ignore` (`IEnumerable<string>?`).
   - [`ColumnInfo.Create(Type type)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L10-L24) reflects over `BindingFlags.Public | BindingFlags.Instance` properties of `type`, reads each property's `ColumnTypeAttribute`, and populates the `ColumnInfo` instance.
3. **[`IMLPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/IMLPredictor.cs#L3-L7)**:
   - Defines `Task<float?> Predict(ColumnInfo colInfo, Dictionary<string, object?> parameters)`.
   - Implemented in `ProblemSource` by `MLPredictor` (local in-process inference), `AzureFunctionPredictor` (remote HTTP POST to `ML.AzureFunction`), and `NullMLPredictor` (no-op fallback).

---

## 3. ASP.NET & C# Implementation Details

### Reflection-Based Schema Extraction in `ColumnInfo.Create`
[`ColumnInfo.Create(Type type)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L10-L24) uses LINQ over `PropertyInfo[]` to enforce schema invariants at creation time:
```csharp
public static ColumnInfo Create(Type type)
{
    var columnTypePerProperty = type
        .GetProperties(System.Reflection.BindingFlags.Public | System.Reflection.BindingFlags.Instance)
        .ToDictionary(o => o.Name, o => (Attribute.GetCustomAttribute(o, typeof(ColumnTypeAttribute)) as ColumnTypeAttribute)?.Type);

    return new ColumnInfo
    {
        Label = columnTypePerProperty.Single(o => o.Value == ColumnType.Label).Key,
        Categorical = columnTypePerProperty.Where(o => o.Value == ColumnType.Categorical).Select(o => o.Key),
        Ignore = columnTypePerProperty.Where(o => o.Value == ColumnType.Ignored).Select(o => o.Key),
        UserId = columnTypePerProperty.SingleOrDefault(o => o.Value == ColumnType.UserId).Key,
    };
}
```
Notice that:
- `Single(o => o.Value == ColumnType.Label)` enforces that **exactly one** property on the feature DTO is marked as `[ColumnType(ColumnType.Label)]` (throwing `InvalidOperationException` if zero or multiple labels exist).
- `SingleOrDefault(o => o.Value == ColumnType.UserId)` allows zero or one `UserId` property (returning `null` for `Key` when `default(KeyValuePair<string, ColumnType?>)` is returned).

---

## 4. Azure Deployment & Cloud Architecture

### Cross-Service Contract Between App Service (`ProblemSource`) and Azure Functions (`ML.AzureFunction`)
In production, `ML.Helpers` is deployed both inside the main **Azure App Service** (`ProblemSource` / `Web`) and inside the **Azure Function App** (`ML.AzureFunction`):
- When `ProblemSource` invokes `AzureFunctionPredictor.Predict(colInfo, parameters)`, the feature dictionary is serialized as JSON over HTTP to `ML.AzureFunction`, which uses `ColumnInfo` (`new ColumnInfo { Label = "EndLevel" }`) and `MLDynamicPredict` to score `JuliaMLModel_Reg.zip` and return the predicted `float?` level.

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Missing `[AttributeUsage]` Constraint on `ColumnTypeAttribute`**
> [`ColumnTypeAttribute`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L14-L22) does not declare `[AttributeUsage]`, so by default it can be applied to classes, methods, fields, or parameters (`AttributeTargets.All`). However, [`ColumnInfo.Create`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L13) **only** inspects public instance **properties** (`GetProperties`). If a developer accidentally decorates a public field instead of a property with `[ColumnType(ColumnType.Label)]`, `ColumnInfo.Create` will silently miss it and throw `InvalidOperationException: Sequence contains no matching element`.
> - **Recommendation**: Decorate `ColumnTypeAttribute` with `[AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = true)]`.

> [!WARNING]
> **Unused Enum Values (`Text`, `ImagePath`) in `ColumnInfo`**
> [`ColumnType`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L3-L12) defines `Text` and `ImagePath`, and [`Tools.MLDynamic.SetupColumnInformation`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs#L172-L213) has comments noting `//colInfo.TextColumnNames` and `//colInfo.ImagePathColumnNames`, but `ColumnInfo` only exposes properties for `Label`, `UserId`, `Categorical`, and `Ignore`. Any property decorated with `[ColumnType(ColumnType.Text)]` or `[ColumnType(ColumnType.ImagePath)]` is silently treated as a default numeric feature by `ColumnInfo.Create`.
> - **Recommendation**: Add `public IEnumerable<string>? Text { get; set; }` and `public IEnumerable<string>? ImagePath { get; set; }` to `ColumnInfo` (and wire them in `ColumnInfo.Create` and `MLDynamic.SetupColumnInformation`).

> [!NOTE]
> **Materializing `IEnumerable<string>` Properties for Serialization & Repeated Enumeration**
> In [`ColumnInfo.Create`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L19-L20), `Categorical` and `Ignore` are assigned lazy LINQ `.Select(o => o.Key)` iterators over the local `columnTypePerProperty` dictionary. Materializing them with `.ToList()` (or `.ToArray()`) avoids keeping the dictionary closure alive in memory and ensures fast repeated `.Contains(...)` checks in `MLDynamic`.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`ColumnTypeAttribute.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs) | [`ColumnType`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L3-L12) / [`ColumnTypeAttribute`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnTypeAttribute.cs#L14-L22) | Declarative attribute and enum (`Numeric`, `Text`, `Categorical`, `Ignored`, `ImagePath`, `Label`, `UserId`) for annotating ML feature DTO properties. | `System.Attribute` |
| [`ColumnInfo.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs) | [`ColumnInfo`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/ColumnInfo.cs#L3-L25) (`Create(Type)`) | Holds column role mappings (`Label`, `UserId`, `Categorical`, `Ignore`) and extracts them via reflection from `[ColumnType]` attributes. | `ColumnTypeAttribute`, `System.Reflection` |
| [`IMLPredictor.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/IMLPredictor.cs) | [`IMLPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/ML.Helpers/IMLPredictor.cs#L3-L7) | Async interface (`Task<float?> Predict(ColumnInfo, Dictionary<string, object?>)`) for ML inference providers. | `ColumnInfo` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to generate the overarching **Main `README.md`**!