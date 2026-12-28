# OSINT Automation Using n8n

> Major Project Report · M.Sc. Digital Forensics and Information Security · National Forensic Sciences University, Delhi Campus · April 2026  
> Supervisor: Ms. Aashi Yadav

## Executive overview

This project designed a full-stack OSINT automation platform to reduce repetitive manual checks across public-information and threat-intelligence services. An investigator enters indicators through a browser interface. An n8n workflow orchestrates lookups, a Flask service brokers requests to the locally hosted workflow and generates the report, and the browser receives a ZIP evidence package.

The project's principal aims were to consolidate multiple lookups into one workflow, execute independent lookups concurrently, normalize heterogeneous API responses, create a readable PDF with website screenshots where available, and generate SHA-256 integrity hashes for collected data and the final report.

## Problem addressed

A manual OSINT workflow can require an analyst to submit an email, telephone number, IP address, domain, URL, username, or MAC address to several separate services. The analyst then interprets different response formats, compares results, captures evidence, and prepares a report. This fragmentation creates context switching, inconsistent reporting, transcription risk, and delays.

The platform addresses orchestration and evidence packaging. It does not replace analyst judgement: findings still require validation, interpretation, corroboration, and consideration of source coverage and freshness.

## Objectives and scope

The submitted major project report sets out these objectives:

- Build a dark-themed HTML frontend (osint_tool.html) for multiple indicator types.
- Use n8n to collect, verify, and aggregate OSINT information from multiple APIs and web sources.
- Build a Flask proxy so the frontend can invoke the locally hosted n8n workflow through one request, including remote access through ngrok.
- Generate a formatted PDF using ReportLab, including website images/screenshots where provided.
- Generate a SHA-256 evidence manifest for the collected data and final PDF.

The scope includes frontend and backend development, API integration, workflow automation, data normalization, proxy routing, screenshot handling, PDF rendering, integrity hashing, packaging, and end-to-end execution.

## Architecture

| Component | Responsibility |
|---|---|
| HTML frontend | Accepts indicators, submits JSON, displays progress, and downloads the result |
| n8n | Webhook-driven workflow engine and orchestration |
| JavaScript Code nodes | Parse, flatten, normalize, and correlate provider JSON |
| Flask (osint_server.py) | Proxy, request routing, report-generation endpoint, and binary response |
| Docker | Runs n8n in a container |
| ngrok | Provides an HTTPS tunnel to Flask for WAN access |
| ReportLab (osint_report.py) | Builds a structured PDF report |
| Python hashlib / SHA-256 | Calculates integrity hashes |
| ZIP / DEFLATE | Bundles the report and integrity manifest |

## End-to-end data flow

1. **Input:** the investigator enters available indicators such as email, phone, domain, IP, URL, username, MAC address, or supported IP/domain fields.
2. **Frontend serialization:** the form is converted into a structured JSON object.
3. **Proxy request:** the browser sends one HTTP request to Flask.
4. **Local workflow invocation:** Flask forwards the request to the n8n webhook at http://localhost:5678/webhook/osint-wan.
5. **Parallel collection:** the webhook fans out into independent provider branches.
6. **Merge and normalization:** results are merged and JavaScript Code nodes convert inconsistent provider structures into a common report model.
7. **Report generation:** normalized data is sent to Flask's /generate endpoint for PDF rendering.
8. **Evidence packaging:** SHA-256 hashes are generated for collected data and the PDF; artifacts and manifest are placed in a ZIP archive.
9. **Delivery:** the binary ZIP is returned to the browser.

## Eleven lookup streams described in the implementation

| Provider / module | Purpose described by the report |
|---|---|
| Kickbox | Email validation and deliverability-related information |
| Numverify | Phone validation, carrier, location, and number type |
| VirusTotal | URL reputation and multi-engine analysis |
| WHOISXMLAPI – WHOIS | Domain registration / WHOIS data |
| WHOISXMLAPI – IP | IP geolocation and network/ISP attributes |
| WhatsMyName | Username discovery across supported services |
| MacLookup | MAC address vendor identification |
| AbuseIPDB | IP abuse reputation, abuse score, and report context |
| Shodan | Host/infrastructure information such as ISP, OS, ports, and exposed services |
| WHOISXMLAPI – domain reputation | Additional domain reputation enrichment |
| URLScan.io | Website scan and screenshot capture |

Coverage and results depend on provider availability, API plans, quotas, input quality, and freshness. A missing response is not evidence that an indicator is harmless.

## Workflow design: fan-out / fan-in

The n8n workflow uses a fan-out/fan-in pattern. The webhook receives the JSON request and initiates multiple independent API branches. Each branch performs a targeted lookup. The responses converge at a merge stage for normalization and report preparation.

