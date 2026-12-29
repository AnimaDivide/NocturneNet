# Interface screenshots

- **Updated:** 2026-12-24T11:01:00Z
- **Status:** Two actual RC7 interface captures with synthetic diagnostic data included.

## Included captures

| File | Shows | SHA-256 |
|---|---|---|
| `rc7-filtered-ping-synthetic.png` | RC7 Overview: LAN 2.1 ms, WAN OK, DNS 19.3 ms, "ICMP filtered — transport still works" | `e60e3dcba6b7397cedd2ed3a1073b932ce52cd2fe1c9b7bf127c01358752ff2f` |
| `rc7-dns-failure-synthetic.png` | RC7 Overview: LAN 2.1 ms, WAN OK, DNS DROP, "DNS failing" | `b46ab7f87f9861c1c6b4ecd8d383b4425d1cb3315655fef815724b265b546446` |

Both are **actual RC7 interface captures populated with synthetic diagnostic data**. They are 1120×710 PNG files showing the NocturneNet `v0.9.1-ea.rc7` desktop with the synthetic Wi-Fi name "Demo Wi-Fi". They contain no earlier product names, real Wi-Fi names, hardware addresses, IP addresses, local paths, or personal information, and no embedded text or metadata beyond standard colour and resolution chunks. The LIVE indicator is part of the interface. **Neither image is a live network test or live acceptance testing.**

The same two images are embedded in the standalone interactive demo included with this showcase (`preview/index.html`), which is labelled **RC7 interface / synthetic data / no live probes**.

## Optional additional captures

These would broaden the showcase but are not required for review.

| Capture | Must show | Must not show |
|---|---|---|
| Mesh / Wi-Fi workspace | Wi-Fi and network-switch observation panels, synthetic or test-network names only | Real network names or hardware addresses |
| HTML report after **Finish & report**, including the integrity manifest | Session summary, outage accounting, manifest hashes | Real network identifiers, local paths, browser profile names or bookmarks |
| **Help** dialog with the Early Access scope description | Help text fully visible without clipping | Desktop background, taskbar items |

Capture checklist: window only; synthetic or test network names; title reads **NocturneNet**; strip image metadata; record build version and capture time (ISO 8601 UTC).
