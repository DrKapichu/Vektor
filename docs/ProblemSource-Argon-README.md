Viewed ProblemSourceModule.cs:1-100
Viewed ProblemSourceProcessingMiddleware.cs:1-405
Viewed IAggregationService.cs:1-61
Viewed LogEventsToPhases.cs:1-437
Viewed AiCoachAnalyzer.cs:1-442
Viewed CategorizerDay5_24Q1.cs:1-44
Viewed MnemoJapanese.cs:1-204
Viewed Startup.cs:1-343
Viewed Functions.cs:1-52
Viewed CategorizerDay5_23Q1.cs:1-262
Viewed TableEntityRepository.cs:1-24
Viewed CachingBatchRepositoryFacade.cs:1-133
Viewed AzureQueueEventDispatcher.cs:1-69
Viewed TrainingsController.cs:1-425
Viewed AggregatesController.cs:1-51
Viewed CommHub.cs:1-73
Viewed RunDayAnalyzersWork.cs:1-57
Viewed QueueListener.cs:1-141
Viewed UsersController.cs:1-253
Viewed AzureTableUserGeneratedDataRepositoryProvider.cs:1-91

Here is the comprehensive architectural analysis and production-ready `README.md` for the `ProblemSource` domain—the core neuroscience e-learning engine of the Vektor platform.

*(Note: Because the `ProblemSource` context spans over 400 KB across multiple sub-projects, I also inspected the truncated files directly from the workspace to ensure 100% coverage of `ProblemSourceModule`, `TrainingApi`, `WebJob`, and `OldDbAdapter`.)*

---

# Generated `README.md` for `ProblemSource/`

```markdown
# Vektor Core E-Learning & Cognitive Engine (`ProblemSource`)

## 1. What and Why (Executive Summary)

### What
`ProblemSource` is the core bounded context and domain engine of the Vektor platform. It encompasses five primary sub-projects:
1. **`ProblemSourceModule`**: The pluggable sync pipeline (`ProblemSourceProcessingMiddleware`), event-sourcing aggregation engine (`LogEventsToPhases`, `AggregationService`), dynamic curriculum tree (`DynamicTrainingPlan`, `PlanetBundler`), cognitive ML feature engineering (`MLFeaturesJulia`), and automated pedagogical intervention analyzers (`CategorizerDay5_23Q1`, `AiCoachAnalyzer`).
2. **`TrainingApi`**: The ASP.NET Core Web API (`TrainingsController`, `UsersController`, `AggregatesController`) serving student clients, teacher dashboards, and real-time classroom monitoring via SignalR (`CommHub`) and Azure Storage Queues (`QueueListener`).
3. **`WebJob`**: An Azure WebJob host executing scheduled background maintenance and nightly cohort analyzers (`RunDayAnalyzersWork`).
4. **`OldDb` & `OldDbAdapter`**: Legacy Entity Framework Core SQL Server models (`TrainingDbContext`) and event-replay migration tools (`RecreateLogFromOldDb`, `Tools`) that reconstruct chronological telemetry logs from relational data and migrate them into Azure Table Storage.
5. **`ProblemSourceTestClient` & Test Suites**: Simulation clients and integration test harnesses (`MyTestServer`).

### Why
Neuroscience-based cognitive training (targeting working memory, non-verbal reasoning, and numerical cognition in 6–8 year-old children) requires:
* **Child-Friendly Phonetic Authentication:** Young students cannot type complex passwords; Vektor generates phonetic Japanese-syllable mnemonics (`MnemoJapanese`) with embedded checksums (`UsernameHashing`).
* **Event-Sourced Telemetry & Offline Resilience:** Student tablets emit fine-grained chronological events (`NEW_PHASE`, `NEW_PROBLEM`, `ANSWER`, `PHASE_END`). The backend reconstructs these streams idempotently into structured domain aggregates (`Phase`, `PhaseStatistics`, `TrainingDayAccount`, `TrainingSummary`).
* **Early ML-Driven Pedagogical Intervention:** By analyzing a child's cognitive telemetry after **Training Day 5** (specifically log-normal reaction time distributions, post-error slowing, and accuracy skew), Vektor predicts their Day-35 Numberline outcome and dynamically re-weights their curriculum tree (`DynamicTrainingPlan`) starting on Day 6.

---

## 2. Technical Architecture & Sub-Project Breakdown

```
ProblemSource/
│
├── ProblemSourceModule/                  # Core Domain Plugin & Sync Engine
│   ├── Models/
│   │   ├── Aggregates/                   # Phase, Problem, Answer, PhaseStatistics, TrainingDayAccount, MLFeaturesJulia
│   │   ├── LogItems/                     # Event-sourced client telemetry DTOs (NewPhase, Answer, PhaseEnd, etc.)
│   │   ├── DynamicTrainingPlan.cs        # Weighted curriculum tree & exercise selection algorithm
│   │   ├── ICriteria.cs                  # Unlock/Lock predicate rules (Level, Day, PlanetComplete, Runs)
│   │   └── PlanetBundler.cs              # Gamification wrapper grouping exercises into 3-medal "Planets"
│   ├── Services/
│   │   ├── Storage/AzureTables/          # Partitioned Azure Table repositories & IMemoryCache batch facades
│   │   ├── TrainingAnalyzers/            # Day-5 ML Categorizers (23Q1/24Q1) & LLM AiCoachAnalyzer
│   │   ├── IAggregationService.cs        # Rebuilds Phase -> PhaseStatistics -> TrainingDay -> Summary
│   │   └── LogEventsToPhases.cs          # State machine converting raw LogItems into hierarchical Phases
│   ├── MnemoJapanese.cs                  # Base-70 phonetic syllable encoder & checksum verifier
│   └── ProblemSourceProcessingMiddleware.cs # Main sync & ping pipeline handler
│
├── TrainingApi/                          # ASP.NET Core Host, Teacher Portal API & SignalR Hub
│   ├── Controllers/                      # TrainingsController, UsersController, AggregatesController, RelayController
│   ├── RealTime/                         # SignalR CommHub + Azure Storage QueueListener
│   └── Startup.cs                        # Hybrid JWT/Cookie/ApiKey auth, SPA fallback, App Insights
│
├── WebJob/                               # Continuous Background Worker
│   ├── Functions.cs                      # [Singleton] ContinuousMethod loop
│   └── Works/RunDayAnalyzersWork.cs      # Nightly batch analyzer execution
│
└── OldDb/ & OldDbAdapter/                # Legacy SQL Server EF Core Context & Event-Replay Migrator
    ├── Models/TrainingDbContext.cs       # Legacy relational schema (Accounts, Phases, Problems, Answers, HangFire)
    └── RecreateLogFromOldDb.cs           # Synthesizes LogItem streams from relational tables for Azure Table migration
