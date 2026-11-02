Here is the comprehensive architectural analysis and production-ready `README.md` for the `EmailServices` domain, structured for both developer onboarding and AI agent semantic indexing.

---

# Generated `README.md` for `EmailServices/`

```markdown
# Vektor Email Services & Template Provider (`EmailServices`)

## 1. What and Why (Executive Summary)

### What
`EmailServices` is the messaging and communication subsystem for the Vektor platform. It abstracts outbound transactional email dispatch (`IEmailService`) and provides a dynamic email template engine (`IEmailTemplateProvider`) implemented directly over the Google Workspace / Gmail REST API (`GmailService`).

### Why
In the Vektor neuroscience e-learning platform, maintaining engagement requires sending automated progress digests, teacher reports, cognitive baseline summaries, and account alerts. 

Rather than maintaining a rigid database of HTML email templates or integrating a heavy CMS, this service leverages **Gmail Drafts as living templates**. Non-technical educational coordinators and neuropsychologists can draft and style emails directly in a shared Gmail account. Vektor queries these drafts via the Gmail API, extracts the HTML and metadata, and uses them as dynamic templates for outbound communications.

---

## 2. Technical Architecture & Component Breakdown

```
EmailServices/
│
├── Abstractions / Contracts
│   └── IEmailService.cs             # IEmailService (send) and IEmailTemplateProvider (templates)
│
└── Implementations
    └── GmailService.cs              # OAuth2 flow, MIME generation, AngleSharp parsing, Gmail API client
```

### Component Architecture & Template Workflow

```mermaid
flowchart TD
    subgraph Google Workspace / Gmail
        GD[Gmail Drafts / Templates Inbox]
        GA[Gmail API: Users.Messages / Drafts]
    end

    subgraph EmailServices Subsystem
        GS[GmailService]
        AS[AngleSharp DOM Parser]
        MB[RFC 2822 MIME Builder]
        B64[Base64Url RFC 4648 Encoder]
    end

    subgraph Downstream Consumers
        Vektor[Vektor Domain Services / Notification Jobs]
    end

    GD -->|1. Pedagogues curate templates| GD
    Vektor -->|2. GetTemplates(filter)| GS
    GS -->|3. Query drafts via API| GA
    GA -->|4. Return draft payload| GS
    GS -->|5. Extract HTML & Headers| Vektor

    Vektor -->|6. SendEmail(MailMessage)| GS
    GS -->|7. Parse HTML to PlainText| AS
    GS -->|8. Synthesize Multipart MIME| MB
    MB -->|9. URL-Safe Base64 Encode| B64
    B64 -->|10. Execute API Send ('me')| GA
