---
layout: default
title: CrowdStrike Falcon Next-Gen SIEM
permalink: /docs/integrations-guide/crowdstrike-falcon-ngsiem/
parent: Integrations Guide
nav_order: 16
---

# CrowdStrike Falcon Next-Gen SIEM

Integration with CrowdStrike Falcon Next-Gen SIEM (NGSIEM) for alert triage and log search.

**Category:** SIEM (Security Information and Event Management)

**Description:** Fetch NGSIEM alerts and run CrowdStrike Query Language (CQL) searches against NGSIEM repositories.

---

## Table of Contents
- [Configuration](#configuration)
- [Required Permissions](#required-permissions)
- [Setup Instructions](#setup-instructions)
- [Supported Actions](#supported-actions)
  - [Fetch Alerts](#1-fetch-alerts)
  - [Run Search](#2-run-search)
- [Best Practices](#best-practices)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)

---

## Configuration

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Server URL** | String | Yes | CrowdStrike API base URL for your cloud. Defaults to `https://api.crowdstrike.com` |
| **Client ID** | String | Yes | Client ID of the CrowdStrike API client |
| **Client Secret** | Password | Yes | Client secret of the CrowdStrike API client |

### Server URL by CrowdStrike Cloud

| Cloud | Server URL |
|-------|------------|
| US-1 | `https://api.crowdstrike.com` |
| US-2 | `https://api.us-2.crowdstrike.com` |
| EU-1 | `https://api.eu-1.crowdstrike.com` |
| US-GOV-1 | `https://api.laggar.gcw.crowdstrike.com` |

---

## Required Permissions

The API client must have the following API scopes:

| Scope | Required For |
|-------|-------------|
| **Alerts: READ** | Fetch Alerts |
| **NGSIEM: WRITE** | Run Search: starting a search, and stopping one that times out |
| **NGSIEM: READ** | Run Search: reading search status and results |
| **NGSIEM Parsers: READ** | Lets Arambh AI agents learn the fields of your data sources from your NGSIEM parsers, so they can build accurate CQL queries |

**Note:** Starting a search is a write operation in the CrowdStrike API, so Run Search needs **NGSIEM: WRITE** even though it does not change any data.

---

## Setup Instructions

### 1. Create an API Client in Falcon

- Falcon Console → **Support and resources → API clients and keys**
- Click **Create API client**
- Name: "Arambh AI Integration"
- Select the scopes listed under [Required Permissions](#required-permissions)
- Click **Create**
- **Important:** Copy the Client ID and Client Secret immediately. The secret is shown only once

### 2. Test API Access

Request a token with the following curl command:

```bash
curl -X POST "https://api.crowdstrike.com/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=your-client-id&client_secret=your-client-secret"
```

A successful response contains an `access_token`. Use the Server URL for your cloud in place of `https://api.crowdstrike.com`.

### 3. Configure in Arambh AI

- Navigate to **Integrations → CrowdStrike Falcon Next-Gen SIEM**
- In the **Configurations** tab, click **Add Configuration**
- Enter the **Server URL**, **Client ID** and **Client Secret**
- Click **Save**. The health check confirms the credentials and checks that the API client has every scope listed under [Required Permissions](#required-permissions). To check the NGSIEM search scopes, it runs a search for one event over the last five minutes in `search-all` and then stops it
- In the **Actions** tab, enable the actions you want the platform to use

---

## Supported Actions

### 1. Fetch Alerts

Retrieve alerts from CrowdStrike Falcon Next-Gen SIEM, most recent first.

**Action:** `crowdstrike_falcon_ngsiem--fetch_alerts`

#### Parameters

- `start_time` (optional): Only return alerts created at or after this time. Accepts a time template (e.g. `{{now - 24h}}`), an ISO-8601 timestamp, or epoch milliseconds
- `end_time` (optional): Only return alerts created at or before this time. Same formats as `start_time`
- `limit` (optional): Maximum number of alerts to return. Defaults to `50`
- `product` (optional): Alert product to fetch. Defaults to `ngsiem`, the alerts raised by NGSIEM correlation rules. Pass an empty string to fetch alerts from every Falcon product
- `filter` (optional): Additional Falcon Query Language (FQL) filter, combined with the time range and product
- `search_text` (optional): Free text searched across all alert metadata
- `sort` (optional): Sort order as `<field>|<asc|desc>`. Defaults to `created_timestamp|desc`
- `include_hidden` (optional): Also return alerts that were hidden in the Falcon console. Defaults to `false`
- `config_name` (optional): Configuration profile name

---

### 2. Run Search

Run a CrowdStrike Query Language (CQL) search against an NGSIEM repository, wait for it to finish, and return the events.

**Action:** `crowdstrike_falcon_ngsiem--initiate_search_sync`

#### Parameters

- `query_string` (required): The CQL query to execute (e.g. `#Vendor="microsoft" | head(20)`)
- `repository` (optional): NGSIEM repository or view to search. Defaults to `search-all`. Other common values: `investigate_view`, `third-party`
- `start` (optional): Start of the search window. Accepts an ISO-8601 timestamp, epoch milliseconds, or a time template (e.g. `{{now - 24h}}`)
- `end` (optional): End of the search window. Same formats as `start`
- `use_ingest_time` (optional): Search on ingest time instead of event time. Defaults to `false`
- `ingest_start` (optional): Start of the ingest-time window
- `ingest_end` (optional): End of the ingest-time window
- `timeout` (optional): Maximum number of seconds to wait for the search to finish. Defaults to `180`
- `additional_fields` (optional): Extra fields to send with the search request, such as `{"timeZone": "UTC"}`
- `config_name` (optional): Configuration profile name

---

## Best Practices

### 1. Search Performance

- **Limit Time Ranges:** Set `start` and `end` to the window you need
- **Filter on Tagged Fields First:** Start queries with tag filters such as `#Vendor` or `#type`. NGSIEM searches tagged fields fastest
- **Limit Results:** End exploratory queries with `head()` or an aggregation such as `groupBy()`

**Example:**
```
#Vendor="microsoft" #event.module="windows" event.code=4625
| groupBy([source.ip], function=count())
| sort(_count, order=desc)
| head(20)
```

### 2. Alert Fetching

- **Use a Time Window:** Set `start_time` for scheduled alert collection, so that each run only fetches new alerts
- **Keep the Product Filter:** The default `ngsiem` product returns only NGSIEM alerts. Clear it only if you want endpoint, identity and other Falcon alerts too

---

## FAQ

### What is the difference between this integration and CrowdStrike Falcon LogScale?

Both run CQL searches through the same CrowdStrike API. This integration also fetches NGSIEM alerts, and reads your NGSIEM parsers so agents know the fields of your data sources. Use it if your data is in Falcon Next-Gen SIEM.

### What is the difference between this integration and CrowdStrike Falcon?

The CrowdStrike Falcon integration covers endpoint actions such as host containment, process and file hunting, and Real Time Response. This integration covers SIEM data: NGSIEM alerts and log search. You can enable both with the same API client if it has all the required scopes.

### Can I use multiple configurations?

Yes, use the `config_name` parameter to maintain separate configurations, for example one per CrowdStrike tenant.

### Which repository should I search?

`search-all` searches all your NGSIEM data, including Falcon endpoint telemetry and third-party data. To search only third-party data, use `third-party`.

### How do I find the parser name for a data source?

In the Falcon console, open the **Parsers** page under **Next-Gen SIEM**. Events parsed by a parser carry its name in `#type`, so `#type="<parser name>"` selects them.

---

## Troubleshooting

### "Authentication failed: 401 Client Error"

**Solution:**
CrowdStrike refused the credentials.
1. Verify the Client ID and Client Secret are copied correctly
2. Check the Server URL matches your CrowdStrike cloud. Credentials from one cloud do not work on another

### "API client cannot use: ..."

The message names one or more of: `Alerts: READ`, `NGSIEM Parsers: READ`, `NGSIEM: WRITE`, `NGSIEM: READ`.

**Solution:**
The health check found that the API client lacks a scope. In the Falcon console, edit the API client, add each scope named in the message, and save the configuration again.

### Search times out

**Solution:**
1. Increase the `timeout` parameter (default 180 seconds)
2. Narrow the time window with `start` and `end`
3. Add tag filters (`#Vendor`, `#type`) to the start of the query

### Query generation uses the wrong field names

**Solution:**
1. Check the API client has the **NGSIEM Parsers: READ** scope. Agents learn field names from your NGSIEM parsers
2. Fields created at search time by `parseJson()` or `kvParse()` are not defined in the parser. Name them explicitly in your request

---

**Related Integrations:**
- [IBM QRadar](ibm-qradar) - SIEM platform
- [Google Chronicle SecOps](google-chronicle-secops) - Security log querying

**Back to:** [Integrations Overview](../)

**Last Updated:** December 2026
