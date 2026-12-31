# LearningLab01 Daily Threat Intelligence Report — 2026-12-31

Generated: 2026-12-31T14:15:05.056Z

Report window: 2026-12-30T14:15:05.029Z through 2026-12-31T14:15:05.029Z

> This report summarizes security telemetry and honeypot activity. An alert indicates that a rule matched observed activity; it does not automatically prove that a system was compromised.

## Executive Summary

| Metric | Count |
|---|---:|
| Wazuh alerts | 53,730 |
| Attack-related alerts | 14,166 |
| Honeypot interactions | 33,767 |
| Authentication failures | 3,623 |
| Authentication successes | 353 |
| Critical alerts | 15 |
| High alerts | 923 |
| T-Pot artifacts observed | 0 |
| Malicious artifact detections | 0 |

### Notable Observations

- 15 critical-severity alerts require priority review.
- 923 high-severity alerts should be reviewed after the critical queue.
- Authentication failures exceeded successful authentications by a ratio of 10.26:1.
- Country attribution currently covers only 1.62% of alerts. Country totals should be treated as partial telemetry.
- The most frequent rule was 110204: T-Pot Honeytrap connection from [IP address] to port 5901 (19,017 alerts).

## Wazuh Security Monitoring

### Alert Severity

| Severity | Alerts | Percentage |
|---|---:|---:|
| Critical | 15 | 0.03% |
| High | 923 | 1.72% |
| Medium | 2,881 | 5.36% |
| Low | 49,911 | 92.89% |
| Informational | 0 | 0.00% |

Severity represents the priority assigned by the Wazuh rule. Critical and high alerts should be investigated first, but repeated lower-severity events can also reveal scanning, credential attacks, or attacker preparation.

### Authentication Activity

- Authentication failures: 3,623
- Authentication successes: 353
- Failure-to-success ratio: 10.26:1

A successful authentication is not considered an attack by itself. Analysts should correlate successful logins with preceding failures, source addresses, usernames, target systems, and expected activity.

### Attack-Type Breakdown

| Category | Alerts | Percentage of attack-related alerts |
|---|---:|---:|
| Network attack | 9,335 | 65.90% |
| Payload delivery | 9,335 | 65.90% |
| Authentication failure | 3,623 | 25.58% |
| Command execution | 822 | 5.80% |
| Malware | 179 | 1.26% |
| Reconnaissance | 135 | 0.95% |
| Web attack | 58 | 0.41% |
| Network scan | 5 | 0.04% |
| SMTP attack | 1 | 0.01% |

> Category counts may overlap because one Wazuh alert can belong to multiple rule groups. The attack-related total counts each alert once.

### Country of Origin

Wazuh supplied country information for 870 alerts, representing 1.62% of all alerts.

| Country | Alerts | Percentage of all alerts | Relative volume |
|---|---:|---:|---|
| Unknown | 52,860 | 98.38% | Not geolocated |
| United Kingdom | 218 | 0.41% | ████████████████████ |
| Azerbaijan | 177 | 0.33% | ████████████████ |
| Spain | 110 | 0.20% | ██████████ |
| Romania | 108 | 0.20% | ██████████ |
| Italy | 55 | 0.10% | █████ |
| United States | 50 | 0.09% | █████ |
| Netherlands | 46 | 0.09% | ████ |
| Canada | 28 | 0.05% | ███ |
| Russia | 28 | 0.05% | ███ |
| Switzerland | 24 | 0.04% | ██ |
| Australia | 8 | 0.01% | █ |
| Ukraine | 4 | 0.01% | █ |
| Germany | 3 | 0.01% | █ |
| South Africa | 3 | 0.01% | █ |
| Bosnia and Herzegovina | 2 | 0.00% | █ |
| Iran | 2 | 0.00% | █ |
| Monaco | 2 | 0.00% | █ |
| Central African Republic | 1 | 0.00% | █ |
| France | 1 | 0.00% | █ |

> Relative-volume bars compare only countries with known geographic attribution. Unknown alerts are excluded from the bar scale.

