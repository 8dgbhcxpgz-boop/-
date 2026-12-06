# Female Visual Director

A modular directing Skill for a recurring fictional adult female social-media character.

## Contents
- `SKILL.md`: core operating instructions and identity continuity rules
- `references/VISUAL_SYSTEMS.md`: reusable photography and video grammars
- `references/QUALITY_GATES.md`: prioritized visual QA and repair order
- `references/SKIN_AND_MAKEUP_REFERENCE.md`: current approved complexion and makeup target
- `references/OUTPUT_TEMPLATES.md`: prompt and sequence output formats
- `tests/`: repeatable tests, review reports, and failure analysis

## Validation policy
Specifications and test cases are not evidence of a passed generation. Identity preservation requires a verified source-image edit; prompt-only similarity does not pass the identity gate. Everyday-photo realism is evaluated through camera logic, action, light, materials, and environment—not by adding artificial defects.

## Install
Copy the entire `female-visual-director/` directory into the target agent's Skill directory. Keep the folder name and `SKILL.md` filename unchanged.

## Master reference handling
The user's private master-face images are intentionally not stored in this repository. Attach the approved original master image in the working session when identity continuity is required. Generated approximations must never replace the canonical master.

## Current status
The skin and makeup direction has been revised to favor a believable warm-neutral / soft peach-beige human complexion, consistent face-to-body color, restrained everyday makeup, and no artificial texture additions. This is a specification update, not proof that image generation has passed. New acceptance tests cover complexion consistency across indoor ambient light, window daylight, and outdoor open shade, plus front-facing composition variation. Previous prompt-only generations showed identity drift, synthetic hair/skin, and repeated composition templates. These remain documented failures, not passed acceptance tests. The next valid identity test must use direct source-image conditioning; if unavailable, report that limitation rather than claiming identity lock.

A source-image editing route is available in the current tool environment, but identity preservation and precise proportion edits have not yet been validated. The Skill now requires explicit source-input verification, narrow edit scope, and protected-region checks; unsupported geometric edits must be stopped rather than replaced with text-to-image regeneration. Test 10 defines this acceptance gate.

## Repository
This folder currently resides in the user's existing Skill collection repository. It is designed to be portable as a standalone repository named `female-visual-director`. No repository migration has been performed yet.