```

---

## 3. ASP.NET & C# Implementation Details

### Dual-Interface Separation of Concerns
* `IEmailService`: Exposes `Task<bool> SendEmail(MailMessage data)`.
* `IEmailTemplateProvider`: Exposes `Task<IEnumerable<MailMessage>> GetTemplates(string? subjectFilter = null)`.
* Both interfaces rely on the standard `System.Net.Mail.MailMessage` contract as a neutral data carrier for headers (`From`, `To`, `Cc`, `Bcc`, `Subject`) and multi-part bodies.

### RFC 2822 Multipart/Alternative MIME Construction
Because the Gmail REST API accepts raw emails in `RFC 2822` format rather than structured JSON parameters, `GmailService` constructs the MIME body manually:
1. **Random Boundary Generation:** Emits a 26-character pseudo-random alphanumeric boundary string.
2. **HTML-to-PlainText Fallback via AngleSharp:**
   ```csharp
   var parser = new HtmlParser();
   var dom = parser.ParseDocument("<html><body></body></html>");
   var nodes = new HtmlParser().ParseFragment(html, dom.Body!);
   return string.Concat(nodes.Select(o => o.Text()));
   ```
   Ensures that every outbound HTML email contains a clean, tag-stripped plain-text counterpart for accessibility and spam score mitigation.
3. **Line-Ending Normalization:** Enforces standard MIME `\r\n` (CRLF) carriage returns throughout the payload.
4. **Base64Url (RFC 4648 §5) Encoding:** Replaces `+` with `-`, `/` with `_`, and strips `=` padding to satisfy the Gmail API's raw message format requirement.

---

## 4. Azure Deployment & Cloud Architecture

### Azure Hosting Compatibility & Pitfalls
While `GmailService` functions well in local development, deploying it to **Azure App Service (Linux/Windows)** or **Azure Container Apps** introduces critical hosting considerations:

| Challenge in Azure | Root Cause | Cloud-Native Solution |
|---|---|---|
| **Ephemeral Token Storage** | `new FileDataStore(pathTokenResponseFolder, true)` saves OAuth tokens to local disk. In Azure App Service, disk writes may be ephemeral or isolated per scale-out instance. | Store refresh tokens in **Azure Key Vault Secret** or an **Azure Blob Storage container** by implementing a custom `IDataStore`. |
| **Headless Authentication Failure** | `GoogleWebAuthorizationBroker.AuthorizeAsync` attempts to open a local browser or listen on a loopback port (`http://localhost`) for the OAuth callback. | **Service Account with Domain-Wide Delegation:** In server-to-server scenarios, avoid user OAuth. Use a Google Cloud Service Account (`GoogleCredential.FromJson(...)`) authorized on the Google Workspace domain. |
| **Multi-Instance Concurrency** | Scaled-out App Service instances running on multiple workers will attempt concurrent token refreshes against the same local folder. | Centralize token storage and manage refresh locks, or switch to service account JWT assertion flows. |

---

## 5. Mentor Architecture & Code Quality Review

> [!WARNING]
> **Critical Production Hazards & Technical Debt**
>
> 1. **Sync-Over-Async Blocking (`.Result` & `.Execute()`):**
>    - `userCredential.RefreshTokenAsync(...).Result` and `GoogleWebAuthorizationBroker.AuthorizeAsync(...).Result` block the thread pool synchronously.
>    - `service.Users.Messages.Send(...).Execute()` executes synchronously inside an async method returning `Task.FromResult(true)`.
>    - **Impact:** In high-concurrency ASP.NET Core environments, sync-over-async causes thread pool starvation and severe request latency spikes.
>    - **Fix:** Make the pipeline fully asynchronous by using `await service.Users.Messages.Send(...).ExecuteAsync()`.
>
> 2. **Interactive `GoogleWebAuthorizationBroker` in Backend Daemons:**
>    - `GoogleWebAuthorizationBroker` is intended for installed/desktop applications. In a non-interactive Azure Linux container, if the refresh token expires or is missing, the service will hang indefinitely waiting for an interactive browser prompt.
>    - **Fix:** Migrate from `GoogleWebAuthorizationBroker` to `ServiceAccountCredential` using Google Cloud Service Account private keys stored in Azure Key Vault.
>
> 3. **AngleSharp Parser Allocation:**
>    - `CreateMimeBody` instantiates two `new HtmlParser()` instances on every email generated.
>    - **Fix:** Allocate a single `static readonly HtmlParser` instance or register `IHtmlParser` as a singleton in the DI container.
>
> 4. **Modern Alternatives for Azure Production:**
>    - While using Gmail drafts as templates is a pragmatic workflow for content curators, for high-volume notification delivery consider **Azure Communication Services (ACS) Email** or **SendGrid**, retaining Gmail only as a template authoring source.

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Dependencies |
|---|---|---|---|
| `IEmailService.cs` | `interface IEmailService` | Abstraction for dispatching emails. | `System.Net.Mail` |
| `IEmailService.cs` | `interface IEmailTemplateProvider` | Abstraction for retrieving email templates by subject filter. | `System.Net.Mail` |
| `GmailService.cs` | `class GmailService : IEmailService, IEmailTemplateProvider` | Integrates with Gmail API v1; handles OAuth2, MIME generation, and drafts retrieval. | `Google.Apis.Gmail.v1`, `Google.Apis.Auth`, `AngleSharp`, `System.Net.Mail` |
```

---

### Ready for Next Context File
The documentation for `EmailServices` is established. Please provide the next `repomix` XML context file when ready.