The project describes provider-specific JavaScript handling because response schemas differ. Examples include flattening nested WHOISXMLAPI location and autonomous-system objects, extracting VirusTotal URL attributes and vendor verdict statistics, handling MAC lookup data that may be flat or nested, normalizing AbuseIPDB responses that may be wrapped in different JSON structures, and selectively extracting Shodan host fields and arrays such as ports or vulnerabilities.

The report also describes n8n's continueRegularOutput error-handling behavior. This lets the broader workflow proceed when an individual provider branch returns an error. Missing or empty fields are filtered before table generation, while provider errors remain visible.

## PDF reporting and evidence manifest

The ReportLab module builds a structured, printable PDF from normalized JSON. Reusable helper functions create section headings and key-value tables, while category-specific renderers display email, phone, IP, domain, URL, username, MAC, and related intelligence. URLScan screenshots are handled as image data and embedded when available.

The evidence-manifest procedure sorts JSON keys for deterministic serialization and calculates SHA-256 hashes for the raw dataset and final PDF. A reviewer can recalculate a file's digest and compare it with the manifest to identify post-hash modification.

**Forensic qualification:** SHA-256 supports integrity checking; it does not by itself establish source authenticity, correctness of the collected data, authority to collect, investigator identity, or legal admissibility. A production chain-of-custody process should also preserve provider/source identifiers, source URLs, timestamps and timezone, request parameters, tool/API versions, operator identity, error states, access logs, and documented evidence transfers.

## Remote access model

The report describes Flask as the public-facing proxy while n8n remains locally accessible. ngrok creates an HTTPS tunnel to Flask, avoiding router port forwarding and a fixed public IP. Flask forwards permitted requests to the local n8n webhook and returns the binary ZIP response.

The report describes discovery of the active tunnel through ngrok's local API at localhost:4040, selecting the HTTPS tunnel for the configured Flask port, and using that URL in frontend configuration.

This avoids exposing the n8n editor as the public entry point, but a public tunnel is still Internet-accessible. The submitted report lists authentication and role-based access control as future work. Before operational use, add authentication, authorization, request validation, rate limiting, strict CORS origins, secret management, audit logs, and a carefully controlled exposure policy. Never commit API keys or investigation data to this public repository.

## Startup and execution

The report describes a Windows startup script named start_osint.bat:

1. Initialize the environment and handle conflicting prior processes.
2. Start the n8n Docker container.
3. Start the Flask server (the report describes port 5000).
4. Initialize ngrok and discover its HTTPS URL.
5. Open or provide the web-based Intelligence Terminal.
6. Enter target indicators and submit the investigation.
7. Download the ZIP package when the interface reports that the report is ready.

The report describes a typical parallel collection cycle of approximately **30–60 seconds**, compared with **15–20 minutes** for the manual sequential baseline. It also reports a startup sequence completing in under 30 seconds. These are results documented by the academic project, not independently reproduced benchmarks or guaranteed performance.

## Results reported

- Eleven configured lookup streams are orchestrated from one webhook-triggered investigation.
- Parallel execution reduces the reported collection cycle to approximately 30–60 seconds.
- Individual provider errors do not necessarily stop unrelated workflow branches.
- ReportLab produces category-organized PDF findings and key-value tables.
- Website screenshots can be included when supplied by the screenshot service.
- SHA-256 hashes are created for the input dataset and final PDF and included in the evidence package.
- Flask and ngrok provide remote invocation while the n8n engine remains locally addressed.

## Constraints and limitations

- The ngrok public URL changes when the app restarts; the new URL must be discovered or supplied to the frontend.
- The described implementation is single-user and writes to output files on each request, limiting concurrent investigations.
- Docker Desktop is required in the described local deployment.
- Third-party APIs impose quotas, rate limits, and service availability constraints.
- Data quality, coverage, and freshness vary by provider and indicator.
- Authentication and differentiated user roles are identified as future improvements.
- A local-host deployment is unavailable when the host or required components are offline.

## Future improvements proposed

The project report proposes adding more OSINT providers, additional output formats such as CSV and interactive HTML, authentication and user roles, cloud deployment and a multi-user database (for example PostgreSQL or MongoDB), and integration with SIEM/SOAR and ticketing workflows so suspicious events can trigger enrichment.

## Skills demonstrated

OSINT collection; API integration; n8n workflow orchestration; fan-out/fan-in processing; JavaScript JSON parsing and normalization; Python and Flask backend development; Docker deployment; webhook design; ngrok tunnel architecture; ReportLab PDF generation; screenshot evidence handling; SHA-256 integrity hashing; fault-tolerant workflow design; and forensic-minded evidence packaging.

## Source and provenance

Based on the submitted major project report **“OSINT Automation Using n8n,” National Forensic Sciences University, April 2026**. This case study summarizes the report's architecture, implementation, findings, and stated limitations. It is a derivative technical summary, not a replacement for the full academic report.
