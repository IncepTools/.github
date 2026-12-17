# Security policy

## Reporting a vulnerability

**Do not open a public issue for a security problem.**

Use GitHub's private vulnerability reporting on the affected repository:
go to the repository → **Security** → **Report a vulnerability**. That channel is private
to you and the maintainers until we publish an advisory.

If private reporting is not enabled on the repository you are looking at, report it on
[IncepTools/.github](https://github.com/IncepTools/.github/security/advisories/new)
instead and name the affected project in the report.

### What to include

- The affected project and version, commit or tag.
- What an attacker can do — the impact, not just the defect.
- Steps to reproduce, ideally a minimal proof of concept.
- Anything you already know about a fix or workaround.

### What to expect

| | |
|---|---|
| Acknowledgement | Within 3 working days |
| Initial assessment | Within 10 working days |
| Fix or mitigation plan | Communicated with the assessment |

We will keep you updated while we work, credit you in the advisory unless you ask us not
to, and let you know before we publish. We do not run a paid bug bounty.

## Supported versions

Unless a repository's own `SECURITY.md` says otherwise, we support the latest released
minor version of each project. Pre-1.0 projects are supported on `main` only.

## Scope

In scope: code in repositories under the [IncepTools](https://github.com/IncepTools)
organization.

Out of scope: DataDack's own products and infrastructure — report those to DataDack
directly. Also out of scope: findings from automated scanners with no demonstrated impact,
and vulnerabilities in third-party dependencies that are already public (please open a
normal issue for those so we can bump the dependency).
