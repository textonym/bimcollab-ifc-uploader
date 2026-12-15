# BIMcollab IFC Uploader

> **Local Web UI + CLI** for uploading local or SharePoint `.ifc` / `.ifczip` models to **BIMcollab Nexus** via the **Documents API v1**.

[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-brightgreen.svg)](LICENSE)
[![Node.js >=20](https://img.shields.io/badge/Node.js-%3E%3D20-339933.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6.svg)](https://www.typescriptlang.org/)

---

## Features

- **BIMcollab Documents API v1 3-Step Upload Workflow:**
  1. `POST /spaces/{spaceGuid}/documents/v1/projects/{projectId}/documents/upload-tokens` *(or `project-phases/{phaseId}/documents/upload-tokens`)*
  2. Streaming `PUT <preSignedUploadUrl>` with `Content-Type: application/octet-stream` and `x-ms-blob-type: BlockBlob` *(no `Authorization` header sent to blob storage)*
  3. `PUT /spaces/{spaceGuid}/documents/v1/projects/{projectId}/documents` with metadata & `blobName`
- **Dual BIMcollab Authentication:**
  - **Bearer Token:** Quick paste with automatic `spaceGuid` extraction from the JWT payload.
  - **OAuth 2.0:** Supports both **Refresh Token** (unattended CLI/automation) and **PKCE interactive sign-in** (from the Local Web UI).
- **Smart Upsert & Dry-Run Preview:**
  - Automatically matches existing project documents by `documentNumber`, `fileName`, or filename stem (Unicode NFC-normalized — full UTF-8 support for umlauts `ä/ö/ü/ß` and international characters).
  - Automatically increments `versionNumber` (`1` → `2`, `01` → `02`, `v1` → `v2`, `1.0` → `2.0`, `A` → `B`) instead of overwriting or failing.
  - Includes a **Dry Run** mode to preview the create vs. new-version plan before uploading.
- **Local & SharePoint Sources:**
  - **Local Files & Folders:** Drag-and-drop in the Web UI or recursive folder upload in the CLI (also works directly on OneDrive-synced SharePoint folders).
  - **SharePoint via Microsoft Graph API:** Supports **Device Code Flow**, **Client Credentials**, and **Direct Graph Access Token** to browse Sites → Document Libraries → Folders or resolve any SharePoint sharing URL directly.

---

## Architecture

```mermaid
flowchart LR
    Local["Local .ifc / .ifczip\n(or OneDrive-Synced SharePoint)"] --> Uploader
    SP["SharePoint Online\n(Microsoft Graph API)"] -->|"Stream to temp disk"| Uploader

    subgraph Uploader["BIMcollab IFC Uploader (Web UI + CLI)"]
        Upsert["Smart Upsert Matcher\n(NFC UTF-8 + Version Bump)"]
        Step1["1. POST upload-tokens"]
        Step2["2. PUT Pre-Signed BlockBlob"]
        Step3["3. PUT documents metadata"]
        Upsert --> Step1 --> Step2 --> Step3
    end

    Step1 --> BC["BIMcollab Nexus\nDocuments API v1"]
    Step2 --> Blob["Azure Blob Storage"]
    Step3 --> BC
```

---

## Quick Start

### Prerequisites
- **Node.js 20+** (tested on Node.js 22 LTS)

### Install & Build

```bash
npm install
npm run build
```

*(Optional)* Copy `env.example` to `.env` to pre-fill your default BIMcollab / Entra ID settings:

```bash
cp env.example .env
```

---

### 1. Local Web UI

```bash
npm run start:ui
# Open http://localhost:4780
```

In the Web UI:
1. Connect to **BIMcollab Nexus** using a **Bearer Token** or **OAuth 2.0**.
2. Select your target **Project** (and optional **Project Phase**, **Manufacturer / Company**, **Discipline**).
3. Review existing IFC documents and choose **Smart Upsert** / **Dry Run**.
4. Drag-and-drop local `.ifc` / `.ifczip` files **or** connect **SharePoint (Microsoft Graph)** to browse and transfer files with live SSE progress bars.

---

### 2. CLI Usage

#### List accessible projects & companies

```bash
node dist/cli.js list-projects --token "<BEARER_TOKEN>"
```

#### Upload local IFC files or a folder (including OneDrive-synced SharePoint folders)

```bash
# Dry-run preview first
node dist/cli.js upload-local "./models" -r \
  --project "<PROJECT_ID>" \
  --token "<BEARER_TOKEN>" \
  --dry-run

# Actual upload (Smart Upsert enabled by default)
node dist/cli.js upload-local "./models" -r \
  --project "<PROJECT_ID>" \
  --manufacturer "<COMPANY_ID>" \
  --token "<BEARER_TOKEN>"
```

#### Upload directly from SharePoint via Microsoft Graph

```bash
# Interactive Microsoft Device Code sign-in using a SharePoint folder/file URL
node dist/cli.js upload-sharepoint \
  --url "https://contoso.sharepoint.com/sites/BIM/Shared%20Documents/Models" \
  --recursive \
  --azure-tenant-id "<TENANT_ID>" \
  --azure-client-id "<CLIENT_ID>" \
  --project "<PROJECT_ID>" \
  --token "<BEARER_TOKEN>"

# Headless automation (BIMcollab OAuth Refresh Token + Entra ID Client Credentials)
node dist/cli.js upload-sharepoint \
  --site-url "https://contoso.sharepoint.com/sites/BIM" \
  --drive "Documents" -r \
  --sp-auth client-credentials \
  --auth oauth \
  --project "<PROJECT_ID>"
```

---

## Microsoft Entra ID Setup (for Direct SharePoint Graph Access)

1. Open **Microsoft Entra admin center → App registrations → New registration**.
2. Under **API permissions → Add a permission → Microsoft Graph**:
   - **Device Code Flow (interactive):** Add **Delegated** permissions `Files.Read.All`, `Sites.Read.All`, `User.Read`, and enable **Authentication → Advanced settings → Allow public client flows = Yes**.
   - **Client Credentials Flow (headless):** Add **Application** permissions `Files.Read.All`, `Sites.Read.All` and click **Grant admin consent**.
3. Copy **Directory (tenant) ID** and **Application (client) ID** into `.env` (`AZURE_TENANT_ID`, `AZURE_CLIENT_ID`).

> **Enterprise Note:** If your organization restricts unapproved Microsoft Graph apps via Admin Consent, you can sync your SharePoint library locally via **OneDrive Sync** and upload from that synced folder using the **Local Files** tab or `upload-local` CLI without needing an Entra ID App Registration.

---

## Testing

```bash
npm test
```

The test suite uses Node's built-in `node:test` runner with local mock HTTP servers to verify:
- JWT `spaceGuid` extraction and Bearer token normalization
- UTF-8 / German umlaut (`ä/ö/ü`) filename recovery from multipart uploads and NFC/NFD document matching
- Smart Upsert version incrementing and fallback handling
- Full 3-step BIMcollab upload (verifying `Authorization` is omitted on the Azure BlockBlob `PUT`)
- End-to-end SharePoint Graph streaming download → BIMcollab upload

---

## Disclaimer & License

This is an independent community tool and is not affiliated with KUBUS BV / BIMcollab or Microsoft.

Licensed under the **Mozilla Public License 2.0 ([MPL-2.0](LICENSE))**.
