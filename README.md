<h1 align="center">Trellix Xdr - Extended Detection and Response Platform for Windows 10/11</h1>

<p align="center"><i>Trellix Xdr is a security operations platform that collects endpoint signals, correlates them with threat intelligence, and runs automated investigation playbooks. Security analysts and SOC teams use it to detect, triage, and respond to incidents across Windows fleets without stitching together separate consoles.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0891b2?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Trellix Xdr on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://linklabdebug.github.io/trellix-xdr/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Trellix Xdr

Trellix Xdr is an extended detection and response platform from Trellix, the security vendor formed from the McAfee enterprise business and FireEye. It differs from a standalone endpoint protection agent because it treats the endpoint as one signal source among many, fusing telemetry with network events, identity data, and external threat intelligence into a single investigation timeline rather than a list of isolated alerts.

The platform was built for security operations centers that need to answer "what happened on this machine, and what else did it touch" without switching between five tools. On Windows 10/11 it installs a lightweight sensor that captures process, file, registry, network, and memory activity, then streams it to a console where analysts can run queries, launch playbooks, and hand findings to a native SIEM integration. It sits alongside antivirus and patch management rather than replacing them, acting as the correlation and response layer above the endpoint.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | 2 cores, 2.0 GHz | 4 cores, 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Persistent outbound HTTPS to the Trellix cloud | Dedicated 100 Mbps link with proxy allowlisting |
| Storage | 10 GB free for sensor and local event cache | 25 GB free on an SSD |
| Console access | Modern browser for the web console | SSO-enabled browser session with MFA |

## What It Does

* Captures process, file, registry, network, and memory events from each Windows endpoint and forwards them to the console.
* Correlates endpoint telemetry with threat intelligence feeds so known indicators surface against live activity.
* Runs automated investigation playbooks that gather context, isolate hosts, or kill processes based on analyst-defined rules.
* Provides a query interface for hunting through historical event data across the whole fleet.
* Forwards normalized detections and raw events into a connected SIEM for long-term retention and cross-source correlation.
* Displays a per-host investigation timeline that merges endpoint, identity, and network evidence in chronological order.
* Quarantines suspicious files and blocks execution on endpoints pending analyst review.

## Why It's Useful

A workstation starts behaving oddly: a browser helper process spawns PowerShell, which reaches out to an unfamiliar IP. Without a platform like this, an analyst would pull logs from three different consoles, guess at the timeline, and hope the endpoint agent kept enough history. Trellix Xdr already has the process tree, the network connection, and the threat-intel match on one screen, so triage takes minutes instead of a morning.

Ransomware containment is the other situation that comes up constantly. When a playbook detects mass file encryption behavior, it can isolate the host from the network within seconds while preserving the memory image and event history for forensics. That automatic first response buys the team time to scope the incident before it spreads to file shares.

For smaller SOCs without a dedicated threat-hunting staff, the value is simpler: the platform does the correlation work that would otherwise require a senior analyst reading raw logs. Detections arrive with context attached, and the playbooks handle the repetitive first steps so the team can focus on the cases that actually need judgment.

## Getting Started

1. Download the Trellix Xdr sensor installer from the Trellix support portal and sign in with your tenant credentials.
2. Run the installer and accept the default install path, or change it to a drive with at least 10 GB free.
3. When the configuration wizard opens, paste your tenant ID and enrollment token from the console's Sensor Management page.
4. Restart the endpoint, then open the Trellix Xdr console in a browser and confirm the host appears under Endpoints within a few minutes.
5. Open Policies > Default Endpoint Policy and enable the automated isolation playbook so the sensor can respond without manual approval.
6. Trigger a test detection from the console's built-in sample to verify telemetry is arriving and alerts fire correctly.

## Common Tasks

**Investigate a suspicious process on one host.** Open the console, search for the hostname, and click the Investigation tab. The timeline shows the process tree with parent and child relationships, and any network connections the process made are listed with reputation context.

**Isolate an infected machine during an incident.** From the host detail page, click Actions > Isolate Host. The endpoint keeps its management channel open so the console can still query it and push a cleanup playbook while all other traffic is blocked.

**Hunt for a known indicator across the fleet.** Open Threat Hunting and paste the hash, domain, or IP into the query bar. Results list every endpoint that touched the indicator, with timestamps and the process responsible.

**Send detections to an existing SIEM.** Open Integrations, add your SIEM connector, and select the event types to forward. The platform normalizes alerts into a common schema before sending so they line up with your existing correlation rules.

## FAQ

### Does Trellix Xdr replace my existing antivirus?
No. It is a detection and response layer that sits above endpoint protection. Most deployments keep their existing antivirus and run the Xdr sensor alongside it for telemetry and response.

### Can the sensor run on servers as well as workstations?
Yes, a separate server-class sensor is available for Windows Server, but the workstation sensor covered here is tuned for Windows 10/11 desktop workloads and their specific event volume.

### How much bandwidth does the sensor consume?
Typical desktop activity generates a few megabytes per hour of compressed telemetry. Heavier workloads like developer machines or build servers generate more, which is why the recommended spec includes a dedicated link.

### What happens if the endpoint loses connectivity to the console?
The sensor buffers events locally in its cache and replays them when the connection returns. Detection and isolation playbooks pause during the outage, but local event capture continues.

## Notes

Trellix and Trellix Xdr are trademarks of Musarubra US LLC or its affiliates. Windows is a trademark of Microsoft Corporation. Product capabilities and requirements may change between releases; consult the official Trellix documentation for the version you deploy.