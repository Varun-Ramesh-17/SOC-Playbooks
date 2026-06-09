# 📋 SOC Playbooks

> Alert triage runbooks and incident response workflows — built from SOC Tier 1 training and TryHackMe SOC Level 1 path.

---

## Overview

This repo contains structured alert triage playbooks I developed during SOC operations training. Each playbook covers a common alert type with a step-by-step investigation workflow, escalation criteria, and MITRE ATT&CK technique references.

These are designed for **SOC Tier 1 analysts** — the first responder layer where speed, consistency, and correct escalation decisions matter most.

---

## Playbook Index

| # | Alert Type | MITRE Tactic | Severity |
|---|---|---|---|
| 01 | [Port Scan / Reconnaissance](#01-port-scan--reconnaissance) | TA0043 Reconnaissance | Medium |
| 02 | [Brute Force Login Attempts](#02-brute-force-login-attempts) | TA0006 Credential Access | High |
| 03 | [Abnormal DNS Queries](#03-abnormal-dns-queries) | TA0011 C2 / TA0043 Recon | Medium–High |
| 04 | [Lateral Movement — SMB](#04-lateral-movement--smb) | TA0008 Lateral Movement | High |
| 05 | [Potential C2 Beaconing](#05-potential-c2-beaconing) | TA0011 Command & Control | Critical |
| 06 | [Large Outbound Data Transfer](#06-large-outbound-data-transfer) | TA0010 Exfiltration | High |
| 07 | [Privilege Escalation Attempt](#07-privilege-escalation-attempt) | TA0004 Privilege Escalation | Critical |

---

## 01. Port Scan / Reconnaissance

**Alert trigger:** High volume SYN packets from single source, no corresponding ACK  
**MITRE:** T1046 — Network Service Discovery

### Triage Steps
1. Identify source IP — internal or external?
2. Check if source IP is a known scanner (vulnerability scanner, IT asset tool)
3. Review destination ports — targeted (specific services) or broad sweep?
4. Check for prior alerts from same source IP in last 24 hours
5. Correlate with authentication logs — any login attempts from same source?

### Escalate if:
- Source is external and unknown
- Scan targets sensitive ports (22, 3389, 445, 1433)
- Source has prior failed auth events

### Close/Note if:
- Source is authorised internal scanner (confirm with IT)
- Scheduled vulnerability scan window

---

## 02. Brute Force Login Attempts

**Alert trigger:** 10+ failed authentication events from single source within 5 minutes  
**MITRE:** T1110 — Brute Force

### Triage Steps
1. Identify targeted account — admin account, service account, or regular user?
2. Identify source IP — internal, external, VPN?
3. Check if any attempts succeeded — look for successful login after failures
4. Review time of attempt — business hours or off-hours?
5. Check if targeted account has MFA enabled

### Escalate if:
- Any successful login after failed attempts
- Targeted account has admin or service privileges
- Source is external or from unusual geography

### Close/Note if:
- User confirms they were locked out and retrying
- Source IP matches known helpdesk or IT system

---

## 03. Abnormal DNS Queries

**Alert trigger:** Single host generating 100+ DNS queries in under 5 minutes, especially to random subdomains  
**MITRE:** T1071.004 — DNS (C2), T1568 — Dynamic Resolution

### Triage Steps
1. Identify source host and user
2. Review queried domains — known good domains, or random subdomains?
3. Check DNS response codes — NXDOMAIN flood can indicate DGA (domain generation algorithm)
4. Look for consistent query intervals — may indicate C2 check-in via DNS
5. Compare to baseline DNS activity for that host

### Escalate if:
- Queries to random subdomains of same root domain (DGA pattern)
- Regular timed intervals (C2 beacon pattern)
- Domain is newly registered or flagged in threat intel

### Close/Note if:
- Host is a DNS server or caching device
- Activity matches known application behaviour

---

## 04. Lateral Movement — SMB

**Alert trigger:** Unusual SMB authentication events between internal hosts, especially outside business hours  
**MITRE:** T1021.002 — SMB/Windows Admin Shares

### Triage Steps
1. Identify source and destination hosts — are these expected to communicate?
2. Review the account used — service account, user account, admin?
3. Check what shares were accessed
4. Review recent activity on source host — prior alerts, login events
5. Timeline: is this before or after other suspicious activity?

### Escalate if:
- Admin shares accessed (C$, ADMIN$, IPC$) from unexpected host
- Account is domain admin or service account
- Activity occurred outside business hours with no change management record

---

## 05. Potential C2 Beaconing

**Alert trigger:** Regular outbound connections at consistent intervals to single external IP  
**MITRE:** T1071 — Application Layer Protocol, T1102 — Web Service

### Triage Steps
1. Identify source host and user
2. Analyse connection pattern — interval regularity, packet size consistency
3. Look up destination IP in threat intel (VirusTotal, AbuseIPDB)
4. Review process making the connection — legitimate app or unknown binary?
5. Check if endpoint protection flagged anything on that host

### Escalate if:
- Destination IP flagged in threat intel
- Process is unknown or from suspicious path (temp folder, appdata)
- Connection persists after hours and on weekends

### Immediate actions if confirmed:
1. Isolate host from network
2. Preserve memory and disk image for forensics
3. Escalate to Tier 2 / Incident Response

---

## 06. Large Outbound Data Transfer

**Alert trigger:** Single host transferring >500MB outbound in short window outside normal business patterns  
**MITRE:** T1041 — Exfiltration Over C2, T1048 — Exfiltration Over Alternative Protocol

### Triage Steps
1. Identify source host and user
2. Identify destination — cloud storage, external IP, known service?
3. Review what protocol — HTTPS, FTP, DNS?
4. Check if scheduled backup or sync task accounts for volume
5. Look for prior lateral movement or access anomalies on that host

### Escalate if:
- Destination is unknown or flagged
- Transfer occurred after suspicious access events
- Sensitive data repositories were accessed before transfer

---

## 07. Privilege Escalation Attempt

**Alert trigger:** Standard user account performing actions requiring elevated privileges, or attempting to modify security controls  
**MITRE:** T1068 — Exploitation for Privilege Escalation, T1078 — Valid Accounts

### Triage Steps
1. Identify account and host
2. What action triggered the alert? (token impersonation, UAC bypass attempt, etc.)
3. Is there a legitimate reason — IT task, scheduled job?
4. Review account's recent activity — any lateral movement before this?
5. Check if endpoint protection blocked or allowed the action

### Escalate if:
- No legitimate business reason confirmed
- Account has prior suspicious activity
- Action succeeded in gaining elevated privileges

---

## Documentation Standards

Every investigated alert is documented with:

```
ALERT TRIAGE RECORD
===================
Alert ID:       <SIEM alert ID>
Date/Time:      <UTC>
Analyst:        Varun Ramesh
Alert Type:     <category>
MITRE Technique: <Txx.xxx>

INVESTIGATION SUMMARY
---------------------
<What happened, what was found>

VERDICT:  True Positive / False Positive / Benign True Positive
ACTION:   Escalated / Closed / Monitoring

EVIDENCE
--------
<Log snippets, IPs, accounts involved>
```

---

*Part of my cybersecurity portfolio. See also: [Network-Threat-Lab](../Network-Threat-Lab) · [Vuln-Scan-Reports](../Vuln-Scan-Reports)*
