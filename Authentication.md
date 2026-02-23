# Authentication

Intune Commander supports two authentication methods and targets four Microsoft cloud environments. This page covers app registration setup, supported auth methods, and multi-cloud configuration.

---

## App Registration Setup

You must create an Azure AD app registration before connecting Intune Commander to a tenant. Each cloud environment requires a **separate** app registration in the corresponding Azure portal.

### Steps

1. Open the appropriate Azure portal for your cloud:

   | Cloud | Portal |
   |-------|--------|
   | Commercial / GCC | [portal.azure.com](https://portal.azure.com) |
   | GCC-High | [portal.azure.us](https://portal.azure.us) |
   | DoD | [portal.apps.mil](https://portal.apps.mil) |

2. Navigate to **Microsoft Entra ID → App Registrations → New registration**.
3. Name your app (e.g., `IntuneCommander-Prod`).
4. Set the **Redirect URI** to `http://localhost:45132` under **Mobile and desktop applications**.
5. Click **Register**.

> **📸 Screenshot needed:** `screenshots/auth-app-registration-new.png`
> *Caption: The "Register an application" form in the Azure portal with the name field filled in, the "Mobile and desktop applications" platform selected, and the redirect URI set to `http://localhost:45132`.*

6. Under **API permissions**, click **Add a permission → Microsoft Graph → Delegated permissions**.
7. Search for and add the following permissions:

   | Permission | Purpose |
   |-----------|---------|
   | `DeviceManagementConfiguration.ReadWrite.All` | Read and write device configurations and compliance policies |
   | `DeviceManagementApps.ReadWrite.All` | Read and write managed app policies and app assignments |
   | `DeviceManagementManagedDevices.ReadWrite.All` | Read managed device information |
   | `DeviceManagementRBAC.ReadWrite.All` | Read role definitions and assignments |
   | `DeviceManagementServiceConfig.ReadWrite.All` | Read enrollment configurations and terms |
   | `Policy.Read.All` | Read Conditional Access policies and named locations |
   | `Agreement.Read.All` | Read Terms of Use agreements |
   | `Group.Read.All` | Read group membership for assignments |
   | `Directory.Read.All` | Read directory objects (users, devices, groups) |
   | `CloudPC.ReadWrite.All` | Read and write Windows 365 Cloud PC provisioning policies |
8. Click **Grant admin consent for [your tenant]**.

> **📸 Screenshot needed:** `screenshots/auth-api-permissions.png`
> *Caption: The API permissions page for the app registration showing all required Microsoft Graph delegated permissions listed with a green "Granted" status after admin consent has been applied.*

---

## Authentication Methods

### Interactive (default)

The default and recommended method for human users. When you click **Connect**, a browser popup opens for you to sign in with your Microsoft credentials. A persistent token cache is stored per profile so subsequent connections do not require re-entering credentials.

> **📸 Screenshot needed:** `screenshots/auth-interactive-browser.png`
> *Caption: The Microsoft login browser popup that appears when connecting with Interactive authentication, showing the Microsoft sign-in page.*

| Property | Value |
|----------|-------|
| `authMethod` | `Interactive` |
| Requires client secret | No |
| Token cache | Yes (per profile) |
| Use case | Human administrators |

### Client Secret

For unattended or automated scenarios. The application authenticates as a service principal using a client ID and client secret — no browser popup required.

To use Client Secret auth:
1. In your app registration, go to **Certificates & secrets → New client secret**.
2. Copy the secret **Value** (it is only shown once).
3. In Intune Commander, set **Auth Method** to `Client Secret` and paste the secret.

> **📸 Screenshot needed:** `screenshots/auth-client-secret-profile.png`
> *Caption: The Login screen profile form with Auth Method set to "Client Secret" and the Client Secret field visible and populated.*

| Property | Value |
|----------|-------|
| `authMethod` | `ClientSecret` |
| Requires client secret | Yes |
| Token cache | No (credential-based, stateless) |
| Use case | Automation / service accounts |

---

## Multi-Cloud Configuration

Each cloud uses different Graph API endpoints and Azure authority hosts. Intune Commander selects them automatically based on the **Cloud** value in your profile.

| Cloud | Graph Endpoint | Authority Host |
|-------|---------------|----------------|
| `Commercial` | `https://graph.microsoft.com` | `AzurePublicCloud` |
| `GCC` | `https://graph.microsoft.com` | `AzurePublicCloud` |
| `GCCHigh` | `https://graph.microsoft.us` | `AzureGovernment` |
| `DoD` | `https://dod-graph.microsoft.us` | `AzureGovernment` |

> **Important:** GCC-High and DoD app registrations must be created in their respective government Azure portals. A Commercial app registration will not work for GCC-High or DoD tenants.

---

## Token Cache

When using **Interactive** authentication, Intune Commander stores a persistent MSAL token cache per profile. This means:

- You will not be prompted to sign in again unless your token expires.
- Each profile has an isolated cache — switching profiles does not affect other profiles' tokens.
- Logging out clears the token cache for the active profile.

---

## Permission Verification

After every successful connection, Intune Commander automatically checks whether your token contains all required Microsoft Graph permissions. The check is fire-and-forget — it never delays or blocks the connection.

### Permissions window

Open **Help → 🔑 Permissions...** (available only when connected) to view the full result:

| Section | Description |
|---------|-------------|
| **Summary pill** | Green — all permissions present; Red — one or more permissions missing |
| **Token type badge** | `Delegated` for Interactive auth; `App` for Client Secret auth |
| **Granted** | Permissions found in the token |
| **Missing** | Required permissions absent from the token — add these in your app registration and re-consent |
| **Extra** | Permissions beyond those required — informational only |

> **Tip:** If the summary pill is red, open the Permissions window to identify exactly which permissions are missing, then follow [App Registration Setup](#app-registration-setup) to add them and grant admin consent.

---

## Deferred Authentication Methods

The following auth methods are recognized in the codebase but are not yet implemented:

| Method | Status |
|--------|--------|
| Client Certificate | Deferred — requires cert-store integration |
| Managed Identity | Not applicable for desktop use |

Attempting to select an unsupported auth method will fail fast with a `NotSupportedException` rather than silently falling back to interactive auth.
