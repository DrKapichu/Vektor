Here is the comprehensive architectural analysis and the production-ready `README.md` for the `Common` domain, structured to serve as both onboarding documentation for engineering teams and a structured semantic index for AI agents.

---

# Generated `README.md` for `Common/`

```markdown
# Vektor Common Infrastructure & Utilities (`Common`)

## 1. What and Why (Executive Summary)

### What
The `Common` library is the foundational, cross-cutting assembly of the Vektor platform. It provides shared system utilities, dynamic type compilation engines, statistical algorithms for neuroscience telemetry analysis, Azure App Service configuration bridge tooling, JWT token issuance primitives, and experimental Azure OpenAI client abstractions.

### Why
In an adaptive neuroscience e-learning platform like Vektor, student interaction streams require high-throughput statistical modeling (e.g., reaction time distributions, cognitive response variance, skewness), dynamic runtime schema generation for custom exercise payloads, and resilient cloud integration. Isolating these shared primitives into a dependency-free, zero-domain-coupling utility layer prevents code duplication across individual domain services (such as assessment engines, user tracking, and content APIs) and standardizes how the system interfaces with Azure infrastructure.

---

## 2. Technical Architecture & Component Breakdown

```
Common/
│
├── Configuration & Azure Cloud Bridge
│   ├── AzureConfigEntry.cs          # Models Azure App Service slot & app settings; JSON flattener
│   └── IConfigurationExtensions.cs  # Bridges Microsoft.Extensions.Configuration with Azure JSON schemas
│
├── Telemetry & Mathematical Extensions
│   ├── StatisticsExtensions.cs      # Descriptive statistics (Median, Sample StdDev, Fisher-Pearson Skewness)
│   ├── IEnumerableExtensions.cs     # Sliding pairwise iteration, chunking, and null-safe aggregations
│   └── DateTimeExtensions.cs        # Unix epoch conversion primitives
│
├── Dynamic Runtime Code Generation
│   └── DynamicTypeFactory.cs        # System.Reflection.Emit IL builder for runtime POCO/DTO synthesis
│
├── Security & Authentication
│   └── TokenHelper.cs               # HMAC-SHA256 JWT builder and claims normalizer
│
├── Language & Functional Helpers
│   ├── ExceptionExtensions.cs       # AggregateException unpacking & safe execution wrappers
│   └── StringExtensions.cs          # Zero-allocation yielding splitters, CSV parsing, regex utilities
│
└── LLM / AI Orchestration (Sub-namespace: Common.LLM)
    └── Class1.cs                    # ILlmService contract and Azure OpenAI REST implementation