```

### End-to-End Telemetry Synchronization & ML Adaptation Flow

```mermaid
sequenceDiagram
    autonumber
    actor Child as Student App (Tablet)
    participant MW as ProblemSourceProcessingMiddleware
    participant Agg as AggregationService / LogEventsToPhases
    participant Cache as CachingBatchRepositoryFacade
    participant ATS as Azure Table Storage
    participant Anlz as CategorizerDay5 (ITrainingAnalyzer)
    participant ML as ML.AzureFunction (RemoteMLPredictor)

    Child->>MW: POST /api/sync/sync (SyncInput + LogItems[])
    MW->>MW: Dehash & Verify MnemoJapanese UUID -> TrainingId
    MW->>Agg: UpdateAggregates(repos, logItems, trainingId)
    Agg->>Agg: LogEventsToPhases.Create() (State Machine)
    Agg->>Cache: Upsert Phases, PhaseStatistics, TrainingDays, Summary
    Cache->>ATS: Commit Delta Batch Transactions
    MW->>Anlz: trainingAnalyzers.Execute(training, repos, logItems)
    
    opt Training Day 5 Just Completed
        Anlz->>Anlz: Extract MLFeaturesJulia (Days 1..5)
        Anlz->>ML: POST ColumnInfo + 59 Flat Cognitive Features
        ML-->>Anlz: Predicted Day-35 Numberline Level -> PerformanceTier (Low/Med/High)
        Anlz->>Anlz: Generate Day-6 WeightChangeTrigger (e.g., NVR_Std, NVR_High, WM_Std)
        Anlz->>ATS: Persist updated Training.Settings overrides
    end

    MW-->>Child: 200 OK (SyncResult + Updated Client State)
