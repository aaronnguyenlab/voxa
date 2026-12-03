# Voxa

**Your voice. Refined.**  
Humanized & Personalized Writing AI

Voxa refines English and Vietnamese drafts for clarity and readability while aiming to preserve the writer's meaning, facts, names, citations, links, numbers, and level of certainty.

## Included skills

- `/humanize` — Refine a draft with choices for voice, length, and output.
- `/ai-check` — Review style and readability without rewriting.
- `/voice-setup` — Create a writing-style profile from user-provided samples or chat text.
- `/humanize-docx` — Edit a Word document and provide tracked changes or a clean copy where supported.

The supplied Claude plugin package also contains shared writing references and local scripts for checks and document editing. Its package manifest identifies the version as **0.8.0**.

## Use responsibly

Writing suggestions can change nuance. Review every edit, especially factual claims, citations, and wording that expresses uncertainty. Style scores are not AI-detector results and should not be treated as proof of authorship.

## Package and compatibility

The package supplied for review is a Claude plugin. A ChatGPT-specific package has not been provided or verified. The package documentation lists Python 3 for local checks and `python-docx` for Word-file features. No GitHub Release is published yet.

Voxa is part of [AI for Academic Productivity](https://github.com/aaronnguyenlab/ai-academic-productivity), alongside [Veyra](https://github.com/aaronnguyenlab/veyra) and [Nexora](https://github.com/aaronnguyenlab/nexora).
