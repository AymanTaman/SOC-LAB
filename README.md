# 🛡️ Cyber Security Home SOC Lab
### Threat Detection & Log Analysis with Wazuh + Sysmon

![SOC Lab](https://img.shields.io/badge/Platform-Wazuh-blue?style=for-the-badge)
![SIEM](https://img.shields.io/badge/SIEM-Self--Hosted-green?style=for-the-badge)
![Sysmon](https://img.shields.io/badge/Telemetry-Sysmon-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

> A fully functional home Security Operations Center (SOC) lab for hands-on threat detection, log analysis, and MITRE ATT&CK simulation — built to mirror real enterprise defensive security workflows.

---

## 📋 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Integration & Configuration](#-integration--configuration)
- [Simulated Attacks & Detection Results](#-simulated-attacks--detection-results)
- [Compliance Assessment](#-compliance-assessment)
- [Current Gaps & Next Objectives](#-current-gaps--next-objectives)
- [Next Phase: AI-Powered Cybersecurity](#-next-phase-ai-powered-cybersecurity)

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────┐
│              HOME SOC NETWORK               │
│                                             │
│  ┌─────────────────────┐                   │
│  │   Wazuh Manager     │  ←── Centralizes  │
│  │   IP: 192.168.1.30  │      all alerts   │
│  │   (Self-Hosted VM)  │      & logs       │
│  └─────────┬───────────┘                   │
│            │  Wazuh Agent (Encrypted)       │
│  ┌─────────▼───────────┐                   │
│  │  Windows 11 Pro     │                   │
│  │  Agent ID: 001      │                   │
│  │  Name: Ayman        │                   │
│  │  IP: 192.168.1.9    │                   │
│  │  + Sysmon Installed │                   │
│  └─────────────────────┘                   │
└─────────────────────────────────────────────┘
```

| Component | Details |
|-----------|---------|
| **SIEM Platform** | Wazuh Manager (Self-Hosted VM) |
| **Manager IP** | `192.168.1.30` |
| **Monitored Endpoint** | Windows 11 Pro |
| **Agent ID / Name** | `001` / `Ayman` |
| **Endpoint IP** | `192.168.1.9` |
| **Log Enrichment** | Sysmon (System Monitor) |

---

## ⚙️ Integration & Configuration

### Sysmon → Wazuh Pipeline

The Wazuh Agent configuration file (`ossec.conf`) on the Windows 11 host was manually updated to ingest Sysmon logs via the Windows Event Channel.

**Added block (before `</ossec_config>`):**

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

**Service restart to activate the telemetry pipeline:**

```powershell
Restart-Service -Name wazuh
```

**Data flow:**

```
Sysmon (kernel-level events)
        ↓
Windows Event Channel (Microsoft-Windows-Sysmon/Operational)
        ↓
Wazuh Agent (ossec.conf localfile block)
        ↓
Wazuh Manager (192.168.1.30) → Alert Engine → Dashboard
```

---

## 🔴 Simulated Attacks & Detection Results

### 1. 🧱 Persistence — Backdoor Account Creation
**MITRE ATT&CK:** `T1136.001` — Create Account: Local Account

**Commands executed (PowerShell as Admin):**
```powershell
net user HackerSupport P@ssw0rd123 /add
net localgroup administrators HackerSupport /add
```

**Detection result:**

| Field | Value |
|-------|-------|
| **Alert Level** | 🔴 Critical — Level 12 |
| **Rules Fired** | `60109` (User account added), `60110` (User account changed) |
| **Sysmon Event** | Event ID 1 (Process Creation) |

> ✅ Wazuh successfully detected a new privileged backdoor account in real time.

---

### 2. 🧹 Anti-Forensics — Log Tampering
**MITRE ATT&CK:** `T1070.001` — Indicator Removal: Clear Windows Event Logs

**Command executed:**
```powershell
wevtutil cl Security
```

**Detection result:**

| Field | Value |
|-------|-------|
| **Alert Level** | Level 5 |
| **Rule Fired** | `5800` (Event log cleared) |

> ✅ Despite the attacker clearing local logs, Wazuh's **centralized, immutable logging** captured the event before it could be erased — demonstrating the core value of a SIEM.

---

### 3. 🎭 Defense Evasion — Binary Masquerading
**MITRE ATT&CK:** `T1036.003` — Masquerading: Rename System Utilities

**Commands executed:**
```powershell
copy C:\Windows\System32\cmd.exe C:\Users\Public\not_a_virus.exe
C:\Users\Public\not_a_virus.exe
```

**Detection result:**

| Field | Value |
|-------|-------|
| **Alert Level** | Detected via Sysmon telemetry |
| **Key Indicator** | `data.win.eventdata.originalFileName` = `Cmd.Exe` |
| **Parent Process** | `powershell.exe` |
| **Hash** | Full SHA256 parsed and logged |

> ✅ Even though the file was renamed to `not_a_virus.exe`, Sysmon's `OriginalFileName` metadata field exposed the true identity of the binary. The full parent command line and cryptographic hash were captured.

---

## 📊 Compliance Assessment

### SCA — Security Configuration Assessment

Wazuh's built-in **SCA module** was run against the Windows 11 host, benchmarked against **CIS (Center for Internet Security) standards**.

| Metric | Result |
|--------|--------|
| **Framework** | CIS Benchmarks — Windows 11 |
| **Initial Score** | ⚠️ 27% pass rate |
| **Gaps Identified** | Multiple misconfigurations across audit, credential, and network policy domains |

> The low initial score is typical of a default Windows install and represents a significant hardening opportunity. Each failing check maps to a specific remediation action.

---

## 🔧 Current Gaps & Next Objectives

- [ ] `wevtutil` log clearing fires at **Level 5** — goal: write custom rule to escalate to **Level 12**
- [ ] No network-layer detection yet — plan to integrate **Suricata** or **Zeek** (NDR)
- [ ] SCA score at **27%** — working toward CIS benchmark compliance hardening
- [ ] No active threat intel feed — plan to integrate **MISP** or **VirusTotal API**
- [ ] No EDR-style response automation — exploring **Wazuh Active Response**

---

## 🤖 Next Phase: AI-Powered Cybersecurity

The next phase of this lab integrates **AI/ML into the defensive security workflow**, targeting:

### Planned Capabilities

| Use Case | Description |
|----------|-------------|
| **AI-Assisted Alert Triage** | Use an LLM to summarize and prioritize Wazuh alerts, reducing analyst fatigue |
| **Anomaly Detection** | Train an ML model on baseline telemetry to flag behavioral outliers |
| **Automated IOC Enrichment** | Query threat intel APIs (VirusTotal, AbuseIPDB) and summarize findings with AI |
| **Natural Language Log Query** | Use an LLM to translate plain-English questions into structured log queries |
| **AI-Generated Incident Reports** | Auto-generate investigation summaries from raw alert data |

> This phase bridges traditional SIEM detection with modern AI-augmented SOC workflows — reflecting how enterprise security teams are evolving today.

---

## 🗂️ Lab Passport (For AI Continuity)

> Copy and paste this block into any new AI chat to instantly restore full context:

```
SIEM: Wazuh Manager | IP: 192.168.1.30 | Self-hosted VM
Endpoint: Windows 11 Pro | Agent ID: 001 | Name: Ayman | IP: 192.168.1.9
Telemetry: Sysmon via ossec.conf eventchannel block
Attacks simulated: Backdoor account (Rule 60109/60110, Level 12), Log clearing (Rule 5800, Level 5), Binary masquerading (OriginalFileName via Sysmon EID 1)
SCA baseline: 27% CIS pass rate
Next goal: AI-powered cybersecurity integration
```

---

## 📚 References

- [Wazuh Documentation](https://documentation.wazuh.com)
- [Sysmon — Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK Framework](https://attack.mitre.org)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

---

*Built for hands-on learning in defensive security, threat detection, and AI-augmented SOC operations.*
