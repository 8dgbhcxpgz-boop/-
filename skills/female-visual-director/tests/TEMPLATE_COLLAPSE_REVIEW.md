# Template-collapse review — 2026-12-06

## Test outcome
Two consecutive generation attempts after the latest skin/template corrections returned nearly the same close bedroom selfie: same cream lace-trimmed knit, pearl-drop earring, long brown hair, direct near-camera gaze, close crop, and bedroom/window background. This is a clear composition and scene-template collapse.

## Visual diagnosis
- Skin: still overly smooth and uniformly pale/pink; small surface speckling does not read as naturally distributed skin texture. Nose/cheek highlights remain too glossy.
- Hair: still has a repeated fine-line/strand-overlay appearance across large areas; the overall hair mass lacks believable variation in density and shadow. The repeated flyaway pattern reads synthetic.
- Face: eye/lip styling remains over-emphasized and the face retains a polished generic beauty-render quality. Exact face-shape identity is not proven.
- Composition: two outputs repeat the same close selfie crop, gaze, clothing family, accessory, and room. The model is not responding to the intended variation, so these are not valid independent scene tests.
- Color: neutral-cool clarity is improved compared with gray-washed images, but the skin grade is still too pink and the highlights too wet.

## Decision
**Not passed.** This round is a failed test due to repeated template collapse. Do not count the second image as new evidence of improvement.

## Workflow correction
Stop repeating prompt-only generations with the same image context when the model collapses to the same scene. For the next valid test, use an explicit image-edit/variation workflow that preserves the master face while replacing the entire environment, outfit, camera distance, and action in one controlled edit. If that editing path is unavailable, state the limitation instead of pretending a new scene test was completed.
