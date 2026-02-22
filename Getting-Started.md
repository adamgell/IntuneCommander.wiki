# Getting Started

This page walks you through everything you need to build and run Intune Commander for the first time.

---

## Prerequisites

Before you begin, ensure you have the following installed:

- **.NET 10 SDK** — [Download from Microsoft](https://dotnet.microsoft.com/download/dotnet/10.0)
- **IDE** — any of the following:
  - Visual Studio 2022 (17.10+) with the **.NET desktop development** workload
  - JetBrains Rider 2024.1+
  - VS Code with the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension
- **Azure AD App Registration** — with the required Microsoft Graph permissions (see [Authentication](Authentication#app-registration-setup))
- *(Optional)* **Syncfusion license key** — required to export PowerPoint files without watermarks (see [Syncfusion Licensing](Features#syncfusion-licensing))

---

## Getting the Source

Clone the repository:

```bash
git clone https://github.com/adamgell/IntuneCommander.git
cd IntuneCommander
```

> **📸 Screenshot needed:** `screenshots/getting-started-clone.png`
> *Caption: Terminal output after cloning the repository, showing the directory structure with `src/`, `tests/`, and `docs/` folders.*

---

## Build

Restore dependencies and build all projects:

```bash
dotnet build
```

A successful build will output binaries to `src/Intune.Commander.Desktop/bin/`.

> **📸 Screenshot needed:** `screenshots/getting-started-build-success.png`
> *Caption: Terminal showing a successful `dotnet build` output with "Build succeeded" and zero errors or warnings.*

---

## Run

Launch the desktop application:

```bash
dotnet run --project src/Intune.Commander.Desktop
```

The login screen will appear on first launch.

> **📸 Screenshot needed:** `screenshots/getting-started-first-launch.png`
> *Caption: The Intune Commander login screen on first launch, before any profiles have been saved. Shows the Tenant ID, Client ID, Cloud dropdown, and Auth Method fields.*

---

## Run Tests

```bash
# Run all unit tests
dotnet test

# Run a specific test class
dotnet test --filter "FullyQualifiedName~ProfileServiceTests"

# Run with coverage report
dotnet test --collect:"XPlat Code Coverage"
```

> **Note:** Integration tests require live Azure credentials. See [Contributing](Contributing#integration-tests) for setup instructions.

---

## First-Time Setup Checklist

1. ✅ Install .NET 10 SDK
2. ✅ Clone the repository and run `dotnet build`
3. ✅ [Register an Azure AD app](Authentication#app-registration-setup) in the appropriate Azure portal for your cloud
4. ✅ Launch the app and [create your first profile](Profile-Management#creating-a-profile)
5. ✅ Click **Connect** and authenticate via browser popup
6. ✅ *(Optional)* Set the `SYNCFUSION_LICENSE_KEY` environment variable if you plan to use PowerPoint export

---

## Downloading a Pre-Built Release

Pre-built self-contained executables are available on the [Releases](https://github.com/adamgell/IntuneCommander/releases) page.

1. Navigate to the [latest release](https://github.com/adamgell/IntuneCommander/releases/latest)
2. Download the `.zip` file for your platform (e.g., `IntuneCommander-win-x64.zip`)
3. Extract and run `Intune.Commander.Desktop.exe`
4. No .NET installation required — the runtime is bundled

> **📸 Screenshot needed:** `screenshots/getting-started-releases-page.png`
> *Caption: The GitHub Releases page showing the latest release assets available for download.*

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| OS | Windows 10 1809+ (initial target) |
| Architecture | x64 |
| RAM | 512 MB minimum, 1 GB recommended |
| .NET | Bundled with self-contained release |
| Network | HTTPS access to Microsoft Graph endpoints |

---

## Troubleshooting

**Build fails with "SDK version not found"**
Ensure you have .NET 10 SDK installed and that `global.json` in the repository root matches your installed SDK version:
```bash
dotnet --list-sdks
```

**Login screen is blank or crashes immediately**
Verify Avalonia rendering compatibility. Try running with:
```bash
AVALONIA_SKIA_DIRECT2D1=0 dotnet run --project src/Intune.Commander.Desktop
```

**Authentication popup does not open**
Confirm your app registration's Redirect URI is set to `http://localhost` under **Mobile and desktop applications**. See [App Registration Setup](Authentication#app-registration-setup).
