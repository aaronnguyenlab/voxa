# QA and testing

## Verification status

This repository contains publication documentation, not the Voxa plugin source or runtime scripts. No plugin runtime tests, compatibility tests, benchmark, or installation test have been run as part of this documentation change. Package README statements and historical test summaries are package-reported, not independent QA evidence.

The reviewed artifact identifies itself as v0.8.0 and includes Python scripts. The package README documents Python 3 for local checks and `python-docx` for Word-file features. It documents running `shared/scripts/check.py` with an original and rewritten text; on Windows, it recommends `py`:

```text
py shared/scripts/check.py draft.txt final.txt
```

Run this only with the corresponding scripts from an approved package and non-sensitive test files. The check reports style indicators and preservation/length information according to the package documentation; it does not prove that a rewrite is correct, safe, human-written, or free of factual errors. Review outputs manually. The package README explicitly says its style score is not an AI-detector result.

## Release QA checklist (proposed)

- [ ] Confirm the exact package files and version intended for release; review the full archive and its manifest.
- [ ] Confirm the Claude installation flow on a supported Claude client, and record the client/version tested.
- [ ] Run documented text-check examples on synthetic English, Vietnamese, and mixed-language samples; inspect outputs and exit codes.
- [ ] Test document editing on disposable `.docx` fixtures; compare input/output and verify tracked-change and clean-copy behavior before describing either as verified.
- [ ] Verify preservation checks on known unchanged and intentionally altered facts, citations, numbers, links, and certainty wording.
- [ ] Review privacy and file-handling behavior against the exact release artifact; do not infer runtime behavior from documentation alone.
- [ ] Check that license and third-party notices are present in any distributed package.
- [ ] Keep ChatGPT/Gemini compatibility marked unverified unless its required specification and a tested integration are available.

Checklist items are proposals, not completed tests or claims about current results.
