# NocturneNet — Engineering Architecture Overview

- **Applies to:** NocturneNet `0.9.1-ea.rc7` Early Access reviewer candidate (RC8 independently reviewed on Windows, with open items remaining)
- **Updated:** 2026-12-29T02:56:52Z
- **Prepared:** 2026-12-24T10:55:00Z
- **Scope:** High-level design only. This document intentionally omits implementation source, internal file listings, and operational detail.

## Design goals

1. **Attribute failures correctly.** Measure each network layer separately and distinguish filtered responses from outages.
2. **Keep sessions bounded.** One monotonic deadline governs the whole session. The monitor loop, command-line wait, deadline watchdog, and desktop timer share it; check waits are capped at the time remaining. In RC8, after the deadline the monitor and probe helpers dispatch no new probes. Reports record requested versus measured time, because stopping, shutdown, and report writing can extend total runtime beyond the requested duration.
3. **Keep evidence trustworthy.** Reports are written locally with an integrity manifest.
4. **Fail closed on scope.** Capabilities outside Early Access are refused by the product itself, from one policy source, with no runtime off-switch.
5. **Keep data local.** No telemetry or upload; alerts stay on the machine.

## Layered view

```mermaid
flowchart LR
    subgraph Presentation
        GUI["Desktop GUI"]
        CLI["Command line"]
    end
    subgraph Control
        ENTRY["Entry and scope check"]
        POLICY["Scope policy"]
        ORCH["Session orchestration"]
    end
    subgraph Acquisition
        PROBES["Probe and OS adapters"]
        LABS["Labs modules (gated)"]
    end
    subgraph Evidence
        REPORTS["Reports and event log"]
        MANIFEST["SHA-256 manifest"]
    end
    GUI --> ENTRY
    CLI --> ENTRY
    POLICY --> ENTRY
    ENTRY --> ORCH
    ORCH --> PROBES
    ORCH -. refused in Early Access .-> LABS
    ORCH --> REPORTS --> MANIFEST
```

## Layers

### Presentation layer
- **Desktop GUI.** A CustomTkinter shell that is per-monitor DPI aware, fits the window to the scaled work area, keeps header actions reachable on narrow windows, and supports keyboard activation with a visible focus ring. It shows live gauges and status cards and exposes **Help**, **Finish & report**, and **Open logs**.
- **Command line.** Offers the same engine, profile, and scope rules for scripted or headless sessions.

### Policy layer
- A **single scope-policy source** defines what Early Access may do. It is checked at both entry points, inside session orchestration, and inside each gated module, so a capability cannot be reached by an alternate path.
- The shipped Home profile is locked: user-data profiles cannot override it.

### Diagnostic orchestration
- Starts a session, establishes **one monotonic deadline** from the requested duration, and coordinates the monitor loop, watchdog, and desktop timer against it.
- Classifies results per layer (gateway, upstream, DNS) and separates filtered paths from outages.
- Accounts for completed and ongoing outages and records timing and sampling quality.

### Probe and adapter layer
- Sends ordinary diagnostic probes: ping to the gateway and an upstream address, a DNS lookup via the system resolver, TCP connections to port 443, and HTTPS reachability checks.
- Reads operating-system state for this PC: active adapter, gateway, DNS servers, routes, and Wi-Fi information Windows already provides.
- Hosts the **probe self-test** used by packaging checks.

### Gated Labs modules
- Discovery, enumeration, vulnerability checks, traffic monitoring, packet capture, the Starlink dish module, passive LAN inventory, and guided cases are reserved for later editions and are refused in Early Access.

### Evidence and manifest layer
- Writes a text summary, JSON summary, HTML report, and structured event log to a per-user local data folder.
- Writes a **SHA-256 manifest** of the session report files at the end of the session. Comparing the files with the recorded hashes can detect later changes, provided the manifest, or a separately retained copy of it, is available for comparison. The manifest is an ordinary file and does not prevent modification.
- Records local alert-policy decisions; no advisory leaves the machine.

### Packaging and shift-left quality gates
- Windows portable packaging bundles the Python runtime and pinned third-party license notices, and embeds Windows executable version metadata.
- A packaged smoke check verifies Early Access exclusions, pinned notices, the probe self-test, refusal of Labs routes, and clean packaged GUI shutdown with matching manifest hashes.
- Automated tests and hygiene scans (retired-name, exposure, PII, and credential, and configuration checks) run before a candidate is handed off for review.

## Data flow

```mermaid
sequenceDiagram
    participant U as User
    participant P as Presentation
    participant O as Orchestration
    participant N as Network and OS
    participant E as Evidence
    U->>P: Start session
    P->>O: Profile + duration (scope checked)
    loop Until deadline
        O->>N: Layered reachability checks
        N-->>O: Results
    end
    U->>P: Finish & report
    O->>E: Summaries, HTML report, event log
    E->>E: Write SHA-256 manifest
    E-->>U: Local report (nothing uploaded)
```

## Technology summary

| Area | Choice |
|---|---|
| Language | Python 3.13 |
| Desktop UI | CustomTkinter / Tk |
| Configuration | YAML profiles (Home profile shipped and locked) |
| Reports | Text, JSON, HTML, structured event log, SHA-256 manifest |
| Windows packaging | PyInstaller portable build with embedded version metadata |
