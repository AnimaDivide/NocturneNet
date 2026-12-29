# NocturneNet — Testing and Verification

- **Applies to:** NocturneNet `0.9.1-ea.rc7` (RC7) reviewer candidate; RC8 independently reviewed on Windows, with open items remaining
- **Updated:** 2026-12-29T02:56:52Z
- **Prepared:** 2026-12-24T10:55:00Z
- **Release status:** Software release hold in effect. No software release or binary distribution has been authorized.

## How to read this document

Verification evidence is kept in two separate categories:

1. **Internal / team-reported results** — results produced and reported by the project's own build and verification team. These show what the internal process measured. They are **not** independent verification.
2. **Independent verification** — results produced through independent review by a separate AI agent, who examined the exported candidate independently of the build agent.

A result in category 1 must never be cited as if it were category 2.

## RC7 candidate identity

| Item | Value |
|---|---|
| Version | `0.9.1-ea.rc7` |
| Private development commit and tree identifiers | Retained in the internal evidence archive; not published |
| Tracked source files | 180 |

## 1. Internal / team-reported results for RC7

Reported from the Windows verification run of RC7 on Python 3.13.

| Check | Team-reported result |
|---|---|
| Full automated test suite (Python 3.13, pytest) | **527 passed, 0 skipped, 0 failed**, 0 errors |
| Windows desktop GUI / DPI tests (real Windows Tk) | **55/55 passed** |
| Per-monitor DPI awareness | Confirmed for source and packaged launches |
| Window fit | Confirmed at 2560×1600 and at 1024×768 with 125% scaling |
| Windows packaging (PyInstaller) | Build completed cleanly |
| Packaged smoke check | Passed: Early Access exclusions enforced, pinned third-party notices verified, probe self-test passed, Labs routes refused, packaged GUI exited cleanly with matching manifest hashes |
| Windows executable version metadata (`VS_VERSIONINFO`) | Present and verified: product name NocturneNet, publisher Anima Divide, version `0.9.1-ea.rc7` |
| Retired-name scan | 0 hits reported |
| Exposure / PII / credential scan | 0 hits reported |

**Classification:** internal, team-reported. Not independently reproduced.

## 2. Independent review of RC7 by a separate AI agent

| Item | Independent result |
|---|---|
| Source-tree integrity | Without direct access to the private Git repository, independently verified **both exported RC7 source trees** against the Git tree IDs supplied by the development team. |
| Release posture | Maintained the release hold. |
| Technical review | Identified **7 targeted remediation items** for RC8 (below). |
| Independent suite rerun (Windows) | 526 passed, 1 failed, 0 skipped. Windows denied creation of a symbolic link during test setup; the symbolic-link case is remediation item 7. |
| Earlier independent runs | Intermittent desktop (Tk) process terminations observed (remediation item 5). |
| Display review | A reduced-work-area simulation exposed clipping in a secondary detail dialog (remediation item 6). |
| Scope checks | Restricted actions were refused and the packaged loopback self-test passed, for the tested cases. |
| Loopback timing run | With a loopback-only test profile (not the shipping Home profile), the packaged application monitored for 12.007 s against a 12 s request; total runtime 18.653 s; 8 of 8 session artifact hashes matched. This does not establish behaviour on a home network. |
| Package comparison | Byte-for-byte reproducibility of the Windows package remains open; the build is unsigned. |

**Classification:** independent. The independent suite rerun did **not** reproduce the internal 527/527 result: it recorded one setup failure. Independent verification does not extend to the internal pass counts above.

### Remediation items identified by independent review (RC8 scope)

1. Eliminate process-wide DNS timeout mutation.
2. Correct Windows IP-driver failure classification.
3. Correct interpretation of localized ping responses.
4. Prevent probe dispatch after the session deadline has expired.
5. Investigate intermittent desktop (Tk) process termination and associated test-fixture lifecycle issues.
6. Correct secondary dialog clipping.
7. Establish reliable Windows symbolic-link test execution without weakening or suppressing the existing test.

## 3. RC8 status

### 3a. RC8 candidate identity

| Item | Value |
|---|---|
| Version | `0.9.1-ea.rc8` |
| Private development commit and tree prefixes | Short prefixes supplied by the development team; identifiers retained in the internal evidence archive; not published |
| Files | 186 |

RC7 remains the comparison baseline. RC8 has its own source and artifact identity.

### 3b. Internal / team-reported results for RC8