```

### Core Subsystems

#### 1. Cognitive Telemetry & Statistical Primitives
* **`StatisticsExtensions` & `IEnumerableExtensions.Pairs`**: 
  - Standard deviation uses Bessel's correction ($N - 1$) for unbiased sample variance estimation.
  - Skewness implements adjusted Fisher-Pearson standardized moment coefficient ($G_1$):
    $$\text{Skew} = \frac{n}{(n-1)(n-2)} \sum \left(\frac{x_i - \bar{x}}{s}\right)^3$$
    *Neuroscience application:* Response times in cognitive tasks are rarely normally distributed; positive skewness flags cognitive fatigue or distraction vs. automaticity.
  - `Pairs<T>()`: Generates a sliding window iterator `(t[i-1], t[i])` for chronological event telemetry (e.g., inter-stimulus intervals and keystroke-latency transitions).

#### 2. Dynamic Runtime Type Synthesis (`DynamicTypeFactory`)
* Uses `System.Reflection.Emit` to generate in-memory dynamic assemblies (`DynamicInput`) at runtime.
* Emits MSIL opcodes (`Ldarg_0`, `Ldfld`, `Stfld`, etc.) to define fields, getter/setter accessors, and default constructors.
* Dynamically casts/converts heterogeneous property payloads (e.g., handles string-to-`ReadOnlyMemory<char>` or numeric conversions) to generate strongly-typed POCOs for consumption by serialization or schema-bound engines.

#### 3. Azure Cloud Configuration Bridge (`AzureConfigEntry`, `IConfigurationExtensions`)
* Flattens nested hierarchical JSON / `IConfiguration` trees into standard colon-delimited Azure App Service / Azure Linux configuration keys (`Parent:Child:Index:Key`).
* Produces schemas directly importable via Azure CLI or Azure Resource Manager (ARM) / Bicep App Service configuration arrays:
  ```json
  [
    {
      "name": "Database:ConnectionStrings:0:Server",
      "value": "tcp:vektor-sql.database.windows.net",
      "slotSetting": false
    }
  ]
  ```

#### 4. Cryptographic Security & Identity (`TokenHelper`)
* Centralized JWT builder using `Microsoft.IdentityModel.Tokens` and HMAC-SHA256 symmetric signing.
* Automatically synthesizes and guarantees standard claims (`iat` epoch timestamp, configurable start/expiration ranges, custom tenant/subject claims).

#### 5. LLM Client Abstraction (`Common.LLM`)
* Defined under `Common.LLM`, providing `ILlmService`, `LlmModelSpecification`, and `AzureOpenAIRESTService`.
* Directly targets the Azure OpenAI `responses` endpoint (API version `2025-04-01-preview`) with structured request bodies and token usage extraction (input, output, reasoning, and cached tokens).

---

## 3. ASP.NET & C# Implementation Details

* **Record Structs & Memory Optimization:** `AzureConfigEntry` is implemented as a `readonly record struct`, eliminating heap allocation overhead during bulk configuration parsing.
* **Recursive JSON Node Traversal:** `AzureConfigEntry.FromJsonObject` leverages `System.Text.Json.Nodes.JsonNode` with a `Stack<string>` path accumulator to traverse arbitrary depth and array indices without recursion-depth limits.
* **Modern C# Attributes & Syntax:**
  - `[StringSyntax(StringSyntaxAttribute.Regex)]` applied to regex extension methods to enable Roslyn-level compile-time regex validation and syntax highlighting.
  - `[NotNull]` contract annotations on string validation guards (`ThrowIfNullOrEmpty`).
* **Exception Unpacking:** `ExceptionExtensions.IsOrContains<T>` unwraps nested `AggregateException` instances commonly encountered in `Task.WhenAll` async processing pipelines.

---

## 4. Azure Deployment & Cloud Integration Specifics

| Azure Service | Integration Touchpoint | Implementation Details |
|---|---|---|
| **Azure App Service / Azure Functions** | `AzureConfigEntry.cs`, `IConfigurationExtensions.cs` | Converts nested ASP.NET settings to Azure App Service settings format (`Section:SubSection:0:Key`), preserving deployment slot rules (`slotSetting: true/false`). |
| **Azure OpenAI Service** | `Class1.cs` (`AzureOpenAIRESTService`) | Directly invokes `{ResourceUri}openai/responses?api-version=2025-04-01-preview` using Bearer API Key authentication and captures deep usage telemetry (including reasoning tokens for o-series models). |
| **Azure AD / Custom Auth Gateway** | `TokenHelper.cs` | Generates self-contained bearer tokens signed with symmetric keys stored in Azure Key Vault. |

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Technical Debt & Recommended Refactorings**
> 
> 1. **`Class1.cs` File Organization & Naming:**
>    - `Class1.cs` currently bundles interfaces, records, DTOs, and concrete REST implementations into one file with default scaffolding naming.
>    - **Action:** Split into `ILlmService.cs`, `LlmModels.cs`, and `AzureOpenAIRESTService.cs` under a dedicated `Common.LLM/` folder.
> 
> 2. **`HttpClient` Lifecycle in `AzureOpenAIRESTService`:**
>    - The implementation uses `var client = new HttpClient();` inside the `Invoke` method. Under sustained e-learning traffic, this will cause socket starvation.
>    - **Action:** Refactor to accept an injected `HttpClient` or `IHttpClientFactory` via ASP.NET Core Dependency Injection.
> 
> 3. **`DynamicTypeFactory` Assembly Isolation:**
>    - Dynamic assemblies created with `AssemblyBuilderAccess.Run` cannot be garbage collected in .NET Core/.NET 5+ without an `AssemblyLoadContext` collectible scope. Long-running processes that emit many types risk uncollectible memory leaks.
>    - **Action:** Ensure types are cached by property signature or emitted inside a collectible `AssemblyLoadContext`.
> 
> 4. **Epoch Milliseconds vs. Seconds:**
>    - `DateTimeExtensions.ToUnixTimestamp()` and `Extensions.ToEpochTime()` return epoch time in **milliseconds**, whereas standard JWT `iat`/`exp` claims (RFC 7519) mandate **seconds**. Standardize claims serialization to prevent token expiration anomalies with external gateways.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `AzureConfigEntry.cs` | `readonly record struct AzureConfigEntry` | Flattens recursive JSON trees to Azure App Service Key-Value pairs with slot flags. | `System.Text.Json`, `System.Text.Json.Nodes` |
| `Class1.cs` | `interface ILlmService`<br>`class AzureOpenAIRESTService` | Contracts for LLM invocation; raw HTTP client for Azure OpenAI `responses` endpoint. | `System.Net.Http`, `System.Text.Json` |
| `DateTimeExtensions.cs` | `class DateTimeExtensions` | Converts `DateTime` to Unix timestamp in milliseconds. | None |
| `DynamicTypeFactory.cs` | `class DynamicTypeFactory` | Emits runtime classes/properties via MSIL opcode generation. | `System.Reflection.Emit` |
| `ExceptionExtensions.cs`| `class ExceptionExtensions`<br>`class ExceptionTools` | Traverses `AggregateException`; wraps calls in exception-safe fallbacks. | None |
| `IConfigurationExtensions.cs` | `class IConfigurationExtensions` | Serializes `IConfiguration` to JSON; bridges to Azure configuration schemas. | `Microsoft.Extensions.Configuration` |
| `IEnumerableExtensions.cs` | `class IEnumerableExtensions`<br>`class StringExtensions` | Sliding pair iterators (`Pairs`), CSV streaming parser (`ReadAsCsv`), chunk splitters. | `System.Text.RegularExpressions` |
| `StatisticsExtensions.cs` | `class StatisticsExtensions` | Computes statistical metrics: `Median`, `StdDev`, sample `Skewness`. | None |
| `TokenHelper.cs` | `class TokenHelper` | Issues HMAC-SHA256 signed JWT tokens and standardizes claim structures. | `Microsoft.IdentityModel.Tokens`, `System.IdentityModel.Tokens.Jwt` |
```

---

### Ready for Next Context File
The documentation structure for `Common` is established. Please supply the next `repomix` XML context file (e.g., domain core, persistence, data access, or web API layer).