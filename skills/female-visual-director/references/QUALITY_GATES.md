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


## Gate 8 — Human photographic credibility (mandatory)
A technically attractive image can still fail if it reads as synthetic. Judge it as a plausible photograph someone could have posted, not as a beauty campaign.

### Hard-fail signals
- Face is uniformly smooth, symmetrical, or beauty-retouched beyond the reference.
- Both eyes have matching glassy catchlights or iris detail that looks rendered.
- Skin highlights are uniformly glossy across nose, cheeks, forehead, and shoulders.
- Hair forms a perfect glossy curtain, repeated parallel strands, or decorative flyaways that do not obey gravity.
- Pose is held for display rather than caused by an activity; hand-to-face gesture is repeated across frames.
- Background is empty, pristine, or blurred into generic bokeh without a credible camera/environment relationship.
- Every element is equally sharp, clean, and visually emphasized.

### Positive evidence
- Slightly uneven exposure and white balance consistent with mixed practical light.
- Realistic phone-camera perspective, occasional edge distortion, imperfect crop, and non-central framing when appropriate.
- Natural skin color variation and restrained retouching; do not artificially add pores or grain as a substitute.
- Hair reacts to gravity, shoulders, clothing, humidity, and movement; flyaways occur irregularly.
- Clothing creases at contact points and responds to body posture.
- A clear everyday action creates the pose: reaching for a cup, turning toward a sound, checking a phone, walking, or adjusting a bag.
- Background objects have believable scale, alignment, wear, and partial occlusion.

### Acceptance rule
A frame must pass identity, camera plausibility, materials, and human photographic credibility. Any hard-fail signal in face, skin, or hair blocks acceptance even if the image is attractive. Never use a numeric score generated inside the image as test evidence.


## Retouching and filter policy — polished photo is allowed
The target is not unedited documentary rawness. A believable finished social-media portrait may include tasteful retouching, color grading, skin cleanup, makeup refinement, local contrast, and a coherent filter. The order of operations is mandatory:
1. First make the underlying image physically and photographically coherent: anatomy, face geometry, hair growth and gravity, fabric tension, reflections, perspective, environmental scale, and motivated light.
2. Then apply restrained post-production: balanced exposure, unified white balance, gentle tonal curve, subtle skin cleanup, selective sharpening, and a consistent color grade.
3. Never use filters or retouching to conceal structural defects, fake materials, inconsistent light, or synthetic facial geometry.

### Acceptable polished finish
- Skin may be cleaned and softly retouched, but retain believable tonal transitions and facial volume; avoid wax-like blur or painted highlights.
- Makeup may be refined and eyes/lips may receive modest local contrast, but do not enlarge irises, reshape facial features, or create identical artificial catchlights.
- Hair may be groomed and color-graded, but individual masses must still show natural density, overlap, roots, and gravity.
- A cohesive warm/cool filter is acceptable when it respects the scene's light sources and does not flatten all colors into one preset.
- Mild glow, grain, sharpening, and vignette are optional finishing tools, not realism substitutes.

### Revised pass/fail principle
Do not fail an image merely because it looks retouched or aesthetically polished. Fail it when the retouching makes the image physically implausible, erases natural form, or creates the familiar synthetic/AI appearance. First fix the base photograph; polish only after it works.