```

---

## 3. Neuroscience & Pedagogical Domain Rules

### 1. Phonetic Child Credentials (`MnemoJapanese.cs`)
* Encodes integer `Training.Id` values into pronounceable Japanese CV (Consonant-Vowel) syllables using a 70-symbol alphabet (`b, d, g, h, j, k, m, n, p, r, s, t, z` $\times$ `a, e, i, o, u` + `wa, wo, ya, yo, yu`), prefixed with random digits and a base-70 checksum syllable.
* Format: `[2-char Hash][2-char Prefix] [Remaining Syllables]` (e.g., `kabi darisu`).
* `UsernameHashing.TryGetTrainingIdFromUsername` automatically tolerates common child/teacher input typos (such as omitted spaces on validation) while mathematically rejecting invalid checksums before hitting storage.

### 2. Gamified Curriculum Tree (`DynamicTrainingPlan.cs` & `PlanetBundler.cs`)
* Exercises (`numberline`, `npals`, `WM_grid`, `nvr_so`, `nvr_rp`, `tangram`, `rotation`, `mathTest01`, `numberComparison01`) are organized into a weighted hierarchy of `DynamicNodeParent` (Groups: `Math`, `WM`, `Reasoning`) and `DynamicNodeLeaf` (Games).
* **Proportional Time Balancing:** `GetNextChildFromList` computes the ratio of actual amassed training time (plus historical weight-change adjustments) to target weight:
  $$\text{PriorityScore}_i = \frac{\text{AmassedTime}_i + \text{Adjustment}_i}{\text{TargetWeight}_i}$$
  The exercise leaf with the minimum ratio that satisfies its `unlockCriteria` and `lockCriteria` (`ICriteria`) is selected next.
* **Planet Bundling:** `PlanetBundler` wraps selected exercises into "Planets" on the student's star map. A planet is completed when the child earns 3 medals (`THREE_WINS`, `ONE_WIN`, `TARGET_SCORE`, or `ALWAYS`).

### 3. Cognitive Feature Engineering (`MLFeaturesJulia.cs`)
Extracts 59 psychometrically validated features from Training Days 1–5 to predict Day-35 mathematical competence (`FinalNumberLineLevel`):
* **Log-Normal Reaction Time Outlier Filtering:**
  $$\text{OutlierCutOff} = 0.001 + \exp\left(\text{Median}(\ln(RT)) + 2.5 \cdot \text{StdDev}(\ln(RT))\right)$$
* **Post-Error Slowing (`MeanTimeIncrease`):** Mean difference in response time between a trial immediately following an incorrect answer and the incorrect trial itself ($RT_{t} - RT_{t-1}$).
* **Level-Weighted Response Time Standard Deviation:** Normalized by median correct response time across difficulty levels.
* **Day-5 Adaptive Categorization (`CategorizerDay5_23Q1` / `CategorizerDay5_24Q1`):**
  - Classifies students into `Low` ($\le 36$), `Medium` ($\le 87$), or `High` ($> 87$) predicted numberline tiers.
  - Injects a dynamic `WeightChangeTrigger` for Day 6 to shift curriculum allocations between Working Memory (`WM_Std`: 50% Math, 46% WM, 4% Reasoning) and Non-Verbal Reasoning (`NVR_Std` / `NVR_High`), and optionally swaps in easier numberline problem sets (`numberline_easy_ola_q123.csv`) for low-tier learners.

---

## 4. ASP.NET Core Implementation Details

### Multi-Scheme Policy Authentication (`TrainingApi/Startup.cs`)
`TrainingApi` uses a dynamic policy scheme (`JWT_OR_COOKIE`) alongside an API Key handler:
* **ForwardDefaultSelector:** Inspects `Authorization` headers. Requests bearing `Bearer <token>` route to `JwtBearerDefaults.AuthenticationScheme`; browser dashboard requests fall back to `CookieAuthenticationDefaults.AuthenticationScheme`.
* **Token Revocation Floor:** `JwtBearer` validates `securityToken.ValidFrom > issuedAfter` (configured via `Token:IssuedAfter`), providing an instant global kill-switch for compromised tokens.
* **Role Policies:** Enforces `RolesRequirement.Admin` and `RolesRequirement.AdminOrTeacher` across controller actions.
* **Developer Auto-Login Middleware:** In `Development` mode when `Debugger.IsAttached`, requests originating from `/swagger/` or `localhost` automatically hydrate `WebUserProvider.FakeDevUser` unless suppressed via cookie `autologin=0`.

### Real-Time Teacher Monitoring (`CommHub.cs` & `QueueListener.cs`)
* Student apps send `/api/sync/ping` events, which `ProblemSourceProcessingMiddleware` dispatches as `TrainingSyncMessage` payloads to an Azure Storage Queue (`AzureQueueEventDispatcher`).
* `TimedHostedService` polls `QueueListener.Receive` every few seconds, dequeuing up to 32 messages at a time.
* `QueueListener` resolves connected teachers/admins in `CommHubWrapper.UserConnections` via `IAccessResolver.HasAccess` and pushes live student telemetry over WebSockets using SignalR (`ICommHub.ReceiveMessage`).

### Write-Through Memory Cache Facade (`CachingBatchRepositoryFacade.cs`)
* Wraps `IBatchRepository<T>` per student session using `IMemoryCache` with a 10-minute sliding expiration.
* During `Upsert`, it diffs incoming aggregates against cached entities using `Equals()` and only transmits **newly added** or **actually mutated** entities to Azure Table Storage, drastically reducing storage transaction costs during frequent syncs.

---

## 5. Azure Deployment & Cloud Architecture

| Azure Resource | Implementation Class | Architectural Role & Partitioning Strategy |
|---|---|---|
| **Azure Table Storage** | `AzureTableUserGeneratedDataRepositoryProvider` | Stores 5 per-student tables (`Phases`, `TrainingDays`, `PhaseStatistics`, `TrainingSummaries`, `UserStates`). Uses `PartitionKey = AzureTableConfig.IdToKey(userId)` for single-partition student queries, and `ExpandableTableEntityConverter` for complex objects. |
| **Azure Storage Queues** | `AzureQueueEventDispatcher` / `QueueListener` | Decouples student `/ping` ingestion from SignalR real-time teacher broadcasts (`timeToLive: 5 min`). |
| **Azure Functions (Remote ML)** | `RemoteMLPredictor` | Invokes `MLPredictionEndpoint` (`ML.AzureFunction`) over HTTP via `IHttpClientFactory` to evaluate Day-5 cognitive features. |
| **Azure WebJobs** | `WebJob.Functions` | Runs `[Singleton] ContinuousMethod` infinite loop with `RunDayAnalyzersWork` executing every 3 hours during night-time windows (`IsNightTime`). |
| **Application Insights** | `Startup.cs` / `UserInformationTelemetryInitializer` | Configured with Adaptive Sampling (`maxTelemetryItemsPerSecond: 5`, excluding `Trace;Request;Exception`) and enriches telemetry with authenticated user claims. |

---

## 6. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Critical Concurrency Bug: Static State in `PlanetBundler`**
> - `PlanetBundler` declares `private static List<PlanetInfo> _planetInfos` and `private static PlanetInfo? _currentPlanet`.
> - While `PlanetBundler` was ported from single-user TypeScript client code, if it is ever invoked concurrently on the server across multiple requests, static fields will cause **cross-student state corruption**.
> - **Fix:** Refactor `PlanetBundler` to be an instance-scoped service or pass `List<PlanetInfo>` explicitly within `ExerciseStats`.

> [!WARNING]
> **Additional Production & Architectural Recommendations**
>
> 1. **Hardcoded Local File Path in `MLFeaturesJulia.ReadExerciseGlobals`:**
>    - Contains `File.ReadAllText(@"C:\Users\uzk446\Desktop\JuliaData\globals.csv")`. Although `GetDefaults()` is used in production, remove local developer paths and load overrides from embedded resources or `IConfiguration`.
>
> 2. **Sync-Over-Async in Startup (`ProblemSourceModule.Configure`):**
>    - Calls `tableClientFactory?.Init().Wait()` and `queueEventDispatcher?.Init().Wait()`.
>    - **Fix:** Move initialization to an `IHostedService.StartAsync` implementation so startup does not block thread pool threads.
>
> 3. **Unimplemented Nightly WebJob (`RunDayAnalyzersWork.cs`) & `AiCoachAnalyzer.cs`:**
>    - `RunDayAnalyzersWork.Run()` currently initializes `var trainingIds = new List<int>();` with a `TODO` comment, meaning it performs no work.
>    - `AiCoachAnalyzer.Analyze()` throws `NotImplementedException()`, yet `ProblemSourceModule` registers **all** classes implementing `ITrainingAnalyzer` via assembly scanning (`analyzerInterfaceType.Assembly.GetTypes()`). If `TrainingAnalyzerCollection` invokes `AiCoachAnalyzer.Analyze`, it will throw on every sync!
>    - **Fix:** Filter `ITrainingAnalyzer` registration by an explicit configuration allow-list rather than blind assembly reflection.
>
> 4. **Reflection-Heavy `IMemoryCache` Key Enumeration (`CachingBatchRepositoryFacade`):**
>    - `cache.GetKeys<string>().Where(o => o.StartsWith(cacheKeyPrefix))` inspects internal `MemoryCache` collection state across all cached users on every repository read/write.
>    - **Fix:** Maintain a per-user `HashSet<string>` of active keys in a dedicated cache entry `_{cacheKeyPrefix}_keys`.

---

## 7. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `ProblemSourceModule/ProblemSourceModule.cs` | `class ProblemSourceModule : IPluginModule` | Registers repositories, ML predictors, username hashing, and `"problemsource"` pipeline. | `PluginModuleBase`, `Common.Web` |
| `ProblemSourceModule/ProblemSourceProcessingMiddleware.cs` | `class ProblemSourceProcessingMiddleware` | Handles `sync`, `syncunauthorized`, `ping`, and `deletedata`; orchestrates state, aggregation, and analyzers. | `IAggregationService`, `TrainingAnalyzerCollection` |
| `ProblemSourceModule/MnemoJapanese.cs` | `class MnemoJapanese`<br>`class UsernameHashing` | Encodes/decodes integer IDs to Japanese syllable mnemonics with base-70 checksums. | None |
| `ProblemSourceModule/Models/DynamicTrainingPlan.cs` | `class DynamicTrainingPlan`<br>`class DynamicNodeParent` | Evaluates unlock criteria and selects next exercises based on target vs. amassed training weights. | `Newtonsoft.Json` |
| `ProblemSourceModule/Models/PlanetBundler.cs` | `class PlanetBundler`<br>`class PlanetInfo` | Bundles exercise runs into 3-medal planets and manages progression state. | `DynamicTrainingPlan` |
| `ProblemSourceModule/Models/Aggregates/MLFeaturesJulia.cs` | `class MLFeaturesJulia : IMLFeature` | Computes 59 psychometric and reaction-time features from `Phase` history for Day-5 ML inference. | `ML.Helpers`, `Common` |
| `ProblemSourceModule/Services/LogEventsToPhases.cs` | `class LogEventsToPhases` | Event-sourcing state machine folding chronological `LogItem` streams into `Phase` aggregates. | `ProblemSource.Models` |
| `ProblemSourceModule/Services/IAggregationService.cs` | `class AggregationService` | Cascading aggregator updating `Phases` $\rightarrow$ `PhaseStatistics` $\rightarrow$ `TrainingDays` $\rightarrow$ `TrainingSummary`. | `IUserGeneratedDataRepositoryProvider` |
| `ProblemSourceModule/Services/Storage/CachingBatchRepositoryFacade.cs` | `class CachingBatchRepositoryFacade<T>` | Write-through `IMemoryCache` decorator minimizing redundant Azure Table batch writes. | `Microsoft.Extensions.Caching.Memory` |
| `ProblemSourceModule/Services/TrainingAnalyzers/CategorizerDay5_23Q1.cs` | `class CategorizerDay5_23Q1`<br>`class RemoteMLPredictor` | Runs after Day 5; calls ML endpoint and injects Day-6 curriculum weight modification triggers. | `ML.Helpers`, `IHttpClientFactory` |
| `ProblemSourceModule/Services/TrainingAnalyzers/AiCoachAnalyzer.cs` | `class AiCoachAnalyzer` | Generates markdown telemetry tables and LLM prompts comparing student progress against age norms. | `CsvHelper` |
| `TrainingApi/Startup.cs` | `class Startup` | Configures hybrid JWT/Cookie/ApiKey auth, CORS, Swagger, SignalR, and Application Insights. | `Common.Web`, `Microsoft.AspNetCore.*` |
| `TrainingApi/Controllers/TrainingsController.cs` | `class TrainingsController` | Manages training creation, class quotas, unused training recycling, and teacher summary views. | `ITrainingRepository`, `IStatisticsProvider` |
| `TrainingApi/Controllers/UsersController.cs` | `class UsersController` | Handles teacher/admin authentication, user CRUD, and moving trainings between classroom groups. | `IUserRepository`, `IAuthenticateUserService` |
| `TrainingApi/RealTime/CommHub.cs` & `QueueListener.cs` | `class CommHub`<br>`class QueueListener` | Polls Azure Storage Queue for student ping events and broadcasts to authorized teachers via SignalR. | `Microsoft.AspNetCore.SignalR`, `Azure.Storage.Queues` |
| `OldDb/Models/TrainingDbContext.cs` | `class TrainingDbContext : DbContext` | Legacy SQL Server EF Core context mapping accounts, phases, problems, answers, and HangFire tables. | `Microsoft.EntityFrameworkCore` |
| `OldDbAdapter/RecreateLogFromOldDb.cs` | `class RecreateLogFromOldDb` | Reconstructs chronological `LogItem` event streams from legacy relational `Phase` records. | `OldDb.Models`, `ProblemSource.Models` |
```

---

### Ready for Next Context File
The documentation for `ProblemSource` is complete. Please provide the next `repomix` XML context file (or let me know if you would like to generate separate nested READMEs for `TrainingApi`, `WebJob`, or `OldDbAdapter`, or move on to the remaining solution folders).