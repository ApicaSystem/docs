# Ascent 4.0.3

**Release Date:** December 15, 2026

Ascent 4.0.3 adds native Splunk forwarder ingest and forwarding to Flow, makes pipeline dashboards more accurate, speeds up searches, and delivers a broad set of reliability and security fixes.

This release applies to both cloud and on‑prem deployments where this version is available.

### Release Highlights

##### Native Splunk S2S Ingest

Flow now receives data directly from Splunk universal and heavy forwarders over the Splunk-to-Splunk protocol, with no intermediate collector. Data is acknowledged only after it is safely stored, so nothing is lost if a component restarts.

#### Native Splunk S2S Forwarding

Flow can forward processed data straight to Splunk indexers, including automatic indexer discovery, compression, TLS, and a choice of in-memory or persistent delivery queues.

#### Splunk HTTP Event Collector Support

Applications and log drivers that send to the Splunk HTTP Event Collector can now send to Ascent without any changes to their configuration format.

### Flow

#### New Features

* **Native Splunk S2S Ingest:** Data from Splunk universal and heavy forwarders can be sent directly to Ascent. Compressed connections, heavy-forwarder metrics events, and resent chunks are all handled, and multi-line events are merged by timestamp the same way a Splunk indexer does. Incoming connections are protected by access tokens, and ingestion slows senders down gracefully under load instead of dropping data.
* **Native Splunk S2S Forwarding:** A new Splunk S2S forwarder sends data to Splunk indexers, with indexer discovery through the cluster manager, compression, weighted load balancing across indexers, and indexed field export. TLS settings for discovery and for data delivery are configured separately, and encrypted client keys are supported. When persistence is off, the in-memory buffer now defaults to 10 MB, and the queue policy (Drop or Block) is shown for both memory and file modes.
* **Splunk HTTP Event Collector Endpoint:** Ascent accepts events through the standard Splunk HTTP Event Collector endpoints, including event, raw, acknowledgement, and health requests. Splunk tokens map to ingest tokens, the Splunk index becomes the namespace, and the sourcetype becomes the application.

#### Improvements

* **Pipeline Dashboard:** Dashboard numbers are now correct, panels follow the selected time range, sizes display with proper byte units, and failures are easier to spot. Forwarded event outcomes are broken down by application and destination, ingest pressure is reported by cause, and oversized events that are rejected are now visible. The savings cards have been removed from the Rules tab.
* **Pipeline Performance:** Pipeline rules run faster, with lower overhead for condition matching, body rewrites, and rule preparation. Storage uploads are retried automatically and no longer hold up incoming data, improving overall ingest throughput.
* **JavaScript Pipeline Rules:** JavaScript-based pipeline rules are now a Tech Preview feature controlled from Labs. Environments that already use JavaScript rules have the feature turned on automatically during upgrade, so existing pipelines keep working.
* **OpenTelemetry Logs and Traces:** OpenTelemetry logs and traces sent in binary protobuf format are now accepted. Previously these requests were rejected and some collectors silently discarded the data. Trace and span IDs in either supported encoding are now converted correctly.
* **Splunk Agent Deployment:** The Splunk ingest deployment now includes health checks and starts up faster, and updates no longer overwrite manual configuration changes.
* **Security Updates:** Third-party components have been updated to address known vulnerabilities, and findings from the 2026 penetration test have been resolved.

#### Bug Fixes

* **Native Splunk S2S:** Delivery to and from Splunk is more reliable, with no lost, duplicated, or stuck data across restarts, upgrades, outages, and large events.
* **Pipeline Rules:** Field masks now redact the full event, and saving or deleting rules returns clear errors instead of server errors.
* **Pipeline Dashboard and Savings:** Dashboards, graphs, savings, and event counts now populate and report accurately.
* **Stability:** Fixed connection leaks, startup restarts, high memory usage, stale downloads, and database availability checks that could affect service health.
* **Forwarder Mapping:** Removed forwarders no longer appear in pipeline configuration, and the mapping stage is now asked for when mapping a forwarder.
* Fixed issues with SIEM rule alerts, Integrations page access, audit trail detail, OpenTelemetry metrics with empty labels, and API responses larger than 4 MiB.

### Observe

#### Improvements

* **Ascent Query Performance:** Keyword searches over long-term stored data are faster and use less processing power, with fewer unnecessary storage lookups.

#### Bug Fixes

* **Search and Queries:** Long-running searches, 8 to 10 day query durations, rule-name search words, and Data Explorer searches (now case-insensitive) work as expected. Logs and Reports queries no longer get stuck in a "queued" state.
* **Native Splunk S2S Ingest:** Events are no longer split under heavy load, forward credentials are hidden, and dedupe rules apply correctly when first loaded.
* Fixed silent loss of OpenTelemetry metric series with empty labels, and a high-severity security issue found during penetration testing.

### Vanguard

#### Improvements

* **Better check description in Venn:** The co-pilot no longer shows internal check type names, and check type descriptions are clearer.
* **TotalView Integration:** The Internal TotalView Diagnose button now includes the source IP of the agent that ran the check, so diagnostics open in the right context.

#### Bug Fixes

* **AI-driven Co-pilot for Check Creation:** The co-pilot now lists the check types supported for the account correctly.
* **Tag Management:** Tags can now be created and deleted without errors in all environments.
* URL v2 check response content now appears on the check analysis page, and excess log volume from repeated authentication retries has been reduced.

### Fleet

#### Bug Fixes

* Reduced memory usage by releasing resources for expired Splunk forwarder connections promptly.

***

### Component Version 4.0.3

| Component                              | Version                                        |
| -------------------------------------- | ---------------------------------------------- |
| Flash                                  | v4.1.3                                         |
| Coffee                                 | v4.1.3                                         |
| ASM                                    | 14.0.6                                         |
| NG Private Agent                       | 1.0.9                                          |
| Check Execution Container: Browser     | fpr-c-149-10.3.4-772-r-2026.10.30-0-base-2.0.0 |
| Check Execution Container: Zebratester | zt-7.5b-p1-r-2026.10.30-0-base-1.3.4           |
| Check Execution Container: Runbin      | runbin-2026.10.30-0-base-2.3.1                 |
| Check Execution Container: Postman     | postman-2026.10.30-0-base-1.4.2                |
| Check Execution Container: Playwright  | playwright-2026.10.30-0-base-0.1.1             |
| Bnet (Chrome Version)                  | 10.3.4 (Chrome 149)                            |
| Zebratester                            | 7.5B                                           |
| ALT                                    | 6.13.3.9888                                    |
| IronDB                                 | 1.5.1                                          |
