I have analyzed the `Tools_context.xml` file. Below is the complete, structured `README.md` for the `Tools` project (`Tools/Tools.csproj`), designed for both human developers and AI agents.

---

# `Tools` — Operational CLI, AutoML Training Pipeline & Data Engineering Suite

## 1. What and Why (Executive Summary)

### What
`Tools` is an internal command-line administrative, data-engineering, and machine-learning workbench (`OutputType: Exe`, targeting `.NET 8.0`). Rather than running as a deployed service, it operates as a developer-operated "Swiss Army knife" that connects directly to Vektor's production or local Azure Table Storage, SQL Server (`OldDb`), Google Workspace (`EmailServices`), and Azure OpenAI (`Common.LLM`). Its capabilities span four primary domains:
1. **ML.NET AutoML Model Training (`MLDynamic`, `OldDbMLFeatures`)**: Extracts longitudinal training cohorts from the legacy SQL database, engineers Day 1–5 cognitive features (`MLFeaturesJulia`), trains regression and multi-class classification models via `Microsoft.ML.AutoML`, and exports the serialized `JuliaMLModel_Reg.zip` consumed by `ML.AzureFunction`.
2. **Normative Baseline & Research Telemetry Generation (`TrainingNormCreator`, `TrainingStatsTools`)**: Computes age-bracketed statistical norms ($\mu$ and $\sigma$ per training day and exercise) used by the AI Coach (`AiCoachAnalyzer`), and exports trial-by-trial research datasets for academic collaborators (specifically the Karolinska Institutet `ExportTrainingsKIFormat` pipeline).
3. **Azure Table Schema Migrations & Data Repair (`MigrateAzureTableColumn`, `MigrateUserStatesTable`, `FixAzureTableQuotedDateTime`)**: Performs large-scale table re-keying (e.g., migrating partition/row keys from phonetic `MnemoJapanese` strings to zero-padded 6-digit integer IDs), repairs malformed JSON/DateTime serialization, and upgrades 32KB-chunked user states.
4. **Live Fleet Administration & Bulk Provisioning (`BatchCreateUsers`, `BatchMail`, `TrainingMod`, `ExportTrainings`, `TrainingDataCopier`, `ClientUtils`)**: Bulk-provisions teacher accounts, dispatches OAuth2 Gmail invitations in rate-limited chunks, surgically modifies live student training states/weights/time limits, and converts TSV level definitions (`LevelDefinitionsSO`, `LevelDefinitionsRP`) into client JSON assets.

