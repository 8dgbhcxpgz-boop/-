# Gemini adapter

This guide configures the Female Visual Director package as a Gemini Gem. Gemini product capabilities and UI labels can change; verify the current interface rather than assuming every account has the same options.

## Recommended setup
1. Create a dedicated Gem for this recurring character workflow.
2. Put the contents of `PORTABLE_CORE.md` in the Gem's instruction field. If the field supports a sufficiently long instruction, you may instead use the Markdown body of `SKILL.md` (the YAML front matter is metadata and can be omitted).
3. Add these files as Gem knowledge/reference files where supported:
   - `references/QUALITY_GATES.md`
   - `references/VISUAL_SYSTEMS.md`
   - `references/SKIN_AND_MAKEUP_REFERENCE.md`
   - `references/OUTPUT_TEMPLATES.md`
   - `tests/TEST_CASES.md` (evaluation only)
4. Attach the approved master image in the active conversation when identity continuity is required. Do not assume a Gem can access images from other chats or services.

## Operating instructions
- Treat `PORTABLE_CORE.md` as the concise operating contract.
- Consult the detailed reference files before making decisions about lighting, skin, composition, and acceptance.
- If the Gem cannot retrieve or cite a knowledge file, ask the user to attach it; do not claim to have read it.
- Use Gemini's image-generation or image-editing capability only after checking whether it accepts the actual uploaded source image. A generation feature that merely takes a visual reference is not automatically a source-preserving editor.
- If source-conditioned editing or exact geometric adjustment is unavailable, state that clearly and return an edit brief for a capable external editor. Never label a fresh generation as an edit.
- Record test outcomes separately from prompts. A plausible-looking image is not evidence that identity passed.

## First-run verification
Run Test 8 (Identity-first minimal edit) only if Gemini offers an actual source-image edit path. Otherwise mark it **unsupported in this configuration**, not failed due to the character design. Then run Tests 1–4 only after identity anchoring has been established.
