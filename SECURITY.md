# Security Policy

## Reporting a Vulnerability

We take the security of Limitry, its SDKs, and the systems protected by Limitry seriously.

If you discover a security vulnerability, **please do not open a public GitHub issue**. Instead, report it privately by emailing:

- **Email:** [security@limitry.com](mailto:security@limitry.com)

Please include as much of the following information as possible to help us triage and remediate quickly:

- Affected package, endpoint, or repository (for example, `@limitry/sdk`, `limitry`, `@limitry/cli`, or `api.limitry.com`)
- Steps to reproduce or a minimal proof of concept
- Potential security impact and any suggested remediation

## Response Targets

- **Initial acknowledgment:** within 48 hours
- **Triage & severity assessment:** within 5 business days
- **Coordinated disclosure:** we will work with you on fix verification and public disclosure timing once a patch is shipped

## Scope Notes

- Cryptographic token verification (`params_hash`, Ed25519 approval tokens, single-use `jti` consumption, and signed policy snapshots)
- Webhook signature verification (`X-Limitry-Signature` HMAC-SHA256)
- Tenant isolation, API key scoping, and authentication boundaries
- Supply-chain integrity across `@limitry/sdk`, `limitry`, and `@limitry/cli`
