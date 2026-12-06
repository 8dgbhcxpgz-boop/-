# First Generation Test Report — Female Visual Director

Date: 2026-12-06

## Scope
Three generated images were produced using the five user-supplied reference images: (1) cafe close portrait, (2) dusk street full-body, and (3) warm indoor close portrait. This is a first-pass visual test, not a complete acceptance run.

## Results
| Gate | Score | Observation |
|---|---:|---|
| Identity continuity | 1/2 | All outputs retain the broad identity cues (long dark hair, similar makeup, delicate features), but exact facial geometry is not sufficiently stable to certify the same master identity. The street full-body frame is the weakest identity check because the face is small in frame. |
| Composition / spatial logic | 1/2 | The street frame provides useful environmental context and a full-body view, but the cafe and bedroom frames revert to similar close, centered portrait grammar. The set lacks shot-size diversity overall. |
| Camera plausibility | 1/2 | The street scene reads plausibly as a companion-taken street photo. The indoor portraits are polished and shallow-focus, but camera position and framing feel more like directed portrait photography than casual social snapshots. |
| Light | 2/2 | Cafe window/daylight mixed with warm interior practicals, dusk street sources, and warm bedside practicals are broadly coherent. |
| Materials | 1/2 | Hair retains some strand variation but is still too uniformly smooth and arranged. Skin is highly retouched; knit texture is visible but the overall rendering remains polished. |
| Action / anatomy | 1/2 | The street walking pose is readable, but the cafe and bedroom images repeat hand-to-face gestures. No multi-frame motion test has been performed. |

## Overall decision
**Identity lock: NOT PASSED.** The broad visual style carries across scenes, but the images do not establish robust same-person identity continuity. Do not describe the Skill as fully validated.

## Main failure modes
1. Prompt descriptions can preserve styling while allowing the face to drift toward a generic polished beauty prior.
2. Two close portraits share similar framing and gesture, so the test under-challenges composition diversity.
3. Hair and skin remain over-smoothed relative to the user's natural-photo target.
4. The first pass does not test carousel continuity, fabric variation across separate outfits, or video motion.

## Required V1.1 changes
- Use one clearest frontal/three-quarter image as primary identity anchor; treat remaining angles as support.
- Freeze hair, earrings, and makeup during identity tests; vary only scene, framing, and lighting.
- Score face identity independently of hair/makeup/style resemblance.
- Require a close, medium, and full-body frame in the same suite.
- If identity drifts, simplify pose/expression before adding facial anatomy descriptions.
- Keep the status provisional until all three scenes pass identity review.

## Not tested yet
Six-frame carousel continuity, material comparison across knit/satin/structured outerwear, and fixed-camera video motion.
