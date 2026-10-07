# Real-Time Threat Intelligence Enrichment Configuration (ELK & OpenCTI)

This document outlines the technical procedures to integrate OpenCTI threat intelligence into the Elastic Stack (ELK) ingestion pipeline, enabling real-time telemetry enrichment and UI deep-linking for SOC analysts.

---

## Phase 1: Establishing Enrich Policies (Dictionaries)

Execute the following commands in Kibana Dev Tools to declare enrichment policies utilizing OpenCTI indices. These policies extract critical Contextual Data (Tags, Labels, Threat Actor, and Software details) to provide Tier 1 Analysts with immediate context within the log viewer.

### 1. IP Address Policy
```json
PUT /_enrich/policy/opencti_ip_dictionary
{
  "match": {
    "indices": "opencti-*",
    "match_field": "threatintel.indicator.ip",
    "enrich_fields": [
      "threatintel.indicator.description", 
      "threatintel.indicator.provider", 
      "tags", 
      "labels", 
      "threat.group.name",
      "threat.software.name",
      "event.url"
    ]
  }
}
```

### 2. SHA 256 Policy
```json
PUT /_enrich/policy/opencti_hash_dictionary
{
  "match": {
    "indices": "opencti-*",
    "match_field": "threatintel.indicator.file.hash.sha256",
    "enrich_fields": [
      "threatintel.indicator.description", 
      "threatintel.indicator.provider", 
      "tags", 
      "labels",
      "threat.group.name",
      "threat.software.name",
      "event.url"
    ]
  }
}
```

### 3. Domain Name Policy
```json
PUT /_enrich/policy/opencti_domain_dictionary
{
  "match": {
    "indices": "opencti-*",
    "match_field": "threatintel.indicator.url.domain",
    "enrich_fields": [
      "threatintel.indicator.description", 
      "threatintel.indicator.provider", 
      "tags", 
      "labels",
      "threat.group.name",
      "threat.software.name",
      "event.url"
    ]
  }
}
```

## Technical Note: Modifying Existing Policies
Elasticsearch explicitly prohibits overwriting or modifying a Policy that is currently attached to an active Ingest Pipeline. To update enrich_fields, strictly follow one of the workflows below:

Elasticsearch explicitly prohibits overwriting or modifying a Policy that is currently attached to an active Ingest Pipeline. To update enrich_fields, strictly follow one of the workflows below:

**Method A: Enterprise Standard (Zero Downtime)**

Create a new policy with a version suffix (e.g., PUT /_enrich/policy/opencti_hash_dictionary_v2).

Execute the new policy: POST /_enrich/policy/opencti_hash_dictionary_v2/_execute.

Update the Ingest Pipeline (Phase 3) to reference the _v2 policy. (Elasticsearch permits overwriting running pipelines).

**Method B: Laboratory Workflow (Rapid Reset)**
Execute the following commands sequentially in Dev Tools to safely decouple and remove existing components without triggering 400 Bad Request errors:

```JSON
// 1. Decouple pipeline from target indices
PUT /soc-endpoint-logs-*/_settings
{
  "index.default_pipeline": null,
  "index.final_pipeline": null
}

// 2. Delete the Ingest Pipeline
DELETE /_ingest/pipeline/soc-enrich-pipeline

// 3. Delete the old Enrich Policy
DELETE /_enrich/policy/opencti_hash_dictionary

// 4. Re-run Phase 1 to Phase 4 with the new configurations.
```

**Loading Policies into Memory (Execute)**
It is mandatory to execute these commands to load the defined indicator data into system RAM for high-performance lookups. Note: Rerun these commands whenever new indicators are ingested into OpenCTI or after policy modifications.

```JSON
POST /_enrich/policy/opencti_ip_dictionary/_execute
POST /_enrich/policy/opencti_hash_dictionary/_execute
POST /_enrich/policy/opencti_domain_dictionary/_execute
Phase 3: Constructing the Ingest Pipeline
This configuration establishes the central inspection funnel, scanning telemetry across three dimensions: IP, DNS, and Hash.
(Note: The remove processor is intentionally omitted to preserve the extracted_sha256 field for Phase 5 Deep-Linking).
```

