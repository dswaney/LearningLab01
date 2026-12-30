# LearningLab01 Daily Threat Intelligence Report — 2026-12-30

Generated: 2026-12-30T14:15:05.102Z

Report window: 2026-12-29T14:15:05.044Z through 2026-12-30T14:15:05.044Z

> This report summarizes security telemetry and honeypot activity. An alert indicates that a rule matched observed activity; it does not automatically prove that a system was compromised.

## Executive Summary

| Metric | Count |
|---|---:|
| Wazuh alerts | 27,222 |
| Attack-related alerts | 15,006 |
| Honeypot interactions | 17,172 |
| Authentication failures | 3,999 |
| Authentication successes | 249 |
| Critical alerts | 0 |
| High alerts | 216 |
| T-Pot artifacts observed | 0 |
| Malicious artifact detections | 0 |

### Notable Observations

- 216 high-severity alerts should be reviewed after the critical queue.
- Authentication failures exceeded successful authentications by a ratio of 16.06:1.
- Country attribution currently covers only 1.79% of alerts. Country totals should be treated as partial telemetry.
- The most frequent rule was 110205: T-Pot Honeytrap received a payload from [IP address] (9,963 alerts).

## Wazuh Security Monitoring

### Alert Severity

| Severity | Alerts | Percentage |
|---|---:|---:|
| Critical | 0 | 0.00% |
| High | 216 | 0.79% |
| Medium | 1,491 | 5.48% |
| Low | 25,515 | 93.73% |
| Informational | 0 | 0.00% |

Severity represents the priority assigned by the Wazuh rule. Critical and high alerts should be investigated first, but repeated lower-severity events can also reveal scanning, credential attacks, or attacker preparation.

### Authentication Activity

- Authentication failures: 3,999
- Authentication successes: 249
- Failure-to-success ratio: 16.06:1

A successful authentication is not considered an attack by itself. Analysts should correlate successful logins with preceding failures, source addresses, usernames, target systems, and expected activity.

### Attack-Type Breakdown

| Category | Alerts | Percentage of attack-related alerts |
|---|---:|---:|
| Network attack | 9,999 | 66.63% |
| Payload delivery | 9,999 | 66.63% |
| Authentication failure | 3,999 | 26.65% |
| Command execution | 718 | 4.78% |
| Web attack | 77 | 0.51% |
| Malware | 69 | 0.46% |
| Reconnaissance | 67 | 0.45% |
| Network scan | 2 | 0.01% |
| SMTP attack | 0 | 0.00% |

> Category counts may overlap because one Wazuh alert can belong to multiple rule groups. The attack-related total counts each alert once.

### Country of Origin

Wazuh supplied country information for 487 alerts, representing 1.79% of all alerts.

| Country | Alerts | Percentage of all alerts | Relative volume |
|---|---:|---:|---|
| Unknown | 26,735 | 98.21% | Not geolocated |
| Azerbaijan | 136 | 0.50% | ████████████████████ |
| United Kingdom | 96 | 0.35% | ██████████████ |
| Romania | 84 | 0.31% | ████████████ |
| Singapore | 52 | 0.19% | ████████ |
| Russia | 48 | 0.18% | ███████ |
| United States | 46 | 0.17% | ███████ |
| China | 9 | 0.03% | █ |
| Ireland | 4 | 0.01% | █ |
| Central African Republic | 3 | 0.01% | █ |
| South Africa | 3 | 0.01% | █ |
| Bulgaria | 2 | 0.01% | █ |
| Canada | 2 | 0.01% | █ |
| Belgium | 1 | 0.00% | █ |
| Georgia | 1 | 0.00% | █ |

> Relative-volume bars compare only countries with known geographic attribution. Unknown alerts are excluded from the bar scale.

> Geolocation is approximate. VPNs, proxies, cloud providers, compromised hosts, carrier networks, and incomplete GeoIP coverage can make the apparent country different from the attacker’s location.

