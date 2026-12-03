# Voxa

**Your voice. Refined.**  
Humanized & Personalized Writing AI

Voxa refines English and Vietnamese drafts for clarity and readability while aiming to preserve the writer's meaning, facts, names, citations, links, numbers, and level of certainty.

## Brand identity

The supplied logo system presents Voxa's logo variations and tagline.

<p><img src="assets/brand/voxa-logo-system.png" alt="Voxa logo system showing the primary wordmark, icon, stacked and monochrome lockups, and badge" width="640"></p>

<details>
<summary>View the Voxa launch poster</summary>
<p><img src="assets/brand/voxa-launch-poster.png" alt="Voxa launch poster artwork with the logo, waveform illustration, and four writing-support panels" width="480"></p>
</details>

## Start here

- [Read the Vietnamese guide](README.vi.md)
- [Install and use Voxa](#install-and-use)
- [Privacy and safe use](#privacy-and-safe-use)
- [Package changelog](CHANGELOG.md) · [QA status and checklist](QA.md)
- [Support](SUPPORT.md) · [Security reporting](SECURITY.md) · [Contributing](CONTRIBUTING.md)
- [Proposed roadmap](ROADMAP.md)

## What is included

The reviewed **v0.8.0** artifact is a Claude plugin package. Its manifest lists four skills:

- `/humanize` — rewrite English or Vietnamese drafts with choices for voice, length, and output.
- `/ai-check` — review style and readability without rewriting.
- `/voice-setup` — create a writing-style profile from samples the user provides in chat or text.
- `/humanize-docx` — edit a Word document; the package describes tracked changes or a clean copy.

The package also contains shared writing references and local Python scripts for style, preservation, and document checks. These descriptions come from the packaged documentation; this repository does not contain the plugin source or scripts.

## Install and use

The package README reports this installation flow for **Claude Cowork / desktop**: open **Customize → Plugins → Upload**, select the `.plugin` package, then use `/humanize` or `/voxa:humanize` in a chat. This repository does not provide a package download link, and these steps have not been independently tested here. Check the release page and its status before obtaining any package; do not treat a draft release as public.

The package also documents local checks using Python 3; its Word-file feature lists `python-docx` as a requirement. See [QA and testing](QA.md) for what is documented versus verified.

### Compatibility

| Environment | Status |
|---|---|
| Claude Cowork / desktop | The supplied artifact is a Claude plugin. Installation steps are package-reported, not independently tested. |
| ChatGPT / Gemini | **Unverified.** The package README's alternate setup requires `Voxa_Full_Specification.md`; that file is absent from both the reviewed package and this repository. |

No compatibility beyond the supplied Claude plugin is claimed.

## Privacy and safe use

The package documentation says its scripts run locally, read the files named by the user, and make no network calls. Static inspection of the packaged Python scripts found no obvious network-client calls; this is not a security certification or a guarantee about the AI host. When using Voxa in Claude, prompts and drafts are handled by that service under its terms and settings. The package says a voice profile is saved only when the user chooses to save it.

Use only text you are authorized to share with the selected AI service. Do not submit passwords, confidential documents, or other people's personal data. Review every suggested edit, especially factual claims, citations, and wording that expresses uncertainty. Style scores are not AI-detector results and are not proof of authorship.

## License and credits

Voxa is distributed under the [MIT License](LICENSE). English patterns are adapted from Siqi Chen's humanizer; its MIT notice is preserved in [LICENSE-humanizer.txt](shared/references/LICENSE-humanizer.txt). The package also credits ideas from other projects; see its bundled credits before redistributing any package material.

Voxa is part of [AI for Academic Productivity](https://github.com/aaronnguyenlab/ai-academic-productivity), alongside [Veyra](https://github.com/aaronnguyenlab/veyra) and [Nexora](https://github.com/aaronnguyenlab/nexora).
