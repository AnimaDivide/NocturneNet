# NocturneNet — Feature and Capability Matrix

- **Applies to:** NocturneNet `0.9.1-ea.rc7` Early Access reviewer candidate (RC8 independently reviewed on Windows, with open items remaining)
- **Updated:** 2026-12-29T02:56:52Z
- **Prepared:** 2026-12-24T10:55:00Z
- **Scope:** High-level capability description only. No implementation source is included.

Legend: **Yes** = available in Early Access · **Labs** = present for later editions, refused in Early Access · **No** = not available

## 1. Diagnostics

| Capability | Status | Description |
|---|:---:|---|
| Local gateway reachability | Yes | Repeated checks to the detected default gateway. |
| Upstream internet reachability | Yes | ICMP, TCP (port 443), and HTTPS checks to well-known public endpoints. |
| DNS resolution check | Yes | A lookup through the system's configured resolver. |
| Filtered-versus-outage classification | Yes | A gateway that ignores ping is not counted as a local outage while internet checks succeed. |
| Bounded monitoring session | Yes | One monotonic deadline shared by the monitor loop, command-line wait, watchdog, and desktop timer. Check waits are capped at the time remaining; a cycle cut short by the deadline is discarded rather than counted as loss. |
| Outage accounting | Yes | Completed outages (recovery observed) are counted separately from outages still open at session end. Open outages are reported as ongoing, with confirmed duration and an estimate to session end. |
| Timing and sampling summary | Yes | Requested versus measured monitoring time, sample count, longest gap, and irregular gaps. |
| Wi-Fi observation | Yes | Connected Wi-Fi network details and nearby networks that Windows already lists. |
| Network-switch / mesh handoff observation | Yes | Observes changes of connected access point or gateway during a session. |
| USB phone tether as uplink | Yes | A tethered phone connection is recognised as the uplink. |
| Adapter, gateway, DNS, and route view | Yes | Reads Windows' own view of this PC's network configuration. |
| Listing other devices on the network | Labs | Early Access does not read or list other devices from the ARP/neighbor table. |
| Automatic speed tests | No | Disabled. No third-party speed-test tool is run, installed, downloaded, or packaged. |

## 2. Guided case workflow

| Capability | Status | Description |
|---|:---:|---|
| Guided diagnostic / security cases | Labs | A structured, step-by-step investigation workflow reserved for later editions. Guided investigations are refused in Early Access and the Security tab shows no case data. |

## 3. Probe self-test

| Capability | Status | Description |
|---|:---:|---|
| Probe self-test | Yes | The packaged build can run a probe self-test that checks the diagnostic probe layer is functional. It is exercised as part of the packaging smoke check. |

## 4. Reports and integrity manifest

| Output | Status | Description |
|---|:---:|---|
| Text summary | Yes | Human-readable session summary. |
| JSON summary | Yes | Machine-readable session summary. |
| HTML report | Yes | Browser-viewable report; can be printed to PDF from the browser. |
| Event log | Yes | Structured per-session event records. |
| SHA-256 manifest | Yes | Written at the end of a session; records SHA-256 hashes of the session report files so a later comparison can detect changes to those files, provided the manifest or a separately retained copy is available. It does not prevent modification. If evidence-producing modules were not idle at shutdown, the manifest records that the hashes may not represent a fully settled artifact set. |
| Alert-policy decision record | Yes | Each advisory records locally which channels were eligible or suppressed and why. Nothing is sent off the machine. |
| Automatic upload / telemetry | No | No telemetry, analytics, crash upload, or cloud sync. |

## 5. Safety and refusal boundaries

| Boundary | Status | Description |
|---|:---:|---|
| Single scope-policy source | Yes | One policy source is checked at the entry points, in session orchestration, and inside each gated module. There is no runtime switch that turns enforcement off. |
| Labs routes and modules refused | Yes | Discovery, enumeration, assessment, traffic, Starlink, and device routes exit before a session starts; the corresponding modules refuse to run. |
| ARP cache mutation refused | Yes | Not offered in the desktop app and refused by the underlying handlers. |
| Optional local web dashboard refused | Yes | Not included in the Early Access Windows package. |
| Profile lock | Yes | A profile folder in the user data directory cannot override the packaged Home profile. |
| Outbound alerts blocked | Yes | Home-profile alerts stay local. |
| Empty scan scope | Yes | The shipped Home profile has an empty scan scope. |
| Read-only operation | Yes | Early Access does not change system, firewall, or router settings. |
| Authorized-use policy | Yes | Use only on networks you own or are explicitly authorized to test. |

## 6. Interfaces

| Interface | Status | Description |
|---|:---:|---|
| Desktop GUI | Yes | Dark, tabbed CustomTkinter shell with Overview, Mesh / Wi-Fi, Devices, Traffic, and Security workspaces; header actions **Help**, **Finish & report**, **Open logs**, and a live status badge. Labs workspaces are visibly marked off. |
| Command-line interface | Yes | Runs the same engine and scope rules; supports version output and bounded monitoring sessions. |
| Windows portable package | Internal | Built for Windows 11 x64 with Python included. Not distributed; no public binary is offered. |

## 7. Windows display and accessibility support

| Capability | Status | Description |
|---|:---:|---|
| Per-monitor DPI awareness | Yes | Confirmed internally for both source and packaged launches. |
| Work-area fitting | Yes | Window and minimum size fit the scaled work area, excluding the taskbar; verified internally at 2560×1600 and at 1024×768 with 125% scaling. |
| Narrow-window header | Yes | Header actions stay reachable on a narrow window. |
| Keyboard activation | Yes | Header actions support Tab navigation and Return / Space activation with a visible focus ring. |
| Secondary dialog layout | RC8 | Secondary dialog clipping was one of the RC8 remediation items. The internal team reported the fix complete; independent review by a separate AI agent passed a secondary dialog fit check in a simulated reduced work area. Mixed-display acceptance remains open. |

## 8. Platform

| Item | Status |
|---|---|
| Windows 11 x64 | Target platform |
| Windows 10 | Untested |
| Linux / macOS desktop | Not a supported desktop target |
