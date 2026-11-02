Viewed Organization.Tests.csproj:1-26

I have analyzed `Organization.Tests_context.xml` and [`Organization.Tests.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/Organization.Tests.csproj). Below is the complete, structured `README.md` for the `Organization.Tests` project (`Organization.Tests/Organization.Tests.csproj`), designed for both human developers and AI agents.

---

# `Organization.Tests` — Domain Graph Benchmarks, Roslyn SQL Transpiler Verification & Swedish School Registry Importer

## 1. What and Why (Executive Summary)

### What
`Organization.Tests` is an xUnit test and data-ingestion prototyping suite (`TargetFramework: net9.0`, `IsPackable: false`) that validates the [`Organization`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Organization.csproj) domain library. It uses **xUnit**, **Shouldly** assertions, **Newtonsoft.Json**, and **ClosedXML** across three distinct test classes:
1. **Organizational Graph & Repository Verification ([`UnitTest1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs))**: Exercises the dual-model persistence lifecycle (`RepositoryService`, `DocumentStore`, `StoreRefresh`), verifies bidirectional graph wiring (`School` $\leftrightarrow$ `Class` $\leftrightarrow$ `ClassTeacher` / `ClassStudent` $\leftrightarrow$ `Assignment`), and benchmarks in-memory graph traversal across **1,000 schools, 10,000 classrooms, 10,000 teachers, and 300,000 student assignments**.
2. **Roslyn Boolean-to-SQL Transpiler Tests ([`TagQueryRenderTests.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs))**: Verifies [`BooleanExpressionTree`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs) and [`SqlGroupExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L107-L197), testing legacy SQL-like boolean syntax normalization (`AND` $\rightarrow$ `&&`, `OR` $\rightarrow$ `||`, `'...'` $\rightarrow$ `"..."`) and validating the generated `SELECT DISTINCT account_id FROM accounts_groups WHERE ...` SQL output for geographic and institutional group tags (e.g., `'_country SE' && '_muni Sollentuna' && '_school Rösjöskolan'`).
3. **Swedish National School Registry (`Skolenhetsregistret`) Excel Importer ([`ReadExcel.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs))**: Tests `Newtonsoft.Json` deserialization of `internal` constructors and C# `init` properties, and implements a `ClosedXML` parser for Sweden's official **Skolverket `Skolenhetsregistret`** `.xlsx` workbook—extracting all 6 statutory Swedish school forms (`Grundskola`, `Grundsärskola`, `Sameskola`, `Specialskola`, `Gymnasieskola`, `Gymnasiesärskola`), grade levels (`FKLASS`, `ÅR1`–`ÅR9`), high-school national programs, municipality/county codes, and `SKOLENHETSKOD` identifiers into polymorphic JSON (`BasicSchool` / `Highschool`).

### Why
- **Scale & Access-Control Validation at Swedish National Scale**: Sweden has roughly 4,800 compulsory schools (`Grundskola`) and 1,300 upper-secondary schools (`Gymnasieskola`). `UnitTest1.Test1` simulates 1,000 schools (300,000 students) in memory to prove that evaluating `HasPersonReadAccess(Person, Assignment)` via `PersonRole.ConnectedRoles()` is both functionally isolated (a teacher can read their own students' assignments but never another classroom's) and fast enough for real-time authorization checks.
- **Bridging Flat Group Tags with Relational/Hierarchical Queries**: In the legacy Vektor database, organizational hierarchy was encoded using flat tag naming conventions (`_country SE`, `_muni Sollentuna`, `_school Rösjöskolan`, `Teacher 77`). `TagQueryRenderTests` verifies that legacy boolean tag filters can be deterministically transpiled into SQL subqueries via Roslyn.
- **Seeding the Domain Graph from Official Skolverket Data**: Rather than manually entering Swedish municipalities and schools, `ReadExcel.ReadSchools` serves as the ETL prototype for ingesting the official Swedish National Agency for Education (*Skolverket*) registry (`Skolenhetsregistret`) directly into strongly-typed C# models.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
Organization.Tests/
├── Organization.Tests.csproj        # .NET 9.0 xUnit test project (ClosedXML, Shouldly, Newtonsoft.Json)
├── Usings.cs                        # Global using Xunit;
├── UnitTest1.cs                     # Repository CRUD/hydration tests + 300,000-student graph & RBAC benchmark
├── TagQueryRenderTests.cs           # Roslyn AST -> SQL renderer tests & SimpleExpressionRenderer harness
└── ReadExcel.cs                     # Skolenhetsregistret .xlsx -> JSON ETL parser & Newtonsoft init/ctor tests
```

### Verification & Data Flow Architecture

```mermaid
flowchart LR
    subgraph UnitTests["UnitTest1.cs (Graph & Repo Verification)"]
        DS["DocumentStore<br/>(In-Memory KV)"]
        RS["RepositoryService<br/>(Schools / Classes / Students)"]
        Perf["300k-Student Benchmark<br/>(1,000 Schools × 10 Classes × 30 Students)"]
        RBAC["HasPersonReadAccess()<br/>(ConnectedRoles() >= RoleQualifier.Read)"]
        DS <--> RS
        Perf --> RBAC
    end

    subgraph RoslynTests["TagQueryRenderTests.cs (Cohort Query DSL)"]
        Legacy["Legacy Tag Filter<br/>'Teacher 77' && '_muni Sollentuna'"]
        Norm["Syntax Normalizer<br/>(' -> \", AND -> &&, OR -> ||)"]
        AST["BooleanExpressionTree<br/>(Roslyn CSharpSyntaxTree)"]
        SQL["SqlGroupExpressionRenderer<br/>(SELECT DISTINCT account_id ...)"]
        Legacy --> Norm --> AST --> SQL
    end

    subgraph SkolverketETL["ReadExcel.cs (Skolenhetsregistret Importer)"]
        XLSX[/"Skolenhetsregistret.xlsx<br/>(6 Skolverket Worksheets)"/]
        ClosedXML["ClosedXML Parser<br/>(FKLASS/ÅR1-9 & Program Detection)"]
        Models["Polymorphic SchoolBase<br/>(BasicSchool / Highschool)"]
        JSON[/"Skolenhetsregistret.json<br/>(TypeNameHandling.All)"/]
        XLSX --> ClosedXML --> Models --> JSON
    end
```

### Core Subsystems

#### 1. Graph Persistence & 300k-Student RBAC Benchmark ([`UnitTest1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs))
- **[`TestRepo()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L13-L57)**: Verifies the end-to-end lifecycle of [`RepositoryService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs):
  1. Instantiates `School`, adds a `Class` via `ClassDef`, and adds a `ClassStudent` via `ClassStudentDef`.
  2. Persists `School` and `Class` into `DocumentStore` (`store.GetValues().Count().ShouldBe(2)` across 2 distinct document `Type` names).
  3. Instantiates a fresh `RepositoryService(store)` (`rs2`), verifies its cache starts empty, invokes `rs2.Init()` to hydrate from `DocumentStore`, and asserts that `rs2.Schools.Query().First().Classes.Count` is `1`.
  4. Deletes the `Class` document from `store` and calls `rs2.Refresh(new[] { toDelete.Id })` to verify cache eviction.
- **[`Test1()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L60-L100)**: Stress-tests the in-memory object graph:
  - Generates `1,000` schools $\times$ `10` classes $\times$ `30` students = **300,000 `ClassStudent` roles and 300,000 `Assignment` instances** using [`CreateSchool`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L134-L154) and times each phase with [`GetAndMeasure`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L123-L132) (`Stopwatch`).
  - Defines the canonical role-based access control predicate `HasPersonReadAccess(Person p, Assignment t)`:
    ```csharp
    bool HasPersonReadAccess(Person p, Assignment t)
    {
        return p.Roles.SelectMany(o => o.ConnectedRoles())
            .Where(o => o.Qualifier >= RoleQualifier.Read)
            .Select(o => o.Role)
            .OfType<IHasOwnAssignments>()
            .Any(o => o.AssignmentsCollection.Contains(t));
    }
    ```
  - Verifies that `teacherPersonA` has read access to their own student's assignment (`true`) and does **not** have read access to a student assignment in the last school (`false`).

#### 2. Roslyn Cohort Query Transpiler Tests ([`TagQueryRenderTests.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs))
- **[`BooleanExpressionToSql`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L8-L25) & [`RenderSqlExpression`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L27-L43)**:
  - Normalizes legacy SQL-like filter strings (`convertFromOldFormat = true`) into valid C# expressions by converting single quotes to double quotes (`'` $\rightarrow$ `"`), `AND` $\rightarrow$ `&&`, `OR` $\rightarrow$ `||`, and `NOT` $\rightarrow$ `!`.
  - Tests integer group ID disjunctions (`1 || 2`), parenthesized mixed expressions (`414 AND (438 OR 439)`), and hierarchical Swedish school tag conjunctions (`'Teacher 77' && '_country SE' && '_muni Sollentuna' && '_school Rösjöskolan'`).
- **[`SimpleExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L53-L96)**: A lightweight subclass of `BooleanExpressionTree.ExpressionRenderer` that renders compact `aa IN (414) AND ( aa IN (438) OR aa IN (439) )` clauses to test AST traversal independently of SQL table names.

#### 3. Swedish National School Registry (`Skolenhetsregistret`) Parser ([`ReadExcel.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs))
- **Encapsulation-Friendly JSON Serialization Tests ([`DeserializeWithInit`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L12-L24) & [`DeserializeWithConstructor`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L26-L44))**: Verifies that `Newtonsoft.Json` can round-trip domain classes with `internal` constructors using either C# 9 `init` properties (`ClassWithInit`) or `[JsonConstructor]` (`ClassWithReadOnlyAndConstructor`).
- **[`ReadSchools()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L46-L157)**: Parses Skolverket's multi-sheet Excel dump (`Skolenhetsregistret_20220818.xlsx`) via `ClosedXML.Excel.XLWorkbook`:
  - Maps the 6 official Swedish school worksheets to `SchoolType`:
    - Compulsory level (`BasicSchool`): `"Grundskola"` (`School`), `"Grundsärskola"` (`Irregular`), `"Sameskola"` (`Sami`), `"Specialskola"` (`Special`). Extracts offered grade years (`Years: List<int>`) by scanning columns `FKLASS` (mapped to grade `0`) and `ÅR1`–`ÅR9` for `"J"` (*Ja*).
    - Upper-secondary level (`Highschool`): `"Gymnasieskola"` (`Highschool`), `"Gymnasiesärskola"` (`HighschoolIrregular`). Dynamically discovers national program columns by sampling rows 2–9 for columns containing exclusively `"J"` / `"N"` flags and records active programs (`Programs: List<string>`).
  - Extracts institutional metadata: `HUVUDMANNATYP` (`Form`), `KOMMUNNAMN` (`Municipality`), `LÄNSNAMN` (`Region`), `SKOLENHETSKOD` (`SchoolUnitId`), `ORGANISATIONSNR` (`OrganisationId`), `SKOLENHETENS NAMN` (`Name`), `INRIKTNING` (`PedagogyType`), and `REKTORS NAMN` (`headmasterName`).
  - Caches the parsed polymorphic list to `Skolenhetsregistret_20220818.json` using `TypeNameHandling.All`.

---

## 3. ASP.NET & C# Implementation Details

### Dynamic Column Discovery in `ClosedXML`
In Skolverket's `Skolenhetsregistret` spreadsheets, upper-secondary (`Gymnasieskola`) sheets contain dozens of national program columns (e.g., *Naturvetenskapsprogrammet*, *Teknikprogrammet*) whose exact column names vary across yearly releases. [`ReadExcel.ReadSchools`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L76-L92) uses a heuristic column-profiling pass over the first 8 data rows (`rowNum = 2..9`): any column whose values across all sampled rows are strictly `"J"` (Yes) or `"N"` (No) is classified as a boolean program-offering column (`candidateColumns`).

### Testing `internal` Domain APIs
Wait—how can [`ReadExcel.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs) and [`UnitTest1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs) test `Organization` types? Note that `Organization` keeps entity constructors (`new Class(school)`, `new Headmaster(school)`) `internal` and exposes `public` definition builders (`ClassDef`, `ClassTeacherDef`, `ClassStudentDef`). Where `Headmaster` is referenced in [`ReadExcel.cs` line 143](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L143), `//var headmasterPerson = new Person(new Headmaster(school));` is commented out because `Headmaster`'s constructor is `internal` to `Organization` and lacks a public `HeadmasterDef` factory or `[InternalsVisibleTo("Organization.Tests")]`.

---

## 4. Azure Deployment & Cloud Architecture

### CI/CD Test Execution Role
`Organization.Tests` is a pure unit/integration test project (`<IsPackable>false</IsPackable>`) that runs in CI/CD pipelines (`dotnet test`) with zero cloud dependencies:
- **`UnitTest1`** and **`TagQueryRenderTests`** execute completely in-memory (`DocumentStore`) in milliseconds.
- **`ReadExcel.ReadSchools`** is decorated with `[Fact(Skip = "missing local files")]` so CI builds do not fail when the local `Skolenhetsregistret_20220818.xlsx` file is absent.

---

## 5. Mentor Architecture & Code Quality Review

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

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`UnitTest1.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs) | [`UnitTest1`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/UnitTest1.cs#L10-L155) (`TestRepo`, `Test1`, `Test2`) | Tests `RepositoryService` persistence/refresh and benchmarks `ConnectedRoles()` access control across 1,000 schools (300,000 students). | `RepositoryService`, `DocumentStore`, `School`, `Class`, `Person`, `Shouldly` |
| [`TagQueryRenderTests.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs) | [`TagQueryRenderTests`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L6-L97) / [`SimpleExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/TagQueryRenderTests.cs#L53-L96) | Validates `BooleanExpressionTree.ParseAndRender` and `SqlGroupExpressionRenderer` with legacy tag-query syntax normalization. | `BooleanExpressionTree`, `SqlGroupExpressionRenderer`, `Shouldly` |
| [`ReadExcel.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs) | [`ReadExcel`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L10-L214) / [`SchoolBase`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L170-L192) / [`BasicSchool`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L193-L196) / [`Highschool`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/ReadExcel.cs#L198-L201) | Parses Skolverket's `Skolenhetsregistret` Excel workbook into `BasicSchool` and `Highschool` records; tests `Newtonsoft.Json` `init`/`[JsonConstructor]` support. | `ClosedXML.Excel`, `Newtonsoft.Json`, `Shouldly` |
| [`Usings.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization.Tests/Usings.cs) | `global using Xunit;` | Global xUnit namespace import for all test files. | `xunit` |

---

Ready for the next `repomix` XML context file—or let me know if you'd like to proceed with any remaining test projects or the overarching **Main `README.md`**!