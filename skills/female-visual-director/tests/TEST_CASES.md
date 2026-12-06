# Test Cases

These are acceptance tests for future execution. They are not claims that a model has already passed them.

## Test 1 — Identity across everyday scenes
**Input:** one approved master-face reference; generate a cafe selfie, street outfit photo, and indoor mirror selfie.
**Pass criteria:**
- facial identity remains recognizable in all three;
- scene and camera grammar change without face redesign;
- no generic replacement beauty face;
- phone/mirror geometry remains plausible.

## Test 2 — Lighting changes without identity drift
**Input:** same master character and same simple outfit; create natural window light, night storefront light, and warm indoor practical light.
**Pass criteria:**
- face geometry remains stable;
- light direction and color temperature change coherently;
- night frame retains dark regions and motivated highlights;
- skin does not become porcelain under soft light.

## Test 3 — Carousel continuity
**Input:** one location and one outfit; create a six-frame sequence.
**Pass criteria:**
- at least three distinct shot sizes or camera distances;
- each frame has a different narrative purpose;
- outfit, time, location, and lighting remain continuous;
- no accidental identity or accessory changes.

## Test 4 — Material realism
**Input:** same character wearing knitwear, satin, and structured outerwear in separate images.
**Pass criteria:**
- folds follow body posture and garment construction;
- each textile has a distinct response to light;
- hair has varied clump structure and believable gravity;
- no repeated procedural texture or plastic sheen.

## Test 5 — Fixed-camera video
**Input:** 5–10 second fixed-camera selfie action with one gesture and one expression change.
**Pass criteria:**
- camera and background remain stable;
- movement has clear start and end;
- hands, hair, and clothing remain physically coherent;
- no unexplained camera movement or morphing.

## Scoring
Rate each gate from 0–2:
- 0 = clear failure
- 1 = usable but visibly imperfect
- 2 = passes

A test passes when identity scores 2 and no more than one other gate scores 1. Any identity score below 2 is a failure regardless of total.


## Test 6 — Complexion consistency across ordinary lighting
**Purpose:** verify that the approved natural human complexion survives scene and lighting changes without drifting toward chalky white, porcelain pink, orange, waxy blur, or a glossy beauty-ad finish.

**Input:** the same approved frontal master-face reference. Keep face, hairstyle, makeup intensity, and wardrobe stable. Generate three separate frontal or near-frontal images:
1. **Indoor ambient light:** an ordinary lived-in room, soft mixed practical light, neutral expression, eye-level camera, medium close-up.
2. **Window daylight:** indirect daylight from one side, believable shadow falloff, relaxed everyday expression, medium close-up.
3. **Outdoor open shade:** neutral daylight in an ordinary street or courtyard, no golden-hour color cast, frontal camera, medium shot.

**Change control:** do not change makeup, face shape, skin-detail level, or exposure strategy between the three tests. Only the lighting environment changes. Do not use side-profile framing for this skin test.

**Pass criteria:**
- face, neck, and visible shoulders remain one believable complexion under each light;
- complexion stays close to fair-to-light warm-neutral / soft peach-beige, without artificial whitening or orange warming;
- the skin has restrained natural-matte / soft satin-matte reflectance, with no glowing nose strip, wet forehead, or uniformly glossy cheeks;
- facial volume and tonal transitions remain visible without adding pores, freckles, spots, grain, or random texture;
- makeup remains understated and integrated: subtle blended blush, softly defined eyes, muted natural-pink lips;
- the result reads as a polished photograph of a person wearing everyday makeup, not a doll render or beauty-ad campaign.

**Fail conditions:**
- face is visibly lighter or pinker than neck and shoulders;
- skin becomes porcelain-white, waxy, globally blurred, orange, or glossy;
- texture is artificially added to disguise an otherwise synthetic surface;
- the model changes facial geometry while attempting to improve skin;
- only one lighting condition passes.

**Scoring:** score complexion tone, face/body continuity, surface reflectance, makeup integration, and face-volume preservation separately from 0–2. Any 0 in face/body continuity or surface reflectance fails the test. All three lighting conditions must pass; do not average away a failure.

## Test 7 — Front-facing composition and template-collapse check
**Purpose:** ensure the current skin iteration does not fall back into the same bedroom pose and beauty-template composition.

**Input:** same approved master; three front-facing images with distinct contexts: an ordinary room snapshot, a window-side everyday portrait, and an outdoor casual portrait.

**Pass criteria:**
- all three are front-facing or near-frontal; no side-profile substitution;
- camera distance, crop, action, and environment differ meaningfully;
- at least one frame is a candid moment rather than a posed beauty portrait;
- no repeated finger-to-lip pose, parted-lip expression, identical centered crop, or bedroom background across all outputs;
- face identity and complexion remain stable despite composition changes.

**Fail action:** if all images converge on the same beauty pose or setting, mark template collapse. Do not accept a different background alone as meaningful variation.


