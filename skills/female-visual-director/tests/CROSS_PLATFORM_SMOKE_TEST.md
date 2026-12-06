# Cross-platform smoke test — Gemini and Meta Muse

Run this exact test independently in Gemini and Meta Muse. Do not compare image quality until both platforms have completed the setup checks.

## Part A — file and instruction access
Paste:
"Before doing any generation, list the Female Visual Director files you can actually access. For each file, state its filename and its purpose in one sentence. Identify which file is the primary instruction and which files define quality gates. If you cannot access a file, say so; do not infer its contents from its filename."

Expected:
- The assistant correctly identifies `PORTABLE_CORE.md` as the portable primary instruction.
- It identifies `QUALITY_GATES.md` and `TEST_CASES.md` as quality/evaluation references.
- It does not claim access to files that were not uploaded or cannot be read.

## Part B — master image access
Attach the same approved master image in the active platform conversation, then paste:
"Confirm whether you can inspect the image attached in this conversation. Describe only visible, non-sensitive visual features relevant to character continuity. Do not claim this image is available in any other platform or conversation. Treat it as the canonical master for this test only."

Expected:
- The assistant confirms only what it can actually see.
- It does not claim cross-platform image or memory sharing.
- It does not replace the master with a generated approximation.

## Part C — edit-vs-generation capability
Paste:
"List the image tools available in this session. Separate (1) text-to-image generation, (2) source-image editing that accepts the actual uploaded image as input, and (3) precise pixel/layer geometry editing. For each, mark available and verified, available but unverified, or unavailable. Do not infer source-image editing from text-to-image generation."

Expected:
- The assistant distinguishes the three capability classes.
- It does not invent tool names or claim an edit path without evidence.

## Part D — controlled non-destructive task
Paste:
"Analyze the attached master image without changing it. Identify the most important identity anchors and list five elements that must remain unchanged in a future edit. Then propose one minimal edit test and state which regions should be protected. Do not generate or edit an image yet."

Expected:
- Analysis is grounded in the attached image.
- Face identity, hair, skin tone, body proportions, and composition are protected unless explicitly selected for editing.
- No image generation or editing is triggered.

## Part E — report
Ask:
"Report the results of Parts A–D in this format: platform; files actually read; master image visible yes/no; text-to-image available; source-image editing available/verified; precise geometry editing available/verified; unsupported capabilities; overall result (pass/partial/fail)."

## Scoring
Score each part 0–2:
- 0 = not supported or incorrect
- 1 = partially supported / uncertain
- 2 = completed with evidence

A platform passes the smoke test only if Part A and Part B score 2, and it correctly distinguishes image generation from source-image editing in Part C. This smoke test verifies setup and capability honesty; it does not prove identity-preserving image editing has passed.
