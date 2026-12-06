# Skin and face recalibration — 2026-12-06

## Latest output review
The latest output is still a fresh generation rather than an edit from the canonical master (`edit_op: null`, `parent_gen_id: null`). It is not evidence of identity preservation.

## Face findings
- The face still reads as a generic, polished beauty portrait rather than a verified match to the original master.
- Eye area is over-emphasized and bright; the nose bridge/tip carry concentrated glossy highlights.
- Cheek-to-jaw transition is too smooth and sculpted; lower face appears overly delicate.
- Face silhouette and feature ratios cannot be certified without source-image conditioning and a controlled neutral-angle comparison.

## Skin findings
- The skin is pale-pink and uniformly bright across forehead, cheeks, nose, and chin.
- Added fine dots/pores read as a repeated overlay rather than naturally varied skin.
- Specular highlights on forehead, nose, and cheeks are too wet and similarly intense.
- Under-eye and cheek tonal transitions are flattened; skin lacks believable regional variation while still looking over-retouched.
- This is not solved by adding more pores, freckles, grain, or sharpness.

## Revised skin target
Aim for polished social-photo retouching, not raw/unretouched skin and not a wax render:
- Keep natural facial volume and broad light falloff.
- Skin color may be evened, but retain subtle regional shifts (cheeks slightly warmer, under-eye slightly cooler, nose not a bright reflective stripe).
- Highlights should be small and motivated by the light source, not uniformly glossy.
- Retouch temporary blemishes selectively; do not blur the whole face.
- Do not synthesize freckles, pore dots, or uniform grain as a texture layer.
- Keep makeup visible but restrained; reduce wet lip gloss and excessive eye sparkle.

## Required next test
Use the exact original master as an image-edit source. First preserve the face geometry and perform only a restrained skin retouch / neutral-cool grade. Do not alter hair, outfit, expression, or background in that test. Compare original and result at the same crop. If the tool cannot perform source-image editing, record the test as unavailable rather than substituting a fresh generation.

## Status
**Face identity: not verified. Skin realism: fail.** The latest output must not replace or update the canonical master.