### Why
A neuroscience research and e-learning platform requires continuous offline calibration and operational maintenance that cannot live inside latency-sensitive web controllers:
- **Offline Model & Norm Calibration**: Training AutoML models with 4-fold cross-validation and Permutation Feature Importance (PFI), or aggregating normative baselines across thousands of students to filter out $2\sigma$ outliers, requires heavy batch compute against historical datasets.
- **NoSQL Schema Evolution**: Because Azure Table Storage is schemaless and lacks server-side `ALTER TABLE` or foreign-key cascades, evolving PartitionKeys/RowKeys or fixing serialization bugs across millions of entities requires custom, idempotent batch-transaction migration scripts.
- **High-Touch School Onboarding & Support**: Onboarding entire Swedish municipalities or research cohorts requires bulk user creation, automated password rotation, templated Gmail dispatch, and occasional surgical state recovery (e.g., cloning phase histories or reconstructing lost usernames from raw event-sink logs).

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
Tools/
├── Tools.csproj                     # .NET 8.0 Console App referencing ProblemSource, Common, EmailServices, ML.Helpers
├── Program.cs                       # Interactive CLI entry point, DI bootstrap, and safety-gated execution harness
├── MLDynamic.cs                     # ML.NET AutoML wrapper (Regression & Multi-classification + PFI evaluation)
├── OldDbMLFeatures.cs               # End-to-end feature extraction from OldDb -> AutoML training -> accuracy decile tables
├── TrainingNormCreator.cs           # Generates age-bracketed mean & stddev TrainingSummaries for AiCoachAnalyzer
├── TrainingStatsTools.cs            # Cohort analytics & Karolinska Institutet (KI) trial-by-trial CSV exporter
├── BatchCreateUsers.cs              # Bulk teacher provisioning, group creation, and chunked email dispatch
├── BatchMail.cs                     # GmailService wrapper for placeholder-templated bulk invitations
├── TrainingMod.cs                   # Surgical live state modifier (move groups, reset weights/medals, regex username parser)
├── TrainingDataCopier.cs            # Deep-clones Phase histories between training IDs and recalculates summaries
├── ExportTrainings.cs               # Full JSON backup/restore of Training + Phases + PhaseStatistics + UserState
├── MigrateAzureTableColumn.cs       # Re-keys Azure Table PartitionKey/RowKey with TableBeingDeleted backoff retry
├── MigrateUserStatesTable.cs        # Upgrades legacy 32KB-chunked user state blobs to ExpandableTableEntity format
├── FixAzureTableQuotedDateTime.cs   # Scans and strips accidental literal quotes from Azure Table DateTime columns
├── TeacherOverview.cs               # Aggregates school adoption metrics by teacher email domain
└── ClientUtils.cs                   # Converts Excel/TSV NVR level definitions (SO/RP) into client JSON arrays
```

### Architectural Flow Diagram

```mermaid
flowchart TD
    subgraph CLI["Tools Console Host (Program.cs)"]
        Gate["Console.ReadKey() Safety Gate<br/>(Checks Azure Storage Target)"]
        DI["ServiceCollection + App : IApplicationBuilder<br/>(Bootstraps ProblemSourceModule)"]
        Gate --> DI
    end

    subgraph ML["AutoML & Psychometric Norming"]
        OldDb[("Legacy SQL Server<br/>(OldDbContext)")]
        Feat["OldDbMLFeatures<br/>(Days 1-5 -> MLFeaturesJulia)"]
        AutoML["MLDynamic<br/>(ML.NET AutoML + 4-Fold CV + PFI)"]
        Zip[/"JuliaMLModel_Reg.zip<br/>(Consumed by ML.AzureFunction)"/]
        Norms["TrainingNormCreator<br/>(norm_{Age} & norm_{Age}_stddev)"]
        KI["TrainingStatsTools<br/>(ExportTrainingsKIFormat CSV)"]

        OldDb --> Feat --> AutoML --> Zip
        Zip --> KI
    end

    subgraph Ops["Azure Table Migrations & State Ops"]
        MigCol["MigrateAzureTableColumn<br/>(Mnemo -> 6-Digit ID Re-keying)"]
        MigState["MigrateUserStatesTable<br/>(Legacy Chunk -> ExpandableEntity)"]
        FixDate["FixAzureTableQuotedDateTime<br/>(Strip Literal Quotes)"]
        Mod["TrainingMod / TrainingDataCopier<br/>(Live State Surgery & DeepClone)"]
        Export["ExportTrainings<br/>(JSON Snapshot Backup/Restore)"]
    end

    subgraph Provision["School Onboarding & Comms"]
        BatchUser["BatchCreateUsers<br/>(Create Teachers & Groups)"]
        BatchMail["BatchMail<br/>(Gmail Draft Template Engine)"]
        Gmail[("Google Workspace API<br/>(EmailServices.GmailService)")]
        BatchUser --> BatchMail --> Gmail
    end

    subgraph Storage["Azure Table Storage"]
        Tables[("vektorTrainings / vektorPhases<br/>vektorPhaseStatistics / vektorUserLogs<br/>vektorUserStates / Users")]
    end

    DI --> ML
    DI --> Ops
    DI --> Provision
    Norms <--> Tables
    KI <--> Tables
    Ops <--> Tables
    BatchUser <--> Tables
