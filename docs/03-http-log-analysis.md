# 03 — HTTP Log Analysis

Applying the SPL commands from [02 — Using SPL Commands](02-spl-commands.md) to an HTTP/web access log, with the goal of a simple, common blue-team task: narrowing down which destinations and source hosts look suspicious.

## 1. Extracted fields
Confirmed the fields Splunk parsed out of the HTTP log — typically things like source/destination IP, HTTP method, URI, status code, and byte count — since every search after this depends on these fields existing and being correctly typed.

![Extracted fields](../screenshots/03-http-log-analysis/01-extracted-fields.png)

## 2. `table` — shape the raw log into a readable view
Used `table` to pull just the relevant fields (source, destination, URI/status/bytes) into a clean row-per-request view instead of scrolling raw event text.

![Table](../screenshots/03-http-log-analysis/02-table.png)

## 3. `table` + `dedup` — reduce to unique entries
Applied `dedup` on top of the table to collapse repeated requests down to unique destination/source combinations — useful when the same connection repeats hundreds of times and you only need to know *that* it happened, not *how many times* just yet.

![Table + dedup](../screenshots/03-http-log-analysis/03-table-dedup.png)

## 4. `top` — identify the most contacted destination
Ran `top` on the destination field (destination IP or URL) to surface which external destination was contacted most frequently. In a real investigation, an unusually dominant or unfamiliar destination is often the first lead worth pulling on.

![Top destination](../screenshots/03-http-log-analysis/04-top-destination.png)

## 5. Pivoting from a suspicious destination to affected hosts
Once a destination IP is treated as known-malicious (e.g. from threat intel or prior context), flipped the query around: `top` on source IP *filtered to that destination* surfaces the top hosts that communicated with it — i.e. the machines most likely to be compromised or infected.

![Top infected source IPs](../screenshots/03-http-log-analysis/05-top-infected-src-ips.png)

## 6. `stats` — summarize the finding
Used `stats` to produce a summary count/aggregation of the filtered result set, and noted where this kind of search fits into a broader **Splunk Enterprise Security** workflow (correlation searches, notable events) rather than staying a one-off manual search.

![Stats](../screenshots/03-http-log-analysis/06-stats.png)

## Why this matters for analysis work

This is a compressed version of a real triage pattern: **start broad (all traffic) → narrow to what's unusual (top talkers) → pivot on a known-bad indicator → identify affected hosts.** The same `search → top → dedup → stats` pattern scales up directly into correlation searches and notable-event rules in Splunk Enterprise Security.

**Next:** [04 — DNS Log Analysis](04-dns-log-analysis.md)
