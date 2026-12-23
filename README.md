# wazuh-siem-home-lab
Single-node Wazuh v4.14.11 SIEM home lab deployed via Docker Compose with a Windows 11 agent (windows-lab-01). Includes real-time FIM detection, simulated SMB brute-force alerting (Event ID 4625), and an incident response report.

# Wazuh SIEM Home Lab & Brute-Force Detection

## Overview
A self-hosted single-node **Wazuh v4.14.11** SIEM stack deployed via Docker Desktop on Windows 11 (WSL 2), enrolled with a live Windows 11 endpoint agent (`windows-lab-01`) to capture, correlate, and investigate real-time security telemetry.

## Architecture
- **SIEM Stack (Docker Compose):**
  - `wazuh.manager` — Log ingestion, decoding, rule evaluation, and alerting (`ports 1514–1515, 514, 55000`)
  - `wazuh.indexer` — OpenSearch engine for indexing and querying alert data (`port 9200`)
  - `wazuh.dashboard` — Web UI for visualization and threat hunting (`port 443`)
- **Monitored Endpoint:**
  - `windows-lab-01` (`agent.id: 001`) — Microsoft Windows 11 Pro running Wazuh Agent `v4.14.11`

## Attack Simulation & Validation
### 1. Simulated Network Brute-Force (Windows Event ID 4625)
Executed 5 consecutive failed SMB/IPC$ network logon attempts against a non-existent account (`fake_attacker`):
```powershell
1..5 | ForEach-Object { net use \\127.0.0.1\IPC$ wrongpassword /user:fake_attacker }
