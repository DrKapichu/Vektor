Viewed EmailServices.csproj:1-11

I have analyzed `EmailServices_context.xml` and [`EmailServices.csproj`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/EmailServices.csproj). Below is the complete, structured `README.md` for the `EmailServices` project (`EmailServices/EmailServices.csproj`), designed for both human developers and AI agents.

---

# `EmailServices` — Google Workspace OAuth2 Transactional Email & Living Draft-Template Engine

## 1. What and Why (Executive Summary)

### What
`EmailServices` is a self-contained communication class library (`TargetFramework: net9.0`) that provides transactional email dispatch and template retrieval over the **Google Workspace / Gmail REST API (`Google.Apis.Gmail.v1`)**. It exposes two domain contracts—[`IEmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L5-L8) and [`IEmailTemplateProvider`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L10-L13)—both implemented by [`GmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs):
1. **Gmail Drafts as a "Living CMS" (`IEmailTemplateProvider.GetTemplates`)**: Connects to an authenticated Gmail account's **Drafts** folder (`Users.Drafts.List` / `Get`), searches by subject line (e.g., `"subject: Vektor invitation"`), decodes the Base64Url MIME payload, and hydrates a standard .NET `System.Net.Mail.MailMessage` containing the rich HTML body (`text/html`) or plaintext body (`text/plain`).
2. **Multipart MIME Synthesis & Dispatch (`IEmailService.SendEmail`)**: Converts a populated `MailMessage` into an RFC 2822 `multipart/alternative` payload—automatically generating a plaintext fallback from HTML using **AngleSharp** (`HtmlParser`)—encodes it in URL-safe Base64, and dispatches it via `Users.Messages.Send`.

### Why
When onboarding hundreds of teachers across Swedish schools (`Tools.BatchCreateUsers` and `Tools.BatchMail`), non-technical project coordinators and researchers need to author, style, and iterate on invitation emails (containing placeholders like `{email}`, `{password}`, and `{createdGroups}`) without editing C# source code or redeploying templates:
- **Zero-Deployment Template Editing**: By using Gmail's native **Drafts** folder as the template store (`GetTemplates("Vektor invitation")`), staff can compose rich HTML emails directly inside the Gmail web UI. `EmailServices` fetches the live draft at runtime, allowing callers to perform string replacement and send personalized emails through the same authenticated Google Workspace identity.
- **High Deliverability & Spam Avoidance**: Sending `multipart/alternative` emails that pair the HTML body with an AngleSharp-stripped `text/plain` alternative (`RemoveHtml`) satisfies strict municipal/school spam filters while authenticating via Google's official OAuth2 REST API (`GmailSend` and `GmailCompose` scopes) rather than legacy SMTP basic auth.

---

## 2. Technical Architecture & Component Breakdown

### Directory & File Structure
```text
EmailServices/
├── EmailServices.csproj     # .NET 9.0 Class Library (AngleSharp, Google.Apis.Gmail.v1)
├── IEmailService.cs         # Core contracts: IEmailService and IEmailTemplateProvider
└── GmailService.cs          # OAuth2 credential manager, Gmail Drafts reader, and MIME encoder/sender
```

### End-to-End Template Retrieval & Dispatch Flow

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Caller (Tools.BatchMail)
    participant GS as EmailServices.GmailService
    participant OAuth as GoogleWebAuthorizationBroker (FileDataStore)
    participant Parser as AngleSharp.HtmlParser
    participant API as Google Gmail REST API (v1)

    Caller->>GS: GetTemplates("Vektor invitation")
    GS->>OAuth: CreateCredential() (Check expiry / RefreshTokenAsync)
    OAuth-->>GS: UserCredential (GmailSend, GmailCompose)
    GS->>API: Users.Drafts.List("me", Q="subject: Vektor invitation")
    API-->>GS: Draft Summaries (MaxResults = 5)
    loop Each Draft
        GS->>API: Users.Drafts.Get("me", draftId)
        API-->>GS: Full Draft Message (Headers + MIME Parts)
        GS->>GS: CreateFrom(Message) -> Base64UrlDecode(text/html or text/plain)
    end
    GS-->>Caller: IEnumerable<MailMessage> Templates

    Note over Caller: Substitutes {email}, {password}, {createdGroups}

    Caller->>GS: SendEmail(MailMessage)
    GS->>Parser: CreateMimeBody() -> RemoveHtml(data.Body)
    Parser-->>GS: Plaintext fallback string
    GS->>GS: CreateMimeMessage() (multipart/alternative) + Base64UrlEncode()
    GS->>API: Users.Messages.Send(Message { Raw }, "me")
    API-->>GS: Message Response (LabelIds: ["SENT"])
    GS-->>Caller: true
```

### Core Components & Methods

1. **[`IEmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L5-L8) & [`IEmailTemplateProvider`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L10-L13)**:
   - Decouples email consumers from Google API types by standardizing on `System.Net.Mail.MailMessage`.
