# 01 — Ingesting Data into Splunk (Upload Local File)

Before any SPL query can run, Splunk needs data indexed and searchable. This module covers the file-upload ingestion path — the simplest way to get a log file into Splunk for ad-hoc analysis, without setting up a forwarder or a listening port.

## Steps performed

### 1. Add Data → New Source
From **Settings → Add Data**, chose the **Upload** path (as opposed to monitoring a directory, or setting up an HTTP Event Collector / TCP / UDP input) and selected the local log file to ingest.

![Add data - new source](../screenshots/01-data-ingestion/01-add-data-new-source.png)

### 2. Select Source Type
Splunk previews the raw file content and proposes a source type based on the log format (e.g. a web access log format). The source type controls how Splunk will parse timestamps and line-break events, so getting this right up front avoids messy field extraction later.

![Select source type](../screenshots/01-data-ingestion/02-select-source-type.png)

### 3. Input Settings — Host, Index
Configured the **host** field (how Splunk labels which system the data came from) and selected/created the **index** the data should land in. Keeping lab data in its own index (rather than the default `main`) keeps searches scoped and avoids mixing it with other data.

![Input settings and index](../screenshots/01-data-ingestion/03-input-settings-index.png)

### 4. Verify ingestion via Search
Once ingestion completes, ran a base search against the new index to confirm events were parsed correctly. Splunk automatically extracts fields it recognizes and surfaces them in the **Interesting Fields** sidebar — this is the first checkpoint to confirm the source type parsed the log correctly (correct timestamps, one row per event, fields populated).

![Field extraction view](../screenshots/01-data-ingestion/04-field-extraction-view.png)

![Search results - interesting fields](../screenshots/01-data-ingestion/05-search-results-interesting-fields.png)

![Search results view 2](../screenshots/01-data-ingestion/06-search-results-view2.png)

![Search results view 3](../screenshots/01-data-ingestion/07-search-results-view3.png)

### 5. Extracted fields summary
Final check of the fields Splunk extracted automatically from the raw events, which become the building blocks for every SPL query in the next modules (`clientip`, `status`, `bytes`, timestamps, etc., depending on the source type).

![Extracted fields summary](../screenshots/01-data-ingestion/08-extracted-fields-summary.png)

## Why this matters for analysis work

Getting ingestion right is the unglamorous but critical first step of any SIEM workflow — a wrong source type or missing timestamp parsing silently breaks every downstream search, `timechart`, and alert built on top of it. This is also the same workflow used when onboarding a new log source in a real SOC (before writing detection rules against it).

**Next:** [02 — Using SPL Commands](02-spl-commands.md)
