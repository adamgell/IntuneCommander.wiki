# Contributing

Thank you for your interest in contributing to Intune Commander. This page covers the development workflow, coding standards, testing conventions, and how to submit pull requests.

---

## Before You Start

1. Check [existing issues](https://github.com/adamgell/IntuneCommander/issues) and [open PRs](https://github.com/adamgell/IntuneCommander/pulls) to avoid duplicate work.
2. For significant changes, open an issue first to discuss the approach.
3. Read [CONTRIBUTING.md](https://github.com/adamgell/IntuneCommander/blob/main/CONTRIBUTING.md) and [CLAUDE.md](https://github.com/adamgell/IntuneCommander/blob/main/CLAUDE.md) in the repository for detailed guidelines.

---

## Development Setup

1. Follow the [Getting Started](Getting-Started) guide to build the project.
2. Create a feature branch from `main`:
   ```bash
   git checkout -b feature/my-feature-name
   ```
3. Make your changes in small, focused commits.
4. Run tests before pushing:
   ```bash
   dotnet test
   ```

---

## Coding Standards

### General

- Target **C# 12** / **.NET 10** — use modern language features (primary constructors, collection expressions, required members).
- Follow existing naming conventions — PascalCase for types and public members, camelCase for locals and parameters.
- Keep classes focused — one responsibility per class.
- Use `async`/`await` for all I/O operations. Never block the UI thread.
- Pass `CancellationToken` to all async methods that perform I/O.

### Graph API

- Always use `Microsoft.Graph.Beta` — not the stable `Microsoft.Graph` package.
- Implement manual `@odata.nextLink` pagination for all list operations.
- Use `$select` query parameters to request only the properties you need.
- Translate `ServiceException` (Graph errors) to user-facing messages in the ViewModel layer, not the service layer.

### Adding a New Intune Object Type

To add support for a new object type, follow this checklist:

1. **Core service** — add `IXxxService` interface and `XxxService` implementation in `Intune.Commander.Core/Services/`.
2. **Export/Import** — extend `IExportService`/`IImportService` and `ExportService`/`ImportService` with the new type.
3. **Cache** — add a cache key constant, lazy-load flag, cache restore on connect, and cache persistence on successful load.
4. **Navigation category** — add a `NavCategory` entry in `MainWindowViewModel`.
5. **Column config** — add `DataGridColumnConfig` entries for the new category's data grid columns.
6. **Detail pane** — add a detail card section in `OverviewView.axaml` bound to the new type.
7. **Tests** — add unit tests covering `GetAllAsync`, `ExportAsync`, and `ImportAsync` for the new service.

---

## Project Structure Reference

```
src/
  Intune.Commander.Core/        ← Business logic (no UI dependency)
  Intune.Commander.Desktop/     ← Avalonia UI
tests/
  Intune.Commander.Core.Tests/  ← xUnit unit tests
docs/                           ← Architecture docs, decision records
.github/                        ← CI workflows, PR templates, profile template
```

---

## Testing

### Unit Tests

Framework: **xUnit**
Coverage target: **40% line coverage** (enforced in CI via `coverlet`)

Run all tests:
```bash
dotnet test
```

Run a specific class:
```bash
dotnet test --filter "FullyQualifiedName~DeviceConfigurationServiceTests"
```

Run with coverage:
```bash
dotnet test --collect:"XPlat Code Coverage"
```

Focus areas for new tests:
- Service logic (`GetAllAsync`, `ExportAsync`, `ImportAsync`)
- Authentication provider selection
- JSON serialization/deserialization
- Profile CRUD operations

### Integration Tests

Integration tests run against a live tenant in CI. They require the following GitHub Actions secrets on the repository:

| Secret | Description |
|--------|-------------|
| `AZURE_TENANT_ID` | Test tenant GUID |
| `AZURE_CLIENT_ID` | App registration client ID |
| `AZURE_CLIENT_SECRET` | App registration client secret |

All objects created by integration tests use the `IntTest_AutoCleanup_` name prefix — they are deleted automatically after the test run.

When writing integration tests, extend `GraphIntegrationTestBase` and use:
- `ShouldSkip()` — returns early if credentials are not configured
- `CreateService<T>()` — creates the service under test with an authenticated client
- `RetryOnTransientFailureAsync()` — wraps Graph calls with retry logic

---

## Submitting a Pull Request

1. Push your branch to GitHub:
   ```bash
   git push origin feature/my-feature-name
   ```
2. Open a pull request against `main`.
3. Fill in the PR template — describe what changed and why.
4. Ensure all CI checks pass (build, unit tests, coverage threshold).
5. Request a review.

For current PR status and merge order, see [PR_STATUS.md](https://github.com/adamgell/IntuneCommander/blob/main/PR_STATUS.md).

---

## Commit Message Style

Use a short, imperative-tense subject line:

```
feat: add DeviceHealthScript export support
fix: resolve null ref in OverviewViewModel on empty tenant
docs: update profile import instructions
test: add ImportService round-trip tests
```

---

## Versioning

Intune Commander follows **Semantic Versioning** (`Major.Minor.Patch`):

| Tag | Stage |
|-----|-------|
| `x.y.z-alpha` | Early development |
| `x.y.z-beta` | Feature-complete, pre-release |
| `x.y.z-rc` | Release candidate |
| `x.y.z` | Production release |

---

## Reporting Bugs

Open an [issue](https://github.com/adamgell/IntuneCommander/issues/new) and include:

- Steps to reproduce
- Expected behavior
- Actual behavior
- Debug log output (View → Debug Log → copy relevant entries)
- .NET version (`dotnet --version`)
- OS and version
- Cloud environment (Commercial / GCC / GCC-High / DoD)
