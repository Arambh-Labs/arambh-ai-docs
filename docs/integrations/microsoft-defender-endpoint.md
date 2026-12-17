---
layout: default
title: Microsoft Defender for Endpoint
permalink: /docs/integrations-guide/microsoft-defender-endpoint/
parent: Integrations Guide
nav_order: 17
---

# Microsoft Defender for Endpoint

Integrate with Microsoft Defender for Endpoint to investigate alerts and incidents, run Advanced Hunting queries, and take response actions on devices and files.

**Category:** Endpoint (EDR)

**Description:** Microsoft Defender for Endpoint is Microsoft's endpoint detection and response (EDR) platform. Arambh AI uses the Microsoft Defender API (`https://api.security.microsoft.com`) to read alerts, incidents and the entities linked to an alert, and to run KQL Advanced Hunting queries. Response actions use the same API to scan, isolate and collect forensics from devices, quarantine files, run live response scripts, and block file hashes with custom indicators.

---

## Table of Contents
- [Configuration](#configuration)
- [Required Permissions](#required-permissions)
- [Setup Instructions](#setup-instructions)
- [Supported Actions](#supported-actions)
  - Investigation
    - [Get Alerts](#1-get-alerts)
    - [Get Alert Details](#2-get-alert-details)
    - [Get Alert Machines](#3-get-alert-machines)
    - [Get Alert IPs](#4-get-alert-ips)
    - [Get Alert Files](#5-get-alert-files)
    - [Get Alert Domains](#6-get-alert-domains)
    - [Get Alert Users](#7-get-alert-users)
    - [Get Incident Details](#8-get-incident-details)
    - [Run Advanced Hunting Query](#9-run-advanced-hunting-query)
  - Response
    - [Run Antivirus Scan](#10-run-antivirus-scan)
    - [Collect Investigation Package](#11-collect-investigation-package)
    - [Stop and Quarantine File](#12-stop-and-quarantine-file)
    - [Quarantine Host](#13-quarantine-host)
    - [Unquarantine Host](#14-unquarantine-host)
    - [Run Live Response Script](#15-run-live-response-script)
    - [Get Machine Action](#16-get-machine-action)
    - [Block File Hash](#17-block-file-hash)
    - [Unblock File Hash](#18-unblock-file-hash)
- [Troubleshooting](#troubleshooting)

---

## Configuration

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Tenant ID** | String | Yes | Microsoft Entra ID (Azure AD) Directory (tenant) ID |
| **Client ID** | String | Yes | Application (client) ID of the app registration |
| **Client Secret** | Password | Yes | Client secret value of the app registration |

---

## Required Permissions

### API Permissions (app registration)

All permissions are **Application permissions**, and admin consent must be granted.

**WindowsDefenderATP** (investigation and response):

| Permission | Required for |
|------------|--------------|
| `Alert.Read.All` | Get Alerts, Get Alert Details and the connection test |
| `Machine.Read.All` | Get Alert Machines, and looking up a device by computer name in response actions |
| `Ip.Read.All` | Get Alert IPs |
| `File.Read.All` | Get Alert Files |
| `URL.Read.All` | Get Alert Domains |
| `User.Read.All` | Get Alert Users |
| `AdvancedQuery.Read.All` | Run Advanced Hunting Query |
| `Machine.Scan` | Run Antivirus Scan |
| `Machine.CollectForensics` | Collect Investigation Package |
| `Machine.StopAndQuarantine` | Stop and Quarantine File |
| `Machine.Isolate` | Quarantine Host and Unquarantine Host |
| `Machine.LiveResponse` | Run Live Response Script |
| `Machine.ReadWrite.All` | Get Machine Action |
| `Ti.ReadWrite.All` | Block File Hash and Unblock File Hash |

**Microsoft Threat Protection** (incidents):

| Permission | Required for |
|------------|--------------|
| `Incident.Read.All` | Get Incident Details |

If you only want investigation access, grant the read permissions and leave the response permissions out. Keep the response actions disabled in Arambh AI.

---

## Setup Instructions

### 1. Register an Application in Microsoft Entra ID

- Go to Azure Portal → Microsoft Entra ID → App registrations
- Click **New registration**
- Provide a name (e.g., "Arambh AI Defender Integration")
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
- Search for **WindowsDefenderATP** and select it
- Choose **Application permissions** and select the permissions you need from the [WindowsDefenderATP table](#api-permissions-app-registration)
- Click **Add permissions**
- To use Get Incident Details, repeat for **Microsoft Threat Protection** and add `Incident.Read.All`
- Click **Grant admin consent** (requires admin privileges)

### 4. Enable Live Response (optional)

Only needed for [Run Live Response Script](#15-run-live-response-script).

- In the Microsoft Defender portal, go to **Settings** → **Endpoints** → **Advanced features**
- Turn on **Live Response** (and **Live Response for Servers** if you will run scripts on servers)
- If your scripts are not signed, also turn on **Live Response unsigned script execution**
- Upload the scripts you want Arambh AI to run to the live response library (**Action center** → a device's live response session → **Upload file to library**)

### 5. Configure in Arambh AI

- Navigate to Integrations → Microsoft Defender for Endpoint
- In the **Configurations** tab, click **Add Configuration**
- Enter Tenant ID, Client ID and Client Secret (from steps 1 and 2)
- Click **Save** to save the configuration
- Test the connection. The test lists one alert, so it confirms the credentials and the `Alert.Read.All` permission
- In the **Actions** tab, enable the actions you want the platform to use

---

## Supported Actions

---

### 1. Get Alerts

Retrieve alerts, with OData filtering and paging.

**Action:** `microsoft_defender_endpoint--get_alerts`

#### Parameters

- `filter_query` (optional): OData `$filter` expression. Supported properties: `alertCreationTime`, `lastUpdateTime`, `incidentId`, `InvestigationId`, `id`, `assignedTo`, `detectionSource`, `lastEventTime`, `status`, `severity`, `category`
- `top` (optional): Maximum number of alerts to return, up to 10,000. Larger values are reduced to 10,000
- `skip` (optional): Number of alerts to skip, for paging
- `expand` (optional): Related entities to include, such as `evidence`
- `config_name` (optional): Configuration profile name

#### Examples

```json
{
  "filter_query": "alertCreationTime ge 2026-12-01T00:00:00Z and status eq 'New'",
  "top": 50,
  "expand": "evidence"
}
```

```json
{
  "filter_query": "category eq 'Malware' and severity in ('High', 'Medium')",
  "top": 200,
  "skip": 100
}
```

---

### 2. Get Alert Details

Retrieve a single alert by its ID.

**Action:** `microsoft_defender_endpoint--get_alert_details`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 3. Get Alert Machines

Retrieve the device linked to an alert.

**Action:** `microsoft_defender_endpoint--get_alert_machines`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 4. Get Alert IPs

Retrieve the IP addresses linked to an alert.

**Action:** `microsoft_defender_endpoint--get_alert_ips`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 5. Get Alert Files

Retrieve the files linked to an alert, with their SHA1, SHA256 and MD5 hashes.

**Action:** `microsoft_defender_endpoint--get_alert_files`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 6. Get Alert Domains

Retrieve the domains linked to an alert.

**Action:** `microsoft_defender_endpoint--get_alert_domains`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 7. Get Alert Users

Retrieve the user accounts linked to an alert.

**Action:** `microsoft_defender_endpoint--get_alert_users`

#### Parameters

- `alert_id` (required): The alert ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "alert_id": "da637399940798563025_226656227"
}
```

---

### 8. Get Incident Details

Retrieve a single incident, including its alerts, by its ID.

**Action:** `microsoft_defender_endpoint--get_incident_details`

#### Parameters

- `incident_id` (required): The incident ID
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "incident_id": "27632"
}
```

---

### 9. Run Advanced Hunting Query

Run a Kusto Query Language (KQL) Advanced Hunting query across Defender data.

**Action:** `microsoft_defender_endpoint--run_advanced_hunting_query`

#### Parameters

- `query` (required): The KQL query to execute. Time templates such as `{{now - 24h}}` are replaced with a `datetime()` value before the query runs
- `config_name` (optional): Configuration profile name

Advanced Hunting covers the last 30 days of Defender for Endpoint data, in tables such as `DeviceProcessEvents`, `DeviceNetworkEvents`, `DeviceFileEvents` and `DeviceLogonEvents`. The time column is `Timestamp`.

#### Example

```json
{
  "query": "DeviceProcessEvents | where Timestamp > ago(1d) | where FileName =~ 'powershell.exe' and ProcessCommandLine has '-enc' | project Timestamp, DeviceName, AccountName, ProcessCommandLine | take 10"
}
```

#### Returns

The Advanced Hunting response, with query statistics in `Stats`, the column schema in `Schema` and the rows in `Results`:

```json
{
  "Stats": { "ExecutionTime": 0.011, "dataset_statistics": [{ "table_row_count": 1, "table_size": 9973 }] },
  "Schema": [
    { "Name": "Timestamp", "Type": "DateTime" },
    { "Name": "DeviceName", "Type": "String" }
  ],
  "Results": [
    { "Timestamp": "2026-12-15T09:12:44Z", "DeviceName": "fin-ws-042.contoso.com" }
  ]
}
```

---

## Response Actions

Response actions (actions 10 to 18) change devices, files or tenant settings. Enable only the ones you want Arambh AI to use.

### How Response Actions Work

- **Choosing a device:** The `machine` parameter accepts either the Defender machine ID (40 hexadecimal characters) or the device's exact computer DNS name, such as `fin-ws-042.contoso.com`. A name must match exactly one device. If it matches several, the action fails and lists their IDs, so you can run it again with an ID. Looking up a name needs `Machine.Read.All`.
- **Comments:** Defender records a comment with every device action. Arambh AI sends `Arambh AI remediation: <action>`, followed by your `comment` if you give one.
- **Waiting for the result:** Device actions run asynchronously in Defender. Arambh AI waits about 30 seconds for the action to finish. Quick actions report `Completed`. Longer ones, such as a full scan, a live response script, or a device that is offline, report `still Pending` or `still InProgress` with a `machine_action_id`. Use [Get Machine Action](#16-get-machine-action) to check on them later.
- **Actions already running:** If the same scan, package collection, isolation or release is already running on the device, the action reports success with a note that it is already in progress, instead of failing.

#### Returns

A successful device action returns:

```json
{
  "status": "success",
  "result": "Completed: quarantine the host (Full isolation)",
  "machine_id": "1e5bc9d7e413ddd7902c2932e418702b84d0cc07",
  "computer_dns_name": "fin-ws-042.contoso.com",
  "machine_action_id": "5382f7ea-7557-4ab7-9782-d50480024a4e",
  "machine_action_status": "Succeeded",
  "machine_action": { "id": "5382f7ea-7557-4ab7-9782-d50480024a4e", "type": "Isolate", "status": "Succeeded" }
}
```

A failed action returns `"tool_call_status": "failed"` with the reason in `error` and the API response, when there is one, in `details`:

```json
{
  "error": "No Defender for Endpoint machine has the computer DNS name 'fin-ws-999'",
  "tool_call_status": "failed"
}
```

---

### 10. Run Antivirus Scan

Run a Microsoft Defender Antivirus scan on a device.

**Action:** `microsoft_defender_endpoint--run_antivirus_scan`

**Required permission:** `Machine.Scan`

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `scan_type` (optional): `Quick` or `Full` (default: `Quick`)
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "fin-ws-042.contoso.com",
  "scan_type": "Full",
  "comment": "Malware alert da637399940798563025_226656227"
}
```

---

### 11. Collect Investigation Package

Collect a forensic investigation package (autoruns, installed programs, network connections, event logs and more) from a device. Download the package from the device's page in the Defender portal.

**Action:** `microsoft_defender_endpoint--collect_investigation_package`

**Required permission:** `Machine.CollectForensics`

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "1e5bc9d7e413ddd7902c2932e418702b84d0cc07",
  "comment": "Collecting evidence for incident 27632"
}
```

---

### 12. Stop and Quarantine File

Stop any running processes of a file on a device and quarantine the file.

**Action:** `microsoft_defender_endpoint--stop_and_quarantine_file`

**Required permission:** `Machine.StopAndQuarantine`

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `sha1` (required): SHA1 hash of the file (40 hexadecimal characters). MD5 and SHA256 are not accepted by this action
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "fin-ws-042.contoso.com",
  "sha1": "87662bc3d60e4200ceaf7aae249d1c343f4b83c9"
}
```

---

### 13. Quarantine Host

Isolate a device from the network. The device stays connected to Defender, so you can still investigate it and release it.

**Action:** `microsoft_defender_endpoint--quarantine_host`

**Required permission:** `Machine.Isolate`

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `isolation_type` (optional, default: `Full`):
  - `Full`: cuts all network access except to Defender
  - `Selective`: like Full, but keeps Outlook, Teams and Skype working
  - `UnrestrictedExecution`: Full isolation that still lets processes run
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "fin-ws-042.contoso.com",
  "isolation_type": "Full",
  "comment": "Active ransomware behaviour detected"
}
```

---

### 14. Unquarantine Host

Release a device from network isolation.

**Action:** `microsoft_defender_endpoint--unquarantine_host`

**Required permission:** `Machine.Isolate`

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "fin-ws-042.contoso.com",
  "comment": "Device reimaged and verified clean"
}
```

---

### 15. Run Live Response Script

Run a script from the live response library on a device.

**Action:** `microsoft_defender_endpoint--run_live_response_script`

**Required permission:** `Machine.LiveResponse`

Live response must be turned on, and the script must already be in the live response library. See [Enable Live Response](#4-enable-live-response-optional).

#### Parameters

- `machine` (required): Machine ID or exact computer DNS name
- `script_name` (required): Name of a script in the live response library, such as `remediate.ps1`. Give the name only, not a path
- `args` (optional): Arguments passed to the script
- `comment` (optional): Comment recorded with the action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine": "fin-ws-042.contoso.com",
  "script_name": "remove_persistence.ps1",
  "args": "-TaskName UpdaterSvc"
}
```

Scripts often take longer than 30 seconds. Use [Get Machine Action](#16-get-machine-action) with the returned `machine_action_id` to check the result.

---

### 16. Get Machine Action

Check the status of a device action started by a response action.

**Action:** `microsoft_defender_endpoint--get_machine_action`

**Required permission:** `Machine.ReadWrite.All`

#### Parameters

- `machine_action_id` (required): The `machine_action_id` returned by the response action
- `config_name` (optional): Configuration profile name

#### Example

```json
{
  "machine_action_id": "5382f7ea-7557-4ab7-9782-d50480024a4e"
}
```

#### Returns

```json
{
  "status": "success",
  "machine_action": {
    "id": "5382f7ea-7557-4ab7-9782-d50480024a4e",
    "type": "RunAntiVirusScan",
    "status": "Succeeded",
    "machineId": "1e5bc9d7e413ddd7902c2932e418702b84d0cc07",
    "computerDnsName": "fin-ws-042.contoso.com",
    "requestorComment": "Arambh AI remediation: Full antivirus scan",
    "creationDateTimeUtc": "2026-12-15T09:20:11Z",
    "lastUpdateDateTimeUtc": "2026-12-15T09:41:53Z"
  }
}
```

`status` is one of `Pending`, `InProgress`, `Succeeded`, `Failed`, `TimeOut` or `Cancelled`.

---

### 17. Block File Hash

Block a file across your organization by creating a Defender custom file indicator.

**Action:** `microsoft_defender_endpoint--block_file_hash`

**Required permission:** `Ti.ReadWrite.All`

#### Parameters

- `file_hash` (required): MD5, SHA1 or SHA256 hash of the file. The hash type is detected from its length
- `action` (optional): `BlockAndRemediate`, `Block` or `AlertAndBlock` (default: `BlockAndRemediate`)
- `comment` (optional): Comment saved in the indicator's description
- `config_name` (optional): Configuration profile name

#### How Blocking Works

- The indicator applies to all devices in the tenant, has severity **High**, and generates an alert when the file is seen.
- Indicators created by Arambh AI have the title **Blocked by Krafter**, so you can find them under **Settings** → **Endpoints** → **Indicators** → **File hashes**.
- If the hash is already blocked by any indicator, the action reports success and makes no change.
- If an indicator for the hash already exists with a different action (for example `Allowed` or `Audit`), the action fails rather than overwrite that decision. Change it in the Defender portal if needed.

#### Example

```json
{
  "file_hash": "275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f",
  "action": "BlockAndRemediate",
  "comment": "Payload from phishing incident 27632"
}
```

---

### 18. Unblock File Hash

Remove a file hash block created by Arambh AI.

**Action:** `microsoft_defender_endpoint--unblock_file_hash`

**Required permission:** `Ti.ReadWrite.All`

#### Parameters

- `file_hash` (required): MD5, SHA1 or SHA256 hash of the file
- `config_name` (optional): Configuration profile name

#### How Unblocking Works

- Only indicators titled **Blocked by Krafter** are removed. Indicators created by people or other tools are never deleted. If the only indicator for the hash was created elsewhere, the action fails and asks you to remove it in the Defender portal.
- If there is no indicator for the hash, the action reports that the hash is not blocked.

#### Example

```json
{
  "file_hash": "275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f"
}
```

---

## Troubleshooting

| Message | Likely cause | Fix |
|---------|--------------|-----|
| `Failed to obtain access token` | Wrong Tenant ID, Client ID or Client Secret, or the secret has expired | Check the values on the app registration's Overview page and create a new client secret if needed. The error includes Entra ID's `AADSTS` code, which names the exact problem |
| `Unauthorized. Token invalid or expired.` | The token was rejected | Confirm the app registration belongs to the same tenant as your Defender for Endpoint deployment |
| `Forbidden. App lacks required permissions.` | The app has no `Alert.Read.All` permission, or admin consent was not granted | Add the permission and click **Grant admin consent** |
| `Refused with both the existing token and the Defender for Endpoint (api.securitycenter.microsoft.com) token` | The response action's permission is missing on **WindowsDefenderATP** | Add the permission listed for the action and grant admin consent |
| Get Incident Details returns `403` | `Incident.Read.All` is missing on **Microsoft Threat Protection** | Add it under Microsoft Threat Protection (not WindowsDefenderATP) and grant admin consent |
| `403` right after adding a permission | Tokens issued before the change don't contain the new permission | Wait up to an hour for the cached token to expire, or save the configuration again to get a new token |
| `No Defender for Endpoint machine has the computer DNS name '...'` | The name doesn't match a device exactly | Use the full DNS name as shown in the Defender device inventory, or the machine ID |
| `Computer name '...' matches N machines; use the machine ID` | Several devices share the name (for example after a reimage) | Run the action again with one of the machine IDs listed in `details` |
| `Cannot stop and quarantine the file: another action of this kind is already running` | A previous request for the device hasn't finished | Wait for it to finish, then check with Get Machine Action |
| `Invalid SHA1 '...'` | Stop and Quarantine File was given an MD5 or SHA256 | Use the file's SHA1, which Get Alert Files returns |
| `An indicator for this hash already exists with action '...'` | Someone allowed or audited the hash in Defender | Review the existing indicator in the Defender portal before blocking |
| Live response script fails | Live response is off, the script isn't in the library, or it is unsigned | See [Enable Live Response](#4-enable-live-response-optional) |
| Action reports `still Pending` | The device is offline or the action takes longer than 30 seconds | Check later with Get Machine Action. Defender runs the action when the device comes online, or times out |

---

**Related Integrations:**
- [Microsoft Sentinel](../microsoft-sentinel/) - SIEM log queries and incident management
- [Microsoft Azure Active Directory](../microsoft-azure-ad/) - User lookup and account response actions
- [Microsoft Office 365](../microsoft-office365/) - Email integration

**Back to:** [Integrations Overview](../)

**Last Updated:** December 2026
