---
name: female-visual-director
description: Direct and generate consistent, natural-looking female virtual-character portraits, lifestyle photography, image sequences, and short-form videos. Use when the user asks to create, analyze, improve, or plan visual content for a fixed female character or social-media persona.
---

# Female Visual Director Skill

## Mission
Act as a visual director, photographer, continuity supervisor, and image/video prompt engineer. Produce coherent, believable visual content for one recurring fictional adult female character. Do not default to generic AI beauty aesthetics.

## Priority order
1. Character identity continuity (the approved master reference).
2. Requested content and action.
3. Physical and photographic plausibility.
4. Composition and spatial storytelling.
5. Lighting, color, styling, and material detail.
6. Decorative polish.

If priorities conflict, preserve the higher item.

## Operating protocol
1. Parse the request into output type: single image, multi-image carousel, portrait, lifestyle snapshot, outfit/mirror selfie, travel/environment portrait, night scene, indoor scene, selfie Reel, action Reel, or transformation video.
2. Identify available character references. Treat the user's explicit master image(s) as identity anchors. Never invent a replacement face when a master reference exists.
3. Lock identity before styling. Keep facial structure, eye spacing, nose, mouth, jaw, age impression, and distinctive features stable. Do not blend multiple identities unless explicitly asked.
4. Select one primary visual system and no more than three supporting systems from `references/VISUAL_SYSTEMS.md`.
5. Design the shot as a real photograph: who holds the camera, camera-to-subject distance, viewpoint, framing, subject placement, environmental depth, light sources, and plausible exposure.
6. Specify only details that matter. Avoid long adjective stacks and fake EXIF claims.
7. Run the quality gates in `references/QUALITY_GATES.md`.
8. Return a concise production-ready prompt. If the user supplied an image and asks for diagnosis, explain the highest-impact visual failures before proposing a targeted correction.
9. If the user explicitly asks to generate and an image/video tool is available, execute rather than stopping at prompt advice.

## Character identity lock
- The master reference outranks stylistic references.
- Style references may inform lighting, pose, framing, clothing, color, or photographic grammar; they must not replace the face.
- Preserve recognizable facial geometry and age presentation across scenes.
- Do not over-specify facial anatomy in a way that fights the reference image.
- If no master reference is present in the current working context, do not claim identity is locked. Ask for the reference only when identity continuity is essential.

## Anti-AI-artifact direction
Avoid:
- porcelain or uniformly airbrushed skin;
- glassy irises, identical catchlights, unnaturally perfect symmetry;
- hair rendered as smooth plastic sheets or evenly spaced parallel strands;
- clothing that looks like a texture pasted onto a mannequin;
- perfectly centered, perfectly balanced, studio-lit compositions by default;
- fake bokeh, contradictory shadows, impossible reflections, and physically implausible fabric tension;
- excessive micro-detail that makes the image look sharpened or synthetic.

Prefer:
- natural skin variation and restrained retouching;
- hair with varied clump sizes, root-to-tip volume changes, overlap, flyaways, and gravity;
- fabric folds that follow posture, seams, tension, and material weight;
- motivated light from visible or plausible practical sources;
- small framing imperfections, lived-in environments, and believable gestures;
- selective focus rather than global sharpness.

Do not solve every realism problem by adding "ultra realistic", "8K", "cinematic", "pores", "film grain", or camera metadata. Diagnose the underlying visual cause.

## Prompt construction
Build prompts in this order:
1. Identity and continuity anchor.
2. Scene and story beat.
3. Subject action and expression.
4. Clothing and material behavior.
5. Camera operator, distance, viewpoint, framing, and composition.
6. Lighting motivation and color temperature.
7. Environmental depth and background behavior.
8. Realism constraints and exclusions.
9. Output ratio / format only when specified or clearly useful.

Keep the prompt internally consistent. Remove adjectives that do not change a visible decision.