| Item | Team-reported result |
|---|---|
| RC8 remediation of the 7 items | Reported complete |
| RC8 integrated test run (Windows, Python 3.13.17) | 576 passed, 0 skipped, 0 failed reported |
| RC8 retired-name and exposure scans | 0 hits reported |

**Classification:** internal, team-reported. Not independent verification.

### 3c. Independent Windows review of RC8 by a separate AI agent (2026-12-24)

| Check | Independent result |
|---|---|
| Supplied by the development team | The staged RC8 candidate files and ZIP, and the short RC8 commit and tree prefixes. |
| Source and tree match | The separate AI agent did **not** have direct access to the private Git repository. It independently verified all 186 staged source files against the candidate ZIP, verified ZIP integrity and checksum, and reconstructed the Git tree (regular files, mode 100644) from the staged source tree, confirming it matched the supplied tree prefix. The candidate ZIP comment begins with the supplied commit prefix. Remote history and commit identity were **not** independently authenticated. |
| Separate Windows suite run (Python 3.13.17) | **575 passed, 1 failed, 0 skipped** (38.51 s). Windows denied both file symlink (`WinError 1314`) and directory junction (`WinError 5`) creation during test setup, before the report writer ran. The test is retained. A rerun on a capable standard Windows host, recording which link type succeeded, remains recommended. |
| RC7 regression checks | Five passed independently: expired-deadline dispatch; overlapping DNS lookups; Windows IP-driver error classification; localized (German) ping reply parsing; secondary dialog fit in a simulated 900×600 work area at 150% scale (dialog client measured 876×540). |
| GUI subset | A separate 38-test GUI subset passed on repeat with **0 desktop (Tk) terminations**. Counts overlap with other suites; mixed-display acceptance and long-term stability remain open. |
| Windows package build | Clean build, exit 0; ZIP checksum and archive integrity verified. |
| ICMP check | Both the packaged ping self-test and native Windows loopback ping failed with an IP-driver error in the review environment. The packaged self-test exited 1 and **correctly distinguished a driver failure from packet loss**; a separate TCP loopback control succeeded. Packaged ICMP operation remains **unverified** in that environment; repeating native and packaged ICMP checks together on a capable host is recommended. |
| Not established by this review | No live Home session, full packaged smoke acceptance, or independent RC8 privacy scan. |

**Classification:** independent, partial. The separate suite run did not reproduce the team-reported 576/576 result because of the link-creation setup failure. Five regression checks passed, but full RC8 acceptance remains open.

### 3d. Remediation status and outstanding acceptance work

| Status | Items |
|---|---|
| **Completed engineering remediation (internal / team-reported)** | All 7 RC8 remediation items listed above are reported complete by the development team, with regression tests and an integrated run of 576/576 reported passing. Not independent acceptance. |
| **Independent checks passed (separate AI agent)** | Five RC7 regression checks (expired-deadline dispatch, overlapping DNS lookups, Windows IP-driver error classification, localized ping parsing, secondary dialog fit); 38-test GUI subset on repeat with 0 Tk terminations; clean Windows package build. |
| **Outstanding independent acceptance work** | Link-test rerun on a capable standard Windows host; native and packaged ICMP checks on a capable host; live Home session; full packaged smoke acceptance; independent RC8 privacy scan; mixed-display acceptance; long-term stability. |

The internal report that the 7 remediations are complete does not close the outstanding independent acceptance work.

## 4. Demonstration material

The interface captures in [`../assets/`](../assets/README.md) and the standalone interactive demo included with this showcase are **RC7 interface captures populated with synthetic diagnostic data**. They illustrate the RC7 interface and are not test evidence or live acceptance testing.

## Summary

| Category | Outcome |
|---|---|
| RC7 internal / team-reported | All reported checks passed (see section 1) |
| RC7 independent review by a separate AI agent | Source trees matched supplied tree IDs; independent rerun 526 passed, 1 failed (symbolic-link setup); 7 remediation items raised; release hold maintained |
| RC8 internal / team-reported (completed engineering remediation) | 7 remediations reported complete; 576/576 reported passing |
| RC8 independent Windows review by a separate AI agent | 186/186 staged files matched the candidate ZIP; reconstructed tree matched the supplied tree prefix; separate run 575 passed, 1 failed (symlink and junction setup denied); five RC7 regression checks passed; GUI subset passed with 0 Tk terminations; package build clean; packaged ICMP unverified in the review environment |
| RC8 outstanding independent acceptance work | Link-test rerun on a capable standard Windows host; native and packaged ICMP checks on a capable host; live Home session; full packaged smoke acceptance; independent RC8 privacy scan; mixed-display acceptance; long-term stability |
