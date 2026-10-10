# Releases

Release tags drive AXIOM's packaging workflows. The GitHub release page and its
workflow result are the source of truth for downloadable artifacts.

## Current release

[v0.2.0-beta.8](https://github.com/NetCore-Technologies/AXIOM-AI/releases/tag/v0.2.0-beta.8)

Published from commit `0e89a0896079279459c4c12536afd3d8024a67ab`.

Beta.8 includes:

- Bare `axiom` command map and local daemon startup.
- Machine-readable daemon lifecycle output with `axiom daemon --json`.
- Optional explicit Headroom CLI passthroughs.
- Platform-aware landing-page install commands.
- Linux x86_64 onedir packaging with checksum and archive validation.

## Artifacts

Linux releases may include:

```text
.tar.gz  .deb  .AppImage  .elf  .sh  SHA256SUMS
```

Windows releases may include:

```text
.exe  .msi  .ps1  .bat
```

## Verify an artifact

Download `SHA256SUMS` beside the artifact and run:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

AXIOM is in beta. A release artifact is not evidence that a plan, fit
estimate, or third-party optimization has been measured on your machine.