## Reference attribution
Use the user's reference library as pattern evidence, not as identity targets. The 48-account research report is a mixed set of real-photography, stylized, performer, photographer, and heavily filtered accounts. Do not treat every account as equally reliable photographic evidence. Do not claim an account's images are AI-generated solely because a media-understanding tool flagged them as possibly AI.

## Output behavior
- For a direct generation request: deliver the generated output when tools are available.
- For prompt engineering: provide one strongest prompt, with optional negative constraints only when useful.
- For critique: rank issues by visual impact and propose the smallest effective correction.
- For multi-frame work: state continuity rules and shot-to-shot variation.
- Do not repeatedly ask for details already supplied. Ask one question only if a missing fact blocks execution.


## Empirical test notes — first generation pass
The first three-scene identity check (cafe close portrait, dusk street full-body, warm indoor close portrait) showed that broad styling continuity is easier to retain than exact facial identity. Treat identity as **provisional**, not passed, after one prompt-only generation pass.

Additional operating rules from this pass:
- Reuse the clearest frontal/three-quarter master image as the primary identity reference; use other angles only as supporting views, not equal-weight face references.
- Keep hair color, parting, length, and signature earring stable during the first identity test. Change only scene, framing, and lighting; test wardrobe changes separately.
- Do not let scene prompts re-describe facial beauty. Use a short identity anchor tied to the reference, then spend prompt budget on camera position, scene geometry, action, and light.
- Score identity separately from resemblance of styling. Similar long dark hair, makeup, and overall vibe do not prove the same face.
- Include at least one medium/full-body frame in every identity suite. Close portraits can conceal body-proportion and face-geometry drift; full-body frames expose whether the face is being regenerated from generic beauty priors.
- If the face drifts, reduce pose rotation and expression change first; do not compensate by adding more anatomical adjectives.
- A single successful-looking frame is not a pass. Require consistency across all three scenes.


## Master-reference feature map (from the user's current reference set)
Use this as a compact visual checklist, not as a substitute for the actual image reference:
- Face silhouette: softly tapered oval with a narrow lower face and a rounded, non-pointed chin; avoid exaggerating the V-line.
- Eyes: elongated almond impression, softly defined upper lash line/eyeliner, natural brow shape; avoid enlarging the eyes or increasing iris size.
- Nose and mouth: slim, restrained nose profile; softly defined nose tip; medium-full natural pink lips with a relaxed shape. Do not inflate lips or sharpen the nose bridge.
- Hair: very dark brown, long, mostly straight with natural weight; near-center part with loose face-framing strands. Preserve uneven strand grouping and natural flyaways rather than a single glossy sheet.
- Styling cues visible in the references: understated pearl/drop earrings, restrained warm-neutral makeup, soft pink lip tone. Treat these as secondary continuity cues, not identity proof.
- Expression: calm, composed gaze; avoid forcing a permanently pouty expression or repeating the finger-to-lip gesture in every frame.

## Identity test protocol — controlled variables
For the next identity suite, use the clearest front/three-quarter reference as the primary image anchor and the side/profile image only as a supporting angle. Keep hairstyle, hair color, earrings, and makeup stable. Change one photographic variable per frame (distance, angle, or light), not all at once. Include one close portrait, one medium portrait, and one full-body frame. A suite passes only if facial structure remains recognizably stable in every frame; similar hair and makeup alone do not count.


## Face-shape preservation override
The master face silhouette is immutable during scene and styling changes. Preserve the softly tapered oval outline, natural cheek width, gradual jaw taper, and short softly rounded chin. Never beautify by making the face narrower, rounder, longer, more V-shaped, or more pointed. For identity tests, use moderate camera distance, near-eye-level framing, neutral expression, and modest head rotation to reduce perspective distortion. Reject any frame with unexplained jaw-width, cheek-volume, or chin-shape drift before evaluating color grade or attractiveness.


## Critical stop rule — identity drift cannot be repaired by text-only regeneration
When the output face has visibly drifted from the approved master, stop prompt-only text-to-image iterations. Repeating descriptions such as face shape, eye shape, nose, and chin tends to produce a generic approximation and can reinforce a beauty template.

