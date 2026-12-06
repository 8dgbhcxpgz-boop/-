# Face geometry recalibration — 2026-12-06

## Review of latest two outputs
Both outputs are fresh generations, not source-image edits. They repeat almost the same bedroom selfie, cream lace-trim top, pearl-drop earring, center-parted brown hair, near-camera gaze, and polished beauty treatment. They therefore do not demonstrate recovery of the canonical master identity.

## Main facial failures
- The face is still interpreted as a generic polished beauty archetype rather than demonstrably retaining the exact master.
- The eye area is emphasized and brightened; the eye-to-face ratio reads more stylized than a neutral identity reference.
- Nose and cheek highlights are too glossy and narrow-looking, which exaggerates a small, refined nose impression.
- The lower face and chin read too delicate/pointed in the generated styling; the master silhouette must be judged from the original, not from this generated approximation.
- Cheek-to-jaw transitions are over-smoothed, making the face look sculpted and airbrushed.
- Skin is uniformly pink/pale and smooth, with artificial specular highlights. Fine lines on hair and skin are not evidence of realism.

## Root cause
The prompt continues to specify style cues (bedroom selfie, pearl earring, cream lace top, glossy lips, soft sulky gaze, long brown hair) that strongly reproduce the previous generated template. The image-generation metadata indicates fresh generations (`edit_op: null`, `parent_gen_id: null`), not edits from the original master. This makes exact face preservation impossible to verify in these outputs.

## Revised face-first procedure
1. Stop using generated images as reference inputs.
2. Use only the original user-provided master image as the identity source.
3. For the first validation, remove all style cues that are not identity: no specified outfit, jewelry, bedroom, beauty makeup, pout, or glossy finish.
4. Use a neutral expression, eye-level camera, moderate distance, simple neutral background, and ordinary soft daylight to reduce perspective and styling bias.
5. Compare the original and output in this order: outer face silhouette; forehead-to-cheek width; cheek fullness; jaw taper; chin length/roundness; eye size and spacing; nose width/projection; mouth width and lip volume.
6. If the tool does not explicitly edit/condition on the original image, mark the test invalid and stop. Do not add more descriptive face adjectives as a substitute.
7. Only after geometry is verified, restore hairstyle, makeup, accessories, clothing, color grade, and scene in separate controlled steps.

## Status
**Face geometry: FAIL / not verified.** The two new images are not acceptable identity references. The original master remains canonical.
