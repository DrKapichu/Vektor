Viewed Organization.csproj:1-11

I have analyzed `Organization_context.xml` and [`Organization.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Organization.csproj). Below is the complete, structured `README.md` for the `Organization` project (`Organization/Organization.csproj`), designed for both human developers and AI agents.

---

# `Organization` — Educational Hierarchy Domain Model, Graph Persistence & Roslyn Group-Query DSL

## 1. What and Why (Executive Summary)

### What
`Organization` is a domain-modeling and query-translation class library (`TargetFramework: net9.0`) that models the institutional hierarchy of schools, classrooms, staff, and students in Vektor. It consists of three distinct architectural pillars:
1. **Rich Bidirectional Domain Graph (`Entities`, `Roles`, `ReferenceAddingCollection`)**: Models `School` $\leftrightarrow$ `Class` $\leftrightarrow$ (`ClassTeacher` / `ClassStudent`) $\leftrightarrow$ `Person` $\leftrightarrow$ `Assignment`, enforcing bidirectional object-graph integrity at instantiation time through custom collection wrappers (`ReferenceAddingCollection` and `ReferenceAddingCollectionFromDefinition`) and role-based access traversal (`ConnectedRoles()` returning `QualifiedRoleConnection` edges with `RoleQualifier.Read` / `Write`).
2. **Two-Tier Document / Object-Graph Persistence (`Repositories`)**: Decouples the cyclic in-memory business object graph (`TBusinessClass`) from flat, Guid-referenced persistence DTOs (`TSerializable` stored as JSON `Document` records in an `IKeyValueStore<string, Document>`), managed by [`BusinessClassRepositoryOfT`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/BusinessClassRepositoryOfT.cs) and [`RepositoryService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs).
3. **Roslyn-Powered Group Query DSL ([`BooleanExpressionTree`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs) & [`SqlGroupExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L107-L197))**: Uses the C# compiler syntax parser (`Microsoft.CodeAnalysis.CSharp.CSharpSyntaxTree`) to parse boolean cohort expressions (e.g., `"GroupA && (GroupB || !104)"`) into an Abstract Syntax Tree (AST) and transpile them into relational SQL `SELECT DISTINCT account_id ... WHERE ... IN (...)` queries over many-to-many group membership tables.

### Why
In Vektor's core training engine (`ProblemSource`), teacher accounts and student trainings are linked via flat string group tags (`UserWithState.Trainings: Dictionary<string, List<int>>`). As Vektor scales from individual teacher accounts to municipality- and school-wide deployments, a richer organizational model is required:
- **Multi-Role Institutional Access Control**: A single `Person` may simultaneously be a `Headmaster` at a `School` and a `ClassTeacher` for specific `Class` instances. By modeling roles as graph nodes (`PersonRole.ConnectedRoles()`), permissions (`RoleQualifier.Write`) cascade naturally from a `Headmaster` down to all `School.Teachers` and `School.Classes.Students`, and from a `ClassTeacher` down to their `Class.Students`.
- **Cycle-Safe NoSQL Serialization**: Rich bidirectional object graphs (`School` $\leftrightarrow$ `Class` $\leftrightarrow$ `ClassStudent`) cannot be naively serialized to JSON without circular reference exceptions or duplicating data. Splitting each entity into a live domain object (`Class`) and a flat `Guid`-linked snapshot (`Class.Serialized`) allows the graph to be persisted into any key-value or document store (such as Azure Table Storage or Cosmos DB) and hydrated in topological order (`Schools` $\rightarrow$ `Classes` $\rightarrow$ `Students`).
- **Expressive Cohort Filtering**: Researchers and administrators frequently query accounts across intersecting or negated experimental groups (`accounts_groups`). Parsing boolean expressions with Roslyn (`BooleanExpressionTree`) avoids hand-rolling a lexer/parser while enabling complex set operations (`&&`, `||`, `!`) over SQL group tables.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
Organization/
├── Organization.csproj                  # .NET 9.0 Class Library (Microsoft.CodeAnalysis.CSharp, Newtonsoft.Json)
├── IRoleRepository.cs                   # Core contracts: IDocumentId, IWithSerializable<T>, IToBusinessObject<T>, IRepository<T>
├── PersonRole.cs                        # Abstract PersonRole base, RoleQualifier enum, QualifiedRoleConnection, AssignmentCollection<T>
├── ReferenceAddingCollection.cs         # Bidirectional parent-child collection wrappers enforcing graph invariants on Add()
├── BooleanExpressionTree.cs             # Roslyn CSharpSyntaxTree parser & SqlGroupExpressionRenderer for SQL cohort queries
├── Entities/
│   ├── School.cs                        # Top-level School record, ClassCollection, and School.Serialized DTO
│   ├── Class.cs                         # Class entity, ClassDef factory, TeacherCollection/StudentCollection, Class.Serialized DTO
│   ├── Person.cs                        # Person entity owning a RoleCollection of PersonRole instances
│   └── Assignment.cs                    # Assignment entity linking a training/task Id to a specific PersonRole
├── Roles/
│   ├── Headmaster.cs                    # School-level role granting Write access to all Teachers and Students in the School
│   ├── Teacher.cs                       # ClassTeacher & ClassTeacherDef granting Write access to all Students in the Class
│   └── ClassStudent.cs                  # Student role owning an AssignmentCollection and ClassStudent.Serialized DTO
└── Repositories/
    ├── IKeyValueStore.cs                # IKeyValueStore<TKey, TValue>, Document(Key, Type, Data) record, in-memory DocumentStore
    ├── RepositoryOfT.cs                 # JSON serialization repository mapping IDocumentId DTOs into IKeyValueStore
    ├── BusinessClassRepositoryOfT.cs    # ConcurrentDictionary-cached repository bridging TBusinessClass <-> TSerializable
    └── RepositoryService.cs             # Top-level unit-of-work coordinating topological hydration (Schools -> Classes -> Students)
```

### Architectural & Domain Graph Diagram

```mermaid
classDiagram
    class Person {
        +Guid Id
        +RoleCollection Roles
    }

    class PersonRole {
        <<abstract>>
        +Guid Id
        +Person Person
        +ConnectedRoles()* IEnumerable~QualifiedRoleConnection~
    }

    class Headmaster {
        +School School
        +ConnectedRoles() Write -> Teachers & Students
    }

    class ClassTeacher {
        +Class Class
        +ConnectedRoles() Write -> Class.Students
    }

    class ClassStudent {
        +Class Class
        +AssignmentCollection Assignments
        +ConnectedRoles() Empty
    }

    class School {
        +Guid Id
        +string Name
        +ClassCollection Classes
        +IEnumerable~ClassTeacher~ Teachers
        +IEnumerable~ClassStudent~ Students
    }

    class Class {
        +Guid Id
        +int Grade
        +string Name
        +School School
        +TeacherCollection Teachers
        +StudentCollection Students
    }

    class Assignment {
        +string Id
        +PersonRole Role
    }

    Person "1" <--> "*" PersonRole : ReferenceAddingCollection
    PersonRole <|-- Headmaster
    PersonRole <|-- ClassTeacher
    PersonRole <|-- ClassStudent
    School "1" <--> "*" Class : ClassDef / ReferenceAddingCollectionFromDefinition
    Class "1" <--> "*" ClassTeacher : ClassTeacherDef
    Class "1" <--> "*" ClassStudent : ClassStudentDef
    Headmaster "*" --> "1" School
    ClassStudent "1" <--> "*" Assignment : AssignmentCollection
```

### Core Subsystems

#### 1. Bidirectional Graph Integrity ([`ReferenceAddingCollection.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs))
To prevent "half-wired" relationships (e.g., adding a `Class` to `School.Classes` without setting `Class.School = school`, or adding a `ClassStudent` to a `Class` without registering that role in `Person.Roles`), the domain model restricts direct entity construction (`internal` constructors) and enforces relationship wiring through two generic collection types:
- **[`ReferenceAddingCollection<TParent, TChild>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs#L6-L46)**: Accepts an `Action<TChild, TParent> setParent` delegate invoked automatically inside `Add(TChild item)`. Used by [`Person.RoleCollection`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Person.cs#L13-L20) (`(role, person) => role.SetPerson(person)`) and [`AssignmentCollection<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L31-L39) (`(assignment, role) => assignment.Role = role`).
- **[`ReferenceAddingCollectionFromDefinition<TParent, TChild, TChildDef>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs#L48-L84)**: Implements the Builder/Definition pattern. Callers cannot instantiate a `Class`, `ClassTeacher`, or `ClassStudent` directly; instead, they pass a definition DTO (`ClassDef`, `ClassTeacherDef`, `ClassStudentDef`) to the parent collection's `Add(TChildDef)` method, which invokes `def.Instantiate(parent)` to atomically wire both sides of the relationship (including `Person.Roles.Add(item)`).

#### 2. Role-Based Access Graph ([`PersonRole.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs) & `Roles/*`)
Authorization within the organizational hierarchy is modeled as a directed graph traversal via [`PersonRole.ConnectedRoles()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L13):
- **[`Headmaster`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Headmaster.cs#L5-L23)**: Yields `QualifiedRoleConnection(role, RoleQualifier.Write)` for every `ClassTeacher` and every `ClassStudent` across all classes in their `School`.
- **[`ClassTeacher`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Teacher.cs#L24-L40)**: Yields `QualifiedRoleConnection(student, RoleQualifier.Write)` for every `ClassStudent` in their `Class`.
- **[`ClassStudent`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs#L25-L45)**: Leaf node in the permission graph (`ConnectedRoles()` returns `Enumerable.Empty<QualifiedRoleConnection>()`), and implements [`IHasOwnAssignments`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L26-L29) to hold student-specific training [`Assignment`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Assignment.cs) records.

#### 3. Dual-Representation Repository Pipeline (`Repositories/*`)
Persistence is split into three layers to bridge the cyclic domain graph with flat key-value storage:
1. **[`IKeyValueStore<string, Document>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L5-L13) & [`DocumentStore`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L17-L37)**: Low-level storage abstraction holding `Document(string Key, string Type, string Data)` records inside a `ConcurrentDictionary<string, Document>`.
2. **[`RepositoryOfT<TSerializable>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryOfT.cs#L3-L63)**: Serializes and deserializes flat `IDocumentId` DTOs (`School.Serialized`, `Class.Serialized`, `ClassStudent.Serialized`) to/from JSON strings via `Newtonsoft.Json`, tagging each `Document` with `typeof(T).FullName`.
3. **[`BusinessClassRepositoryOfT<TBusinessClass, TSerializable>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/BusinessClassRepositoryOfT.cs#L5-L58) & [`RepositoryService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs#L12-L46)**: Maintains an in-memory `ConcurrentDictionary<Guid, TBusinessClass> cache` and coordinates `StoreRefresh(ids, this)` in strict topological parent-to-child order:
   - First hydrates `Schools` (`new School { Id = Id, Name = Name }`).
   - Next hydrates `Classes`, looking up the parent `School` from `repos.Schools.Get(School)` and calling `.Classes.Add(def)`.
   - Finally hydrates `Students`, looking up the parent `Class` from `repos.Classes.Get(Class)` and calling `.Students.Add(def)`.

#### 4. Roslyn AST Boolean-to-SQL Transpiler ([`BooleanExpressionTree.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs))
- **[`BooleanExpressionTree.ParseAndRender`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L32-L91)**: Parses an arbitrary C#-syntax boolean expression string using `CSharpSyntaxTree.ParseText(input)`, locates the first `ExpressionStatementSyntax`, and recursively walks `BinaryExpressionSyntax` (`&&`, `||`), `PrefixUnaryExpressionSyntax` (`!`), `ParenthesizedExpressionSyntax`, `LiteralExpressionSyntax` (numeric group IDs or quoted group names), and `IdentifierNameSyntax` (unquoted group names).
- **[`SqlGroupExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L107-L197)**: Visits each syntax node to emit nested SQL subqueries against `accounts_groups` (`M2MTableConfig`) and `groups` (`GroupTableConfig`), translating C# `&&` to `AND`, `||` to `OR`, and `!` to `NOT IN (...)`.

---

## 3. ASP.NET & C# Implementation Details

### Enforcing Graph Invariants via `internal` Constructors and Definitions
In C#, preventing callers from constructing invalid domain states is achieved here by marking [`Class(School school)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Class.cs#L28), [`ClassTeacher(Class @class)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Teacher.cs#L26), [`ClassStudent(Class @class)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs#L27), and [`Headmaster(School school)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Headmaster.cs#L7) as `internal`. External assemblies can only add children through a parent's collection using a `*Def` builder object:
```csharp
var school = new School { Name = "KTH Grundskola" };
var teacherPerson = new Person();
var studentPerson = new Person();

var mathClass = school.Classes.Add(new ClassDef
{
    Name = "4A",
    Grade = 4,
    Teachers = [ new ClassTeacherDef(teacherPerson) ],
    Students = [ new ClassStudentDef(studentPerson) ]
});
// Invariants guaranteed:
// 1. mathClass.School == school && school.Classes.Contains(mathClass)
// 2. teacherPerson.Roles.Single().Person == teacherPerson
// 3. studentPerson.Roles.Single().Person == studentPerson
```

### Target Framework Notice (`.NET 9.0`)
Unlike the other projects in the solution which target `.NET 8.0` (`net8.0`), [`Organization.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Organization.csproj#L3) targets **`net9.0`**. Any `.NET 8.0` project attempting to reference `Organization.csproj` will encounter an MSB3277 / NU1201 target-framework incompatibility error unless multi-targeted (`<TargetFrameworks>net8.0;net9.0</TargetFrameworks>`) or aligned to `net8.0`.

---

## 4. Azure Deployment & Cloud Architecture

### Storage-Agnostic Key-Value Abstraction
`Organization` has zero direct Azure SDK dependencies, making it pure, unit-testable domain logic. To deploy `Organization` against Azure in production, implement [`IKeyValueStore<string, Document>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L5-L13) over **Azure Table Storage** (`ITableClientFactory` from `Common.Web`) or **Azure Cosmos DB**:

| `Document` Field | Recommended Azure Table Mapping | Purpose |
| :--- | :--- | :--- |
| `Document.Type` | `PartitionKey` (e.g., `"Organization.Entities.School+Serialized"`) | Groups all entities of the same type into a single partition for fast `RepositoryOfT<T>.Query()` scans and atomic batch transactions. |
| `Document.Key` | `RowKey` (`Guid.ToString()`) | Provides $O(1)$ point lookups for `RepositoryOfT<T>.Get(Guid id)`. |
| `Document.Data` | `Data` (`string` / `ExpandableTableEntityConverter`) | Stores the serialized JSON representation of `School.Serialized`, `Class.Serialized`, or `ClassStudent.Serialized`. |

---

## 5. Mentor Architecture & Code Quality Review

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

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Entities/School.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/School.cs) | [`School`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/School.cs#L7-L56) / [`School.Serialized`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/School.cs#L34-L55) | Aggregate root representing a school; owns `ClassCollection` and aggregates all `Teachers` and `Students`. | `ReferenceAddingCollectionFromDefinition`, `Class`, `IRepositoryService` |
| [`Entities/Class.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Class.cs) | [`Class`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Class.cs#L26-L97) / [`ClassDef`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Class.cs#L6-L24) / [`Class.Serialized`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Class.cs#L59-L96) | Classroom entity belonging to a `School`; manages `TeacherCollection` and `StudentCollection`. | `School`, `ClassTeacher`, `ClassStudent`, `IRepositoryService` |
| [`Entities/Person.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Person.cs) | [`Person`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Person.cs#L3-L21) / [`Person.RoleCollection`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Person.cs#L13-L20) | Represents a human user capable of holding multiple organizational `PersonRole` instances across schools/classes. | `PersonRole`, `ReferenceAddingCollection` |
| [`Entities/Assignment.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Assignment.cs) | [`Assignment`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Entities/Assignment.cs#L9-L13) | Links an external assignment/training `Id` string to a `PersonRole`. | `PersonRole` |
| [`PersonRole.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs) | [`PersonRole`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L5-L14) / [`RoleQualifier`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L16-L21) / [`QualifiedRoleConnection`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/PersonRole.cs#L23) | Base class for all organizational roles; defines permission graph edges (`ConnectedRoles()`) with `None`/`Read`/`Write` qualifiers. | `Person`, `Assignment` |
| [`Roles/Headmaster.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Headmaster.cs) | [`Headmaster`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Headmaster.cs#L5-L23) | School-wide leadership role yielding `RoleQualifier.Write` connections to all teachers and students in the school. | `PersonRole`, `School` |
| [`Roles/Teacher.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Teacher.cs) | [`ClassTeacher`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Teacher.cs#L24-L40) / [`ClassTeacherDef`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/Teacher.cs#L5-L22) | Classroom teacher role yielding `RoleQualifier.Write` connections to all students in the class. | `PersonRole`, `Class`, `Person` |
| [`Roles/ClassStudent.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs) | [`ClassStudent`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs#L25-L69) / [`ClassStudentDef`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Roles/ClassStudent.cs#L6-L23) | Classroom student role holding an `AssignmentCollection<ClassStudent>` and `ClassStudent.Serialized` persistence mapping. | `PersonRole`, `Class`, `Assignment`, `IRepositoryService` |
| [`ReferenceAddingCollection.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs) | [`ReferenceAddingCollection<TParent, TChild>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs#L6-L46) / [`ReferenceAddingCollectionFromDefinition<...>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/ReferenceAddingCollection.cs#L48-L84) | Custom collection wrappers that automatically wire inverse parent references upon element insertion. | `System.Collections.Generic.ICollection<T>` |
| [`IRoleRepository.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/IRoleRepository.cs) | [`IDocumentId`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/IRoleRepository.cs#L7-L10), [`IWithSerializable<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/IRoleRepository.cs#L12-L15), [`IToBusinessObject<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/IRoleRepository.cs#L17-L20), [`IRepository<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/IRoleRepository.cs#L22-L28) | Core persistence and dual-model conversion interfaces. | `IRepositoryService` |
| [`Repositories/IKeyValueStore.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs) | [`IKeyValueStore<TKey, TValue>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L5-L13) / [`Document`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L15) / [`DocumentStore`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/IKeyValueStore.cs#L17-L37) | Key-value storage abstraction and thread-safe in-memory `ConcurrentDictionary` implementation. | `System.Collections.Concurrent` |
| [`Repositories/RepositoryOfT.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryOfT.cs) | [`RepositoryOfT<T>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryOfT.cs#L3-L63) | Generic JSON document repository persisting `IDocumentId` DTOs into `IKeyValueStore<string, Document>`. | `IKeyValueStore`, `Newtonsoft.Json` |
| [`Repositories/BusinessClassRepositoryOfT.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/BusinessClassRepositoryOfT.cs) | [`BusinessClassRepositoryOfT<TBusinessClass, TSerializable>`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/BusinessClassRepositoryOfT.cs#L5-L58) | Bridges live domain objects cached in a `ConcurrentDictionary` with their `RepositoryOfT<TSerializable>` backing store. | `RepositoryOfT<TSerializable>`, `IRepositoryService` |
| [`Repositories/RepositoryService.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs) | [`RepositoryService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs#L12-L46) / [`IRepositoryService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/Repositories/RepositoryService.cs#L6-L11) | Coordinates `Schools`, `Classes`, and `Students` repositories and executes topological `StoreRefresh`. | `BusinessClassRepositoryOfT`, `IKeyValueStore` |
| [`BooleanExpressionTree.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs) | [`BooleanExpressionTree`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L7-L105) / [`SqlGroupExpressionRenderer`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Organization/BooleanExpressionTree.cs#L107-L197) | Parses C# boolean expressions with Roslyn (`CSharpSyntaxTree`) and renders SQL subqueries over `accounts_groups` and `groups` tables. | `Microsoft.CodeAnalysis.CSharp` |

---

Ready for the next `repomix` XML context file (or let me know if you are ready to generate the overarching **Main `README.md`**)!