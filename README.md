# NocturneNet

**Network diagnostics and security toolkit for Windows** — by **Anima Divide**.

NocturneNet watches one PC's connection over a bounded session, measures local and upstream reachability, separates *filtered* paths (for example a gateway that ignores ping) from *real* outages, and writes local, verifiable reports. Early Access is read-only, home-profile only, and never uploads results.

| | |
|---|---|
| **Status** | Early Access reviewer candidate `0.9.1-ea.rc7` baseline; RC8 `0.9.1-ea.rc8` independently reviewed on Windows with open items remaining (see Testing and verification) |
| **Platform** | Windows 11 x64 (desktop GUI + command line) |
| **Distribution** | Closed source. This repository is a **documentation-only showcase**; no implementation source or binaries are included. |
| **License** | [Proprietary — All Rights Reserved (Anima Divide)](LICENSE) |
| **Built with** | Grok Build cloud agents and a Grok Bot coordination workflow |

> **Release hold:** No software release or binary distribution has been authorized. Nothing here is an offer of a download.

---

## Contents

- [Product overview](#product-overview)
- [Intended audience](#intended-audience)
- [Interface](#interface)
- [Interactive offline demo](#interactive-offline-demo)
- [Feature and capability matrix](#feature-and-capability-matrix)
- [Engineering architecture](#engineering-architecture)
- [How Grok Build and Grok Bot built and verified NocturneNet](#how-grok-build-and-grok-bot-built-and-verified-nocturnenet)
- [Testing and verification](#testing-and-verification)
- [Roadmap and known limitations](#roadmap-and-known-limitations)
- [Ownership and evaluation notice](#ownership-and-evaluation-notice)

---

## Product overview

When a connection drops, the hard question is rarely *"is something wrong?"* — it is *"where?"* Is the PC disconnected from its own router, is the router ignoring probes, is DNS failing, or is the upstream link down? NocturneNet answers that question with ordinary, low-impact diagnostic checks and presents the result in plain language.

- **Layered reachability checks.** Local gateway, upstream internet, DNS resolution, TCP connectivity, and HTTPS reachability are measured separately, so a failure is attributed to the layer that actually failed.
- **Filtered is not broken.** A gateway that does not answer ping is not reported as a local outage while internet checks succeed.
- **Bounded sessions.** Every monitoring session runs against a single deadline. Checks are capped at the time remaining, and a cycle cut short by the deadline is discarded rather than counted as loss.
- **Honest outage accounting.** Outages that recovered are counted separately from outages still open when monitoring ends; open outages are labelled ongoing with the duration actually confirmed.
- **Local, verifiable reports.** *Finish & report* writes a text summary, JSON summary, HTML report, event log, and a manifest of SHA-256 hashes so a report can be checked for later changes.
- **Safe by construction.** Early Access is observational: it does not change settings, scan or list other devices, capture packets, run speed tests, or send alerts off the machine. Advanced "Labs" capabilities are refused, and the refusal is enforced in the product itself.
- **Private by default.** No telemetry, analytics, or cloud upload. Logs and reports stay on the PC.

## Intended audience

| Audience | What NocturneNet gives them |
|---|---|
| **Starlink and mesh-Wi-Fi operators** | A timeline of gateway, upstream, and DNS reachability, plus observation of Wi-Fi and network-switch (roaming/handoff) changes, to tell a local mesh event from an upstream outage. |
| **Home-lab and prosumer users** | A guided, readable view of connection health with reports they can keep or share with their ISP. |
| **Field and on-site troubleshooters** | A portable, bounded diagnostic session that produces a timestamped report with an integrity manifest. |
| **Reviewers and evaluators** | A clear statement of scope, safety boundaries, and verification evidence, with internal and independent results kept separate. |

## Interface

The desktop application is a dark, DPI-aware Windows shell: a workspace sidebar, an *Overview* with LAN / WAN / DISH / DNS gauges, connection and internet-access status cards, and header actions **Help**, **Finish & report**, and **Open logs**. Labs workspaces are visible but clearly marked *off in Early Access*.

When a connection drops, a failed ping alone tells you very little. The two examples below show the same kind of connection with different symptoms, so the next troubleshooting step changes.

> **About these images:** both are **actual RC7 interface captures populated with synthetic diagnostic data**. The Wi-Fi name "Demo Wi-Fi" and all readings are synthetic. The LIVE indicator is part of the interface. Neither image is a live network test or live acceptance testing.

### 01 · Ping fails, web connections succeed

The gateway responds in 2.1 ms. TCP and HTTPS succeed. The Internet Access card flags possible ping filtering ("ICMP filtered — transport still works") and the WAN tile stays OK. A missing ping reply alone gives little reason to restart the router.

![Actual RC7 desktop interface with synthetic diagnostic data: LAN 2.1 ms, WAN OK, DNS 19.3 ms, and an ICMP filtering notice](assets/rc7-filtered-ping-synthetic.png)

*Actual RC7 interface capture populated with synthetic diagnostic data — not live acceptance testing.*

### 02 · Internet transport works, DNS fails

The gateway reading stays the same. This time the DNS tile shows DROP and the Internet Access card reads "DNS failing — transport still works; name resolution did not." The next useful question is whether other names resolve on the same device. The display cannot identify who caused the failure.

![Actual RC7 desktop interface with synthetic diagnostic data: LAN 2.1 ms, WAN OK, DNS DROP, and a DNS failure warning](assets/rc7-dns-failure-synthetic.png)

*Actual RC7 interface capture populated with synthetic diagnostic data — not live acceptance testing.*

### Interactive offline demo

The showcase includes a standalone, single-file interactive product demonstration. It works offline in any browser, embeds the same two RC7 captures, and lets the reader expand a short explanation of each symptom. It is labelled **RC7 interface / synthetic data / no live probes** and is **not** live network acceptance testing.

**[Open the interactive preview](https://animadivide.github.io/NocturneNet/preview/)**

See [`assets/README.md`](assets/README.md) for screenshot provenance and optional additional captures.

## Feature and capability matrix

| Capability | Early Access | Notes |
|---|:---:|---|
| Gateway, upstream, DNS, TCP, and HTTPS reachability monitoring | Yes | Bounded by one shared session deadline |
| Filtered-versus-outage classification | Yes | Ping-ignoring gateways are not reported as outages while internet checks pass |
| Outage accounting (completed vs. ongoing) | Yes | Reports requested vs. measured time, sample counts, and gaps |
| Wi-Fi and network-switch observation | Yes | Uses Windows' own view of this PC's connection |
| USB phone tether recognised as uplink | Yes | |
| Desktop GUI (DPI-aware, keyboard-accessible header actions) | Yes | Fits the scaled work area, including 1024×768 at 125% |
| Command-line interface | Yes | Same engine and scope rules as the desktop app |
| Local text / JSON / HTML reports and event log | Yes | Stored locally only |
| SHA-256 integrity manifest for reports | Yes | Written once per session |
| Probe self-test (packaged build check) | Yes | Part of the packaging smoke check |
| Safety and refusal boundaries for Labs modules | Yes | Enforced from a single policy source; no runtime off-switch |
| Device discovery, LAN inventory, enumeration, vulnerability checks | Labs | Refused in Early Access |
| Traffic monitoring and packet capture | Labs | Refused in Early Access |
| Starlink dish module | Labs | Refused in Early Access; dish gauge shows OFF |
| Guided case workflow | Labs | Refused in Early Access |
| Automatic speed tests | No | Disabled; no third-party speed-test tool is bundled |

Full matrix: [`docs/capabilities.md`](docs/capabilities.md).

## Engineering architecture

NocturneNet is a Python 3.13 application organised in layers, with one policy source that every entry point and module must pass through.

```mermaid
flowchart TD
    CLI["Command-line interface"] --> ENTRY["Entry and scope check"]
    GUI["Desktop GUI<br/>(DPI-aware, keyboard-accessible)"] --> ENTRY
    ENTRY --> POLICY["Early Access scope policy<br/>(single source, no off-switch)"]
    ENTRY --> ORCH["Session orchestration<br/>shared deadline and watchdog"]
    ORCH --> PROBES["Probe and adapter layer<br/>gateway, upstream, DNS, TCP, HTTPS, Wi-Fi"]
    ORCH --> LABS["Labs modules<br/>refused in Early Access"]
    POLICY -. governs .-> ORCH
    POLICY -. refuses .-> LABS
    ORCH --> REPORT["Reports and evidence<br/>text, JSON, HTML, event log"]
    REPORT --> MANIFEST["SHA-256 integrity manifest"]
    BUILD["Packaging and shift-left quality gates<br/>tests, hygiene scans, packaged smoke check"] -.-> GUI
    BUILD -.-> CLI
```

Details: [`docs/architecture.md`](docs/architecture.md).

## How Grok Build and Grok Bot built and verified NocturneNet

NocturneNet's Early Access candidate was prepared and checked through an AI-assisted engineering workflow:

- **Grok Build cloud agents** produced the reviewer-ready NocturneNet source tree from an allowlisted, history-free source seed, applied the NocturneNet / Anima Divide identity throughout, and added Windows executable version metadata — each step recorded as its own commit with a clean working tree. One concrete example: a working Windows executable had blank product details; Grok Build added the version resource and regression tests, and a separate Windows rebuild confirmed the expected product, publisher, and version fields.
- **Shift-left automated gates** ran before any hand-off: the full automated test suite, retired-name scans, exposure, PII, and credential scans, and continuous-integration configuration checks.
- **Multi-agent review.** Separate agents handled build and verification, desktop GUI review, and independent review by a separate AI agent. Findings from review were turned into scoped follow-up work rather than accepted on report alone.
- **Cross-platform verification.** Source-level tests ran on Linux; Windows-specific behaviour (Python 3.13 test run, Windows packaging, packaged smoke check, executable metadata, real Windows GUI and DPI behaviour) was verified on Windows.
- **Grok Bot coordination** tracked provenance, kept the verified baseline as the unchanged comparison reference, enforced the release hold and confidentiality boundaries, and consolidated results for owner review.

## Testing and verification

Results are reported in two separate categories and must not be conflated.

| Category | RC7 result |
|---|---|
| **Internal / team-reported** (build and verification) | 527/527 automated tests passed on Python 3.13 (0 skipped, 0 failed); 55/55 Windows GUI/DPI tests passed; Windows packaging and packaged smoke check passed; executable version metadata verified; 0 retired-name and 0 exposure hits reported. |
| **Independent review by a separate AI agent** | Without direct access to the private Git repository, verified both exported RC7 source trees against the Git tree IDs supplied by the development team. Maintained the release hold and identified **7 targeted remediation items** for RC8. An independent Windows rerun of the suite passed 526 with 1 failure caused by Windows denying symbolic-link creation during test setup. |

| Category | RC8 result |
|---|---|
| **Internal / team-reported** | All 7 RC8 remediations reported complete; 576/576 Windows Python 3.13.17 tests reported passing (0 skipped, 0 failed); 0 retired-name and 0 exposure hits reported. |
| **Independent Windows review by a separate AI agent** (2026-12-24) | The development team supplied the staged RC8 candidate files and ZIP and the short RC8 commit and tree prefixes. Without direct access to the private Git repository, the separate AI agent independently verified all 186 staged source files against the candidate ZIP, verified ZIP integrity and checksum, and reconstructed the Git tree from the staged source tree, confirming it matched the supplied tree prefix. Remote history and commit identity were not independently authenticated. Separate suite run: **575 passed, 1 failed, 0 skipped**, because Windows denied file symlink and directory junction creation during test setup. Five RC7 regression checks passed, and a 38-test GUI subset passed on repeat with 0 desktop (Tk) terminations. Windows package build was clean. Packaged ICMP operation remains unverified in the review environment. |

The internal pass counts are **not** independent verification.

**Completed engineering remediation (internal / team-reported):** the development team reported all 7 RC8 remediation items complete. This is not independent acceptance.

**Outstanding independent acceptance work:** link-test rerun on a capable standard Windows host; native and packaged ICMP checks on a capable host; live Home session; full packaged smoke acceptance; independent RC8 privacy scan; mixed-display acceptance; long-term stability. No release decision will be made before these items are resolved.

Details: [`docs/testing-and-verification.md`](docs/testing-and-verification.md).

## Roadmap and known limitations

- **Now:** RC8 independently reviewed on Windows. The 7 RC8 remediations are reported complete by the internal team. Outstanding independent acceptance work: link-test rerun on a capable standard Windows host; native and packaged ICMP checks on a capable host; live Home session; full packaged smoke acceptance; independent RC8 privacy scan; mixed-display acceptance; long-term stability.
- **Next:** Private beta hardening.
- **Later:** Controlled release, only with owner authorization.

Known limitations include the Windows 11-first desktop focus, unsigned Early Access builds, Labs capabilities being unavailable, and the RC8 hardening items listed in [`docs/roadmap-and-limitations.md`](docs/roadmap-and-limitations.md).

## Ownership and evaluation notice

NocturneNet, its documentation, and its associated materials are the proprietary property of **Anima Divide**. All rights reserved. This showcase is provided for evaluation and review only; it grants no license to copy, modify, distribute, or create derivative works, and it distributes no source code or executables. See [`LICENSE`](LICENSE).

Use NocturneNet only on networks you own or are explicitly authorized to test.
