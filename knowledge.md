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

## Seam painting design (feature 1)
- Existing: GLGizmoSeam.cpp paints enforcer and blocker triangles with brush, smart fill and bucket fill (GLGizmoPainterBase.hpp). SeamPlacer.cpp already supports a global seam mode "random" (spRandom).
- Gap: no per-region "random" seam. A painted region always uses the aligned/nearest rule.
- DECIDED (reuse): painted seam enforcer areas use random seam points in Aligned and Rear modes. Change is in SeamPlacer.cpp init (painted_random). No config option, no 3MF change. Nearest mode is not changed.
- Earlier plan (not used): add a third paint state (random-seam region) stored alongside enforcers and blockers. Serialize it in the 3MF (bbs_3mf.cpp). In SeamPlacer.cpp, for candidate points on those triangles, pick a random position per layer, seeded by layer index so slicing is repeatable.
- Risks: 3MF format change needs backward-compatible reading. Undo and rendering need the same state.

## Ironing paint design (feature 2)
- DECIDED: a new ironing paint tool, separate from seam paint.
- Today: Layer::make_ironing (Fill/Fill.cpp) ironing top solid surfaces per ironing_type (no ironing, topmost only, all). It cannot be limited to painted surfaces.
- Plan: new paint gizmo modeled on GLGizmoSeam.cpp, stored as a new facets annotation on ModelVolume (like seam_facets), serialized in 3MF with a backward-compatible default. In make_ironing, keep only surfaces whose top faces are inside painted triangles.
- Each step is verified by CI before the next.