### MITRE ATT&CK Tactics

| Tactic | Alerts |
|---|---:|
| Defense Evasion | 211 |
| Initial Access | 210 |
| Persistence | 210 |
| Privilege Escalation | 210 |
| Credential Access | 71 |
| Lateral Movement | 70 |
| Execution | 69 |
| Impact | 13 |

### MITRE ATT&CK Techniques

| Technique | Alerts |
|---|---:|
| Valid Accounts | 210 |
| Brute Force | 71 |
| Remote Services | 70 |
| Command and Scripting Interpreter | 69 |
| Stored Data Manipulation | 13 |
| Disable or Modify Tools | 1 |

MITRE ATT&CK describes adversary behavior rather than declaring that an attack succeeded. These mappings help analysts connect individual alerts to possible attacker objectives and investigative hypotheses.

### Most Frequent Wazuh Rules

| Rule ID | Highest Level | Alerts | Description | Agents |
|---|---:|---:|---|---|
| 110205 | 6 | 9,963 | T-Pot Honeytrap received a payload from [IP address] | tpot (9,963) |
| 110204 | 4 | 5,476 | T-Pot Honeytrap connection from [IP address] to port 5901 | tpot (5,476) |
| 110101 | 3 | 4,128 | Cowrie SSH connection from [IP address]. | tpot (4,128) |
| 110102 | 5 | 3,999 | Cowrie failed login from [IP address] using username root. | tpot (3,999) |
| 110104 | 7 | 649 | Cowrie captured a command from [IP address]: (40+2 | tpot (649) |
| 110201 | 4 | 532 | T-Pot Dionaea pptpd connection from [IP address] to port 1723 | tpot (532) |
| 110219 | 4 | 389 | T-Pot CiscoASA web activity from [IP address]: "GET /+CSCOE+/logon.html HTTP/1.1" 302 - | tpot (389) |
| 110207 | 5 | 369 | T-Pot SentryPeer SIP activity from [IP address]:10067, method INVITE | tpot (369) |
| 2904 | 7 | 283 | Dpkg (Debian Package) half configured. | wazuh (283) |
| 533 | 7 | 179 | Listened ports status (netstat) changed (new port opened or closed). | tpot (174), wazuh (5) |
| 2902 | 7 | 174 | New dpkg (Debian Package) installed. | wazuh (174) |
| 5501 | 3 | 140 | PAM: Login session opened. | tpot (138), wazuh (2) |
| 110213 | 4 | 133 | T-Pot RDP connection from [IP address] to port 3389. | tpot (133) |
| 5502 | 3 | 129 | PAM: Login session closed. | tpot (127), wazuh (2) |
| 510 | 7 | 82 | Host-based anomaly detection event (rootcheck). | wazuh (80), tpot (2) |
| 110223 | 5 | 77 | T-Pot HoneyAML received  request from  to  on port . | tpot (77) |
| 110106 | 10 | 71 | Cowrie detected repeated failed logins from [IP address]. | tpot (71) |
| 5715 | 3 | 70 | sshd: authentication success. | tpot (69), wazuh (1) |
| 110108 | 12 | 69 | Cowrie captured suspicious execution or staging activity from [IP address]: >/var/run/.x&&cd /var/run;>/mnt/.x&&cd /mnt;>/usr/.x&&cd /usr;>/dev/.x&&cd /dev;>/dev/shm/.x&&cd /dev/shm;>/tmp/.x&&cd /tmp;>/var/.x&&cd /var;/bin/busybox echo -e '\x4c\x5a\x51\x4e\x54\x51' | tpot (69) |
| 110221 | 7 | 61 | T-Pot CiscoASA detected configuration discovery from [IP address]: "GET /appGet.cgi?hook=get_cfg_clientlist() HTTP/1.1" 404 - | tpot (61) |
| 110216 | 4 | 46 | T-Pot Mailoney received SMTP command from [IP address]:   | tpot (46) |
| 110103 | 10 | 39 | Cowrie accepted login from [IP address] using username Accept-Language: en-US;q=0.6,en;q=0.4. | tpot (39) |
| 110212 | 10 | 36 | T-Pot Honeytrap detected repeated payload activity from [IP address]. | tpot (36) |
| 110220 | 8 | 36 | T-Pot CiscoASA captured a login request from [IP address]: "POST /login.cgi HTTP/1.1" 200 - | tpot (36) |
| 110215 | 4 | 28 | T-Pot MiniPrint event: connection, action open_conn, Connection opened | tpot (28) |
| 110209 | 5 | 19 | T-Pot Conpot IEC104 event from [IP address]: CONNECTION_LOST | tpot (19) |
| 592 | 8 | 13 | Log file size reduced. | tpot (13) |
| 2901 | 3 | 8 | New dpkg (Debian Package) requested to install. | wazuh (8) |
| 2903 | 7 | 7 | Dpkg (Debian Package) removed. | wazuh (7) |
| 502 | 3 | 3 | Wazuh server started. | wazuh (3) |
| 110208 | 7 | 2 | T-Pot SentryPeer detected SIP scanner friendly-scanner from [IP address]:10279 | tpot (2) |
| 110211 | 9 | 2 | T-Pot Dionaea detected a connection burst from [IP address]. | tpot (2) |
| 503 | 3 | 2 | Wazuh agent started. | tpot (2) |
| 591 | 3 | 2 | Log file rotated. | tpot (2) |
| 110218 | 9 | 1 | T-Pot Mailoney detected repeated SMTP activity from one source. | tpot (1) |
| 110222 | 9 | 1 | T-Pot CiscoASA detected repeated web requests from one source. | tpot (1) |
| 110226 | 10 | 1 | T-Pot HoneyAML detected repeated web requests from one source. | tpot (1) |
| 202 | 7 | 1 | Agent event queue is 90% full. | tpot (1) |
| 205 | 3 | 1 | Agent event queue is back to normal load. | tpot (1) |
| 506 | 3 | 1 | Wazuh agent stopped. | tpot (1) |

### New or Previously Unseen Detections

Historical novelty comparison is not enabled in the exporter yet. This section will compare the current report window with the preceding 30-day baseline. Until that comparison is enabled, no rule should be described as new solely because it appears in this report.

### SOC Analyst Learning Notes

1. Begin with critical and high alerts, but validate the underlying event.
2. Determine whether the event represents scanning, attempted access, payload delivery, execution, persistence, or impact.
3. Correlate source IP, username, target, timestamp, and related alerts.
4. Check whether a successful login followed repeated failures.
5. Separate honeypot interaction from activity against production assets.
6. Document evidence supporting both malicious and benign explanations.
7. Escalate based on confirmed risk, affected assets, and confidence—not alert volume alone.

## T-Pot Artifact Intelligence

### Artifact Summary

- Artifacts observed: 0
- Known hashes: 0
- Uploaded or analyzed: 0
- Malicious detections: 0
- Suspicious detections: 0
- Lookup errors: 0

### Artifacts

| SHA-256 | Bytes | Status | Malicious | Suspicious | Undetected | VirusTotal |
|---|---:|---|---:|---:|---:|---|
| No artifacts observed | — | — | — | — | — | — |

## Security Onion Network Monitoring

_Planned integration._

This section will eventually contain Suricata alerts, Zeek observations, network attack types, source-country information, targeted services, new network behaviors, and correlations with Wazuh endpoint alerts.

## Report Limitations

- Alert counts represent rule matches, not necessarily unique attackers.
- Attack-category counts may overlap.
- Honeypot traffic is intentionally exposed and is not equivalent to a compromise of a production system.
- GeoIP attribution is approximate and currently has incomplete coverage.
- VirusTotal results can change as vendors update their detections.

Generated automatically by the LearningLab01 threat-intelligence pipeline.
