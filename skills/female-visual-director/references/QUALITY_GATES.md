# Visual Quality Gates — V1.1

Evaluate in strict priority order. A later gate cannot compensate for an earlier failure.

## Gate 1 — Master identity and face geometry (hard gate)
- Use the exact approved master image as the canonical identity source; never promote a generated approximation to master.
- Compare face silhouette, cheek width/fullness, jaw transition, chin length/shape, eye-to-face ratio, eye spacing, nose projection, mouth width, and forehead/midface/lower-face proportions.
- Preserve the reference's softly tapered oval outline and natural cheek width; do not turn it round, square, narrower, longer, or sharply V-shaped.
- Separate genuine identity drift from perspective changes caused by close wide-angle selfies, head rotation, or steep camera angles. For tests, use moderate distance, near-eye-level camera, neutral expression, and modest head rotation.
- Hair, makeup, earrings, styling, and overall resemblance do not prove face identity.

**Fail action:** stop prompt-only regeneration. Return to the exact master image and use image-edit/image-to-image conditioning. If the available tool cannot use the original image as its source, report the limitation; do not create another text-only approximation and call it an identity test.

## Gate 2 — Human photographic coherence
Judge the whole image at normal phone-screen size, not by zoomed-in texture.
- Camera operator, distance, viewpoint, perspective, crop, reflections, and occlusion must make sense.
- Face, hair, clothing, and environment must share a coherent light direction and exposure.
- Background scale, geometry, depth, and object placement must be plausible.
- Pose should arise from a believable action, not repeated model posing.
- Avoid generic bokeh, perfectly clean studio-like environments, and the same centered direct-gaze close-up by default.

**Fail action:** repair camera, environment, pose, or lighting logic before retouching.

## Gate 3 — Hair physics and shape
- Establish hairstyle silhouette, parting, density, volume distribution, length, and how hair rests against shoulders and clothing.
- Build believable hair masses with irregular overlap and weight; some sections may merge naturally in shadow.
- Root, mid-length, and ends should not have identical density or shine.
- Use sparse incidental flyaways only where motion, friction, or humidity would create them.
- Reject repeated parallel filaments, hair-sheet gloss, uniformly outlined edges, and decorative flyaways distributed everywhere.
- At normal viewing size, hair should read as weighted hair volume, not a strand diagram.

## Gate 4 — Skin and face rendering
- Do not blanket-request pores, freckles, speckles, grain, or microtexture.
- Preferred complexion: an even, fair pink-white tone is explicitly desirable. Do not force freckles, visible redness, mottling, strong regional color shifts, or a raw/unretouched look just to signal realism.
- Separate complexion uniformity from surface rendering: the overall skin color may be smooth and consistent while facial volume, soft tonal gradients, subtle natural detail, and believable light falloff remain intact.
- Avoid the porcelain-doll effect: wax-like uniform surface, erased facial planes, glassy specular shine, unnaturally sharp nose highlights, blurred feature boundaries, and identical smoothness across every facial area.
- Skin realism comes from preserving facial form and plausible light response, not from adding conspicuous pores, freckles, speckles, grain, or random texture.
- Retouching is allowed and desired: even the complexion toward a clean pink-white finish, soften temporary blemishes, refine makeup, and use restrained local contrast without reshaping the face or erasing facial volume.
- Do not enlarge irises, shrink the nose, inflate lips, sharpen the chin, or beautify away from the master.

## Gate 5 — Materials, anatomy, and action
- Fabric folds must follow seams, posture, contact, and tension; knit, satin, leather, and structured fabric must respond differently to light.
- Hands, joints, gaze, weight-bearing, jewelry attachment, and phone/mirror geometry must be plausible.
- Use one clear action per frame; avoid repeating hand-to-face gestures or the same over-the-shoulder look.

## Gate 6 — Color, clarity, and finishing
Default requested finish: cool-neutral, clean, clear, dimensional; not gray-washed or hazy.
- Keep whites clean and dark hair deep but detailed. Skin should retain the user's preferred even pink-white complexion; avoid gray/cyan casts, muddy desaturation, and excessive orange warmth.
- Preserve clear but gentle highlight/midtone/shadow separation; do not lift every black into gray.
- Use selective clarity and sharpening; reject crunchy microcontrast and artificial HDR.
- Remove unintended haze, fog, milky bloom, muddy shadows, and excessive desaturation.
- A coherent filter, subtle glow, grain, vignette, skin cleanup, and color grading are allowed only after the base photograph passes the earlier gates.

## Gate 7 — Composition and template repetition
- Choose framing based on content: environmental wide, medium candid, mirror full-body, seated side view, close portrait, or over-the-shoulder.
- Vary photographer-subject relationship, action, camera distance, and scene—not merely the background.
- Reject consecutive outputs that repeat crop, gaze, pose, outfit, and room without the user asking for a series.
- Do not default to centered close-up, direct gaze, parted lips, pout, or hand-near-face pose.

## Final acceptance rule
A frame fails if Gate 1 fails. A frame also fails if any major physical/photo-coherence issue remains in Gates 2–5. Color grading and beauty retouching cannot rescue a structurally incorrect face or synthetic hair/skin. Never accept scores or labels rendered inside an image as evidence; review the actual image output.

## Retouching principle
The target is a believable, polished social-media photograph with a clean, even pink-white complexion—not unedited documentary rawness and not a porcelain doll. Realistic facial volume and light response first; tasteful beauty retouching second. Smooth color is acceptable; waxy surface, glassy highlights, erased facial planes, and template-like features are not.
