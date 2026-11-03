# Issues and notes per directory


## Common (from Common README)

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


## Common.Web (from Common README)

> [!CAUTION]
> **RowKey Collision Risk & Redundant `CreateIfNotExistsAsync()` on Every Log Write in `AzureTableLogSink`**
> Look at [`AzureTableLogSink.Log`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/Services/AzureTableLogSink.cs#L16-L30):
> ```csharp
> if (!inited)
> {
>     await client.CreateIfNotExistsAsync();
>     inited = true;
> }
> var entity = new TableEntity(uuid, ((long)(DateTime.UtcNow - new DateTime(1970, 1, 1, 0, 0, 0, 0, DateTimeKind.Utc)).TotalMilliseconds).ToString());
> AzureTableHelpers.SetLongString(entity, System.Text.Json.JsonSerializer.Serialize(data));
>
> await client.CreateIfNotExistsAsync(); // <-- Called AGAIN on every single Log() call!
> await client.AddEntityAsync(entity);
> ```
> 1. **Double `CreateIfNotExistsAsync()` Call**: Line 28 calls `await client.CreateIfNotExistsAsync()` unconditionally outside the `if (!inited)` block, doubling the number of HTTP round-trips to Azure Table Storage on every single log write!
> 2. **Millisecond `RowKey` Collision (`409 EntityAlreadyExists`)**: Because `RowKey` is millisecond-resolution Unix epoch time and `AddEntityAsync` (not `UpsertEntityAsync`) is used, if the same `uuid` emits two log events within the same millisecond, `AddEntityAsync` throws `RequestFailedException (409 EntityAlreadyExists)`.
> - **Recommendation**: Remove the second `CreateIfNotExistsAsync()` on line 28, and append a short uniqueness suffix to `RowKey` (e.g., `$"{DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()}_{Guid.NewGuid():N}"`) or use `UpsertEntityAsync`.

> [!WARNING]
> **Request Stream Disposal Bug in `HttpRequestExtensions.ReadBodyAsStringAsync`**
> In [`ProcessingMiddlewareExtensions.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/ProcessingMiddlewareExtensions.cs#L13-L26):
> ```csharp
> using (var stream = new StreamReader(reqBody))
> {
>     return await stream.ReadToEndAsync();
> }
> ```
> Wrapping `request.Body` in `using (var stream = new StreamReader(reqBody))` without passing `leaveOpen: true` **disposes the underlying `HttpContext.Request.Body` stream** when the `using` block exits! Furthermore, in ASP.NET Core, `request.Body.CanSeek` is `false` by default unless `request.EnableBuffering()` is called first. If `SinkProcessingMiddleware` reads `request.Body` and then invokes `await next.Invoke(context)`, any downstream middleware attempting to read `request.Body` will read an empty/disposed stream.
> - **Recommendation**: Call `request.EnableBuffering();`, pass `leaveOpen: true` to `new StreamReader(reqBody, Encoding.UTF8, detectEncodingFromByteOrderMarks: true, bufferSize: 1024, leaveOpen: true)`, and reset `reqBody.Position = 0;` after reading.

> [!WARNING]
> **Fragile `!o.PropertyType.IsSealed` Heuristic in `TypedConfiguration.RecurseBind`**
> In [`TypedConfiguration.cs` line 41](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common.Web/TypedConfiguration.cs#L41):
> - If a configuration class contains a `List<string>` or `Dictionary<string, string>` property, `List<T>` and `Dictionary<TKey, TValue>` are **not sealed** (`IsSealed == false`)! `RecurseBind` will register `List<string>` as a singleton in DI and recursively reflect over `List<string>.Capacity` and `Count`.
> - Conversely, if a developer marks a nested config class `public sealed class AzureTableConfig`, `RecurseBind` will skip it entirely!
> - **Recommendation**: Replace `!o.PropertyType.IsSealed` with `o.PropertyType.IsClass && o.PropertyType != typeof(string) && !typeof(System.Collections.IEnumerable).IsAssignableFrom(o.PropertyType)`.


## Email Services

> [!CAUTION]
> **Base64 Padding Bug in `Base64UrlDecode` (`FormatException` on Draft Templates)**
> Look closely at [`Base64UrlDecode`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L158-L164):
> ```csharp
> private static string Base64UrlDecode(string input)
> {
>     input = input
>         .Replace('-', '+')
>         .Replace('_', '/');
>     return System.Text.Encoding.UTF8.GetString(Convert.FromBase64String(input));
> }
> ```
> Gmail's API returns Base64Url-encoded `part.Body.Data` **without trailing `=` padding characters**. However, .NET's `Convert.FromBase64String(input)` strictly requires the string length to be a multiple of 4 (`input.Length % 4 == 0`); if the draft body's Base64 length has remainder 2 or 3, `Convert.FromBase64String` throws `System.FormatException: The input is not a valid Base-64 string`!
> - **Recommendation**: Pad `input` before decoding (`input = input.PadRight(input.Length + (4 - input.Length % 4) % 4, '=');`), or use `Microsoft.AspNetCore.WebUtilities.WebEncoders.Base64UrlDecode(input)`.

> [!WARNING]
> **Stale Token Bug in `CreateCredential()` & Sync-Over-Async Blocking**
> 1. **Fallthrough When Cached Token Is Still Valid**: In [`CreateCredential()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L30-L45):
>    ```csharp
>    if (userCredential != null)
>    {
>        if (userCredential.Token.ExpiresInSeconds.HasValue == false)
>            return userCredential;
>        else
>        {
>            if (DateTime.UtcNow > userCredential.Token.IssuedUtc.AddSeconds(userCredential.Token.ExpiresInSeconds.Value))
>            {
>                var success = userCredential.RefreshTokenAsync(CancellationToken.None).Result;
>                if (success) return userCredential;
>            }
>        }
>    }
>    ```
>    When `userCredential != null` and `ExpiresInSeconds.HasValue == true` and the token is **not** expired (`DateTime.UtcNow <= IssuedUtc + ExpiresInSeconds`), the `if` branch does not return `userCredential`! Instead, execution falls through and re-runs `GoogleWebAuthorizationBroker.AuthorizeAsync(...)` on every single email sent.
> 2. **Sync-Over-Async (`.Result` and `.Execute()`)**: `CreateCredential()` blocks on `.Result`, and `SendEmail()` calls synchronous `.Execute()` instead of `await service.Users.Messages.Send(msg, MeUser).ExecuteAsync()`.
> - **Recommendation**: Use `userCredential.Token.IsStale` (built into `Google.Apis.Auth.OAuth2`) and return `userCredential` immediately when `!userCredential.Token.IsStale`, and convert `CreateCredential` and `SendEmail` to `async`/`await`.

> [!WARNING]
> **Missing Closing MIME Boundary Delimiter (`--{boundary}--`) & Omitted `Bcc`/`CC` Headers in `CreateMimeMessage`**
> 1. In RFC 2046 §5.1.1, the final boundary of a `multipart/alternative` message must end with two trailing hyphens (`--{boundary}--`), whereas [`CreateMimeBody`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L92) emits `--{boundary}`.
> 2. While [`CreateFrom`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L236-L237) reads `Bcc` and `Cc` headers from Gmail Drafts into `MailMessage`, [`CreateMimeMessage`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L113-L118) only writes `From:`, `To:`, and `Subject:`—silently dropping any `CC` or `Bcc` recipients when sending!


## ML.AzureFunction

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


## ML.Helpers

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


## MLTools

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


## Organization

> [!CAUTION]
> **SQL Injection Vulnerability in `SqlGroupExpressionRenderer`**
> In [`BooleanExpressionTree.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L123-L124), `SqlGroupExpressionRenderer` interpolates user/identifier tokens directly into raw SQL strings:
> ```csharp
> private string GroupNamePredicate(string groupName) =>
>     string.Format(baseQuery, $"{m2mTable.GroupIdColumnName} IN (SELECT {groupTable.IdColumnName} FROM {groupTable.TableName} WHERE {groupTable.NameColumnName} = '{groupName}')");
> ```
> If `ParseAndRender` is fed untrusted input containing a string literal like `"\"a') OR 1=1 --\""`, the single quote breaks out of the SQL string literal.
> - **Recommendation**: Have `SqlGroupExpressionRenderer` emit parameterized SQL placeholders (`@p0`, `@p1`) along with a `Dictionary<string, object>` parameter bag, or at minimum escape single quotes (`groupName.Replace("'", "''")`) and validate numeric tokens with `int.TryParse`.

> [!WARNING]
> **Incomplete Graph Rehydration & Orphaned References on Delete**
> 1. **Lost `Person` and `Assignments` on Deserialization**: In [`ClassStudent.Serialized.ToBusinessObject`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs#L61-L67), deserialization instantiates a brand-new `new Person()` instead of resolving `Guid Person` from a `Person` repository, and `Assignments` is commented out in `FromInstance`.
> 2. **Orphaned References on `StoreRefresh` Deletion**: As noted by the author's own `TODO` in [`BusinessClassRepositoryOfT.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/BusinessClassRepositoryOfT.cs#L39-L41), when a `Class` or `ClassStudent` is removed from `cache` during `StoreRefresh`, it is **not** removed from its parent `School.Classes` or `Class.Students` collection, leaving dangling references in the in-memory graph.
> 3. **Duplicate Child Addition on Repeated `StoreRefresh`**: Calling `StoreRefresh` on an already-loaded `Class.Serialized` calls `repos.Schools.Get(School).Classes.Add(def)`, which appends a **second** `Class` instance to `School.Classes` because `ReferenceAddingCollectionFromDefinition` uses a backing `List<TChild>` without deduplicating by `Id`.

> [!WARNING]
> **Unimplemented `GetValues(IEnumerable<TKey> keys)` Usage in `RepositoryOfT<T>`**
> In [`RepositoryOfT.Get(IEnumerable<Guid> ids)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryOfT.cs#L29-L34):
> ```csharp
> var docs = keyValueStore.GetValues().Where(o => stringIds.Contains(o.Key)).Select(o => o.Value);
> ```
> It calls the parameterless `keyValueStore.GetValues()` (fetching the entire database into memory) instead of calling `keyValueStore.GetValues(stringIds)`, and evaluates `stringIds.Contains(o.Key)` over a lazy `IEnumerable<string>` ($O(N \times M)$ complexity).
> - **Recommendation**: Materialize `var stringIds = ids.Select(o => o.ToString()).ToHashSet();` and delegate directly to `keyValueStore.GetValues(stringIds)`.


## Organization.Test

> [!WARNING]
> **Exposed Bug in Parent-Child Cache Eviction (`UnitTest1.TestRepo` Line 56)**
> Look closely at the last two lines of [`UnitTest1.TestRepo()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L50-L57):
> ```csharp
> var toDelete = rs2.Classes.Query().First();
> store.Delete(toDelete.Id.ToString());
> rs2.Refresh(new[] { toDelete.Id });
>
> rs2.Classes.Query().Count().ShouldBe(0);
> //rs.Schools.Query().First().Classes.Count.ShouldBe(0);
> ```
> That commented-out assertion (`rs2.Schools.Query().First().Classes.Count.ShouldBe(0)`) is a smoking gun: it fails if uncommented because `BusinessClassRepositoryOfT.StoreRefresh` removes `toDelete` from `rs2.Classes.cache`, but leaves `toDelete` attached inside `School.Classes`!
> - **Recommendation**: Uncomment that assertion (fixing `rs` $\rightarrow$ `rs2`) and use it to drive the implementation of inverse-reference cleanup inside `BusinessClassRepositoryOfT.StoreRefresh`.

> [!WARNING]
> **Commented-Out Negation (`!`) Test Cases in `TagQueryRenderTests`**
> In [`TagQueryRenderTests.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L18-L21), all three unary negation test cases are commented out with `"TODO"`:
> ```csharp
> //[InlineData(@"!(1)", "TODO")]
> //[InlineData(@"!1", "TODO")]
> //[InlineData(@"!(1 || 2)", "TODO")]
> ```
> In `SqlGroupExpressionRenderer`, rendering `!1` at the root of a `WHERE` clause produces `SELECT DISTINCT account_id FROM accounts_groups WHERE NOT IN ( account_id IN (...) )`, which is invalid SQL syntax (missing the left-hand column operand `account_id` before `NOT IN`, and nesting a boolean predicate inside `NOT IN (...)` instead of a `SELECT account_id` projection).
> - **Recommendation**: Fix `SqlGroupExpressionRenderer.Render(PrefixUnaryExpressionSyntax)` so unary `!` emits `account_id NOT IN (SELECT account_id FROM accounts_groups WHERE ...)` and re-enable the three `[InlineData]` test cases.

> [!NOTE]
> **Missing `HeadmasterDef` / `InternalsVisibleTo` for `Headmaster` Instantiation**
> In [`ReadExcel.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L143), `new Headmaster(school)` could not be called because `Headmaster`'s constructor is `internal` and, unlike `ClassTeacher` (`ClassTeacherDef`) and `ClassStudent` (`ClassStudentDef`), `Headmaster` has no `HeadmasterDef` factory or `School.Headmasters` collection. Adding `HeadmasterDef` (or `School.Headmaster`) will complete the role hierarchy.


## Plugin Module Base

> [!WARNING]
> **Silent No-Op in `SemVerHelper.AssertClientVersion`**
> [`SemVerHelper.AssertClientVersion`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/SemVerHelper.cs#L5-L12) has its entire body commented out (`//if (trainingPlan.clientRequirements.Version.Min != null ...)`). Any caller invoking `SemVerHelper.AssertClientVersion(...)` expecting incompatible mobile clients to be rejected will silently allow all client versions through.
> - **Recommendation**: Implement version parsing using `System.Version.TryParse` (or `NuGet.Versioning.SemanticVersion`) and throw a typed domain exception (e.g., `ClientVersionNotSupportedException`) when `clientVersion < minVersion` or `clientVersion > maxVersion`.

> [!WARNING]
> **Deprecated `Microsoft.AspNetCore.Http.Abstractions` Package & `.NET 9.0` Target Mismatch**
> 1. [`PluginModuleBase.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/PluginModuleBase/PluginModuleBase.csproj#L8) references the legacy `<PackageReference Include="Microsoft.AspNetCore.Http.Abstractions" />` package (which Microsoft deprecated in .NET 3.0+) instead of `<FrameworkReference Include="Microsoft.AspNetCore.App" />`.
> 2. `PluginModuleBase.csproj` targets `net9.0`, whereas `Common.Web` and `ProblemSource` (which depend on `PluginModuleBase`) target `net8.0`.
> - **Recommendation**: Replace `Microsoft.AspNetCore.Http.Abstractions` with `<FrameworkReference Include="Microsoft.AspNetCore.App" />` and align `<TargetFramework>` across all projects in the solution (or use `Directory.Build.props`).


## Problm Source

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


##