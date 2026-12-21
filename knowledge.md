# knowledge.md — BambuStudio

Persistent project knowledge. Keep this updated with every change that matters.

## Origin
- Upstream: https://github.com/bambulab/BambuStudio
- Baseline commit imported: e80c5de18619d4a242c687fe2684c53fe4501ed9 (HEAD of default branch at import time)
- Our repo: snjvirtual/BambuStudio

## Goal
Add extra functionality to this slicer (see the list in the project thread):
1. Seam painting: brush and fill modes; "random" seam placement on a painted surface. (Check whether upstream already supports seam painting.)
2. Ironing on painted top surfaces: any top surface, not just the topmost, and not all top-facing surfaces.
3. Fuzzy skin print speed settable independently of perimeter and small-perimeter speeds.
Also: point update checks at this repo's releases, and make installs coexist with the official app on Windows, macOS and Linux.

## Build
- See the upstream CLAUDE.md / build scripts in this repo.
- Every commit must produce compiled builds for macOS, Windows and Linux.

## Status
- Baseline imported. Update check now points at snjvirtual/bambuStudio (GUI_App.cpp check_new_version and check_beta_version). Not compile-tested yet. Our repo has no releases yet, so the check finds nothing until one is published.
- No features implemented yet.
