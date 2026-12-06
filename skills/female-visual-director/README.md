# Female Visual Director

A platform-agnostic visual direction and quality-control package for a recurring fictional adult female character. It is designed to be usable in Gemini and Muse, as well as other assistants that accept Markdown instructions and reference files.

## Package contents
- `SKILL.md` — full operating instructions and identity-continuity rules.
- `PORTABLE_CORE.md` — compact instruction set for hosts with limited Skill/file support.
- `adapters/GEMINI.md` — setup and usage guide for a Gemini Gem.
- `adapters/MUSE.md` — setup and usage guide for Muse.
- `references/` — photography systems, quality gates, skin/makeup direction, and output templates.
- `tests/TEST_CASES.md` — repeatable acceptance tests.

## Compatibility model
The Markdown instructions are the source of truth. Platform adapters explain how to load them; they do not change the visual standards. The YAML front matter in `SKILL.md` is optional and can be omitted when pasting instructions into a host that does not support Skill metadata.

No adapter can guarantee that a platform has the same tools, memory, uploaded files, image-editing support, or context as another platform. The user must provide the approved master image in each independent workspace where identity continuity is required.

## Gemini setup
1. Create a Gem for this character/workflow.
2. Paste the instruction content from `PORTABLE_CORE.md` into the Gem's instructions. If the instruction field permits a longer prompt, use the body of `SKILL.md` instead.
3. Upload the relevant reference files from `references/` as Gem knowledge: at minimum `VISUAL_SYSTEMS.md`, `QUALITY_GATES.md`, `SKIN_AND_MAKEUP_REFERENCE.md`, and `OUTPUT_TEMPLATES.md`.
4. Keep `TEST_CASES.md` available as a separate evaluation document.
5. Attach the approved master image in the Gem conversation whenever identity continuity matters. Do not assume the Gem has access to images from another chat or platform.
6. Follow `adapters/GEMINI.md` for tool and limitation handling.

## Muse setup
1. Create or open the Muse workspace/agent where this character workflow will be used.
2. Add `PORTABLE_CORE.md` as the primary instruction, or install `SKILL.md` if that Muse environment supports Markdown Skills with relative references.
3. Add the files in `references/` as knowledge/reference documents. If Muse cannot load a folder, attach the files individually.
4. Keep `TEST_CASES.md` available for evaluation; do not mix test criteria into every generation prompt unless running a test.
5. Attach the approved master image in the active Muse workspace whenever identity continuity matters.
6. Follow `adapters/MUSE.md` and verify the actual tools available in that Muse environment.

## Validation policy
Specifications and test cases are not evidence of a passed generation. Identity preservation requires a verified source-image edit; prompt-only similarity does not pass the identity gate. Everyday-photo realism is evaluated through camera logic, action, light, materials, and environment—not by adding artificial defects.

## Current project status
- Visual direction, identity rules, quality gates, and reference standards are documented.
- Prompt-only generations have shown identity drift, synthetic hair/skin, and repeated composition templates. These remain documented failures.
- A source-image editing route has been identified in one ChatGPT tool environment, but service initialization failed during testing. This does not establish that Gemini or Muse can or cannot edit the source image.
- Precise head/body proportion editing and cross-platform identity preservation remain unvalidated.
- The standalone repository migration has not been completed; this package remains inside the existing Skill collection repository.

## Important limitation
This repository is a set of instructions, reference material, and tests—not a model, image-generation engine, or cross-platform plugin. Actual output quality depends on each host's models, image inputs, tools, context limits, and configuration.
