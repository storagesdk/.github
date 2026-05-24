# Security policy

storagesdk is an open-source project maintained by a small team (mostly one person), so please bear with response times.

## Reporting a vulnerability

**Please don't open a public issue for security bugs.** Open a private security advisory instead:

- `storagesdk/storagesdk` → https://github.com/storagesdk/storagesdk/security/advisories/new

Useful to include:

- What the issue is and what an attacker could do with it.
- Steps to reproduce, or a minimal proof-of-concept.
- The versions you tested (package, Node, adapter, backend).
- A suggested fix if you have one in mind.

I'll get back to you as soon as I can. For anything critical, I'll prioritize a patched release; for lower-severity issues, expect a bit of latency.

## Scope

All repositories in the `storagesdk` GitHub organization — `@storagesdk/core`, `@storagesdk/adapters`, and any future packages here.

Vulnerabilities in upstream dependencies should be reported to those projects directly; storagesdk picks up their patches via Dependabot / Renovate.

Once a fix lands, I'll publish a GitHub Security Advisory and a patched release, with credit to the reporter unless they prefer to stay anonymous.
