# Deployment & Registration Guide

This document covers how to build, deploy, and register the **Quick-Access Sidebar** FLP plugin on an ABAP backend (on-premise or S/4HANA Cloud Private Edition).

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Node.js 18+ | `node -v` to verify |
| npm 9+ | `npm -v` to verify |
| ABAP user | Needs authorisation objects `S_DEVELOP` (DEVCLASS write) and `S_TRANSPRT` |
| Transport request | Create one in SE09 / SE10 before deploying (skip for `$TMP`) |
| Network access | Your machine must be able to reach the ABAP host on HTTPS (port 443 or 44300) |

---

## 1. Initial Setup

### 1.1 Install dependencies

```powershell
npm install
```

### 1.2 Configure credentials

```powershell
copy .env.example .env
```

Open `.env` and fill in your ABAP credentials:

```
ABAP_USERNAME=your_abap_username
ABAP_PASSWORD=your_abap_password
```

> `.env` is listed in `.gitignore` and will never be committed to source control.

### 1.3 Configure the deployment target

Open `ui5-deploy.yaml` and replace the three placeholders:

```yaml
target:
  url: https://<YOUR-ABAP-HOST>     # e.g. https://my-s4.company.com or https://my-s4.company.com:44300
  client: "100"                     # your SAP client number (3 digits)
  scp: false                        # set to true for BTP ABAP Environment (steampunk)

app:
  name: ZQUICKACCESS_PLG            # BSP app name — max 15 chars, must start with Z or Y
  package: ZLOCAL                   # ABAP package (use $TMP for local/temporary)
  transport: <YOUR-TRANSPORT-REQUEST> # e.g. NW1K900123 — omit / leave blank for $TMP
```

---

## 2. Build & Deploy

### Build only (no deployment)

Compiles the plugin into the `dist/` folder for inspection:

```powershell
npm run build
```

### Build + deploy to ABAP

Builds and uploads in one step:

```powershell
npm run deploy
```

What happens under the hood:

1. `ui5 build` compiles the sources and excludes the `test/` folder.
2. The `deploy-to-abap` task (from `@sap/ux-ui5-tooling`) pushes the compiled output to the ABAP BSP repository as application `ZQUICKACCESS_PLG`.
3. If a transport request was configured, the change is automatically recorded in it.

> On first deployment the BSP application is **created**. Subsequent runs **update** it in place.

---

## 3. Register the Plugin in the Fiori Launchpad

Deploying the BSP application makes the code available on the server, but the FLP shell will not load it until it is registered as a plugin. Follow the steps below.

### 3.1 Open the FLP Plugin Configuration

1. Log on to the ABAP system with an administrator account.
2. Run transaction `/UI2/FLP_CUS` **or** open the SAP Fiori Launchpad Designer and navigate to **Plugin Management**.

### 3.2 Create a new plugin entry

| Field | Value |
|---|---|
| **Plugin ID** | `com.example.quickAccessSidebar` |
| **Name / Description** | Quick-Access Sidebar |
| **Component** | `com.example.quickAccessSidebar` |
| **BSP Application** | `ZQUICKACCESS_PLG` |
| **BSP Application Namespace** | *(leave empty)* |
| **Enabled** | Yes |

### 3.3 Assign the plugin to a scope / role

Plugins are activated per **site** (FLP site / scope):

1. In `/UI2/FLP_CUS`, expand the site you want to add the plugin to.
2. Under **Plugins**, click **Add** and select `com.example.quickAccessSidebar`.
3. Save and activate the configuration.

Alternatively, assign the plugin via PFCG roles:

1. Open transaction `PFCG` and edit the relevant role.
2. Go to the **Menu** tab.
3. Add a new entry of type **SAP Fiori Launchpad Plugin**.
4. Enter the plugin component ID `com.example.quickAccessSidebar`.
5. Save and re-generate the role profile.

### 3.4 Verify in the browser

1. Open the Fiori Launchpad in the browser.
2. Hard-refresh (Ctrl+Shift+R) to clear any cached shell configuration.
3. A **hamburger / menu icon** should appear in the shell header on the right side.
4. Click it to toggle the Quick-Access Sidebar open and closed.

---

## 4. Updating the Plugin

To push a new version after making code changes:

```powershell
npm run deploy
```

The BSP application is updated in place. Users will pick up the new version on their next page load (or after a hard-refresh if the browser has cached the old files).

---

## 5. Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| `401 Unauthorized` during deploy | Wrong credentials in `.env` | Double-check `ABAP_USERNAME` / `ABAP_PASSWORD` |
| `403 Forbidden` during deploy | Missing ABAP authorisations | Ensure the user has `S_DEVELOP` (DEVCLASS write) and `S_TRANSPRT` |
| `ETIMEDOUT` / connection refused | Host / port unreachable | Check `url` in `ui5-deploy.yaml`; confirm VPN is active if required |
| Plugin icon does not appear | Plugin not assigned to site/role | Re-check step 3.3 / 3.4 |
| Plugin loads but sidebar is empty | FLP renderer API mismatch | Ensure the SAPUI5 version on the server is ≥ 1.71 |
| Changes not reflected after deploy | Browser cache | Hard-refresh (Ctrl+Shift+R) or clear the browser cache |
