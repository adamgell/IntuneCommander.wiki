# Features

This page covers the core features of Intune Commander: the main data grid, supported Intune object types, export/import, and the Conditional Access PowerPoint export.

---

## Main Interface

After connecting to a tenant, you land on the main window. It has three primary areas:

> **📸 Screenshot needed:** `screenshots/features-main-window.png`
> *Caption: The Intune Commander main window with the left navigation panel showing policy categories, the center data grid displaying a list of device configurations, and the right detail pane showing properties for the selected item.*

| Area | Description |
|------|-------------|
| **Left panel** | Category navigation — click any category to load its objects |
| **Center data grid** | Sortable, filterable list of objects in the selected category |
| **Right detail pane** | Properties and metadata for the currently selected object |

---

## Navigation and Filtering

> **📸 Screenshot needed:** `screenshots/features-search-filter.png`
> *Caption: The search/filter bar above the data grid with a search term typed in, showing filtered results in the grid below.*

- Click any category in the left panel to load data for that object type.
- Use the **search bar** above the data grid to filter by name.
- Click a column header to sort ascending or descending.
- Click any row to populate the detail pane on the right.

---

## Supported Intune Object Types

Intune Commander supports viewing, exporting, and importing the following Intune object categories:

### Device Management

| Category | Description |
|----------|-------------|
| Device Configurations | Classic device configuration profiles |
| Compliance Policies | Device compliance rules and actions |
| Settings Catalog | Modern settings catalog policies |
| Endpoint Security | Antivirus, firewall, disk encryption, and attack surface reduction profiles |
| Administrative Templates | ADMX-backed group policy settings |
| Enrollment Configurations | Enrollment restrictions and status page profiles |

### App Management

| Category | Description |
|----------|-------------|
| App Protection Policies | MAM policies for iOS and Android |
| Managed Device App Configurations | App config policies for managed devices |
| Targeted Managed App Configurations | App config policies for managed apps |
| Applications | Managed app catalog and assignments |
| Application Assignments | App assignment relationships |

### Identity & Access

| Category | Description |
|----------|-------------|
| Conditional Access | Azure AD Conditional Access policies |
| Named Locations | IP ranges and country/region locations |
| Authentication Strengths | Custom authentication strength policies |
| Authentication Contexts | Conditional Access authentication contexts |
| Terms of Use | Azure AD Terms of Use agreements |

### Organization

| Category | Description |
|----------|-------------|
| Scope Tags | RBAC scope tags |
| Role Definitions | Custom Intune RBAC roles |
| Intune Branding | Company portal branding |
| Azure Branding | Azure AD company branding |
| Assignment Filters | Dynamic enrollment and policy assignment filters |
| Policy Sets | Logical groupings of policies for targeted assignment |

### Devices & Groups

| Category | Description |
|----------|-------------|
| Autopilot Profiles | Windows Autopilot deployment profiles |
| Device Health Scripts | PowerShell detection and remediation scripts |
| Compliance Scripts | PowerShell compliance detection scripts |
| Mac Custom Attributes | macOS shell script custom attribute policies |
| Feature Updates | Windows feature update deployment rings |
| Quality Update Profiles | Windows quality update deployment policies |
| Driver Update Profiles | Driver update deployment policies |
| Dynamic Groups | Azure AD dynamic membership groups |
| Assigned Groups | Azure AD groups with assigned membership |

### Windows 365

| Category | Description |
|----------|-------------|
| Cloud PC Provisioning | Windows 365 Cloud PC provisioning policies |

> **📸 Screenshot needed:** `screenshots/features-category-navigation.png`
> *Caption: The left navigation panel fully expanded, showing all available category groups including Device Management, App Management, Identity & Access, and Organization sections.*

---

## Export / Import

