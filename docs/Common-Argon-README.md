Viewed Common.csproj:1-11

I have analyzed `Common_context.xml` and [`Common.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Common.csproj). Below is the complete, structured `README.md` for the `Common` project (`Common/Common.csproj`), designed for both human developers and AI agents.

---

# `Common` — Core Utilities, Azure OpenAI Client, IL Type Emitter & Psychometric Statistics Library

## 1. What and Why (Executive Summary)

### What
`Common` is the foundational utility and cross-cutting infrastructure library (`TargetFramework: net9.0`) shared across the Vektor solution (`Common.Web`, `ProblemSource`, `MLTools`, and `Tools`). It provides five specialized capabilities:
1. **Azure OpenAI Responses API Client ([`Class1.cs` / `Common.LLM`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs))**: Defines [`ILlmService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L6-L12) and [`AzureOpenAIRESTService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L48-L320), a lightweight REST client targeting Azure OpenAI's `/openai/responses?api-version=2025-04-01-preview` endpoint to power Vektor's AI Coach (`AiCoachAnalyzer`).
2. **Runtime IL Type Emission ([`DynamicTypeFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs))**: Uses `System.Reflection.Emit` (`AssemblyBuilder`, `TypeBuilder`, `ILGenerator`) to dynamically synthesize CLR classes with public getters, setters, and backing fields at runtime from dictionaries or ML.NET `DataViewSchema` definitions.
3. **Psychometric & Descriptive Statistics ([`StatisticsExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs))**: Extends `IEnumerable<double>` and `IEnumerable<decimal>` with `Median`, `MedianOrNull`, sample `StdDev` ($N-1$ Bessel's correction), and sample `Skewness` (Fisher-Pearson adjusted third standardized moment) used for student response-time and cognitive level feature engineering.
4. **Azure App Service Configuration Flattener ([`AzureConfigEntry.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/AzureConfigEntry.cs) & [`IConfigurationExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IConfigurationExtensions.cs))**: Recursively traverses hierarchical `IConfiguration` or `JsonObject` trees and flattens them into colon-delimited (`Section:SubSection:0`) `AzureConfigEntry(Name, Value, SlotSetting)` JSON arrays for bulk import into Azure App Service Application Settings.
5. **JWT Minting & Functional Collection/String Extensions ([`TokenHelper.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs), [`IEnumerableExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs), [`DateTimeExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DateTimeExtensions.cs), [`ExceptionExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/ExceptionExtensions.cs))**: Provides HMAC-SHA256 JWT generation (`TokenHelper`), regex CSV/TSV parsing (`ReadAsCsv`), sliding-window `Pairs()`, conditional sequence chunking (`SplitBy`), and `AggregateException` unwrapping (`IsOrContains<T>`).

### Why
- **Zero-SDK Azure OpenAI Integration**: Newer reasoning models on Azure OpenAI (such as `gpt-5-mini` using the `2025-04-01-preview` `/openai/responses` API) introduce new schema fields (`reasoning_tokens`, `max_output_tokens`, `output[].content[]`) and reject legacy parameters like `temperature`. Implementing `AzureOpenAIRESTService` directly over `HttpClient` and `System.Text.Json` avoids SDK version lock-in.
- **Enabling Schema-Free ML.NET Inference**: Because ML.NET's `PredictionEngine<TSrc, TDst>` requires concrete CLR types at runtime, `DynamicTypeFactory` emits those types in-memory via MSIL opcodes (`Ldarg_0`, `Ldfld`, `Stfld`, `Ret`), enabling `ML.Dynamic` (`MLDynamicPredict`) to score arbitrary `.zip` models without compile-time C# classes.
- **Psychometric Feature Engineering**: Cognitive neuroscience telemetry (such as student reaction times on Numberline, N-Back, and Grid tasks) exhibits right-skewed distributions with outliers. `StatisticsExtensions` provides the exact `Median`, `StdDev`, and `Skewness` primitives required by `FeaturesFromTrainingRecord` (`MLFeaturesJulia`) and `TrainingNormCreator`.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
Common/
├── Common.csproj                # .NET 9.0 Class Library (Configuration.Abstractions, Jwt)
├── AzureConfigEntry.cs          # Flattens hierarchical JSON into Azure App Service slot settings
├── Class1.cs                    # Common.LLM namespace: ILlmService & AzureOpenAIRESTService
├── DateTimeExtensions.cs        # Unix epoch millisecond conversion (ToUnixTimestamp)
├── DynamicTypeFactory.cs        # System.Reflection.Emit runtime class generator & object mapper
├── ExceptionExtensions.cs       # Exception unwrapping (IsOrContains<T>) & TryOrDefault<T>
├── IConfigurationExtensions.cs  # GetOrThrow<T>, SectionToJson, and ConfigToAzureConfig
├── IEnumerableExtensions.cs     # SumOrDefault, MinOrDefault, Pairs, SplitBy, ReadAsCsv, StringExtensions
├── StatisticsExtensions.cs      # Median, StdDev, Skewness, and AggregateWithPrevious
└── TokenHelper.cs               # HMAC-SHA256 JwtSecurityToken generator (CreateToken)
```

### Component Interaction Diagram

```mermaid
flowchart LR
    subgraph CommonLib["Common Library"]
        LLM["Common.LLM<br/>(ILlmService / AzureOpenAIRESTService)"]
        DTF["DynamicTypeFactory<br/>(Reflection.Emit IL Generator)"]
        Stats["StatisticsExtensions<br/>(Median / StdDev / Skewness)"]
        Cfg["AzureConfigEntry &<br/>IConfigurationExtensions"]
        Seq["IEnumerableExtensions &<br/>StringExtensions (ReadAsCsv, Pairs)"]
        JWT["TokenHelper<br/>(HMAC-SHA256 JWT)"]
    end

    subgraph Consumers["Downstream Solution Consumers"]
        Coach["ProblemSource: AiCoachAnalyzer"]
        MLFeat["ProblemSource: MLFeaturesJulia"]
        Norms["Tools: TrainingNormCreator"]
        MLDyn["MLTools: MLDynamicPredict"]
        WebCfg["Common.Web: ServiceConfiguration"]
        Auth["ProblemSource & TokenGenerator"]
    end

    LLM --> Coach
    Stats --> MLFeat
    Stats --> Norms
    Seq --> MLFeat
    DTF --> MLDyn
    Cfg --> WebCfg
    JWT --> Auth
```

### Core Subsystems

#### 1. Azure OpenAI Responses Client ([`Class1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs))
- **[`ILlmService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L6-L12)**: Defines `Task<LlmResult?> Invoke(string prompt, LlmCallOptions? options = null)`, `int CountTokens(string text)`, and `LlmModelSpecification ModelSpecification`.
- **[`AzureOpenAIRESTService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L48-L320)**:
  - Sends `POST {ResourceUri}openai/responses?api-version=2025-04-01-preview` with `Authorization: Bearer {ApiKey}` and JSON payload `{ input = prompt, max_output_tokens = options.MaxTokens, model = ModelSpecification.DeploymentName }`.
  - Deserializes the response into [`AutoGeneratedResponseClasses.Root`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L194-L273), extracting all text blocks across `typed.Output[].Content[].Text` and token counts (`Usage.InputTokens`, `Usage.OutputTokens`, including `ReasoningTokens` metadata).

#### 2. Dynamic IL Type Emitter ([`DynamicTypeFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs))
- **[`CreateType(Dictionary<string, Type> props, AssemblyName? assemblyName)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs#L76-L85)**:
  - Defines a dynamic assembly (`AssemblyBuilder.DefineDynamicAssembly(..., AssemblyBuilderAccess.Run)`) and module (`"MainModule"`).
  - Emits a public class with a default constructor and, for each entry in `props`, emits a private backing field `_<Name>` and public `get_<Name>` / `set_<Name>` methods using raw CIL instructions (`OpCodes.Ldarg_0`, `OpCodes.Ldfld`, `OpCodes.Ldarg_1`, `OpCodes.Stfld`, `OpCodes.Ret`).
- **[`CreateInstance` Overloads](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs#L9-L74)**:
  - Populates an instance of a dynamically emitted `Type` from either a `Dictionary<string, object?>` (coercing numeric values to `float` via `Convert.ToSingle` when the target property is `Single`) or an existing CLR object (`values`), automatically converting `string` values to `ReadOnlyMemory<char>` when required by ML.NET's `DataViewSchema`.

#### 3. Psychometric Statistics ([`StatisticsExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs))
- **[`Median`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L19-L29)**: Sorts the sequence and returns the middle element `enumerable[count / 2]` (or `0` if empty).
- **[`StdDev`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L33-L43)**: Computes the unbiased sample standard deviation:
  $$s = \sqrt{\frac{1}{N - 1} \sum_{i=1}^{N} (x_i - \bar{x})^2}$$
- **[`Skewness`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L45-L64)**: Computes the adjusted Fisher-Pearson standardized moment coefficient (matching Excel's `SKEW` function):
  $$G_1 = \frac{N}{(N - 1)(N - 2)} \sum_{i=1}^{N} \left(\frac{x_i - \bar{x}}{s}\right)^3$$

#### 4. Azure App Service Config Flattener ([`AzureConfigEntry.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/AzureConfigEntry.cs) & [`IConfigurationExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IConfigurationExtensions.cs))
- **[`AzureConfigEntry.FromJsonObject(JsonObject root)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/AzureConfigEntry.cs#L22-L89)**: Walks nested JSON objects and arrays using a `Stack<string> path` and emits `AzureConfigEntry(Name, Value, SlotSetting: false)` where `Name` joins path segments with `:` (`string.Join(":", path.Reverse())`).
- **[`IConfigurationExtensions.ConfigToAzureConfig`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IConfigurationExtensions.cs#L44)**: Converts an `IConfiguration` tree to JSON via `SectionToJson` and serializes it into the exact `[{ "name": "...", "value": "...", "slotSetting": false }]` format accepted by Azure App Service's **Advanced Edit** configuration blade.

#### 5. Collection, CSV & JWT Helpers ([`IEnumerableExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs), [`TokenHelper.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs))
- **[`StringExtensions.ReadAsCsv(this string data)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs#L82-L114)**: Streams lines lazily via `SplitYield('\n')`, applies a lookbehind/lookahead regex `(?<=^|,)(("[^"]*")|([^,]*))(?=$|,)` to parse comma-separated cells, and automatically falls back to tab-delimited (`\t`) parsing if the header row contains no commas (`cells.Count == 1`).
- **[`IEnumerableExtensions.Pairs<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs#L29-L41)**: Yields adjacent tuples `(item[i], item[i+1])` in a single pass.
- **[`TokenHelper.CreateToken`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs#L36-L56)**: Mints an HMAC-SHA256 `JwtSecurityToken`, automatically injecting an `iat` (issued-at epoch milliseconds) claim if not already present.

---

## 3. ASP.NET & C# Implementation Details

### Generic Math Note in `IEnumerableExtensions.SumOrDefault`
In [`IEnumerableExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs#L8-L21), the author noted `// TODO: how to make generic for types that have + implemented?` and wrote six overloads for `decimal`, `int`, and `long`. Because `Common` targets `.NET 9.0`, this can now be unified using **C# 11 / .NET 7+ Generic Math (`System.Numerics.INumber<T>`)**:
```csharp
public static T SumOrDefault<T>(this IEnumerable<T> values, T defaultValue = default!)
    where T : System.Numerics.INumber<T>
{
    using var e = values.GetEnumerator();
    if (!e.MoveNext()) return defaultValue;
    T sum = e.Current;
    while (e.MoveNext()) sum += e.Current;
    return sum;
}
```
This also eliminates the double enumeration (`values.Any() ? values.Sum() : defaultValue`) present in the current overloads.

---

## 4. Azure Deployment & Cloud Architecture

### Azure OpenAI & App Service Configuration Integration
1. **Azure OpenAI Service (`AzureOpenAIRESTService`)**: Connects to cognitive resources (`https://<resource>.openai.azure.com/openai/responses?api-version=2025-04-01-preview`) using API Key authentication (`Bearer <ApiKey>`).
2. **Azure App Service Application Settings (`AzureConfigEntry`)**: Bridges local hierarchical `appsettings.json` / `secrets.json` files with Azure Portal's flat key-value App Service configuration schema (`Section:Key`).

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Division-by-Zero (`NaN` / `Infinity`) in `StatisticsExtensions.Skewness` & Wrong Behaviour in `AggregateWithPrevious`**
> 1. **`Skewness` with $< 3$ Elements or Zero Variance**: In [`StatisticsExtensions.Skewness`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L45-L64):
>    - If `cnt == 1` or `cnt == 2`, `cnt / (cnt - 1) / (cnt - 2)` divides by `0.0`, returning `double.NaN` or `double.PositiveInfinity`.
>    - If all values in the sequence are identical (e.g., `[5.0, 5.0, 5.0, 5.0]`), `sd` is `0.0`, so `(enumerable[i] - avg) / sd` evaluates `0.0 / 0.0 = double.NaN`! When `NaN` is serialized into `AllTrainings.csv` or JSON requests to `ML.AzureFunction`, downstream parsers and ML models can fail.
>    - **Fix**: Guard `if (enumerable.Length < 3) return null; var sd = enumerable.StdDev(); if (sd == 0) return 0;`.
> 2. **Bug in `AggregateWithPrevious` (`prev` Is Never Updated!)**: Look at [`StatisticsExtensions.AggregateWithPrevious`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L5-L12):
>    ```csharp
>    var prev = values.First();
>    foreach (var item in values.Skip(1))
>    {
>        yield return actOnPreviousAndCurrent(prev, item);
>    }
>    ```
>    `prev` is never updated to `item` inside the loop (`prev = item;` is missing), so every element is compared against `values.First()` instead of its immediate predecessor! (Note that `IEnumerableExtensions.Pairs()` implements adjacent pairing properly.)

> [!WARNING]
> **`new HttpClient()` Instantiation per Call in `AzureOpenAIRESTService.Invoke`**
> In [`Class1.cs` line 86](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L86), `Invoke` instantiates `var client = new HttpClient();` on every LLM request without disposing or pooling it, and ignores `options.Timeout`. Under load, this can lead to socket/SNAT port exhaustion on Azure App Service.
> - **Recommendation**: Inject `HttpClient` (via `IHttpClientFactory`) or reuse a static/singleton `SocketsHttpHandler`-backed `HttpClient`, and pass a `CancellationTokenSource(options.Timeout)` into `client.SendAsync`.

> [!WARNING]
> **UTF-8 Byte-to-Char Corruption in `DynamicTypeFactory.CreateInstance`**
> In [`DynamicTypeFactory.cs` line 59](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs#L57-L60):
> ```csharp
> if (prop.PropertyType.Name.Contains("ReadOnlyMemory`") && val is string str)
> {
>     val = new ReadOnlyMemory<char>(Encoding.UTF8.GetBytes(str).Select(o => (char)o).ToArray());
> }
> ```
> Converting a `string` to UTF-8 `byte[]` and casting each `byte` to `(char)` corrupts any non-ASCII character (such as Swedish `å`, `ä`, `ö`), and allocates two unnecessary arrays. In .NET, a `string` converts to `ReadOnlyMemory<char>` in $O(1)$ with **zero allocations** via `val = str.AsMemory();`!

> [!NOTE]
> **Non-Standard `iat` Claim Units (Milliseconds vs. Seconds) in `TokenHelper` & `DateTimeExtensions`**
> Both [`DateTimeExtensions.ToUnixTimestamp`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DateTimeExtensions.cs#L6) and [`Extensions.ToEpochTime`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs#L60-L63) return `.TotalMilliseconds`. Per RFC 7519 §2 (`NumericDate`), standard JWT `iat`, `nbf`, and `exp` claims are measured in **seconds** (`DateTimeOffset.UtcNow.ToUnixTimeSeconds()`), not milliseconds.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Class1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs) | [`ILlmService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L6-L12) / [`AzureOpenAIRESTService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L48-L320) / [`LlmModelSpecification`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/Class1.cs#L16-L24) | Calls Azure OpenAI's `/openai/responses` API (`2025-04-01-preview`) and deserializes structured reasoning/text completions. | `System.Net.Http.HttpClient`, `System.Text.Json` |
| [`DynamicTypeFactory.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs) | [`DynamicTypeFactory`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DynamicTypeFactory.cs#L7-L147) (`CreateType`, `CreateInstance`) | Emits dynamic CLR classes via `System.Reflection.Emit` (`AssemblyBuilder`, `ILGenerator`) and maps dictionary/object properties onto them. | `System.Reflection.Emit` |
| [`StatisticsExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs) | [`StatisticsExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/StatisticsExtensions.cs#L3-L65) (`Median`, `StdDev`, `Skewness`, `AggregateWithPrevious`) | Computes descriptive statistics over `IEnumerable<double>` and `IEnumerable<decimal>` sequences. | `System.Linq`, `System.Math` |
| [`AzureConfigEntry.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/AzureConfigEntry.cs) | [`AzureConfigEntry`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/AzureConfigEntry.cs#L6-L90) (`FromJsonObject`, `FromJsonConfigString`, `ToAzureJson`) | Flattens nested `JsonObject` trees into colon-delimited Azure App Service configuration entries. | `System.Text.Json.Nodes` |
| [`IConfigurationExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IConfigurationExtensions.cs) | [`IConfigurationExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IConfigurationExtensions.cs#L5-L45) (`GetOrThrow<T>`, `SectionToJson`, `ConfigToAzureConfig`) | Typed configuration retrieval and conversion of `IConfiguration` sections to JSON / Azure App Service settings. | `Microsoft.Extensions.Configuration`, `AzureConfigEntry` |
| [`IEnumerableExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs) | [`IEnumerableExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs#L6-L65) / [`StringExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/IEnumerableExtensions.cs#L67-L143) (`Pairs`, `SplitBy`, `ReadAsCsv`, `SumOrDefault`) | Sequence sliding windows, conditional chunking, regex-based CSV/TSV parsing, and string manipulation helpers. | `System.Text.RegularExpressions` |
| [`TokenHelper.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs) | [`TokenHelper`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs#L8-L57) / [`CreateTokenParams`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs#L10-L34) | Creates and signs HMAC-SHA256 `JwtSecurityToken` instances from claim dictionaries. | `System.IdentityModel.Tokens.Jwt`, `Microsoft.IdentityModel.Tokens` |
| [`ExceptionExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/ExceptionExtensions.cs) | [`ExceptionExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/ExceptionExtensions.cs#L4-L18) / [`ExceptionTools`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/ExceptionExtensions.cs#L20-L33) | Checks/extracts typed inner exceptions from `AggregateException` (`IsOrContains<T>`) and wraps fallible delegates (`TryOrDefault<T>`). | `System.AggregateException` |
| [`DateTimeExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DateTimeExtensions.cs) | [`DateTimeExtensions`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/DateTimeExtensions.cs#L3-L7) (`ToUnixTimestamp`) | Converts `DateTime` to Unix epoch milliseconds. | `System.DateTime` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to synthesize the overarching **Main `README.md`**!