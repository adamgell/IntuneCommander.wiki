# Architecture

This page describes the technical architecture of Intune Commander: the technology stack, project structure, MVVM pattern, services layer, and key design decisions.

---

## Technology Stack

| Component | Library / Version |
|-----------|-----------------|
| Runtime | .NET 10, C# 12 |
| UI Framework | Avalonia 11.3.x (`.axaml` files, FluentTheme) |
| MVVM | CommunityToolkit.Mvvm 8.2.x |
| Authentication | Azure.Identity 1.17.x |
| Graph API | Microsoft.Graph.Beta 5.130.x-preview |
| Local Cache | LiteDB 5.0.x (AES-encrypted via DataProtection) |
| Charts | LiveChartsCore.SkiaSharpView.Avalonia |
| PowerPoint Export | Syncfusion.Presentation.Net.Core 28.1.x |
| Dependency Injection | Microsoft.Extensions.DependencyInjection 10.0.x |
| Encryption | Microsoft.AspNetCore.DataProtection 8.0.x |
| Testing | xUnit |

> **Note:** This project uses `Microsoft.Graph.Beta`, not the stable `Microsoft.Graph` package. All models and `GraphServiceClient` are from `Microsoft.Graph.Beta.*`.

---

## Project Structure

```
IntuneCommander/
├── src/
│   ├── Intune.Commander.Core/          # Business logic — .NET 10 class library
│   │   ├── Auth/                       # Azure.Identity credential providers
│       ├── Models/                     # Enums, TenantProfile, ProfileStore, DTOs, CacheEntry, PermissionCheckResult
│       ├── Services/                   # 30+ Graph API services, ProfileService, CacheService, ExportService, PermissionCheckService
│   │   └── Extensions/                 # DI registration (AddIntuneManagerCore)
│   └── Intune.Commander.Desktop/       # Avalonia UI application
│       ├── Views/                      # MainWindow, LoginView, OverviewView, DebugLogWindow, RawJsonWindow, PermissionsWindow
│       ├── ViewModels/                 # MainWindowViewModel, LoginViewModel, OverviewViewModel
│       ├── Services/                   # DebugLogService (in-memory, UI-thread-safe)
│       └── Converters/                 # ComputedColumnConverters, HumanDateTimeConverter, PermissionSummaryBrushConverter, PermissionSummaryTextConverter, CountGreaterThanZeroConverter
└── tests/
    └── Intune.Commander.Core.Tests/    # xUnit unit tests (200+ cases)
```

The `Core` library has no UI dependency — it can be tested and consumed headlessly. `PermissionCheckResult` is a plain model in `Core/Models/` consumed by both the service layer and the `PermissionsWindow` view. The `Desktop` project references `Core` and wires up the Avalonia UI.

---

## MVVM Pattern

Intune Commander uses the **Model-View-ViewModel** pattern via `CommunityToolkit.Mvvm`, which uses C# source generators to eliminate boilerplate `INotifyPropertyChanged` code.

```
Views/
  MainWindow.axaml          ← Shell with left nav + content region
  LoginView.axaml           ← Profile creation / connection form
  OverviewView.axaml        ← Data grid + detail pane
  GroupLookupWindow.axaml   ← Group membership lookup
  DebugLogWindow.axaml      ← Floating real-time log viewer
  RawJsonWindow.axaml       ← Full Graph API JSON inspector

ViewModels/
  MainWindowViewModel.cs    ← Navigation state, category switching, connect flow
  LoginViewModel.cs         ← Profile CRUD, import, connect command
  OverviewViewModel.cs      ← Data grid items, selection, refresh, search
  GroupLookupViewModel.cs
  DebugLogViewModel.cs
  NavCategory.cs            ← Left-nav category model
  DataGridColumnConfig.cs   ← Per-category column definitions
```

> **📸 Screenshot needed:** `screenshots/architecture-mvvm-diagram.png`
> *Caption: A diagram showing the MVVM relationship between Views (LoginView, OverviewView), ViewModels, and Core services (ProfileService, CacheService, Graph services), with data-binding arrows connecting the layers.*

---

## Dependency Injection

Services are registered at startup via the `AddIntuneManagerCore` extension method. Graph API services are **not** pre-registered — they are instantiated after successful authentication using `new XxxService(graphClient)`.

| Service | Lifetime |
|---------|---------|
| `IAuthenticationProvider` | Singleton |
| `IntuneGraphClientFactory` | Singleton |
| `IPermissionCheckService` | Singleton |
| `ProfileService` | Singleton |
| `IProfileEncryptionService` | Singleton |
| `ICacheService` | Singleton |
| `IExportService` | Transient |
| `MainWindowViewModel` | Transient |
| Graph API services (`DeviceConfigurationService`, etc.) | Created post-auth, not in DI |

---

## Authentication Architecture

Authentication uses `Azure.Identity` with a `TokenCredential` abstraction, enabling multiple credential types without direct MSAL dependency:

```
InteractiveBrowserCredential
  └── Browser popup with persistent token cache (MSAL cache per profile)
  └── AuthorityHost configured per cloud

ClientSecretCredential
  └── Service principal — no browser interaction
  └── Suitable for unattended automation
```

The `InteractiveBrowserAuthProvider` throws `NotSupportedException` for unsupported auth methods — it fails fast rather than silently falling back.

`IntuneGraphClientFactory.CreateClientWithCredentialAsync` returns a `(GraphServiceClient, TokenCredential, string[])` 3-tuple. The credential is passed to `IPermissionCheckService` so the access token can be inspected for permission verification without requiring a second authentication round-trip.

---

## Caching Architecture

Graph API responses are cached in a **LiteDB** database encrypted with AES via ASP.NET DataProtection.