```

### Core Subsystems

#### 1. The AutoML Training Pipeline ([`MLDynamic.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs) & [`OldDbMLFeatures.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs))
- **[`MLDynamic`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs#L15-L214)**: Wraps `Microsoft.ML` and `Microsoft.ML.AutoML` to train models directly from CSV files using metadata defined by `ML.Helpers.ColumnInfo`:
  - **Column Inference**: Inspects `ColumnInfo` flags (`IsLabel`, `IsFeature`, `IsGroupKey`, `IsIgnored`) and forces numeric feature columns to `DataKind.Single` (`float`) to satisfy ML.NET's vectorization requirements.
  - **Regression & Classification**: Supports both `RegressionExperiment` (optimizing $R^2$, testing LightGBM, FastTree, FastForest, SDCA, and L-BFGS) and `MulticlassClassificationExperiment` (optimizing `LogLoss`).
  - **Evaluation & Explainability**: Runs 4-fold cross-validation (`CrossValidateRegression`) and computes **Permutation Feature Importance (`PermutationFeatureImportance`)**, ranking cognitive predictors by their impact on $R^2$ and RMSE.
- **[`OldDbMLFeatures`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs#L19-L361)**: Orchestrates the end-to-end training data pipeline:
  1. Queries `OldDb` for students who reached at least Day 34 with $\ge 4$ phases on Day 33 and reached level $\ge 6$ on `grid` or `nback`.
  2. Extracts all phases from **Days 1–5** (early baseline predictors) and **Days 33–36** (late outcome targets) via `FeaturesFromTrainingRecord.CreateRecordJulia`.
  3. Filters out invalid records (`HighestLevel == 0` or `EndLevel == 0`) and writes `AllTrainings.csv`.
  4. Invokes `MLDynamic` to train and save `JuliaMLModel_Reg.zip` (`PredictColumn = "EndLevel"`).
  5. Evaluates out-of-fold predictions (`GenerateAccuracyTable`), bucketing actual vs. predicted outcomes into deciles (`numGroups = 10`) to compute exact-decile and $\pm 1$-decile accuracy matrices.

#### 2. Psychometric Norm Generation & Research Exports ([`TrainingNormCreator.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingNormCreator.cs) & [`TrainingStatsTools.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs))
- **[`TrainingNormCreator`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingNormCreator.cs#L11-L263)**: Builds longitudinal normative baselines stored directly in the `ITrainingRepository` as synthetic `Training` entities with usernames `norm_{AgeBracket}` (mean) and `norm_{AgeBracket}_stddev` (standard deviation):
  - **Outlier & Compliance Filtering**: Prior to computing norms, it computes global per-exercise level distributions and rejects trainings outside $\mu \pm 2\sigma$ (`validIntervalForExercises`), trainings with $< 5$ days, or "slacker" sessions where total time spent exceeds $1.5\times$ the configured target minutes (`slackerFactor = 1.5`).
  - **Consumed by AI Coach**: These synthetic norm records are loaded at runtime by `ProblemSource.Services.AiCoachAnalyzer` to compute daily student z-scores before prompting Azure OpenAI.
- **[`TrainingStatsTools.ExportTrainingsKIFormat`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs#L168-L320)**: Exports high-granularity CSV telemetry for neuroscience researchers at **Karolinska Institutet (KI)**:
  - Flattens every `Phase`, `Problem`, and `Answer` across a cohort into a single denormalized CSV row.
  - Enriches each student with their **Day-5 ML predicted outcome** (`CachedPredictor.Predict`) and flags whether dynamic adaptive interventions (`numberline_mod` or `weight_mod`) were triggered after Day 5.

#### 3. Azure Table Schema Migration & Data Repair ([`MigrateAzureTableColumn.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs), [`MigrateUserStatesTable.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateUserStatesTable.cs), [`FixAzureTableQuotedDateTime.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/FixAzureTableQuotedDateTime.cs))
- **[`MigrateAzureTableColumn`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs#L13-L215)**: Re-keys all core Azure Tables (`vektorPhases`, `vektorPhaseStatistics`, `vektorTrainingDays`, `vektorUserLogs`, `vektorUserStates`, `vektorTrainings`) when changing entity key schemes (e.g., replacing phonetic `MnemoJapanese` keys with `AzureTableConfig.IdToKey` 6-digit zero-padded IDs).
  - Stages entities into `{TableName}Tmp`, deletes and recreates the source table, and batches writes (`TableTransactionAction` in chunks of 99 per `PartitionKey`).
  - Explicitly handles Azure Table Storage's eventual-consistency deletion delay (`TableErrorCode.TableBeingDeleted`) using an exponential backoff loop ($1000 \times 1.3^i\text{ ms}$).
- **[`MigrateUserStatesTable`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateUserStatesTable.cs#L10-L43)**: Reads legacy user state rows stored via `AzureTableHelpers.GetLongString` (`Data` column chunking) and migrates them into the modern `AzureTableUserGeneratedDataRepositoryProvider` (`ExpandableTableEntityConverter`).
- **[`FixAzureTableQuotedDateTime`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/FixAzureTableQuotedDateTime.cs#L11-L97)**: Scans Azure Tables for `DateTime` or `DateTimeOffset` properties that were accidentally serialized as literal quoted strings (e.g., `"\"2023-05-01T...\""` or `"\"null\""`), parses the inner ISO timestamp, and updates the entities in batches.

#### 4. Live Fleet Operations & Bulk Onboarding ([`BatchCreateUsers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchCreateUsers.cs), [`BatchMail.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchMail.cs), [`TrainingMod.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs), [`TrainingDataCopier.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingDataCopier.cs), [`ExportTrainings.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ExportTrainings.cs))
- **[`BatchCreateUsers`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchCreateUsers.cs#L13-L237) & [`BatchMail`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchMail.cs#L12-L120)**: Automates school rollouts. Generates random pronounceable/alphanumeric passwords, provisions `UserWithState` teacher accounts with pre-allocated student trainings, persists local recovery logs (`createdUsers.json`, `Sent-{timestamp}.json`), and dispatches personalized HTML/plaintext invitations via `EmailServices.GmailService` using the `"Vektor invitation"` Gmail Draft template (`{email}`, `{password}`, `{createdGroups}`).
- **[`TrainingMod`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs#L14-L202)**: Provides live support utilities:
  - [`ExtractTrainingsFromText`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs#L120-L154): Uses a dynamically constructed regex of all `MnemoJapanese` syllables to scrape 5-syllable student usernames out of unstructured teacher support emails.
  - [`ModifyTimeSpent`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs#L156-L201): Resets or rescales `customData.weights` and `medalCount` inside a student's `UserGeneratedState` while adjusting `TrainingSettings.timeLimits`.
  - [`AddTrainingUsername`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs#L76-L108): Reconstructs missing `Training.Username` fields by scanning raw `vektorUserLogs` sink entries for `StartedTraining` events or matching `UserTest` password hashes.
- **[`TrainingDataCopier`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingDataCopier.cs#L12-L86)**: Deep-clones (`Force.DeepCloner`) a filtered subset of `Phase` records from a source training ID onto a target training ID, recalculates `PhaseStatistics` and `TrainingDayAccount`, and synchronizes `UserGeneratedState.exercise_stats.trainingDay`.

---

## 3. ASP.NET & C# Implementation Details

### Bootstrapping `ProblemSourceModule` Without a Web Host
Because `ProblemSource` registers its services via `ProblemSourceModule.ConfigureServices` and initializes singleton hooks via `IApplicationBuilder`, [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L20-L71) implements a minimal shim (`class App : IApplicationBuilder`) around a standard `ServiceCollection`:
```csharp
var services = new ServiceCollection();
var config = AddConfiguration(services, "C:\\temp\\logs");
ProblemSourceModule.ConfigureServices(services, config);
var sp = services.BuildServiceProvider();
var app = new App(sp);
ProblemSourceModule.ConfigureApp(app, null);
```
This allows CLI scripts to resolve `ITrainingRepository`, `IUserRepository`, `IAggregationService`, and `TypedConfiguration` identically to the production ASP.NET Core web host.

### Production Safety Gate in `Program.cs`
Because `Tools` executes destructive or bulk-mutating operations directly against configured storage accounts, [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L31-L40) inspects the `TypedConfiguration` connection string at startup and forces an interactive confirmation if it detects a non-local Azure endpoint:
```csharp
var storageConnStr = sp.GetRequiredService<TypedConfiguration>().AzureTable.ConnectionString;
var isLocal = storageConnStr.Contains("127.0.0.1") || storageConnStr.Contains("UseDevelopmentStorage=true");
Console.WriteLine($"Using Local storage: {isLocal}. Press any key to continue");
Console.ReadKey();
```

### Dynamic ML.NET Pipeline Construction
In [`MLDynamic.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs#L131-L157), the training pipeline dynamically adapts to either regression or multi-class classification based on `ExperimentTypes`:
- For multi-class classification, it automatically prepends `mlContext.Transforms.Conversion.MapValueToKey(labelColumn)` and appends `MapKeyToValue("PredictedLabel")` so string or integer class labels map cleanly through ML.NET's key-type system.
- When evaluating feature importance (`EvaluateRegressionPFI`), it locates the last `ITransformer` in the AutoML best-run `EstimatorChain` via reflection (`lastTransformer.GetType().GetProperty("Model")?.GetValue(lastTransformer) as ISingleFeaturePredictionTransformer<object>`) to pass the underlying prediction transformer into `mlContext.Regression.PermutationFeatureImportance`.

---

## 4. Azure Deployment & Cloud Architecture

### Local-to-Cloud Operational Model
`Tools` is **not deployed to Azure**; it runs locally on an engineer's workstation and authenticates out-of-band against cloud resources using local secret files:
1. **Azure Table Storage (`Azure.Data.Tables`)**: Configured via `ProblemSource/TrainingApi/secrets.json` (loaded via `AddJsonFile(..., "secrets.json")`). Used for reading/writing student telemetry, running table migrations, and publishing `norm_*` training summaries.
2. **Azure OpenAI (`Common.LLM.AzureOpenAIRESTService`)**: Configured via user secrets (`UserSecretsId: 65fb4b84-8f03-4fb1-a755-82428561997c`). Invoked in [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L43-L61) using deployment `"gpt-5-mini"` to test `AiCoachAnalyzer` prompts against historical student trainings.
3. **Google Workspace / Gmail API (`EmailServices.GmailService`)**: Loaded from `C:\ work\vektor\secrets\client_secret.json` to dispatch bulk teacher onboarding emails.
4. **Legacy SQL Server (`OldDbAdapter`)**: Connected via `Server=localhost;Database=problem_source;Trusted_Connection=True;` for offline ML feature extraction.

### Azure Table Storage Batching & Throttling Patterns
- **Partition-Scoped Atomic Batches**: Both [`MigrateAzureTableColumn`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs#L95-L106) and [`FixAzureTableQuotedDateTime`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/FixAzureTableQuotedDateTime.cs#L76-L91) group `TableTransactionAction` items by `PartitionKey` and chunk them into batches of **99 entities** (staying safely under Azure Table Storage's hard limit of 100 operations / 4 MB per transaction batch).
- **Handling Asynchronous Table Deletion (`TableBeingDeleted`)**: When dropping and recreating an Azure Table in [`MigrateAzureTableColumn.CopyTable`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs#L156-L185), Azure garbage-collects the table asynchronously for 30–60+ seconds. The tool catches `RequestFailedException` where `ErrorCode == TableErrorCode.TableBeingDeleted` and retries with exponential backoff (`1000 * Math.Pow(1.3, i)` ms) up to 20 times.

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Unstructured Scratchpad Entry Point (`Program.cs`) & Production Risk**
> [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L20-L246) is a 240-line scratchpad of commented-out code blocks and `if (true) { ... return; }` early-exit branches. Running `dotnet run` executes whichever block happens to be uncommented at the top of `Main`, against whichever storage account is currently active in `ProblemSource/TrainingApi/secrets.json`.
> - **Recommendation**: Refactor `Program.cs` using **`System.CommandLine`** or **`Spectre.Console.Cli`** into explicit, named subcommands (e.g., `tools ml-train`, `tools generate-norms`, `tools export-ki`, `tools provision-users --dry-run`) with mandatory `--environment <local|prod>` flags.

> [!WARNING]
> **Hardcoded Local Developer Paths Across Multiple Utilities**
> Almost every utility hardcodes absolute Windows file paths belonging to specific developer machines:
> - `C:\work\vektor\...` and `C:\temp\...` in [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L22), [`BatchCreateUsers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchCreateUsers.cs#L20), [`BatchMail.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchMail.cs#L43), [`ExportTrainings.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ExportTrainings.cs#L24), [`TrainingStatsTools.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs#L180), and [`OldDbMLFeatures.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs#L23).
> - `C:\proj\vektor\ProblemSource\...` in [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L80).
> - `C:\Users\admin\Downloads\...` in [`ClientUtils.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ClientUtils.cs#L15).
> - **Recommendation**: Bind all input/output directories and secret file paths through `IConfiguration` or CLI options, defaulting to relative workspace paths (`Path.Combine(AppContext.BaseDirectory, ...)`).

> [!WARNING]
> **Data-Leakage & Train/Test Split Caveats in `OldDbMLFeatures`**
> In [`OldDbMLFeatures.TrainRegModel`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs#L279-L300):
> 1. When `fracTrain = 1.0` (the default passed in `FullFlow()`), the model is trained on 100% of `AllTrainings.csv`, and `GenerateAccuracyTable` then evaluates predictions on that exact same training set (`CreatePredictor(mlContext, result.Model)` over `allRows`), which reports **in-sample training accuracy** rather than held-out generalization accuracy (especially for tree ensembles like `FastTree`/`LightGBM`).
> 2. When `fracTrain < 1.0`, the split is performed via `GetPseudoRandomIndices` using a deterministic modular stride (`(i * 19) % count`), which does not group by school/classroom if consecutive IDs belong to the same cohort.
> - **Recommendation**: Always evaluate `GenerateAccuracyTable` using out-of-fold predictions from `mlContext.Regression.CrossValidate` or a strict held-out test split (`mlContext.Data.TrainTestSplit` with `samplingKeyColumnName` set to school/teacher group).

> [!NOTE]
> **Deprecated `System.Data.SqlClient` Reference**
> [`Tools.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Tools.csproj#L19) references the legacy `System.Data.SqlClient` (`4.8.6`) package alongside `Microsoft.EntityFrameworkCore.SqlServer`. Upgrading to `Microsoft.Data.SqlClient` aligns with `.NET 8.0` security and connection-pooling improvements.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs) | [`Program`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L18-L247) / [`App`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/Program.cs#L249-L265) | CLI entry point, storage safety gate, DI bootstrap (`IApplicationBuilder` shim), and task runner including `AiCoachAnalyzer` testing. | `ProblemSourceModule`, `AzureOpenAIRESTService`, `AiCoachAnalyzer` |
| [`MLDynamic.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs) | [`MLDynamic`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MLDynamic.cs#L15-L214) | Wraps `Microsoft.ML.AutoML` for regression and multi-class classification, 4-fold CV, and Permutation Feature Importance (PFI). | `Microsoft.ML`, `Microsoft.ML.AutoML`, `ML.Helpers.ColumnInfo` |
| [`OldDbMLFeatures.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs) | [`OldDbMLFeatures`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/OldDbMLFeatures.cs#L19-L361) | Extracts Day 1–5 features and Day 33–36 targets from `OldDb`, trains `JuliaMLModel_Reg.zip`, and builds decile accuracy matrices. | `OldDbContext`, `FeaturesFromTrainingRecord`, `MLDynamic`, `MLDynamicPredict` |
| [`TrainingNormCreator.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingNormCreator.cs) | [`TrainingNormCreator`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingNormCreator.cs#L11-L263) | Computes longitudinal age-bracketed mean (`norm_{Age}`) and standard deviation (`norm_{Age}_stddev`) summaries after $2\sigma$ outlier removal. | `ITrainingRepository`, `IBatchDataContract`, `StatisticsExtensions` |
| [`TrainingStatsTools.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs) | [`TrainingStatsTools`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs#L15-L343) / [`CachedPredictor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingStatsTools.cs#L322-L342) | Cohort analytics and Karolinska Institutet (`ExportTrainingsKIFormat`) trial-by-trial CSV exporter enriched with Day-5 ML predictions. | `ITrainingRepository`, `MLDynamicPredict`, `FeaturesFromTrainingRecord` |
| [`BatchCreateUsers.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchCreateUsers.cs) | [`BatchCreateUsers`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchCreateUsers.cs#L13-L237) | Bulk teacher provisioning (`CreateAndEmail`, `ResetPasswordAndEmail`), password generation, and chunked email dispatch (100/batch). | `IUserRepository`, `TrainingService`, `BatchMail` |
| [`BatchMail.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchMail.cs) | [`BatchMail`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/BatchMail.cs#L12-L120) | Loads `"Vektor invitation"` Gmail draft template, substitutes `{email}`/`{password}`/`{createdGroups}`, and sends via `GmailService`. | `EmailServices.GmailService` |
| [`TrainingMod.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs) | [`TrainingMod`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingMod.cs#L14-L202) | Live operational fixes: regex extraction of `MnemoJapanese` usernames, moving trainings between groups, resetting weights/medals, and recovering usernames from logs. | `ITrainingRepository`, `IUserRepository`, `AzureTableLogReaderService`, `MnemoJapanese` |
| [`TrainingDataCopier.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingDataCopier.cs) | [`TrainingDataCopier`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TrainingDataCopier.cs#L12-L86) | Deep-clones (`Force.DeepCloner`) filtered `Phase` records from a source training to a destination training and recalculates summaries. | `IBatchDataContract`, `IUserGeneratedDataRepositoryProvider`, `AggregationService` |
| [`ExportTrainings.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ExportTrainings.cs) | [`ExportTrainings`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ExportTrainings.cs#L14-L143) | Full JSON snapshot export and import of `Training`, `TrainingSummary`, `TrainingDayAccount`, `PhaseStatistics`, `Phase`, and `UserState`. | `ITrainingRepository`, `IBatchDataContract`, `Newtonsoft.Json` |
| [`MigrateAzureTableColumn.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs) | [`MigrateAzureTableColumn`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateAzureTableColumn.cs#L13-L215) | Re-keys Azure Tables from phonetic `MnemoJapanese` keys to 6-digit padded integer keys (`IdToKey`) with `TableBeingDeleted` retry logic. | `ITableClientFactory`, `Azure.Data.Tables`, `MnemoJapanese` |
| [`MigrateUserStatesTable.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateUserStatesTable.cs) | [`MigrateUserStatesTable`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/MigrateUserStatesTable.cs#L10-L43) | Migrates legacy 32KB-chunked `AzureTableHelpers.GetLongString` user states into `AzureTableUserGeneratedDataRepositoryProvider`. | `ITableClientFactory`, `AzureTableHelpers`, `AzureTableUserGeneratedDataRepositoryProvider` |
| [`FixAzureTableQuotedDateTime.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/FixAzureTableQuotedDateTime.cs) | [`FixAzureTableQuotedDateTime`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/FixAzureTableQuotedDateTime.cs#L11-L97) | Scans Azure Tables for `DateTime`/`DateTimeOffset` properties stored with literal surrounding quotes (`"..."`) and repairs them in batches. | `ITableClientFactory`, `Azure.Data.Tables` |
| [`TeacherOverview.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TeacherOverview.cs) | [`TeacherOverview`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/TeacherOverview.cs#L8-L35) | Groups teacher accounts by email domain to identify active municipalities/schools ($\ge 3$ teachers and $> 10$ student trainings). | `IUserRepository`, `ITrainingRepository` |
| [`ClientUtils.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ClientUtils.cs) | [`ClientUtils`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Tools/ClientUtils.cs#L11-L162) | Parses TSV exports of Non-Verbal Reasoning (`LevelDefinitionsSO`, `LevelDefinitionsRP`) exercises into strongly-typed JSON arrays for the game client. | `Common.IEnumerableExtensions.ReadAsCsv`, `System.Text.Json` |

---

Ready for the next `repomix` XML context file—or let me know if we have covered all sub-directories and you would like to synthesize the top-level **Main `README.md`**!