```JSON
PUT /_ingest/pipeline/soc-enrich-pipeline
{
  "description": "Full SOC Enrichment Pipeline (IP, DNS, Hash)",
  "processors": [
    {
      "enrich": {
        "description": "1. Scan Destination IP (Sysmon Event ID 3)",
        "policy_name": "opencti_ip_dictionary",
        "field": "winlog.event_data.DestinationIp",
        "target_field": "enriched_intel_ip",
        "ignore_missing": true,
        "ignore_failure": true
      }
    },
    {
      "enrich": {
        "description": "2. Scan Domain Name (Sysmon Event ID 22)",
        "policy_name": "opencti_domain_dictionary",
        "field": "winlog.event_data.QueryName",
        "target_field": "enriched_intel_dns",
        "ignore_missing": true,
        "ignore_failure": true
      }
    },
    {
      "grok": {
        "description": "3. Extract SHA256 from Sysmon Hashes string",
        "field": "winlog.event_data.Hashes",
        "patterns": ["SHA256=(?<extracted_sha256>[A-Fa-f0-9]{64})"],
        "ignore_missing": true,
        "ignore_failure": true
      }
    },
    {
      "enrich": {
        "description": "4. Scan SHA256 against Blacklist (Sysmon Event ID 1, 15)",
        "policy_name": "opencti_hash_dictionary",
        "field": "extracted_sha256",
        "target_field": "enriched_intel_hash",
        "ignore_missing": true,
        "ignore_failure": true
      }
    }
  ]
}
```

**Attaching Pipeline to Index (Final Pipeline)**
It is crucial to utilize `index.final_pipeline` rather than default_pipeline to ensure Elastic Agent/Winlogbeat routing mechanisms do not bypass the SOC enrichment funnel.

```JSON
PUT /soc-endpoint-logs-*/_settings
{
  "index.final_pipeline": "soc-enrich-pipeline"
}
```

## Deep-Linking Configuration (Kibana UI)
This step transforms static text fields into actionable hyperlinks, allowing analysts to pivot directly to the OpenCTI Global Search interface.

Navigate to Stack Management -> Data Views -> Select soc-endpoint-logs-*.

Locate the following fields and click Edit (Pencil icon):

winlog.event_data.DestinationIp

winlog.event_data.QueryName

extracted_sha256 (Utilize this normalized field instead of the raw Hashes array to ensure clean URL parameters).

Apply the following configuration:

Format: Url

Type: Link

Url Template: `http://[YOUR_OPENCTI_IP]:[PORT]/dashboard/search/{{value}}`

Label Template: Investigate on OpenCTI

Click Save field.

## Troubleshooting & Common Pitfalls
**500 Internal Server Error during Policy or Pipeline Creation**

Root Cause: Referencing a `match_field` that does not exist within the OpenCTI indices, or calling a policy name that hasn't been PUT yet.

Resolution: Execute `GET opencti-*/_searc`h` to verify exact field nomenclature. Ensure policies are successfully created before referencing them in pipelines.

**Ping test generates logs but no Enrichment occurs**

Root Cause: Standard ICMP (ping) is typically ignored by Sysmon network configurations, thus only generating Event ID 1 (Process Creation). Event ID 1 lacks the DestinationIp field, causing the pipeline IP processor to skip it.

Resolution: Rely on Hash enrichment (Event ID 1) or utilize Test-NetConnection (TCP) to successfully trigger Sysmon Event ID 3 (Network Connection).

**Dev Tools _simulate succeeds, but live logs are not enriched**

Root Cause A (Grok Failure): The Sysmon Hashes string is too complex for standard `%WORD` patterns.

Fix: Implemented explicit Regex `[A-Fa-f0-9]{64}` in the pipeline.

Root Cause B (Pipeline Override): index.default_pipeline is being overwritten by native Winlogbeat ingest funnels.

Fix: Enforce `index.final_pipeline` in Phase 4.

**400 Bad Request when attempting to delete a Pipeline**

Root Cause: Elasticsearch securely locks pipelines that are actively set as a default or final pipeline for any index.

Resolution: Execute the decoupling command provided in Method B of the Technical Notes `(PUT /<index>/_settings -> set to null)` prior to deletion.