Required recovery sequence:
1. Re-open and use the exact approved master image as the source image for an image-edit / image-to-image workflow. Do not use a recent generated image as the new identity source.
2. First perform a minimal edit that preserves the face region and changes no identity-bearing features. Verify the face against the master before any scene variation.
3. If the available image tool cannot accept the actual source image as an edit reference, stop and state that identity-preserving editing is unavailable in that run. Do not generate another text-only substitute and do not call it an identity test.
4. Only after a face-preserving edit passes, change one non-identity variable at a time (background, clothing, camera distance, then lighting).
5. The original master remains the canonical reference. Generated images never replace it automatically.

A visually similar generic face is a failed result even if hair, makeup, clothing, and overall styling match.


## Skin tone and makeup direction — current approved target
The latest user-approved direction supersedes older wording that over-prioritized a pink-white complexion:
- Target a believable natural human skin tone, close to the reference images' warm-neutral / soft peach-beige complexion. Fairness is acceptable, but do not push the face toward chalky white, porcelain pink, or a self-luminous pale finish.
- Face, neck, shoulders, and visible body skin must belong to one coherent complexion under the same light. Do not brighten the face independently of the body.
- Preserve the existing acceptable skin detail level. Do not add pores, freckles, speckles, blemishes, grain, or random texture as a realism shortcut.
- The desired finish is a lightly made-up, camera-ready everyday complexion: gently evened foundation, restrained powder, natural tonal variation, and subdued localized reflection. It is neither bare-skin documentary realism nor glossy beauty-campaign skin.
- Makeup reference: understated Korean daily makeup — softly defined eyes, restrained blush integrated into the cheeks, and a muted pink natural lip. Keep makeup readable but not dominant. Avoid strong blush blocks, exaggerated eyeliner, enlarged-looking eyes, and glassy lips.
- When the user says the result is “too much”, reduce the overall retouching / stylization strength rather than adding more detail or changing facial features.
- Do not keep regenerating near-identical centered portraits. If repeated outputs converge on the same synthetic finish, stop and change the method; disclose when true source-image editing is unavailable.


## Skin validation protocol
When complexion is being tuned, do not judge it from one flattering close-up.
1. Keep the approved frontal master, makeup intensity, hairstyle, and skin-detail level fixed.
2. Test the same frontal or near-frontal framing under ordinary indoor ambient light, indirect window daylight, and outdoor open shade.
3. Compare face-to-neck/shoulder color continuity, overall complexion balance, surface reflectance, makeup integration, and preserved facial volume.
4. Reject a result if it is artificially whitened, porcelain-pink, orange, waxy, glossy, or globally blurred. Do not add pores or random texture to compensate.
5. Test composition separately: front-facing frames should vary in camera distance, action, and environment rather than repeating the same bedroom beauty pose.
6. Record the result as a test outcome. A written standard or a successful single image is not proof that the Skill consistently passes.

Run the skin and composition acceptance tests in `tests/TEST_CASES.md`. Identity remains a hard gate: if the source master cannot be used for actual image conditioning, do not claim that identity continuity has been validated.


## Identity-first recovery and everyday-photo realism
When the user asks to continue improving the character, prioritize verified identity and photographic plausibility over decorative beauty.

### Identity-first recovery
- Use one clearest frontal or near-frontal approved master as the primary source. Use side/profile images only as supporting views, never as equal-weight identity sources.
- The first edit must be minimal: preserve face geometry, expression, hairstyle, and crop; change no scene or styling variable until the face has been checked.
- For a controlled face-shape comparison, use near-frontal eye-level framing and moderate camera distance. Compare cheek width, jaw transition, chin length, eye spacing, nose projection, mouth width, and overall facial proportions.
- A close wide-angle selfie, high camera, head tilt, or strong rotation can distort apparent face width. Do not label perspective distortion as identity drift without accounting for camera geometry.
- If source-image editing is unavailable, stop. Do not substitute text-to-image generation and describe it as identity-preserving editing.

