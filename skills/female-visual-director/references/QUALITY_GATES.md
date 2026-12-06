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
- Preferred complexion: a believable natural human skin tone close to the current reference set — fair-to-light warm-neutral / soft peach-beige rather than chalky white or porcelain pink. Do not pursue whiteness as a beauty goal.
- Face, neck, shoulders, and visible body skin must remain in one coherent complexion under the same light. The face must not be independently brightened or desaturated relative to the body.
- Target surface: restrained natural-matte / soft satin-matte. A light everyday foundation may gently even the complexion, with modest powder control and subdued localized reflection. Avoid both dry flatness and glossy beauty-campaign shine.
- Keep believable skin volume and soft tonal transitions around cheeks, nose, under-eyes, and jaw. Maintain the existing acceptable skin-detail level; do not add texture to compensate for a synthetic overall finish.
- Avoid doll-like signals: waxy blur, airbrushed gradients, glassy or wet highlights, overly bright nose strips, perfectly identical smoothness across all facial areas, and hard artificial edge transitions.
- Do not add visible pores, freckles, speckles, grain, or random texture as a substitute for realism. Do not deliberately introduce redness, mottling, or strong regional color shifts.
- Retouching is allowed but restrained: lightly even the complexion, refine makeup, and control local reflection without whitening the face or flattening facial volume. Preserve the face's original geometry and the natural relationship between face and body skin tone.
- Makeup target from the latest user references: understated Korean daily makeup — softly defined eyes, subtle blush blended into the cheek rather than a visible pink patch, and a muted natural pink lip. Keep the makeup low-intensity and integrated with the complexion.
- Do not enlarge irises, shrink the nose, inflate lips, sharpen the chin, or beautify away from the master.

## Gate 5 — Materials, anatomy, and action
- Fabric folds must follow seams, posture, contact, and tension; knit, satin, leather, and structured fabric must respond differently to light.
- Hands, joints, gaze, weight-bearing, jewelry attachment, and phone/mirror geometry must be plausible.
- Use one clear action per frame; avoid repeating hand-to-face gestures or the same over-the-shoulder look.

## Gate 6 — Color, clarity, and finishing
Default requested finish: clean, clear, dimensional, with white balance motivated by the scene; not gray-washed or hazy.
- Keep whites clean and dark hair deep but detailed. Skin should retain a believable warm-neutral / soft peach-beige human complexion consistent across face and body. Avoid chalky pink-white, artificial face brightening, gray/cyan casts, muddy desaturation, and excessive orange warmth.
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
The target is a believable, polished social-media photograph with a natural human complexion close to the reference images: fair-to-light warm-neutral / soft peach-beige, not artificially white. The face must sit naturally with the neck and shoulders. Use restrained everyday foundation and light powder, soft natural-matte / satin-matte finish, subdued highlights, and preserved facial volume. Keep the current skin-detail level; do not add pores, freckles, speckles, or grain. Not raw documentary skin, not glossy beauty advertising, and not a porcelain doll.
