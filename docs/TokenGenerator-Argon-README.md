Viewed TokenGenerator.csproj:1-18

I have analyzed `TokenGenerator_context.xml` and [`TokenGenerator.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/TokenGenerator.csproj). Below is the complete, structured `README.md` for the `TokenGenerator` project (`TokenGenerator/TokenGenerator.csproj`), designed for both human developers and AI agents.

---

# `TokenGenerator` — Legacy JWT Provisioning CLI for Log-Sink & Pipeline Clients

## 1. What and Why (Executive Summary)

### What
`TokenGenerator` is a standalone, single-file command-line utility (`OutputType: Exe`, targeting `.NET 6.0` with `ManagePackageVersionsCentrally: false`) designed to mint long-lived JSON Web Tokens (JWTs) using [`Common.TokenHelper`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/Common/TokenHelper.cs). Specifically, [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/Program.cs) demonstrates generating a 5-year HMAC-SHA256 bearer token with:
- **`Issuer`**: `"jwmb"`
- **`Audience`**: `"logsink_client"`
- **`ClaimsDictionary`**: `{ "sub": "klingberglab", "pipeline": "problemsource" }`

Currently, the entire body of [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/Program.cs#L1-L24) is commented out, leaving it as a dormant developer scratchpad.

### Why
When Vektor's multi-pipeline `WebProcessor` architecture (`Common.Web.Controllers.SyncController` and `ProcessingPipelineRepository`) was designed, client applications (representing research labs such as `"klingberglab"`) needed a pre-shared, cryptographically signed JWT embedding their target processing pipeline (`"pipeline": "problemsource"`) and subject identifier (`"sub": "klingberglab"`). Because these tokens are provisioned out-of-band and embedded into client/partner configurations with multi-year lifetimes (`DateTime.UtcNow.AddYears(5)`), `TokenGenerator` served as the offline CLI tool for operators to mint and print those bearer strings.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
TokenGenerator/
├── TokenGenerator.csproj      # .NET 6.0 Console App (opts out of Central Package Management)
└── Program.cs                 # Commented-out top-level script invoking TokenHelper.CreateToken
```

### Token Provisioning & Pipeline Routing Flow

```mermaid
sequenceDiagram
    autonumber
    participant Operator as Developer / Operator
    participant CLI as TokenGenerator (Program.cs)
    participant TH as Common.TokenHelper
    participant Client as Research Client ("klingberglab")
    participant Web as Common.Web (SyncController)

    Operator->>CLI: Run TokenGenerator with signing key & claims
    CLI->>TH: CreateToken(key, Issuer="jwmb", Audience="logsink_client", sub="klingberglab", pipeline="problemsource")
    TH-->>CLI: Signed JWT (5-year expiry)
    CLI-->>Operator: Console.WriteLine(tokenString)
    Operator->>Client: Provision static Bearer JWT
    Client->>Web: HTTP Sync Request (Authorization: Bearer <JWT>)
    Web->>Web: Extract "pipeline": "problemsource" & "sub": "klingberglab"
```

---

## 3. ASP.NET & C# Implementation Details

### Relationship with `Common.TokenHelper`
Although [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/Program.cs#L9-L21) calls `TokenHelper.CreateToken(...)`, [`TokenGenerator.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/TokenGenerator.csproj) originally contained `TokenHelper` before `TokenHelper.cs` was moved into `Common` (`namespace Common`). Because the entire `Program.cs` file is currently commented out:
1. Uncommenting `Program.cs` without adding `<ProjectReference Include="..\Common\Common.csproj" />` and `using Common;` will fail to compile (`TokenHelper` does not exist in namespace `TokenGenerator`).
2. Furthermore, in [`TokenGenerator.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/TokenGenerator.csproj), `<OutputType>Exe</OutputType>` requires an entry point (`Main`). A C# file with only commented-out lines has no top-level statements and no `Main` method, causing `CSC : error CS5001: Program does not contain a static 'Main' method suitable for an entry point` if built.

---

## 4. Azure Deployment & Cloud Architecture

### Offline Administrative Utility
Like `Tools`, `TokenGenerator` is **not deployed to Azure**. It is an offline key-ceremony utility intended to be run locally by an administrator holding the symmetric HMAC signing key (`IssuerSigningKey` configured in Azure App Service's `appsettings.json` / Application Settings).

---

## 5. Mentor Architecture & Code Quality Review

> [!CAUTION]
> **Compile Failure (`CS5001`) When Built & Out-of-Support `.NET 6.0` Target**
> 1. **Missing Entry Point (`CS5001`)**: Because every line in [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/Program.cs#L1-L24) is commented out, building `TokenGenerator.csproj` fails with `error CS5001: Program does not contain a static 'Main' method suitable for an entry point`.
> 2. **End-of-Life Framework & Vulnerable JWT Package**: `TokenGenerator.csproj` targets `net6.0` (which reached End of Support in November 2024), opts out of Central Package Management (`<ManagePackageVersionsCentrally>false</ManagePackageVersionsCentrally>`), and pins `System.IdentityModel.Tokens.Jwt` to version `6.20.0` (which has known security advisories in the 6.x series).
> - **Recommendation**: Either **retire `TokenGenerator.csproj` completely** by moving its 15 lines of token-generation logic into a subcommand inside `Tools` (which already references `Common` and `TokenHelper` on `.NET 8.0`), or upgrade `TokenGenerator.csproj` to `net8.0` with Central Package Management enabled and uncomment `Program.cs`.

> [!WARNING]
> **5-Year Static Symmetric JWTs (`AddYears(5)`)**
> Minting bearer tokens with a 5-year expiration (`Expiry = DateTime.UtcNow.AddYears(5)`) and no token-id (`jti`) revocation list means a leaked client token grants write access to the telemetry sink for half a decade unless the global signing key is rotated (invalidating all clients simultaneously).
> - **Recommendation**: Include a unique `jti` or client key identifier (`kid`) claim in each issued token so individual client tokens can be revoked via configuration without rotating the master signing key.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`Program.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/Program.cs) | Top-Level Script (Commented Out) | Mints 5-year HMAC-SHA256 JWTs for `"klingberglab"` / `"problemsource"` using `TokenHelper.CreateToken`. | `Common.TokenHelper`, `Microsoft.Extensions.Configuration` |
| [`TokenGenerator.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/TokenGenerator/TokenGenerator.csproj) | Project Definition (`TokenGenerator`) | Legacy `.NET 6.0` console executable configuration opting out of Central Package Management. | `System.IdentityModel.Tokens.Jwt` (`6.20.0`) |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to generate the overarching **Main `README.md`**!