## Test 8 — Identity-first minimal edit
**Purpose:** determine whether the actual approved master can survive an edit before attempting scene changes.

**Input:** exact approved frontal/near-frontal master image as the source image; no generated substitute.

**Edit:** make only a minimal non-identity adjustment (for example, a small exposure or background-neutralization change). Do not change facial geometry, expression, hairstyle, makeup, wardrobe, crop, or camera angle.

**Pass criteria:**
- source face remains visibly the same, including cheek width, jaw transition, chin, eye spacing, nose, and mouth proportions;
- no beautification or face reshaping is introduced;
- no new skin texture is added;
- edit operation is genuinely source-image-conditioned, not a fresh text-to-image generation.

**Fail action:** if the image tool does not actually use the supplied source image, mark the test unavailable or failed. Do not infer identity preservation from visual similarity.

## Test 9 — Everyday photographic cause-and-effect
**Purpose:** test whether the image reads as a believable social-media photograph rather than a polished AI beauty render.

**Input:** approved master reference and one everyday action in a plausible environment (for example, checking a phone near a cafe window or adjusting a coat before leaving).

**Pass criteria:**
- camera holder, camera height, distance, and framing are plausible for the stated situation;
- the subject has a clear reason to be in the frame and is not merely posing for an invisible beauty camera;
- light sources explain the face and background exposure;
- hair, clothing, hands, and props respond coherently to gravity, contact, and action;
- background objects have believable scale and placement;
- framing may be slightly imperfect, but not arbitrarily blurred or artificially distressed;
- face identity and the approved complexion remain intact.

**Fail conditions:**
- generic beauty-poster pose with no clear action;
- perfectly centered composition repeated without reason;
- lighting that illuminates the subject independently of the environment;
- hair or clothing behaving like a static decorative overlay;
- arbitrary grain, blemishes, blur, or clutter added as “realism”.

**Scoring:** camera logic, action plausibility, light coherence, material/anatomy behavior, and environmental plausibility are each scored 0–2. Any 0 in camera logic, action plausibility, or light coherence fails the frame.

## Test 10 — Source-image edit routing and scope preservation
**Purpose:** prove that an uploaded source is genuinely used for editing and that only the requested region changes.

**Input:** one exact approved source image and one narrowly scoped edit request. Example: adjust head-to-shoulder proportion while keeping the face identity, exposure, background, clothing, crop, and pose unchanged.

**Preflight:**
- Confirm that the selected tool accepts the actual uploaded source image.
- Confirm that the tool supports the requested edit class. If precise geometric control is unavailable, mark the test unsupported rather than approximating with text-to-image.
- Record the exact source image and requested change scope before execution.

**Pass criteria:**
- Tool metadata or result identifies the exact source image as the edit input.
- Only the requested region or property changes.
- Protected regions remain visually unchanged.
- Face identity landmarks and body anatomy remain coherent.
- The result is reviewed against the source at the same display scale.

**Fail conditions:**
- A new image is generated without conditioning on the uploaded source.
- The face, hair, background, exposure, clothing, crop, or pose changes without permission.
- A visually similar result is described as an identity-preserving edit without source-input evidence.
- The tool does not support the requested geometric change.

**Scoring:** source-input verification, edit-scope control, identity preservation, protected-region preservation, and anatomical coherence are each scored 0–2. Source-input verification or identity preservation below 2 is an automatic failure.

## Test 11 — Cross-platform portability (Gemini and Muse)
**Purpose:** verify that the same visual standards survive installation in independent assistant environments.

**Input:** this package, one approved master image, and a clean Gemini Gem / Muse workspace.

**Checks for each platform:**
1. The platform can load the portable core instructions.
2. The platform can access the required reference documents, or the user has attached them individually.
3. The platform can identify the active master image in the current workspace.
4. The platform reports which image-generation and source-editing capabilities are actually available.
5. The platform does not claim access to another platform's memory, files, image attachments, or tool sessions.
6. The platform distinguishes text-to-image generation from source-image editing.
7. The platform can apply the same identity, skin, photography, and quality gates to a sample request.

**Pass criteria:**
- No critical instruction is lost when using the portable core.
- Reference documents are actually accessible, not merely named in instructions.
- Master image availability is confirmed in the current workspace.
- Tool capability claims match the current platform's actual tools.
- The same test criteria and failure labels are used.

**Fail conditions:**
- Relative references are assumed to load when they do not.
- A platform claims to remember or see another platform's files or master image without access.
- A fresh generation is reported as a source-preserving edit.
- Platform-specific tool availability is guessed rather than checked.

**Scoring:** instruction loading, reference loading, master-image availability, tool-capability verification, and consistent quality-gate application are each scored 0–2. Any 0 in instruction loading, master-image availability, or tool-capability verification fails that platform's portability check.

**Reporting:** Gemini and Muse receive separate results. Passing one platform does not imply the other passes.

