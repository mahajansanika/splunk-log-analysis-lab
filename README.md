# Splunk Log Analysis Lab

Hands-on Splunk lab covering data ingestion and SPL (Search Processing Language) query development, applied to DNS and HTTP log analysis for basic threat/anomaly detection use cases.

This repo documents a self-driven lab exercise done as part of my cybersecurity coursework, with a focus on the kind of log analysis and SIEM query work a **SOC Analyst / Blue Team** role involves day-to-day.

## Why this repo exists

Screenshots from a lab are easy to lose track of and hard for anyone else to make sense of on their own. This repo turns that raw set of screenshots into a walkthrough anyone — a fellow student, or a recruiter — can actually follow: what was done, in what order, and what each SPL command was for.

## What's covered

| Module | What it demonstrates |
|---|---|
| [`01 - Data Ingestion`](docs/01-data-ingestion.md) | Uploading a raw log file into Splunk, selecting a source type, configuring index/host settings, and validating ingestion via search |
| [`02 - Using SPL Commands`](docs/02-spl-commands.md) | Core SPL commands — `stats`, `table`, `top`, `dedup`, `search`, `eval`, `timechart` — and building a simple dashboard from the results |
| [`03 - HTTP Log Analysis`](docs/03-http-log-analysis.md) | Applying SPL to HTTP/web traffic logs to identify top destinations and narrow down potentially malicious/infected source IPs |
| [`04 - DNS Log Analysis`](docs/04-dns-log-analysis.md) | Applying SPL to DNS query logs to identify frequently-queried domains and correlate a suspicious domain back to the source machine querying it (e.g. during a ransomware/C2 investigation) |

## Tools used

- **Splunk Enterprise** (local instance, file-based ingestion)
- **SPL** — `search`, `table`, `top`, `stats`, `dedup`, `eval`, `timechart`
- Sample DNS and HTTP/web access logs

## Repo structure

```
splunk-log-analysis-lab/
├── README.md                     <- you are here
├── docs/                         <- module-by-module writeups
│   ├── 01-data-ingestion.md
│   ├── 02-spl-commands.md
│   ├── 03-http-log-analysis.md
│   └── 04-dns-log-analysis.md
├── screenshots/                  <- supporting screenshots, referenced from docs/
│   ├── 01-data-ingestion/
│   ├── 02-spl-commands/
│   ├── 03-http-log-analysis/
│   └── 04-dns-log-analysis/
└── GIT_PUSH_GUIDE.md              <- reference notes for how this was pushed to GitHub
```

## About me

I'm a final-year B.Tech Computer Science student specializing in Cyber Security & Digital Forensics, ISC2 Certified in Cybersecurity (CC), currently focused on SOC/blue-team roles. Feel free to connect if you have feedback or questions about this lab.

## Notes for anyone reusing this

This was a learning exercise on a local/practice Splunk instance using non-production sample logs. If you're new to Splunk, start with `01-data-ingestion.md` — everything after it assumes data is already searchable in Splunk.
