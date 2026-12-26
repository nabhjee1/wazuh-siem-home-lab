# wazuh-siem-home-lab

Single-node Wazuh v4.14.11 SIEM home lab deployed via Docker Compose with a Windows 11 agent (`windows-lab-01`). Includes real-time FIM detection, simulated SMB brute-force alerting (Event ID 4625), and an incident response report.

---

## Wazuh SIEM Home Lab & Brute-Force Detection

### Overview

A self-hosted single-node **Wazuh v4.14.11** SIEM stack deployed via Docker Desktop on Windows 11 (WSL 2), enrolled with a live Windows 11 endpoint agent (`windows-lab-01`) to capture, correlate, and investigate real-time security telemetry.

---

### Architecture

- **SIEM Stack (Docker Compose):**
  - `wazuh.manager` — Log ingestion, decoding, rule evaluation, and alerting (`ports 1514-1515, 514, 55000`)
  - `wazuh.indexer` — OpenSearch engine for indexing and querying alert data (`port 9200`)
  - `wazuh.dashboard` — Web UI for visualization and threat hunting (`port 443`)
- **Monitored Endpoint:**
  - `windows-lab-01` (`agent.id: 001`) — Microsoft Windows 11 Pro running Wazuh Agent `v4.14.11`

![Active Wazuh Agent](screenshots/Agent_Active.png)

---

### Attack Simulation & Validation

#### 1. Simulated Network Brute-Force (Windows Event ID 4625)

Executed 5 consecutive failed SMB/IPC$ network logon attempts against a non-existent account (`fake_attacker`):

```powershell
1..5 | ForEach-Object { net use \\127.0.0.1\IPC$ wrongpassword /user:fake_attacker }
```

- **Log Validation (`fake_attacker`):** Confirmed Windows Security Event ID `4625` (*An account failed to log on*) was ingested by the Wazuh Manager and indexed into OpenSearch.

![Fake Attacker Logs](screenshots/Fake_Attacker_Logs.png)

- **Brute-Force Detection:** Verified Wazuh triggered the corresponding failed logon / brute-force alert inside the dashboard.

![Brute Force Attack Alert](screenshots/Brute_Force_Attack.png)

#### 2. Real-Time File Integrity Monitoring (FIM)

Tested Wazuh's `syscheck` File Integrity Monitoring module to detect unauthorized file creation, modification, or deletion in real time on `windows-lab-01`.

![Real Time FIM Alert](screenshots/Real%20Time%20FIM%20Alert.png)

---

### Incident Response Report

A full incident scoping and remediation write-up covering the simulated brute-force detection is available here:

- [View Full Incident Report (`incident report.md`)](incident%20report.md)

---

### Remediation & Hardening Recommendations

1. **Account Lockout Policy:** Enforce threshold-based account lockouts to mitigate repeated `Event ID 4625` password-guessing attacks.
2. **Restrict SMB Exposure:** Block unnecessary inbound SMB traffic (`port 445`) via host and network firewalls.
3. **File Integrity Monitoring:** Maintain real-time FIM on critical system directories and sensitive configuration files.
4. **Continuous Log Retention:** Forward Windows Security and Sysmon logs to the centralized SIEM indexer for correlation and forensic readiness.