> Geolocation is approximate. VPNs, proxies, cloud providers, compromised hosts, carrier networks, and incomplete GeoIP coverage can make the apparent country different from the attacker’s location.

### MITRE ATT&CK Tactics

| Tactic | Alerts |
|---|---:|
| Defense Evasion | 318 |
| Initial Access | 291 |
| Persistence | 291 |
| Privilege Escalation | 291 |
| Execution | 179 |
| Impact | 104 |
| Lateral Movement | 97 |
| Credential Access | 63 |

### MITRE ATT&CK Techniques

| Technique | Alerts |
|---|---:|
| Valid Accounts | 291 |
| Command and Scripting Interpreter | 179 |
| Remote Services | 97 |
| Stored Data Manipulation | 80 |
| Brute Force | 63 |
| Data Destruction | 24 |
| File Deletion | 24 |
| Disable or Modify Tools | 3 |

MITRE ATT&CK describes adversary behavior rather than declaring that an attack succeeded. These mappings help analysts connect individual alerts to possible attacker objectives and investigative hypotheses.

### Most Frequent Wazuh Rules

| Rule ID | Highest Level | Alerts | Description | Agents |
|---|---:|---:|---|---|
| 110204 | 4 | 19,017 | T-Pot Honeytrap connection from [IP address] to port 5901 | tpot (19,017) |
| 110205 | 6 | 9,298 | T-Pot Honeytrap received a payload from [IP address] | tpot (9,298) |
| 23502 | 3 | 7,115 | The CVE-2012-4542 that affected linux-image-6.8.0-146-generic was solved due to an update in the agent or feed. | tpot (7,115) |
| 110101 | 3 | 3,847 | Cowrie SSH connection from [IP address]. | tpot (3,847) |
| 110102 | 5 | 3,623 | Cowrie failed login from [IP address] using username root. | tpot (3,623) |
| 110213 | 4 | 2,542 | T-Pot RDP connection from [IP address] to port 3389. | tpot (2,542) |
| 23504 | 7 | 1,149 | CVE-2015-7837 affects linux-image-6.8.0-155-generic | tpot (1,149) |
| 23508 | 3 | 998 | CVE-2012-4542 affects linux-image-6.8.0-155-generic (Missing information, CVE awaiting analysis) | tpot (998) |
| 110201 | 4 | 951 | T-Pot Dionaea pptpd connection from [IP address] to port 1723 | tpot (951) |
| 110207 | 5 | 896 | T-Pot SentryPeer SIP activity from [IP address]:51781, method INVITE | tpot (896) |
| 110219 | 4 | 675 | T-Pot CiscoASA web activity from [IP address]: "GET /+CSCOE+/logon.html HTTP/1.1" 302 - | tpot (675) |
| 110104 | 7 | 643 | Cowrie captured a command from [IP address]: (7*7 | tpot (643) |
| 23505 | 10 | 582 | CVE-2017-13165 affects linux-image-6.8.0-155-generic | tpot (582) |
| 23503 | 5 | 298 | CVE-2018-1121 affects linux-image-6.8.0-155-generic | tpot (298) |
| 2904 | 7 | 291 | Dpkg (Debian Package) half configured. | tpot (259), wazuh (32) |
| 533 | 7 | 241 | Listened ports status (netstat) changed (new port opened or closed). | tpot (241) |
| 5501 | 3 | 194 | PAM: Login session opened. | tpot (192), wazuh (2) |
| 110108 | 12 | 179 | Cowrie captured suspicious execution or staging activity from [IP address]: >/var/run/.x&&cd /var/run;>/mnt/.x&&cd /mnt;>/usr/.x&&cd /usr;>/dev/.x&&cd /dev;>/dev/shm/.x&&cd /dev/shm;>/tmp/.x&&cd /tmp;>/var/.x&&cd /var;/bin/busybox echo -e '\x4a\x41\x48\x55\x55\x5a' | tpot (179) |
| 2902 | 7 | 178 | New dpkg (Debian Package) installed. | tpot (153), wazuh (25) |
| 5502 | 3 | 175 | PAM: Login session closed. | tpot (173), wazuh (2) |
| 110221 | 7 | 127 | T-Pot CiscoASA detected configuration discovery from [IP address]: "GET /appGet.cgi?hook=get_cfg_clientlist() HTTP/1.1" 404 - | tpot (127) |
| 5715 | 3 | 97 | sshd: authentication success. | tpot (96), wazuh (1) |
| 110220 | 8 | 68 | T-Pot CiscoASA captured a login request from [IP address]: "POST /login.cgi HTTP/1.1" 200 - | tpot (68) |
| 110106 | 10 | 63 | Cowrie detected repeated failed logins from [IP address]. | tpot (63) |
| 110103 | 10 | 62 | Cowrie accepted login from [IP address] using username root. | tpot (62) |
| 550 | 7 | 59 | Integrity checksum changed. | wazuh (59) |
| 110223 | 5 | 57 | T-Pot HoneyAML received  request from  to  on port . | tpot (57) |
| 510 | 7 | 43 | Host-based anomaly detection event (rootcheck). | wazuh (40), tpot (3) |
| 110216 | 4 | 40 | T-Pot Mailoney received SMTP command from [IP address]: EHLO prober.heinsenbug.local  | tpot (40) |
| 110212 | 10 | 37 | T-Pot Honeytrap detected repeated payload activity from [IP address]. | tpot (37) |
| 110209 | 5 | 36 | T-Pot Conpot snmp event from [IP address]: SNMPv2 Bulk | tpot (36) |
| 553 | 7 | 24 | File deleted. | wazuh (24) |
| 592 | 8 | 21 | Log file size reduced. | tpot (21) |
| 23506 | 13 | 15 | CVE-2021-3773 affects linux-image-6.8.0-155-generic | tpot (15) |
| 2901 | 3 | 15 | New dpkg (Debian Package) requested to install. | wazuh (8), tpot (7) |
| 2903 | 7 | 15 | Dpkg (Debian Package) removed. | wazuh (8), tpot (7) |
| 110215 | 4 | 14 | T-Pot MiniPrint event: connection, action open_conn, Connection opened | tpot (14) |
| 554 | 5 | 8 | File added to the system. | wazuh (8) |
| 110214 | 9 | 4 | T-Pot RDP honeypot detected a connection burst from [IP address]. | tpot (4) |
| 19004 | 7 | 4 | SCA summary: CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.: Score less than 50% (47) | tpot (4) |
| 203 | 9 | 4 | Agent event queue is full. Events may be lost. | tpot (4) |
| 202 | 7 | 3 | Agent event queue is 90% full. | tpot (3) |
| 205 | 3 | 3 | Agent event queue is back to normal load. | tpot (3) |
| 503 | 3 | 3 | Wazuh agent started. | tpot (3) |
| 506 | 3 | 3 | Wazuh agent stopped. | tpot (3) |
| 86003 | 3 | 3 | Docker: Error message | tpot (3) |
| 110208 | 7 | 2 | T-Pot SentryPeer detected SIP scanner Friendly-Scanner/1.1 from [IP address]:53214 | tpot (2) |
| 19010 | 3 | 2 | CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.: Ensure nftables default deny firewall policy.: Status changed from failed to passed | tpot (2) |
| 19011 | 9 | 2 | CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.: Ensure nftables default deny firewall policy.: Status changed from passed to failed | tpot (2) |
| 110211 | 9 | 1 | T-Pot Dionaea detected a connection burst from [IP address]. | tpot (1) |
| 110217 | 7 | 1 | T-Pot Mailoney captured suspicious SMTP activity from [IP address]: AUTH NTLM  | tpot (1) |
| 110224 | 7 | 1 | T-Pot HoneyAML received an HTTP POST from [IP address] to /. | tpot (1) |
| 591 | 3 | 1 | Log file rotated. | tpot (1) |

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
