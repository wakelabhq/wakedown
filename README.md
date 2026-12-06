# wakeLAB · Releases

Official public download packages and SHA-256 checksums for **wakeLAB** audio plugins and Max for Live devices.

For product pages, installation guides and changelogs, visit **[wakelabhq.com](https://wakelabhq.com)**.

## Products

| Product | Type | Formats | Status |
| --- | --- | --- | --- |
| **wakeSCOPE** | Real-time waveform radar | Max for Live (`VST3 & AU` upcoming) | [v1.0.0 Available](https://github.com/wakelabhq/wakedown/releases/tag/wakescope-v1.0.0) |
| **wakeCRUSHER** | Grit, filter and crush box | VST3 & AU (macOS) · VST3 (Windows) | Coming soon |
| **wakeLOUD** | One-knob drive machine | VST3 & AU (macOS) · VST3 (Windows) | Coming soon |
| **wakePUNCH** | 6-stage drum shaper | VST3 & AU (macOS) · VST3 (Windows) | Coming soon |
| **wakeTONE** | Target-based auto-EQ | VST3 & AU (macOS) · VST3 (Windows) | Coming soon |
| **wakeSATURATE** | Tape and waveshaper saturation | VST3 & AU (macOS) · VST3 (Windows) | Coming soon |

All wakeLAB releases are free to keep. No iLok, no account, no mandatory license hub.

## Package Structure

Every release is published under the tag format `<plugin>-v<version>` (for example, `wakescope-v1.0.0`) and includes:

- **macOS:** Universal installer `.pkg` (Apple Silicon & Intel, macOS 11+, VST3 and AU)
- **Windows:** 64-bit `.zip` archive (VST3)
- **Max for Live:** single cross-platform `.zip` archive
- **Verification:** `SHA256SUMS.txt` with SHA-256 checksums for every file in the release

## Verify a Download

**macOS (Terminal):**

```sh
shasum -a 256 -c SHA256SUMS.txt
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\wakeLOUD-1.0.0-windows.zip -Algorithm SHA256
```

## Notes & Support

- Source repositories remain private. This repository hosts release packages and verification metadata only.
- Machine-readable update catalog: [wakelabhq.com/updates/catalog.json](https://wakelabhq.com/updates/catalog.json)
- Questions or bug reports: [Support](https://wakelabhq.com/support.html) · [Discord](https://discord.gg/WMpPwF6e78)

---

<sub>VST is a registered trademark of Steinberg Media Technologies GmbH. All other product names and trademarks are property of their respective owners.</sub>
