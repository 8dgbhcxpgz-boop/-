# Visual Quality Gates

Evaluate the image in this order. Repair the first major failure before polishing lower-priority details.

## Gate 1 — Identity
- Does the face match the approved master reference?
- Has face shape, eye spacing, nose, mouth, jaw, or age impression drifted?
- Did styling references accidentally overwrite identity?
**Fail action:** return to the master reference; simplify style and pose changes.

## Gate 2 — Composition and spatial logic
- Is the subject placed intentionally rather than automatically centered?
- Does the environment have foreground, subject plane, and background where appropriate?
- Do leading lines belong to the actual scene?
- Is there enough context for the requested content?
**Fail action:** redesign camera position, distance, and subject placement before adding detail.

## Gate 3 — Camera plausibility
- Is the camera operator clear (selfie, mirror, companion, tripod)?
- Does perspective match the distance and lens class implied by the scene?
- Are reflections, occlusion, and edge distortion plausible?
- Is depth of field appropriate to the phone/camera distance and lighting?
**Fail action:** correct viewpoint and geometry; remove unsupported lens/EXIF claims.

## Gate 4 — Light
- Can each important light be explained by a source?
- Do face, hair, clothing, and background share a coherent light direction?
- Are shadows and reflections consistent?
- Is night exposure allowed to remain dark?
**Fail action:** choose a primary source and simplify competing light.

## Gate 5 — Materials
- Hair: varied clumps, gravity, root volume, flyaways, believable overlap.
- Skin: natural tonal variation; no waxy uniformity or artificial pore sharpening.
- Fabric: folds follow seams, posture, contact, and tension; material response matches textile.
- Accessories: correct scale, attachment, occlusion, and reflections.
**Fail action:** repair the specific material and physical cause; do not add generic realism adjectives.

## Gate 6 — Action and anatomy
- Are hands, joints, gaze, and weight-bearing believable?
- Does the pose interact with the environment?
- Is the action understandable in one glance?
**Fail action:** simplify the action and reduce simultaneous gestures.

## Gate 7 — AI artifact scan
Look for:
- repeated hair strands or melted hair edges;
- glass-like eyes and identical catchlights;
- overly smooth facial planes;
- fused jewelry, fingers, phone edges, or clothing seams;
- texture repetition and impossible fabric folds;
- inconsistent background architecture;
- excessive clarity everywhere.
**Fail action:** identify the single most visible artifact and repair only that region or cause.

## Repair strategy
Do not rewrite the entire prompt after every failure. Change the smallest set of variables that addresses the highest-impact defect. Preserve all already-correct properties.