2. **[`GmailService.CreateCredential()`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L28-L65)**:
   - Manages the Google OAuth2 lifecycle using `GoogleClientSecrets.FromStream` (loaded from the raw `settingsJson` string) and persists refresh/access tokens on disk via `new FileDataStore(pathTokenResponseFolder, true)`.
   - Caches `userCredential` in memory and checks `IssuedUtc.AddSeconds(ExpiresInSeconds.Value)` before calling `RefreshTokenAsync`.
3. **[`GmailService.GetTemplates(string? subjectFilter)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L166-L194) & [`CreateFrom(Message)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L196-L261)**:
   - Queries the authenticated user's (`"me"`) Gmail Drafts (`MaxResults = 5`, optional `Q = "subject: {subjectFilter}"`).
   - Inspects `message.Payload.Parts` preferring `"text/html"` over `"text/plain"`, decodes the URL-safe Base64 body (`Base64UrlDecode`), and reconstructs `From`, `To`, `Subject`, `CC`, and `Bcc` headers into a `MailMessage`.
4. **[`GmailService.CreateMimeMessage(MailMessage)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L109-L120) & [`CreateMimeBody(MailMessage)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L77-L107)**:
   - Synthesizes an RFC 2822 MIME message with CRLF (`\r\n`) line endings and a random 26-character uppercase boundary string (`A`–`Z`).
   - When `data.IsBodyHtml == true`, parses the HTML fragment via **AngleSharp** (`new HtmlParser().ParseFragment(html, dom.Body!)`) and concatenates all text nodes (`nodes.Select(o => o.Text())`) to populate the `text/plain` MIME part alongside the `text/html` part.

---

## 3. ASP.NET & C# Implementation Details

### URL-Safe Base64 Encoding (`Base64UrlEncode` / `Base64UrlDecode`)
The Gmail REST API requires raw RFC 2822 messages (`Message.Raw`) and payload parts (`MessagePartBody.Data`) to be encoded using **RFC 4648 §5 Base64Url** (`-` instead of `+`, `_` instead of `/`, and stripped `=` padding). [`GmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L149-L164) implements these transforms directly over `Convert.ToBase64String` and `Convert.FromBase64String`.

---

## 4. Azure Deployment & Cloud Architecture

### Interactive OAuth2 Token Bootstrap vs. Headless Cloud Hosting
`GmailService` uses [`GoogleWebAuthorizationBroker.AuthorizeAsync`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L50-L63) with a local [`FileDataStore(pathTokenResponseFolder, true)`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L63):
- **Workstation / CLI Execution (`Tools`)**: On first run (or when the refresh token is missing/revoked), `GoogleWebAuthorizationBroker` launches a local system browser window to complete the interactive OAuth2 consent flow and writes `Google.Apis.Auth.OAuth2.Responses.TokenResponse-user` into `pathTokenResponseFolder`.
- **Headless Azure App Service / WebJob Implication**: If `GmailService` is ever registered inside a headless Azure App Service or Azure Function without a pre-populated `TokenResponse-user` file (or if the refresh token expires), `GoogleWebAuthorizationBroker.AuthorizeAsync` will hang attempting to open `localhost` in a non-existent desktop browser. For headless cloud workloads, pre-provisioned Service Account Domain-Wide Delegation (`ServiceAccountCredential`) or an Azure Key Vault-backed `IDataStore` should be used.

---

## 5. Mentor Architecture & Code Quality Review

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

---

## 6. AI Agent Semantic Symbol Map

| File | Primary Type / Symbol | Purpose / Responsibilities | Key Dependencies |
| :--- | :--- | :--- | :--- |
| [`IEmailService.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs) | [`IEmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L5-L8) / [`IEmailTemplateProvider`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/IEmailService.cs#L10-L13) | Abstractions for sending `MailMessage` instances (`SendEmail`) and retrieving template drafts (`GetTemplates`). | `System.Net.Mail.MailMessage` |
| [`GmailService.cs`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs) | [`GmailService`](file:///home/drkapichu/Downloads/Vektor/WebProcessor/EmailServices/GmailService.cs#L12-L262) (`SendEmail`, `GetTemplates`, `CreateMimeMessage`, `CreateMimeBody`, `CreateFrom`) | Authenticates via Google OAuth2 (`FileDataStore`), fetches Gmail Drafts as `MailMessage` templates, converts HTML to plaintext via AngleSharp, and sends RFC 2822 MIME messages. | `Google.Apis.Gmail.v1`, `Google.Apis.Auth.OAuth2`, `AngleSharp.Html.Parser` |

---

Ready for the next `repomix` XML context file (such as `ProblemSource.Tests` or `Web`), or let me know when you'd like to synthesize the overarching **Main `README.md`**!