- On connect, cached data is loaded immediately so the UI is responsive before Graph calls complete.
- Categories are **lazy-loaded** — data is fetched from Graph only when the user navigates to that category.
- A forced refresh clears the relevant cache entry and re-fetches from Graph.
- Cache keys are per-category per-profile, so multiple tenant profiles have isolated caches.

> **📸 Screenshot needed:** `screenshots/architecture-cache-flow.png`
> *Caption: A flow diagram showing the cache-first data loading sequence: App connects → loads cache into UI → background Graph API fetch → updates UI and persists to cache.*

---

## Graph API Services

Each Intune object type has a dedicated service class in `Intune.Commander.Core/Services/`. Services follow a consistent pattern:

```csharp
public class DeviceConfigurationService(GraphServiceClient graphClient)
{
    public Task<IEnumerable<DeviceConfiguration>> GetAllAsync(CancellationToken ct = default);
    public Task<DeviceConfiguration> GetByIdAsync(string id, CancellationToken ct = default);
    public Task ExportAsync(DeviceConfiguration policy, string folderPath, CancellationToken ct = default);
    public Task<DeviceConfiguration> ImportAsync(string jsonPath, CancellationToken ct = default);
}
```

All list operations use manual `@odata.nextLink` pagination to handle tenants with large policy counts.

### Page-size limits

Several Microsoft Graph endpoints have hard server-side `$top` caps. Services use conservative page sizes to avoid HTTP 400/500 errors:

| Service | Page size | Reason |
|---------|-----------|--------|
| `SettingsCatalogService` | 100 | Cosmos DB skip-token cursor failure at higher values; 3-attempt exponential-backoff retry with partial results on exhaustion |
| `QualityUpdateProfileService` | 200 | Hard API cap |
| `DriverUpdateProfileService` | 200 | Hard API cap |
| `CloudPcProvisioningService` | 200 | Potential 400 |
| `ComplianceScriptService` | 200 | Potential 400 |

---

## Permission Check Service

`IPermissionCheckService` / `PermissionCheckService` provides automatic verification that the authenticated token contains all required Graph permissions.

### How it works

1. On connect, `MainWindowViewModel` calls `IPermissionCheckService` as a fire-and-forget operation.
2. The service acquires the current access token via `TokenCredential`, base64url-decodes the JWT payload, and compares `roles` (app) or `scp` (delegated) claims against the 14 required Graph permissions.
3. The result is stored as `MainWindowViewModel.LastPermissionCheckResult`.
4. Exceptions are swallowed and logged to the Debug Log only — the permission check never blocks or interrupts the connection flow.

### PermissionCheckResult model

| Property | Type | Description |
|----------|------|-------------|
| `GrantedPermissions` | `IReadOnlyList<string>` | Permissions present in the token |
| `MissingPermissions` | `IReadOnlyList<string>` | Required permissions absent from the token |
| `ExtraPermissions` | `IReadOnlyList<string>` | Permissions beyond those required |
| `AllPermissionsGranted` | `bool` | `true` when `MissingPermissions` is empty |
| `ClaimSource` | `string` | `"roles"` (app) or `"scp"` (delegated) |

---

## Error Handling

Graph API errors are translated to user-friendly messages displayed in the UI:

| HTTP Status | User Message |
|------------|-------------|
| `403 Forbidden` | "Missing permission: DeviceManagementConfiguration.ReadWrite.All" |
| `429 Too Many Requests` | "Request throttled. Retrying in X seconds..." |
| `401 Unauthorized` | "Session expired. Please sign in again." |
| `404 Not Found` | "Object not found. It may have been deleted." |

Retry strategy uses exponential backoff (1s → 2s → 4s → 8s → 16s, max 5 retries) and respects `Retry-After` response headers.

---

## Logging

Intune Commander uses an in-memory `DebugLogService` singleton:

- Stores up to **2,000** log entries in an `ObservableCollection<string>`.
- All writes are dispatched to the UI thread via `Dispatcher.UIThread.Post`.
- Accessible from the **Debug Log** window in the application.
- Usage: `DebugLog.Log(category, message)` / `DebugLog.LogError(category, message, exception)`.

File-based logging (Serilog) is deferred to a future release.

---

## Export / Import Architecture

The export format maintains backward compatibility with the PowerShell IntuneManagement tool:

```
ExportFolder/
├── DeviceConfigurations/
│   └── *.json             ← One file per object
├── CompliancePolicies/
│   └── *.json
└── migration-table.json   ← ID mapping: originalId → newId
```

`IExportService` and `IImportService` handle serialization. The migration table enables re-importing to a different tenant while preserving cross-object relationships.

---

## Performance Considerations

- **Async/await** throughout — no blocking UI thread calls.
- **Cancellation tokens** passed to all long-running operations.
- **Select queries** on Graph API calls — only required properties are requested.
- **Parallel service calls** with concurrency limits during initial cache warm-up.
- **Progress reporting** via `IProgress<T>` for bulk operations.

---

## Security

- Access tokens are never logged.
- Token cache is cleared on logout.
- `ClientSecret` values are stored only in the encrypted profile file.
- All Graph API calls use HTTPS — no HTTP fallback, no proxy credential storage.
- Certificate-based authentication code paths do not exist yet (deferred).

---

## Further Reading

- [docs/ARCHITECTURE.md](https://github.com/adamgell/IntuneCommander/blob/main/docs/ARCHITECTURE.md) — full architectural decision records
- [docs/DECISIONS.md](https://github.com/adamgell/IntuneCommander/blob/main/docs/DECISIONS.md) — design decision log
- [CONTRIBUTING.md](https://github.com/adamgell/IntuneCommander/blob/main/CONTRIBUTING.md) — development workflow and coding standards
