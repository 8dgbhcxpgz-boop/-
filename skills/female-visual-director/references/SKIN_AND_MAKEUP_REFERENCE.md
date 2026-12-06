# Skin and Makeup Reference — Current Approved Direction

## Scope
This reference governs complexion rendering and makeup styling for the recurring fictional adult female character. It does not override the approved master face or identity constraints.

## Complexion target
The latest user-provided social-media references establish a more natural human complexion than the earlier pink-white target.

- Aim for fair-to-light warm-neutral / soft peach-beige skin, with believable human color rather than an artificially brightened white surface.
- The face should sit naturally with the neck, shoulders, and visible body skin. Do not render the face as a separate, brighter color layer.
- Preserve natural color relationships and soft tonal transitions. Do not make the entire face one flat beige or pink value.
- Keep highlights restrained and physically plausible. No bright white nose stripe, glowing forehead, glass-skin sheen, or uniformly glossy cheeks.
- Do not over-warm the skin into orange or brown. The target is human skin color, not a tan filter.
- Do not interpret natural complexion as rough or unretouched skin. A polished social-media finish is acceptable when it remains believable.

## Skin detail: preserve, do not manufacture
The user has explicitly stated that the current amount of skin texture is already sufficient.
- Do not add pores, freckles, spots, speckles, grain, noise, or random blemishes.
- Do not use texture overlays to solve a problem caused by color, light, reflectance, or global smoothing.
- Do not increase sharpening or micro-contrast to make skin appear “real”.
- Diagnose the whole-surface rendering: complexion, tonal transitions, local reflectance, facial volume, and consistency with body skin.

## Makeup target
Use understated Korean daily makeup as a styling reference, not a heavy beauty-editorial look:
- Base: lightly evened foundation, restrained powder, natural-matte / soft satin-matte finish.
- Blush: subtle and softly blended into the cheek; no obvious pink circles or broad pink filter.
- Eyes: softly defined upper lash line and restrained eyeliner; preserve natural eye size and shape.
- Lips: muted natural pink with modest moisture; avoid thick glassy gloss.
- Contour and highlight: minimal. Do not sculpt a new nose, sharpen the jaw, or create bright highlight strips.

## Common failure modes
Reject:
- chalky, porcelain, or luminous pink-white complexion;
- face visibly lighter or more desaturated than neck and shoulders;
- orange warmth used to compensate for over-whiteness;
- waxy global smoothing or a uniform digital skin shader;
- strong localized highlights on nose tip, nose bridge, or forehead;
- makeup that floats above the skin as a separate color layer;
- heavy blush, exaggerated eyeliner, enlarged-looking eyes, or glassy lips;
- added spots or texture marks that were not present in the source.

## Iteration protocol
1. Keep the master face and composition fixed.
2. Keep the current accepted skin-detail level unchanged.
3. Adjust only complexion balance and whole-surface rendering: face/body color continuity, tonal transitions, and local reflectance.
4. Change one variable per comparison. Do not simultaneously change skin tone, makeup intensity, lighting, and facial structure.
5. If repeated text-to-image generations produce near-identical artificial skin, stop repeating the same approach. Use true source-image editing if available; otherwise state that the current tool cannot guarantee a source-preserving edit.
6. Treat the user's “暂定” as provisional approval of the current direction, not final sign-off on identity or photorealism.

## Priority
Master identity > human complexion and face/body color continuity > restrained makeup > realistic lighting > decorative polish.
