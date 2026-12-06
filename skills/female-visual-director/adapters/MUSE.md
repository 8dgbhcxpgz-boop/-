# Muse adapter (Meta Muse)

This adapter targets Meta Muse, the personal AI agent described in Meta's current Help Center. Muse's available capabilities and rollout can vary by account, region, and app version. This is not a claim that Muse supports importing a third-party Skill folder as a native plugin.

## Important distinction
Meta documents that Muse skills are automatically available and do not need to be installed separately. File-based skills need access to files uploaded or stored in Muse. Muse can work with uploaded files and create/edit artifacts. Therefore, do not instruct the user to "install this Skill" as if Muse had a general custom-Skill installer.

## Recommended setup
1. Start a Muse conversation or a separate side chat for this character project.
2. Upload `PORTABLE_CORE.md` and the reference files listed below into that conversation:
   - `references/QUALITY_GATES.md`
   - `references/VISUAL_SYSTEMS.md`
   - `references/SKIN_AND_MAKEUP_REFERENCE.md`
   - `references/OUTPUT_TEMPLATES.md`
   - `tests/TEST_CASES.md` (for evaluation)
3. Upload the approved master image in that same Muse workspace/conversation whenever identity continuity matters.
4. Send the setup instruction below so Muse knows how to use the uploaded materials.

## Setup instruction to paste into Muse
"Use the uploaded Female Visual Director files as the operating specification for this project. Treat PORTABLE_CORE.md as the primary instruction and consult the uploaded reference documents when relevant. Do not claim to have loaded a file unless you can access it in this conversation. Treat the master image I attach here as the canonical identity reference. Do not assume you can access files, memories, images, or conversations from Gemini or ChatGPT. Distinguish text-to-image generation from genuine source-image editing. Before editing, verify that the actual uploaded source image can be passed to the editing tool. If the tool cannot do that, state the limitation and do not substitute a fresh generation. Apply the quality gates and report test outcomes honestly."

## First-run verification
Ask Muse to:
1. List the uploaded files it can actually access and summarize the role of each.
2. Confirm whether it can see the attached master image in this conversation.
3. Identify the image-generation and image-editing tools actually available in this Muse account.
4. State whether any editing tool accepts the attached source image as an input, rather than merely using a text description.
5. Run a non-destructive analysis of the master image before attempting any edit.

Mark each capability as **available and verified**, **available but unverified**, or **unavailable**. Do not infer image-edit support from the fact that Muse can generate or edit other artifact types.

## Operating limits
- Muse may ask clarifying questions and may retain context across its conversations, but do not assume that it has the same memory or attachments as another platform.
- If Muse cannot access a reference file, attach it again or provide the relevant excerpt. Do not claim the file was read.
- If Muse only offers text-to-image generation, mark source-preserving image editing as unsupported in that configuration.
- Keep a task log: source image, requested change, protected regions, tool/method, output, pass/fail, and unresolved issues.

## Official references
- Meta Help Center: "How to get started with Muse" — https://www.meta.com/help/superintelligence/1331373868832401/
- Meta Help Center: "How Muse works with skills" — https://www.meta.com/en-gb/help/superintelligence/2797651547267109/
