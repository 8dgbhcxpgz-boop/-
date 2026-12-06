# Identity drift root-cause review — 2026-12-06

## Finding
The recent generations repeatedly converged on a generic close-up bedroom selfie template. The outputs changed small styling details but did not preserve the exact face geometry of the original master reference. The face silhouette, cheek width, eye-to-face ratio, nose/lip proportions, and chin shape drifted from the master.

## Root cause
The recent workflow relied on prompt-led text-to-image regeneration rather than a verified source-image edit. Text descriptions of facial features are not an adequate substitute for direct identity conditioning. Repeating more facial adjectives encouraged the model to synthesize a familiar beauty archetype instead of retaining the master face.

## Decision
All recent prompt-only generations are **failed identity tests**. They may be used to diagnose style and composition failures, but must not be presented as proof of identity preservation.

## Required change
Stop prompt-only generation whenever identity drift is detected. Resume only through an image-edit / image-to-image workflow that accepts the exact original master image as its source. Verify the face first with a minimal edit; change scene, outfit, camera, and light only after the face passes. Never promote a generated approximation to the canonical master.

## Test status
- Master reference inspected: yes.
- Prompt-only iterations reviewed: yes.
- Exact face lock demonstrated: no.
- Recovery workflow documented: yes.
