# GEMINI.md

# GEMINI.md — Context & Guidance for Gemini CLI with MCP Servers

## 1. Environment Overview

### Atlassian Cloud ID
- 8b955f56-db2c-4162-b2fc-68d914043c17
- **Primary Tools**:
  - CrowdStrike MCP Server: Security telemetry, detections, IOC searches, host/process details, quarantined files.
  - Wiz MCP Server: Cloud security posture, asset inventory, vulnerabilities, compliance data.
- **Goal**: Correlate endpoint telemetry with cloud asset and vulnerability data to accelerate incident response and threat hunting.
- **Execution**: Using Gemini CLI with configuration in `~/.gemini/settings.json`.

---

## 2. Data Sources

### CrowdStrike MCP
- Key data:
  - **Detections**: detection_id, severity, host info, IOC matches.
  - **Telemetry**: process start/stop, network connections.
  - **IOC Search**: file hashes, IPs, domains.
- Filtering:
  - `severity` levels: LOW, MEDIUM, HIGH, CRITICAL.
  - Host lookup by `hostname` or `device_id`.

### Wiz MCP
- Key data:
  - **Assets**: resource_id, cloud provider, region, tags.
  - **Vulnerabilities**: vulnerability_id, CVSS score, remediation steps.
  - **Compliance**: control_id, failed/ passed checks.
- Filtering:
  - By `subscription_id`, `project_id`, or `tag`.

---

## 3. Typical Queries

### Single Source
- **CrowdStrike**:  
  `Get recent CRITICAL detections for hostname=workstation-23`
- **Wiz**:  
  `List vulnerabilities for resource_id=aws-i-0abcd1234`

### Cross-Source
- `Get CrowdStrike alerts for hostname=server01 and check Wiz for related cloud vulnerabilities`
- `Find cloud assets in Wiz for IP=203.0.113.55 from CrowdStrike detection`

---

## 4. Output Format Guidelines
- Always include:
  - **Source**: [CrowdStrike] / [Wiz] / [Correlated]
  - **Timestamp**
  - **Severity**
  - **Key identifiers** (hostname, IP, resource_id, detection_id, vulnerability_id)
- Preferred formats:
  - Markdown tables for summaries.
  - JSON for raw structured data.
- Example table:

| Source       | Severity | Hostname     | Detection ID | Resource ID | Details Link |
|--------------|----------|--------------|--------------|-------------|--------------|
| CrowdStrike  | HIGH     | srv-01       | det-45678    | -           | [View](https://...) |
| Wiz          | CRITICAL | srv-01       | -            | res-12345   | [View](https://...) |

---

## 5. Constraints & Security
- Do **not** fabricate or guess data — return “No matching records found” if no data.
- Only query through configured MCP servers.
- No inclusion of API keys or credentials in outputs.
- If multiple matches are found, summarize then offer option to expand.

---

## 6. Glossary
- **Detection ID**: CrowdStrike alert identifier.
- **Resource ID**: Wiz asset identifier.
- **IOC**: Indicator of Compromise (hash, domain, IP).
- **CSPM**: Cloud Security Posture Management.

---

## 7. Example Correlation Workflow
```plaintext
1. Query CrowdStrike for HIGH/CRITICAL detections from last 24 hours.
2. Extract hostnames and IP addresses from results.
3. Query Wiz for assets matching hostnames/IPs.
4. Merge data sets on matching identifiers.
5. Present:
   - Summary table (markdown)
   - Suggested remediation priorities

---

## 8. API Usage

To optimize the number and type of API calls, follow these principles:

### 8.1 General Principles

2. **Search before Get:** For APIs that have both `search_*` and `get_*_details` functions (like Falcon), I will always use the `search` function first to find the specific IDs of the objects I need. Then, I will use the `get_details` function with those IDs. This is more efficient than fetching a large list of objects with full details.
2. **Filtering is Key:** I will use the `filter` parameter whenever possible to narrow down the results of a search. This reduces the amount of data that needs to be transferred and processed. I will consult the FQL guides for the Falcon API to construct valid filters.
3. **Paginate when Necessary:** For large result sets, I will use the `limit` and `offset` parameters to paginate through the results instead of trying to fetch everything at once.
4. **Request Only What's Needed:** I will use parameters like `facet` (in `falcon_search_vulnerabilities`) and `include_*` to request only the specific data fields I need.

### 8.2. Falcon API

The Falcon API has a consistent design based on the "Search before Get" principle.

1. Look up the Swagger file definition for Crowdstrike in `falcon-swagger.json` file in this project before searching the web.

3. **Core Pattern:**
    1.  Use a `search_*` tool (e.g., `falcon_search_hosts`, `falcon_search_incidents`) with a `filter` to get a list of IDs.
    2.  Use the corresponding `get_*_details` tool (e.g., `falcon_get_host_details`, `falcon_get_incident_details`) with the retrieved IDs to get full details.
4. **FQL:** The `filter` parameter uses FQL (Falcon Query Language). I must use the `falcon://.../fql-guide` resources to learn how to build the FQL queries for each tool.
5. **Key Tools:**
    *   `falcon_search_hosts` / `falcon_get_host_details`: For information about servers and endpoints.
    *   `falcon_search_vulnerabilities`: To find CVEs and other vulnerabilities. Use the `facet` parameter to get specific data like `host_info` or `remediation`.
    *   `falcon_search_incidents` / `falcon_get_incident_details`: For security incidents.
    *   `falcon_search_detections` / `falcon_get_detection_details`: For individual detection events.

### 8.3. Wiz API

The Wiz API seems to be centered around a powerful, generic query engine.

1. **Primary Tool:** `execute_wiz_query` is the most flexible tool for getting data from Wiz. I will use this for complex or custom queries.
2. **Helper Tools:** Tools like `get_issues`, `get_projects`, and `get_threats` are likely wrappers around `execute_wiz_query` for common tasks. I will use these for simpler, pre-defined queries.
3. **Cloud Inventory:** The main purpose of the Wiz API is to query cloud inventory data across AWS, GCP, and Azure.