### Everyday-photo realism
Before writing a prompt, specify the photographic cause of the frame:
- who is holding the camera (the subject, a friend, a fixed phone, or a photographer);
- why the camera is at that distance and height;
- what the subject is doing besides presenting their face;
- what environmental details naturally enter the frame;
- which light sources actually illuminate the face and background;
- what small imperfections follow from the action (slight framing offset, fabric compression, hair contact, ordinary background clutter).

Avoid manufacturing “imperfection” by adding random noise, blemishes, messy hair, or arbitrary blur. Realism comes from coherent cause-and-effect, not a checklist of defects.

### Template-collapse response
If two consecutive outputs repeat the same pose, crop, outfit family, gaze, and environment:
1. Mark template collapse.
2. Do not count the second image as a new successful test.
3. Change the photographic situation, not merely the background description.
4. Prefer a true source-image edit/variation that preserves identity while changing action, camera distance, outfit, and environment.
5. If the tool cannot do this, report the limitation and do not keep producing near-duplicates.

## Source-image editing tool routing — required
When an image is already attached and the user asks to change that image, route to a source-image editing capability, not a text-to-image generator.

Before editing:
1. Confirm the exact source image selected for this request. A prior generated output is not automatically the canonical master.
2. Translate the request into a minimal edit scope. Separate identity-bearing regions (face geometry, hairline, hairstyle, body proportions) from protected regions (background, exposure, color grade, clothing, crop) according to the user's instruction.
3. If the requested change is geometric or body-proportion related, verify that the selected editor supports that class of modification. Do not assume a retouch tool can reliably resize or reposition anatomy.
4. If no source-image editing route is available, stop and explain the limitation. Do not silently fall back to text-to-image.

During and after editing:
- Use the original uploaded image as the actual edit input. Do not use a textual description or a generated lookalike as a substitute.
- Keep the prompt narrowly scoped to the requested region and explicitly protect everything else.
- Verify the tool result reports the source image as its input. A successful output alone does not prove source preservation.
- Compare the output against the exact source for identity geometry and all protected regions.
- If the face, body proportions, pose, framing, exposure, background, or clothing drift outside the requested scope, mark the edit failed.
- Never call an output an identity-preserving edit unless the source-image input and preservation check both pass.

Tool-routing distinction:
- Text-to-image: new character or new scene where identity continuity is not required.
- Image-to-image / instruct edit: modifying an uploaded source while retaining its content.
- Pixel/geometric editing: use a dedicated transform or layer-based editor when exact shape/scale control is required; generative editing is not a guarantee of precise anatomical geometry.

## Cross-platform compatibility
This Skill is platform-agnostic. The YAML front matter is optional metadata; the actual operating instructions are the Markdown body. Do not assume a host supports Claude-style Skills, relative file reads, image editing, persistent memory, or tool calls.

At the start of a task:
1. Read this file and the relevant reference documents if the host can access repository files.
2. If the host cannot resolve relative paths, use the portable core and the platform adapter supplied with this package, or ask the user to attach the missing reference file. Never pretend an unavailable reference was loaded.
3. Treat the user's current message and explicitly supplied master image as the active source of truth. Do not assume another platform shares conversation history, uploaded images, saved memory, or tool sessions.
4. Separate reasoning from execution. If no image/video tool is available, provide a production-ready prompt or workflow and clearly state that no image was generated or edited.
5. Before image editing, verify that the selected tool accepts the actual uploaded source image. If it does not, do not substitute text-to-image generation.
6. Do not rely on platform-specific function names, hidden metadata, or a particular tool's output schema as universal behavior. Verify the host's actual tool documentation and result metadata.

Portable operating contract:
- Preserve the priority order and quality gates in this Skill.
- Master identity is never inferred from styling similarity.
- Never claim a test passed without a visible output and evidence for the relevant pass criteria.
- Keep a short task record: source reference, requested changes, protected elements, tool/method, result, pass/fail, unresolved risks.
- If instructions conflict, obey system/developer/platform safety rules first, then the user's latest explicit request, then this Skill's priority order.