Intune Commander supports exporting Intune objects to JSON files and importing them into the same or a different tenant. The format is compatible with the original PowerShell [IntuneManagement](https://github.com/Micke-K/IntuneManagement) exports.

### Exporting

> **📸 Screenshot needed:** `screenshots/features-export.png`
> *Caption: The export dialog showing a folder picker, with several object types checked for export and the "Export Selected" button visible.*

1. Select a category or specific objects in the data grid.
2. Click **Export** in the toolbar.
3. Choose a destination folder.
4. Objects are written as individual JSON files per object under named subfolders.

#### Export folder structure
```
ExportFolder/
├── DeviceConfigurations/
│   ├── PolicyA.json
│   └── PolicyB.json
├── CompliancePolicies/
│   └── PolicyC.json
└── migration-table.json
```

The `migration-table.json` maps original object IDs to their exported names, enabling accurate re-import.

### Importing

> **📸 Screenshot needed:** `screenshots/features-import.png`
> *Caption: The import dialog showing a previously exported folder selected, with a preview list of objects to be imported and a "Start Import" button.*

1. Click **Import** in the toolbar.
2. Select the export folder root (containing the named subfolders).
3. Intune Commander creates each object in the target tenant and records new IDs in the migration table.

**Backward compatibility:** The .NET version can import exports created by the PowerShell IntuneManagement tool.

---

## Conditional Access PowerPoint Export

Generate a comprehensive PowerPoint presentation from your Conditional Access policies with a single click.

> **📸 Screenshot needed:** `screenshots/features-ca-export-button.png`
> *Caption: The Conditional Access category loaded in the data grid with the "📊 Export PowerPoint" button visible in the toolbar.*

### What's in the export

Each generated `.pptx` file includes:

| Slide | Content |
|-------|---------|
| Cover | Tenant name and export timestamp |
| Summary | Policy count, enabled/disabled/report-only breakdown |
| Policy Inventory | Table of all CA policies with name and state |
| Per-policy slides | Conditions, grant controls, session controls, and assignment targets |

### How to use

1. Navigate to the **Conditional Access** category in the left panel.
2. Wait for policies to load.
3. Click **📊 Export PowerPoint**.
4. Choose a save location — the default filename includes the tenant name and a timestamp.
5. Open the generated `.pptx` in Microsoft PowerPoint or compatible viewer.

> **📸 Screenshot needed:** `screenshots/features-ca-export-pptx.png`
> *Caption: An example of the generated PowerPoint deck open in Microsoft PowerPoint, showing the cover slide with tenant name and timestamp, and the thumbnail panel on the left showing multiple policy detail slides.*

### Current limitations (v1)

- Commercial cloud only — GCC/GCC-High/DoD support is planned for a future release.
- Basic policy details — advanced dependency lookups (e.g., resolving group names in assignments) are deferred.
- Feature-level parity with idPowerToys CA decks; not a pixel-perfect template match.

---

## Syncfusion Licensing

The PowerPoint export feature uses `Syncfusion.Presentation.Net.Core`, which requires a license key for use without watermarks.

### Community License (FREE)

Available to companies and individuals with less than **$1M annual revenue** and no more than **5 developers**.

1. Register at [syncfusion.com/sales/communitylicense](https://www.syncfusion.com/sales/communitylicense)
2. Set the environment variable before launching the app:
   ```
   SYNCFUSION_LICENSE_KEY=your-license-key-here
   ```

### Commercial License

Required for organizations exceeding the Community License thresholds. See [syncfusion.com/sales/products](https://www.syncfusion.com/sales/products).

> **Note:** The app runs without a license key but exported PowerPoint files will contain Syncfusion watermarks on each slide.

---

## Permissions Checker

> **📸 Screenshot needed:** `screenshots/features-permissions-window.png`
> *Caption: The Permissions window showing a green "All permissions granted" summary pill, the token type badge (Delegated or App), and three sections listing Granted, Missing, and Extra Graph permissions.*

When you connect to a tenant, Intune Commander automatically checks whether your token contains the required Microsoft Graph permissions. The result is available immediately — no extra sign-in step required.

### Opening the Permissions window

1. Connect to a tenant (the menu item is disabled when not connected).
2. Go to **Help → 🔑 Permissions...**
3. The non-modal window opens showing a summary and per-permission breakdown.

| Section | Description |
|---------|-------------|
| **Summary pill** | Green if all permissions are present; red if any are missing |
| **Token type** | Badge showing `Delegated` (interactive) or `App` (client secret) |
| **Granted** | Permissions present in the token |
| **Missing** | Required permissions absent from the token — action required |
| **Extra** | Permissions beyond those required — informational only |

### How it works

On each successful connect, a fire-and-forget check decodes the JWT access token and compares the `roles` (app) or `scp` (delegated) claims against the 14 required Graph permissions. The result is stored on the main view-model and surfaced in the Permissions window. Errors during the check are logged to the Debug Log only and never interrupt the connection flow.

---

## Debug Log

> **📸 Screenshot needed:** `screenshots/features-debug-log.png`
> *Caption: The Debug Log window open as a floating panel, showing real-time log entries with timestamps, categories (e.g., "Graph", "Cache", "Export"), and log messages during a data load operation.*

The built-in debug log captures all Graph API calls, cache operations, and errors in real time. To open it:

1. Go to **View → Debug Log** (or use the keyboard shortcut if available).
2. The log window floats independently and updates live.
3. Entries are capped at 2,000 lines to keep memory usage low.

---

## Raw JSON Viewer

> **📸 Screenshot needed:** `screenshots/features-raw-json.png`
> *Caption: The Raw JSON viewer window showing the full Microsoft Graph API JSON response for a selected device configuration policy, with syntax highlighting.*

Select any object in the data grid and open the **Raw JSON** viewer to inspect the full Microsoft Graph API response for that object. Useful for debugging policy settings or preparing export/import configurations.
