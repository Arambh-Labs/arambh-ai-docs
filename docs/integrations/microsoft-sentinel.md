---
layout: default
title: Microsoft Sentinel
permalink: /docs/integrations-guide/microsoft-sentinel/
parent: Integrations Guide
nav_order: 15
---

# Microsoft Sentinel

Integrate with Microsoft Sentinel to query workspace logs with KQL and to triage, enrich and update Sentinel incidents.

**Category:** SIEM

**Description:** Microsoft Sentinel is Microsoft's cloud-native SIEM, built on an Azure Log Analytics workspace. Arambh AI uses two Microsoft APIs: the Log Analytics Query API to run KQL queries during investigations, and the Azure Resource Manager (Microsoft.SecurityInsights) API to read incidents, their alerts and entities, add comments, and update status, severity, classification and labels.

---

## Table of Contents
- [Configuration](#configuration)
- [Required Permissions](#required-permissions)
- [Setup Instructions](#setup-instructions)
- [Supported Actions](#supported-actions)
  - [Query Logs](#1-query-logs)
  - [Get Incident List](#2-get-incident-list)
  - [Get Incident Details](#3-get-incident-details)
  - [Get Incident Alerts](#4-get-incident-alerts)
  - [Get Incident Entities](#5-get-incident-entities)
  - [Create Incident Comment](#6-create-incident-comment)
  - [Update Incident](#7-update-incident)
- [Troubleshooting](#troubleshooting)

---

## Configuration

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Tenant ID** | String | Yes | Microsoft Entra ID (Azure AD) Directory (tenant) ID |
| **Client ID** | String | Yes | Application (client) ID of the app registration |
| **Client Secret** | Password | Yes | Client secret value of the app registration |
| **Subscription ID** | String | Yes | Azure subscription ID that contains the Sentinel workspace |
| **Resource Group** | String | Yes | Name of the resource group that contains the Sentinel workspace |
| **Workspace Name** | String | Yes | Name of the Log Analytics workspace Sentinel is enabled on. Use the workspace **name**, not the workspace ID (GUID) |

**Note:** Only client secret authentication is supported. Certificate-based authentication is not currently available for this integration.

---

## Required Permissions

The integration calls two APIs, so the app needs access to both. It requests a separate token for each:

| API | OAuth Scope | Used by |
|-----|-------------|---------|
| Log Analytics Query API | `https://api.loganalytics.io/.default` | Query Logs |
| Azure Resource Manager | `https://management.azure.com/.default` | All incident actions and the connection test |

### API Permissions (app registration)

- **Log Analytics API** → `Data.Read`
- **Permission Type:** Application permissions (client credentials flow)
- Admin consent must be granted

### Azure RBAC Roles (on the Log Analytics workspace)

API permissions alone are not enough. The app's service principal also needs Azure role assignments on the workspace (or on its resource group):

| Role | Required for |
|------|--------------|
| **Log Analytics Reader** | Query Logs |
| **Microsoft Sentinel Responder** | Listing and reading incidents, alerts and entities, adding comments, and updating incidents |

If you only want read access to incidents, assign **Microsoft Sentinel Reader** instead of Responder, and leave the Create Incident Comment and Update Incident actions disabled in Arambh AI.

---

## Setup Instructions

### 1. Register an Application in Microsoft Entra ID

- Go to Azure Portal → Microsoft Entra ID → App registrations
- Click **New registration**
- Provide a name (e.g., "Arambh AI Sentinel Integration")
- Select **Accounts in this organizational directory only**
- Click **Register**
- From the **Overview** page, note the **Application (client) ID** and **Directory (tenant) ID**

### 2. Create a Client Secret

- Navigate to **Certificates & secrets**
- Click **New client secret**
- Provide a description and select an expiration period
- Copy the secret **value** immediately (it is only shown once)

### 3. Grant API Permissions

- Navigate to **API permissions**
- Click **Add a permission** → **APIs my organization uses**
- Search for **Log Analytics API** and select it
- Choose **Application permissions** → select `Data.Read`
- Click **Add permissions**
- Click **Grant admin consent** (requires admin privileges)

### 4. Assign Azure Roles on the Workspace

- Open your Log Analytics workspace in the Azure Portal
- Go to **Access control (IAM)** → **Add** → **Add role assignment**
- Select **Log Analytics Reader**, then under **Members** choose **User, group, or service principal** and select your app registration
- Click **Review + assign**
- Repeat for **Microsoft Sentinel Responder** (or **Microsoft Sentinel Reader** for read-only access)

Role assignments can take a few minutes to take effect.

### 5. Find Your Workspace Details

- In the Azure Portal, open the Log Analytics workspace
- On the **Overview** page, note the **Subscription ID**, **Resource group** and the workspace **Name**

### 6. Configure in Arambh AI

- Navigate to Integrations → Microsoft Sentinel
- In the **Configurations** tab, click **Add Configuration**
- Enter Tenant ID, Client ID and Client Secret (from steps 1 and 2)
- Enter Subscription ID, Resource Group and Workspace Name (from step 5)
- Click **Save** to save the configuration
- Test the connection. The test lists one incident from the workspace, so it confirms the credentials, the Sentinel role and the workspace details
- In the **Actions** tab, enable the actions you want the platform to use

---

## Supported Actions

All actions accept an optional `config_name` parameter to select a configuration when you have more than one. If omitted, the default configuration is used.

**Incident IDs:** Actions that take an `incident_id` expect the incident's resource name, which is a GUID such as `c27c94d0-f8d5-434d-ba01-2d47a72f2d33`. This is the `name` field returned by [Get Incident List](#2-get-incident-list), not the incident number shown in the Sentinel portal.

---

### 1. Query Logs

Run a Kusto Query Language (KQL) query against the Sentinel workspace.

**Action:** `microsoft_sentinel--query_logs`

#### Parameters

- `query` (required): The KQL query to execute
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "query": "SigninLogs | where TimeGenerated > ago(1d) | where ResultType != 0 | summarize FailedSignIns = count() by UserPrincipalName | top 10 by FailedSignIns"
}
```

#### Returns

Each result table is returned with its rows as objects keyed by column name:

```json
{
  "status": "success",
  "tables": [
    {
      "name": "PrimaryResult",
      "rows": [
        { "UserPrincipalName": "john.doe@company.com", "FailedSignIns": 42 },
        { "UserPrincipalName": "jane.roe@company.com", "FailedSignIns": 17 }
      ]
    }
  ]
}
```

If the query fails (for example, a KQL syntax error), the action returns `"status": "failed"` with the error from the API in `message`.

---

### 2. Get Incident List

Retrieve Sentinel incidents, filtered by status, severity and creation time.

**Action:** `microsoft_sentinel--get_incident_list`

#### Parameters

- `status` (optional): `New`, `Active` or `Closed`
- `severity` (optional): `High`, `Medium`, `Low` or `Informational`
- `created_datetime` (optional): Return incidents created at or after this time. Accepts an ISO 8601 timestamp or a time template
- `top` (optional): Number of incidents to return, 1 to 1000 (default: `50`)
- `order_by` (optional): Data sort expression (default: `properties/createdTimeUtc desc`)
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "status": "New",
  "severity": "High",
  "created_datetime": "{{now - 1d}}",
  "top": 20
}
```

### 3. Get Incident Details

Retrieve a single incident by its ID.

**Action:** `microsoft_sentinel--get_incident_details`

#### Parameters

- `incident_id` (required): The incident's GUID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "incident_id": "c27c94d0-f8d5-434d-ba01-2d47a72f2d33"
}
```
---

### 4. Get Incident Alerts

Retrieve the alerts that make up an incident.

**Action:** `microsoft_sentinel--get_incident_alerts`

#### Parameters

- `incident_id` (required): The incident's GUID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "incident_id": "c27c94d0-f8d5-434d-ba01-2d47a72f2d33"
}
```

---

### 5. Get Incident Entities

Retrieve the entities (accounts, hosts, IP addresses, files and so on) linked to an incident.

**Action:** `microsoft_sentinel--get_incident_entities`

#### Parameters

- `incident_id` (required): The incident's GUID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "incident_id": "c27c94d0-f8d5-434d-ba01-2d47a72f2d33"
}
```
---

### 6. Create Incident Comment

Add a comment to an incident, for example to record investigation findings.

**Action:** `microsoft_sentinel--create_incident_comment`

**Required role:** Microsoft Sentinel Responder

#### Parameters

- `incident_id` (required): The incident's GUID
- `message` (required): The comment text
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "incident_id": "c27c94d0-f8d5-434d-ba01-2d47a72f2d33",
  "message": "Arambh AI investigation: 42 failed sign-ins from 203.0.113.45 followed by a successful sign-in. Recommend resetting the user's password."
}
```
---

### 7. Update Incident

Update an incident's title, description, status, severity, classification or labels.

**Action:** `microsoft_sentinel--update_incident`

**Required role:** Microsoft Sentinel Responder

#### Parameters

- `incident_id` (required): The incident's GUID
- `title` (optional): New incident title
- `description` (optional): New incident description
- `status` (optional): `New`, `Active` or `Closed`
- `severity` (optional): `High`, `Medium`, `Low` or `Informational`
- `classification` (optional): `Undetermined`, `TruePositive`, `BenignPositive` or `FalsePositive`
- `classification_reason` (optional): `SuspiciousActivity`, `SuspiciousButExpected`, `IncorrectAlertLogic` or `InaccurateData`
- `classification_comment` (optional): Free-text explanation of the classification
- `labels` (optional): Comma-separated labels to add (e.g., `phishing,reviewed-by-ai`)
- `config_name` (optional): Configuration profile name

#### How Updates Are Applied

- Fields you leave out keep their current values. The incident's current owner is also kept.
- Labels are **added** to the existing labels. Labels already on the incident are not duplicated. This action cannot remove labels.
- Sentinel requires a `classification` when setting `status` to `Closed`. Valid reasons depend on the classification: `TruePositive` uses `SuspiciousActivity`, `BenignPositive` uses `SuspiciousButExpected`, and `FalsePositive` uses `IncorrectAlertLogic` or `InaccurateData`.
- The update uses the incident's current etag. If someone else changes the incident while the update is in progress, Sentinel rejects the update. Run the action again to apply it to the latest version.

#### Example: Close an Incident as a False Positive

```json
{
  "incident_id": "c27c94d0-f8d5-434d-ba01-2d47a72f2d33",
  "status": "Closed",
  "classification": "FalsePositive",
  "classification_reason": "IncorrectAlertLogic",
  "classification_comment": "Sign-ins came from the corporate VPN egress range during a scheduled password rotation.",
  "labels": "reviewed-by-ai"
}
```
---

## Troubleshooting

| Message | Likely cause | Fix |
|---------|--------------|-----|
| `Failed to obtain access token` | Wrong Tenant ID, Client ID or Client Secret, or the secret has expired | Check the values on the app registration's Overview page and create a new client secret if needed |
| `Unauthorized. Token invalid or expired.` | The token was rejected | Confirm the app registration belongs to the same tenant as the subscription |
| `Forbidden. App lacks required permissions.` | The service principal has no Sentinel role on the workspace | Assign **Microsoft Sentinel Responder** (or Reader) on the workspace and wait a few minutes |
| `Workspace not found` | Subscription ID, Resource Group or Workspace Name is wrong | Copy the values from the workspace's Overview page. Use the workspace **name**, not its GUID |
| `Access denied` or `403` on Query Logs only | Missing Log Analytics access | Assign **Log Analytics Reader** on the workspace and confirm admin consent was granted for `Data.Read` |
| Query Logs returns `"status": "failed"` | The KQL query is invalid or references a table that doesn't exist in the workspace | Read the error in `message`, then correct the query |
| Update Incident fails when closing | `classification` is missing | Provide `classification` (and a matching `classification_reason`) with `status: "Closed"` |

---

**Related Integrations:**
- [Microsoft Azure Active Directory](../microsoft-azure-ad/) - User lookup and account response actions
- [Microsoft Office 365](../microsoft-office365/) - Email integration
- [Microsoft Teams](../microsoft-teams/) - Teams messaging

**Back to:** [Integrations Overview](../)

**Last Updated:** December 2026
