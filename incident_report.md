# Incident Report: Simulated Brute-Force Logon Attempt & Real-Time FIM Validation

- **Incident ID:** LAB-2026-1222-001
- **Date/Time (UTC):** 2026-12-23T04:38:44Z – 04:38:52Z
- **Severity:** Medium (Simulated Lab Activity)
- **Affected Host:** `windows-lab-01` (`BIGDADDY1`, `127.0.0.1`)
- **Detection Source:** Wazuh SIEM v4.14.11 (`Rule ID: 60122`, Windows Event ID `4625`)

---

## 1. Preparation
- Deployed a single-node **Wazuh v4.14.11** SIEM stack (Manager, Indexer, Dashboard) via Docker Compose on Windows 11 (WSL 2).
- Enrolled the local Windows 11 host as endpoint agent **`windows-lab-01`** (`agent.id: 001`) streaming Windows Security EventChannel logs and File Integrity Monitoring (`syscheck`) telemetry.
- Configured real-time FIM monitoring (`realtime="yes" check_all="yes"`) on `C:\Users\Nabizzle\Desktop\fim-test` inside `ossec.conf`.

## 2. Detection
- **Brute-Force Alert:** Five consecutive `AUDIT_FAILURE` events (`Windows Event ID 4625`) fired within 9 seconds and triggered Wazuh **Rule ID `60122`** (*Logon Failure - Unknown user or bad password*, Level 5).
- **Real-Time FIM Validation:** Creating test files inside `C:\Users\Nabizzle\Desktop\fim-test` triggered immediate `syscheck` file-creation events in **Endpoint Security → File Integrity Monitoring → Events**.

## 3. Analysis
- **Raw Log Telemetry (`alerts.json`):**
  - **Target Account:** `fake_attacker` (non-existent local account)
  - **Failure Reason:** `Unknown user name or bad password` (`Status: 0xC000006D`, `Sub Status: 0xC0000064`)
  - **Logon Type:** `3` (Network authentication via `NtLmSsp` / `NTLM`)
  - **Source IP & Ephemeral Ports:** `127.0.0.1` (`57417`–`57562`)
- **MITRE ATT&CK & Compliance Mappings:** Automatically enriched by Wazuh with `T1531` (*Account Access Removal*), `PCI DSS 10.2.4 / 10.2.5`, `NIST 800-53 AU.14 / AC.7`, and `HIPAA 164.312.b`.
- **Triage Verdict:** Confirmed **controlled lab simulation** with **zero successful logons** (`Authentication success: 0`). In a production environment, 5 rapid `4625` events against an invalid username over SMB/IPC$ indicate credential stuffing, password spraying, or brute-force reconnaissance.

## 4. Containment
- Verified no active SMB sessions (`net session`) or unauthorized local accounts were created.
- *Production Playbook Action:* Isolate the offending source IP at the host/network firewall and temporarily block excessive NTLM/SMB authentication attempts.

## 5. Eradication
- Confirmed no persistence mechanisms, unauthorized accounts, or malicious binaries were introduced on `windows-lab-01`.
- Removed temporary lab test files (`wazuh-fim-test.txt` and `fim-test` test artifacts).

## 6. Recovery
- Validated that `windows-lab-01` remained `active` and continued streaming baseline Security EventChannel and real-time FIM telemetry to `wazuh.manager`.

## 7. Lessons Learned & Hardening Recommendations
- **Alert Tuning:** Create a custom Wazuh correlation rule to escalate `Rule 60122` from Level 5 to Level 10+ when ≥5 failures occur from the same source IP within 60 seconds.
- **Account Lockout Policy:** Enforce threshold-based lockouts (e.g., 5–10 failed attempts within 15 minutes) to blunt automated brute-force attempts.
- **Avoid WOW64 Redirection Blind Spots:** On 64-bit Windows endpoints, monitor critical folders using native paths or custom real-time directories outside `System32` redirection paths when running the 32-bit Wazuh agent.
- **Reduce NTLM Exposure:** Prefer Kerberos authentication and restrict SMB (`TCP 445`) to authorized internal network segments only.
