# Identity Test Protocol — Controlled Variables

## Reference selection
- Primary anchor: the clearest frontal or three-quarter master image.
- Supporting anchor: side/profile image for profile geometry only.
- Do not blend all uploaded angles as equal-weight identities.

## Stable cues
- Softly tapered oval face; narrow lower face; rounded, not needle-pointed chin.
- Elongated almond eye impression; restrained upper eyeliner; natural brows.
- Slim, restrained nose profile; natural medium-full pink lips.
- Very dark brown long hair, near-center part, loose face-framing strands.
- Understated pearl/drop earrings and warm-neutral makeup as secondary continuity cues.

## Controlled generation sequence
1. Close portrait: frontal/three-quarter, neutral indoor light.
2. Medium portrait: same styling, change camera distance only.
3. Full-body: same styling, change framing and environment only; keep face sufficiently large to inspect.
4. Lighting variation: keep camera angle and pose fixed; change only the motivated light source.

## Scoring
Score facial identity independently from hair, makeup, outfit, and overall aesthetic. Similar styling is not proof of identity. Score 2 only when face geometry remains consistent; score 1 for recognizable but drifted; score 0 for generic replacement face. Any frame scoring below 2 means the identity suite fails.

## Important limitation
The first three generated scenes were prompt-driven and visually reviewed, but this does not isolate variables rigorously. The next run must use image-reference conditioning directly and change one variable at a time. Do not mark this protocol as passed until the resulting individual frames are inspected.
