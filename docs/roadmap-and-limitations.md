# NocturneNet — Development Roadmap and Known Limitations

- **Applies to:** NocturneNet `0.9.1-ea.rc7` Early Access reviewer candidate (RC8 independently reviewed on Windows, with open items remaining)
- **Updated:** 2026-12-29T02:56:52Z
- **Prepared:** 2026-12-24T10:55:00Z
- **Release status:** Release hold in effect. All release decisions rest with the owner.

## Roadmap

```mermaid
flowchart LR
    RC7["RC7 reviewer candidate<br/>(comparison baseline)"] --> RC8["RC8 remediation<br/>7 items from independent review"]
    RC8 --> INT["Complete integrated<br/>test run"]
    INT --> REV["Independent Windows<br/>review (completed,<br/>open items remain)"]
    REV --> BETA["Private beta<br/>hardening"]
    BETA --> REL["Controlled release<br/>(owner authorization required)"]
```

### Phase 1 — RC8 remediation and independent review (current)

Internal status: all seven remediations are reported complete, with 576/576 Windows Python 3.13.17 tests reported passing (0 skipped, 0 failed). *Team-reported.*

Independent Windows review of RC8 by a separate AI agent (2026-12-24): the development team supplied the staged RC8 candidate files and ZIP and the short RC8 commit and tree prefixes; without direct access to the private Git repository, the separate AI agent verified all 186 staged source files against the candidate ZIP and ZIP integrity, and reconstructed the Git tree from the staged source tree, which matched the supplied tree prefix; separate suite run 575 passed, 1 failed, 0 skipped (Windows denied symlink and junction creation during setup); five RC7 regression checks passed; 38-test GUI subset passed on repeat with 0 Tk terminations; package build clean; packaged ICMP unverified in the review environment.

Completed engineering remediation (internal / team-reported): the development team reported all seven remediation items below complete, with regression tests and a complete integrated test run (576/576 reported passing). RC8 was then submitted for independent review, which is recorded above.

The seven remediation items raised by independent review:
  1. Scope DNS timeout handling so it no longer changes process-wide settings.
  2. Correct Windows IP-driver failure classification.
  3. Correct interpretation of localized ping responses.
  4. Prevent probe dispatch after the session deadline has expired.
  5. Stabilise intermittent desktop (Tk) process termination and test-fixture lifecycle.
  6. Correct secondary dialog clipping.
  7. Make Windows symbolic-link tests run reliably without weakening or suppressing them.

Outstanding independent acceptance work (remaining Phase 1 items):
- Rerun the symbolic-link test on a capable standard Windows host and record which link type succeeded.
- Repeat native and packaged ICMP checks together on a capable host.
- Run a live Home session, full packaged smoke acceptance, and an independent RC8 privacy scan.
- Complete mixed-display acceptance and assess long-term stability.

### Phase 2 — Private beta hardening
- Broader Windows configuration coverage (display scaling, locales, network types).
- Usability and reporting refinements based on private beta feedback.
- Code-signing evaluation for distributed builds.

### Phase 3 — Controlled release
- Release only after independent re-verification and explicit owner authorization.
- Evaluate later editions that enable selected Labs capabilities under their existing authorization and scope controls.

## Known limitations

| Area | Limitation |
|---|---|
| Platform | Windows 11 x64 is the desktop target. Windows 10 is untested; there is no supported Linux or macOS desktop build. |
| Verification stage | RC7 is the comparison baseline. RC8 was independently reviewed on Windows by a separate AI agent: staged source matched the candidate ZIP and the reconstructed tree matched the supplied tree prefix, and five regression checks passed, but the separate suite run recorded 1 setup failure and several acceptance items remain open. |
| RC8 hardening items | Five RC7 regression checks passed independently (expired-deadline dispatch, overlapping DNS lookups, Windows IP-driver error classification, localized ping parsing, secondary dialog fit). Symbolic-link test reliability remains open: link creation was denied during setup on the review host. Desktop stability: 0 Tk terminations in a repeated 38-test GUI subset; long-term stability remains open. |
| ICMP verification | Packaged ICMP operation remains unverified in the review environment, where native loopback ping also failed with an IP-driver error. |
| Acceptance not yet established | Live Home session, full packaged smoke acceptance, independent RC8 privacy scan, and mixed-display acceptance. |
| Early Access scope | Read-only and Home-profile only. Labs capabilities (device discovery, LAN inventory, enumeration, vulnerability checks, traffic and packet capture, Starlink dish module, guided cases) are unavailable. |
| Speed tests | Disabled; no speed-test results are produced. |
| Signing | Early Access builds are unsigned, so Windows may show an unknown-publisher warning. |
| Reports | Logs and reports can contain local network names and addresses; review them before sharing. |
| Distribution | Closed source. This showcase distributes documentation only — no source code or executables. |
| Guarantees | No automatic repair and no security guarantee is offered. |

## Ownership

NocturneNet is proprietary software of Anima Divide. All rights reserved. See [`../LICENSE`](../LICENSE).
