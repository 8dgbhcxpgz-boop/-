# Muse adapter

This guide prepares the Female Visual Director package for a Muse workspace/agent. Muse configurations and available tools may differ by product version, account, and workspace. This document does not assume a specific undocumented import mechanism.

## Recommended setup
1. Open the Muse workspace or agent intended for this character workflow.
2. If Muse supports Markdown Skills with file references, install the full `skills/female-visual-director/` folder and preserve its relative structure.
3. If Muse supports only custom instructions, paste `PORTABLE_CORE.md` into the instruction field.
4. Add the following as knowledge/reference files if file attachment is supported:
   - `references/QUALITY_GATES.md`
   - `references/VISUAL_SYSTEMS.md`
   - `references/SKIN_AND_MAKEUP_REFERENCE.md`
   - `references/OUTPUT_TEMPLATES.md`
   - `tests/TEST_CASES.md` (evaluation only)
5. Attach the approved master image in the active Muse workspace whenever identity continuity matters.

## Operating instructions
- If Muse can load the full folder, use `SKILL.md` as the main instruction and consult its relative references.
- If relative file loading is not supported, use `PORTABLE_CORE.md` plus individually attached references.
- Confirm that the current Muse session can actually see each reference file and image before relying on it.
- Before editing, inspect the available image tools and verify they accept the actual uploaded source image. Do not assume a tool can perform source-preserving edits or precise anatomy transforms based only on its name.
- If Muse offers only text-to-image generation, do not use it as a substitute for identity-preserving editing. Provide a production-ready edit brief and mark the test unsupported in that configuration.
- Keep a test log: source image, requested change, protected regions, tool/method, output, pass/fail, and unresolved issues.

## First-run verification
Start by checking whether Muse can load the instruction/reference files and whether its image tools accept a supplied source image for editing. Mark each capability as **available and verified**, **available but unverified**, or **unavailable**. Do not infer one from the other.
