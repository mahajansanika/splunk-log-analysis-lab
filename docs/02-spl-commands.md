# 02 — Using Core SPL Commands

With data ingested (see [01 — Data Ingestion](01-data-ingestion.md)), this module walks through the core SPL commands used to shape raw events into readable, analysis-ready output — the same commands that show up constantly in SOC dashboards and detection searches.

## `stats` — aggregate and count
`stats count by <field>` summarizes how many events fall under each value of a field — e.g. counting events per host, per status code, or per user. This is usually the first command reached for once you want a summary instead of a raw event list.

![stats count by](../screenshots/02-spl-commands/01-stats-count-by.png)

## `table` — select and format specific fields
`table` narrows the results down to only the fields relevant to the question at hand, displayed as a clean table instead of raw event text. Useful once you know which fields matter and want a report-style view.

![table](../screenshots/02-spl-commands/02-table.png)

## `top` — find the most frequent values
`top <field>` returns the most common values for a field along with their count and percentage share — handy for quickly spotting "what shows up most" (most active user, most common status code, most contacted destination).

![top](../screenshots/02-spl-commands/03-top.png)

## `table` + `dedup` — remove duplicate rows
Combining `table` with `dedup <field>` keeps only the first (or last) event per unique value of a field, cutting a noisy event list down to one representative row per distinct value — e.g. one row per unique source IP instead of every single connection it made.

![table + dedup](../screenshots/02-spl-commands/04-table-dedup.png)

## `search` — filter events
The `search` command (implicit at the start of every SPL pipeline, and usable again after a pipe) filters events down using field-value pairs, keywords, wildcards, and boolean logic — the foundation every other command above builds on.

![search](../screenshots/02-spl-commands/05-search.png)

## `eval` — compute new fields
`eval` creates a new field from an expression — arithmetic, string manipulation, conditional logic (`if`, `case`), etc. — without changing the underlying raw data. Common uses: converting bytes to MB, flagging events that meet a threshold, or labeling severity.

![eval](../screenshots/02-spl-commands/06-eval.png)

## `timechart` — trend data over time
`timechart` buckets events into time intervals and plots a chosen statistic (usually `count`) over time, split by a field if needed. This is the go-to command for spotting spikes, beaconing patterns, or unusual activity windows — a staple of SOC monitoring.

![timechart](../screenshots/02-spl-commands/07-timechart.png)

## Bringing it together — Dashboard
The searches above were pinned into a simple dashboard panel, which is how these individual ad-hoc searches would normally be operationalized for ongoing monitoring instead of being re-run manually each time.

![dashboard](../screenshots/02-spl-commands/08-dashboard.png)

## Why this matters for analysis work

These seven commands cover the majority of what shows up in real SOC triage and reporting work: filter (`search`), summarize (`stats`), format (`table`), rank (`top`), de-noise (`dedup`), derive (`eval`), and trend (`timechart`). Everything in the HTTP and DNS log analysis modules below is built from these same building blocks.

**Next:** [03 — HTTP Log Analysis](03-http-log-analysis.md)
