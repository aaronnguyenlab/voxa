# Security

## Reporting a concern

Please do not publish vulnerability details, private documents, credentials, or exploit steps in a public issue. The package README lists the maintainer's [LinkedIn profile](https://www.linkedin.com/in/vietan-nguyen/) for feedback; contact the maintainer there and ask for a private reporting route before sharing technical details.

This repository does not currently document a dedicated security email or a guaranteed response time. Do not include real personal or confidential data in a report. Share only the minimum sanitized information needed to describe the affected version, environment, impact, and safe reproduction conditions.

## Scope and limitations

The reviewed v0.8.0 artifact is a Claude plugin package. This repository contains publication documentation only, not the plugin implementation. Its bundled README says the local scripts make no network calls; static inspection found no obvious network-client calls in the packaged Python scripts. Neither statement is a security audit or a guarantee about Claude or another AI service.

No security support window or supported-version policy is established here. Check release notes for the exact artifact under review.
