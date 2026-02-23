# Intune Commander

A cross-platform Microsoft Intune management tool built with .NET 10 and Avalonia UI. Intune Commander is a compiled C# remake of the PowerShell/WPF [IntuneManagement](https://github.com/Micke-K/IntuneManagement) tool, designed to eliminate threading, UI refresh, and data caching limitations inherent to PowerShell WPF applications.

> **📸 Screenshot needed:** `screenshots/home-overview.png`
> *Caption: The Intune Commander main window showing the left navigation panel, data grid, and detail pane after connecting to a tenant.*

---

## What is Intune Commander?

Intune Commander lets IT administrators connect to one or more Microsoft Intune tenants (Commercial, GCC, GCC-High, DoD) and manage configurations, policies, apps, groups, and assignments — all from a single native desktop application. Data is cached locally in an AES-encrypted LiteDB database so subsequent sessions load instantly while refreshes happen in the background.

---

## Key Features

- **Multi-cloud support** — Commercial, GCC, GCC-High, and DoD tenants
- **Multi-tenant profile management** — Save and switch between tenant connections with a single click
- **30+ Intune object types** — Device configurations, compliance policies, apps, assignments, groups, Conditional Access, and more
- **Export / Import** — JSON export/import compatible with the original PowerShell IntuneManagement format
- **Conditional Access PowerPoint export** — Generate a comprehensive `.pptx` deck directly from your CA policies
- **Encrypted local cache** — LiteDB with AES encryption via ASP.NET DataProtection
- **Dark and light theme** — Fluent UI theme with proper dark-mode color support
- **Built-in permission checker** — automatic Graph permission verification on connect; instantly shows granted, missing, and extra permissions via **Help → 🔑 Permissions...**

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Prerequisites, build instructions, and first launch |
| [Profile Management](Profile-Management) | Creating, saving, importing, and switching tenant profiles |
| [Authentication](Authentication) | Auth methods (Interactive, Client Secret) and multi-cloud setup |
| [Features](Features) | Supported Intune object types, data grid, export/import, CA PowerPoint export |
| [Architecture](Architecture) | Technology stack, project structure, MVVM pattern, services |
| [Contributing](Contributing) | Development workflow, coding standards, testing, and submitting PRs |

---

## Quick Start

1. **[Register an Azure AD app](Authentication#app-registration-setup)** with the required Microsoft Graph permissions.
2. **[Download or build](Getting-Started)** the application.
3. **[Create a profile](Profile-Management#creating-a-profile)** with your Tenant ID and Client ID.
4. Click **Connect** — a browser popup will open for interactive authentication.
5. Browse and manage your Intune objects from the left navigation panel.

---

## Supported Clouds

| Cloud | Graph Endpoint | Authority |
|-------|---------------|-----------|
| Commercial | `https://graph.microsoft.com` | Azure Public Cloud |
| GCC | `https://graph.microsoft.com` | Azure Public Cloud |
| GCC-High | `https://graph.microsoft.us` | Azure Government |
| DoD | `https://dod-graph.microsoft.us` | Azure Government |

---

## Current Version

**v0.4.0** — See [CHANGELOG](https://github.com/adamgell/IntuneCommander/blob/main/CHANGELOG.md) for release notes.

---

## Acknowledgments

This project is a ground-up remake of [Micke-K/IntuneManagement](https://github.com/Micke-K/IntuneManagement). Additional thanks to Merill Fernando for originally creating [idPowerToys](https://github.com/merill/idPowerToys), which inspired the Conditional Access PowerPoint export feature.

