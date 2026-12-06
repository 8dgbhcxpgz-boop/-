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


## Gate 9 — Face-shape lock (critical identity gate)
The face silhouette is a protected identity feature. Do not let style, pose, makeup, lens language, or beauty enhancement redesign it.

### Master silhouette to preserve
- Overall outline: softly tapered oval, not round and not sharply V-shaped.
- Upper/mid face: retain the reference's natural cheek width and cheek fullness; do not hollow or inflate the cheeks.
- Lower face: narrow gradually toward the chin with a smooth jaw transition; do not widen the mandibular angle or make the jaw square.
- Chin: short-to-moderate and softly rounded; do not lengthen, sharpen, or turn it into a needle point.
- Preserve the relative forehead-to-midface-to-lower-face proportions. Do not shorten the midface or enlarge the eyes as a beautification shortcut.

### Distortion diagnosis
Before judging a face as drifted, check whether the difference is caused by camera distance, wide-angle selfie perspective, head rotation, or strong upward/downward camera angle. Prefer a moderate camera distance and near-eye-level camera for identity checks. Do not use an extreme close wide-angle selfie as the benchmark.

### Hard-fail conditions
- Face outline changes from tapered oval to round, square, or exaggerated V-shape.
- Jaw width, chin length/point, or cheek volume visibly changes between test frames without a plausible pose/perspective explanation.
- The model beautifies by enlarging eyes, shrinking the nose, narrowing the lower face, or inflating lips beyond the reference.

### Repair order
1. Return to the clearest front/three-quarter master image as the single primary identity anchor.
2. Remove descriptive face-shape adjectives from the scene prompt except the short protected silhouette note; avoid competing facial descriptions.
3. Keep expression neutral, head rotation modest, camera near eye level, and distance moderate.
4. Generate a standalone frame and compare silhouette before makeup, skin finish, or styling.
5. If silhouette fails, reject the frame. Do not attempt to fix identity drift with stronger beauty retouching.


## Anti-synthetic correction — reduce detail stacking
Recent iterations became more synthetic when prompts over-specified pores, individual hair strands, flyaways, glossy highlights, and facial micro-detail. Reverse this approach.

### Hair must be designed by mass and physics first
- Define the overall hairstyle silhouette, parting, volume distribution, length, and how the hair rests on shoulders/clothing.
- Use a few broad, irregular hair masses with natural overlap and weight; allow some sections to merge in shadow.
- Add only sparse, incidental flyaways where motion, friction, or humidity would produce them.
- Avoid evenly spaced strand lines, repeated thin filaments, uniform gloss, and hair that looks independently outlined from the background.
- Do not demand visible individual strands everywhere. At normal viewing size, hair should read as believable hair volume, not a strand diagram.

### Skin and face
- Stop stacking pores, microtexture, wet highlights, and glossy skin descriptors.
- Preserve natural facial volume and restrained tonal variation; avoid uniform blur and painted specular highlights.
- Do not increase eye size, iris clarity, lip gloss, or nose highlight to manufacture attractiveness.

### Prompt simplification
- Keep the identity anchor short and reference-led.
- Describe one camera relationship, one motivated light setup, one action, and one environmental interaction.
- Remove redundant realism adjectives and excessive negative prompt lists.
- Prefer a coherent ordinary photograph with a few imperfections over a hyper-detailed beauty render.

### Acceptance check
View the image at normal phone-screen size and as a thumbnail. If the first impression is a rendered beauty portrait, reject it even if zoomed-in texture looks detailed. Realism is judged by the coherence of the whole photograph, not the amount of detail.


## Color and clarity direction — cool, clean, dimensional
The default finish should not be gray, hazy, muddy, or low-contrast. A cool/neutral clean grade is allowed and preferred when requested, while skin remains naturally colored.

- White balance: neutral to slightly cool in ambient shadows; keep skin from turning cyan, gray, or lifeless.
- Contrast: establish clear but gentle separation between highlights, midtones, and shadows. Preserve shadow detail without lifting every black into gray.
- Clarity: retain crisp subject edges and believable material definition; avoid global over-sharpening, crunchy microcontrast, or artificial HDR.
- Color: keep whites clean, dark hair deep but detailed, and skin warm-neutral. Avoid a uniform gray veil over the whole frame.
- Light: use a motivated key light and controlled fill; do not flatten the face with equal illumination everywhere.
- Atmosphere: remove unintended haze, bloom, fog, and washed-out blacks. Use glow only around actual bright sources and keep it restrained.
- Finish: apply selective retouching and a coherent cool-neutral grade after the base image is physically coherent.

### Reject if
The image looks gray-washed, low-contrast, milky, muddy, excessively desaturated, or sharpened into a digital/HDR look. Cool does not mean colorless; crisp does not mean harsh.


## Skin realism and beauty-template suppression
Recent tests show that asking for skin texture can create evenly distributed speckles/freckle-like noise rather than believable skin. This is a failure, not a realism improvement.

### Skin rendering rules
- Do not request pores, freckles, tiny dots, or microtexture as a blanket effect.
- Skin should read through broad tonal transitions, subtle color variation, natural cheek/nose redness, and believable light falloff.
- Texture must vary by region and scale: forehead, cheeks, nose, under-eyes, and chin should not share one repeated pattern.
- Avoid waxy blur, airbrushed gradients, uniformly glossy highlights, and evenly sprinkled grain.
- Retouching may soften temporary blemishes and even tone, but must preserve facial volume and natural tonal transitions.

### Beauty-template suppression
Reject the default synthetic beauty-face combination: oversized bright eyes, tiny narrow nose, over-defined glossy lips, exaggerated V-shaped chin, unnaturally tiny lower face, and perfectly balanced symmetry.
- Do not add facial beautification adjectives that compete with the reference.
- Do not repeatedly describe the subject as flawless, doll-like, perfect, porcelain, or hyper-beautiful.
- Preserve the reference's actual eye-to-face ratio, cheek width, nose projection, mouth width, and chin shape.
- Expression should vary naturally; do not default to pout, parted lips, or direct seductive gaze.

### Composition-template suppression
- Do not default to close-up, centered, direct-gaze portraits or the same hand-near-face pose.
- Rotate among environmental wide, medium candid, mirror full-body, seated side view, and over-the-shoulder only when the task calls for them.
- Change the photographer-subject relationship and the action, not merely the background.
- If two consecutive outputs repeat the same crop, gaze, pose, and room type, treat it as scene-template failure.

### Acceptance
At phone-screen size, the person must read as a specific consistent character rather than a generic polished AI beauty model. Skin detail must look naturally uneven in scale and distribution, not algorithmically sprinkled.
