# 04 — DNS Log Analysis

DNS logs are one of the most useful data sources in an investigation — most malware and C2 (command-and-control) infrastructure still relies on DNS resolution, and DNS is far less commonly monitored by attackers trying to evade detection than, say, HTTP. This module applies the same SPL foundations to a DNS query log.

## 1. Upload and confirm the DNS file is searchable
Uploaded the DNS log file and ran a base search to confirm events were parsed correctly, checking the auto-extracted fields Splunk surfaced (query/domain, query type, answer, source IP, etc.).

![Uploaded DNS file](../screenshots/04-dns-log-analysis/01-uploaded-dns-file.png)

## 2. Extracted fields
Reviewed the full set of extracted fields available for this source type before writing any queries against it.

![Extracted fields](../screenshots/04-dns-log-analysis/02-extracted-fields.png)

## 3. `top fqdn` — find the most-queried domains
Ran `top` on the fully qualified domain name (fqdn) field to see which domains were queried most often across the dataset. This is the DNS equivalent of the HTTP "top destination" check — a quick way to spot a dominant or unfamiliar domain worth investigating further.

![Top fqdn](../screenshots/04-dns-log-analysis/03-top-fqdn.png)

## 4. Domain + `top` + source IP — tracing back to the infected host
This is the key investigative step: once a domain is treated as suspicious (e.g. a known ransomware C2 domain), filtering the search to that domain and running `top` on `src_ip` identifies **which machine on the network actually made that query** — the starting point for isolating and remediating an infected host during a ransomware/malware investigation.

![Domain + top src_ip](../screenshots/04-dns-log-analysis/04-top-domain-src-ip.png)

## 5. `table` — final clean output
Used `table` to present the filtered result (suspicious domain, querying host, timestamp) in a clean, shareable format — the kind of output that would go straight into an incident ticket or a short report.

![Table](../screenshots/04-dns-log-analysis/05-table.png)

## Why this matters for analysis work

This mirrors a real DNS-based threat hunt: **query volume analysis (`top fqdn`) → pivot on a known-bad indicator → identify the source host (`top src_ip`) → produce a clean summary (`table`) for reporting.** It's a small-scale version of exactly the kind of query a SOC analyst runs when a threat intel feed flags a malicious domain and the question becomes *"who on our network talked to it?"*

---

**Back to:** [Main README](../README.md)
