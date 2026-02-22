# Profile Management

Intune Commander stores connection details as **profiles**. Each profile holds a Tenant ID, Client ID, cloud environment, and authentication method. Profiles are persisted locally in an AES-encrypted file and never leave your machine.

---

## Profile Storage Location

Profiles are saved to a per-platform local path:

| OS | Path |
|----|------|
| Windows | `%LOCALAPPDATA%\Intune.Commander\profiles.json` |
| Linux | `~/.config/Intune.Commander/profiles.json` |
| macOS | `~/Library/Application Support/Intune.Commander/profiles.json` |

The file is encrypted using ASP.NET DataProtection (DPAPI-backed on Windows). It is never stored in plaintext.

---

## Creating a Profile

1. Launch Intune Commander — you will land on the **Login** screen.
2. Fill in the following fields:
   - **Profile Name** — a friendly label (e.g., `Contoso-Prod`)
   - **Tenant ID** — your Azure AD tenant GUID
   - **Client ID** — the Application (client) ID of your app registration
   - **Cloud** — `Commercial`, `GCC`, `GCCHigh`, or `DoD`
   - **Auth Method** — `Interactive` (browser popup) or `Client Secret`
   - **Client Secret** *(only for Client Secret auth)* — your app's secret value
3. Click **Save Profile** to persist it for future sessions.

> **📸 Screenshot needed:** `screenshots/profile-management-create.png`
> *Caption: The Login screen with all profile fields filled in: Profile Name, Tenant ID, Client ID, Cloud dropdown set to "Commercial", and Auth Method set to "Interactive".*

---

## Importing Profiles from a JSON File

If you manage multiple tenants, you can bulk-import profiles from a JSON file instead of entering them one by one.

1. On the Login screen, click **Import Profiles**.
2. Select a `.json` file containing one or more profile definitions.
3. Profiles are merged in — duplicates (same Tenant ID + Client ID) are skipped automatically.
4. The imported profiles appear immediately in the **Saved Profiles** dropdown.

> **📸 Screenshot needed:** `screenshots/profile-management-import.png`
> *Caption: The "Import Profiles" file picker dialog open, with a JSON file selected and the Saved Profiles dropdown showing multiple entries after a successful import.*

### Profile Template

A ready-to-use template is available at [`.github/profile-template.json`](https://github.com/adamgell/IntuneCommander/blob/main/.github/profile-template.json). Download it, fill in your real Tenant IDs and Client IDs, and import it directly.

#### Supported JSON shapes

**Array of profiles (recommended):**
```json
[
  {
    "name": "Contoso-Prod",
    "tenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "clientId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "cloud": "Commercial",
    "authMethod": "Interactive"
  },
  {
    "name": "Contoso-GCCHigh",
    "tenantId": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy",
    "clientId": "zzzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzzzzz",
    "cloud": "GCCHigh",
    "authMethod": "Interactive"
  }
]
```

**With Client Secret auth:**
```json
[
  {
    "name": "Automation-Account",
    "tenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "clientId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "cloud": "Commercial",
    "authMethod": "ClientSecret",
    "clientSecret": "your-secret-here"
  }
]
```

Valid `cloud` values: `Commercial`, `GCC`, `GCCHigh`, `DoD`
Valid `authMethod` values: `Interactive`, `ClientSecret`

---

## Switching Between Profiles

> **📸 Screenshot needed:** `screenshots/profile-management-switch.png`
> *Caption: The Saved Profiles dropdown expanded, showing multiple tenant profiles. One profile is highlighted and about to be selected.*

1. Open the **Saved Profiles** dropdown on the Login screen.
2. Select the profile you want to connect to.
3. Click **Connect** — authentication runs for the selected profile.

Each profile maintains its own token cache, so switching between tenants does not require re-authentication as long as tokens are still valid.

---

## Editing or Deleting a Profile

Profiles can be managed by editing the encrypted profiles file directly, or by deleting the file to start fresh. A profile editor UI is planned for a future release.

To reset all profiles:
1. Close Intune Commander.
2. Delete `%LOCALAPPDATA%\Intune.Commander\profiles.json` (Windows).
3. Relaunch and create new profiles.

---

## Security Notes

- Profile files are encrypted with AES via ASP.NET DataProtection. On Windows, encryption keys are further protected by DPAPI.
- `ClientSecret` values are stored within the encrypted profile file — they are never written to disk in plaintext.
- Keys are persisted to `%LocalAppData%\Intune.Commander\keys` on Windows.
- Profiles are local to your machine and are never transmitted to any external service.
