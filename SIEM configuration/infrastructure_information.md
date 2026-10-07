Markdown
# Endpoint Telemetry Collection and Domain Infrastructure Setup Guide

This document details the baseline operating system configurations, Active Directory (AD) core setup requirements, and the technical deployment of host-based logging agents (Sysmon and Winlogbeat) to establish a continuous telemetry pipeline to the SIEM.

---

## 1. Operating System Baselines & Specifications

To accurately emulate an enterprise environment and capture sophisticated post-exploitation behaviors, the lab infrastructure leverages specific Windows and Linux subsystem environments:

* **Domain Controller (AD DC):** en_windows_server_2019_updated_nov_2019_x64_dvd_56432a3e.iso (Desktop Experience with GUI). This node governs centralized identity management, internal DNS resolution, and core domain authentication loops.
* **Workstation Client (Victim Node):** en_windows_10_business_editions_version_1909_x64_dvd_ada535d0.iso. This endpoint acts as the primary targets for initial access and privilege escalation scenarios.
* **SIEM & CTI Platform:** Ubuntu Server LTS (Allocated with a minimum of 100GB storage and locked JVM Heap Size limits to sustain heavy ingestion workloads).

---

## 2. Active Directory Domain Controller Provisioning

The Windows Server infrastructure is promoted to a Domain Controller with the following structural parameters:

### Domain Context Creation
* **Active Directory Domain Services (AD DS):** Installed via Server Manager deployment wizard.
* **Forest/Domain Functional Level:** Windows Server 2016 or higher to support modern security descriptors and event logging enhancements.
* **Internal DNS Server:** Integrated directly with AD DS to support dynamic service location (SRV) records tracking.

### Endpoint Hardening Level (Simulated Adversary Bypass Environment)
To focus exclusively on detection engineering and log visibility without native components blocking execution mid-chain, the target endpoints are configured with specific defensive overrides:
* **Windows Defender Real-Time Protection:** Disabled during execution phases to simulate a state where an adversary has successfully achieved an AMSI Bypass or executed Reflective DLL Injection.
* **Host Stateful Firewalls:** Configured to strictly block non-essential ports, preserving only authorized communication channels (such as RPC and SMB) to guarantee high-fidelity log generation during lateral movement.

---

## 3. Host-Based Auditing Deployment (Sysmon)

Windows Security logs natively lack deep visibility into process lineage and network connections. Microsoft Sysinternals System Monitor (Sysmon) is deployed on all Windows nodes to fill this gap.

### Step 1: Configuration Optimization
The installation utilizes a heavily tuned configuration schema (leveraging the SwiftOnSecurity baseline). The schema is customized to monitor critical process creation paths, registry modifications, and highly abused system directories (such as `\Windows\Temp\` and `\ProgramData\`).

### Step 2: Service Initialization
Execute the following command from an elevated Command Prompt (`Run as Administrator`) on the target endpoint to install the Sysmon driver and register it as a persistent system service:

```cmd
sysmon64.exe -accepteula -i sysmonconfig.xml
```

## 4. Log Shipping Infrastructure (Winlogbeat)
While Sysmon generates high-fidelity telemetry locally, Winlogbeat is deployed to collect, format, and ship these event streams from the local Windows Event Log provider straight into the central SOC Logstash ingestion funnel.

### Step 1: Ingestion Routing Configuration
Modify the primary Winlogbeat configuration file located at C:\Program Files\Winlogbeat\winlogbeat.yml. Locate the winlogbeat.event_logs: array and explicitly declare the custom Sysmon operational log channel alongside standard system hives:

```YAML
winlogbeat.event_logs:
  - name: Application
    ignore_older: 72h
  - name: System
  - name: Security
  # MANDATORY INCLUSION FOR DEEP TELEMETRY VISIBILITY:
  - name: Microsoft-Windows-Sysmon/Operational
```

###  Step 2: Output Destination Configuration
Ensure the shipping output is directed away from the direct Elasticsearch storage node and routed into the Logstash parsing instance for normalization alignment:

```YAML
output.logstash:
  hosts: ["soc-logstash:5044"]
```

### Step 3: Service Initialization
Open an elevated PowerShell console (Run as Administrator) and execute the following command to initialize and apply the telemetry shipping routing rules:

```PowerShell
Restart-Service winlogbeat
```

Upon successful initialization, host-based telemetry logs are continuously parsed, dynamically assigned to the `soc-endpoint-logs-*` data stream index pattern, and made instantly queryable inside the Kibana interface.