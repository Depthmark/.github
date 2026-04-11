# Security Policy

## Supported Versions

We provide security updates for the latest minor release of each project. Older releases do not receive patches.

| Project | Supported |
|---|---|
| github-sts | Latest release |
| github-sts-action | Latest release |
| github-sts-helm | Latest release |
| vcs-pr-peer-review | Latest release |
| github-arc-metrics | Latest release |
| reusable-workflows | `main` branch |

## Reporting a Vulnerability

If you discover a security vulnerability in any Depthmark project, **do not open a public issue**.

Instead, please report it via [GitHub Security Advisories](https://github.com/Depthmark/.github/security/advisories/new) or email **security@depthmark.io**.

Include:
- Affected project and version
- Description of the vulnerability
- Steps to reproduce
- Potential impact

## Response Timeline

- **Acknowledgment** — within 48 hours
- **Initial assessment** — within 5 business days
- **Fix or mitigation** — dependent on severity, targeting 30 days for critical issues

## Disclosure

We follow coordinated disclosure. We will work with you on a timeline to publish fixes before public disclosure. Credit will be given to reporters unless anonymity is requested.

## Scope

The following are in scope:
- Authentication bypass or token escalation in github-sts
- Workflow injection or secret exfiltration in reusable-workflows
- Review check bypass in vcs-pr-peer-review
- Container escape or privilege escalation in any Helm deployment
- Dependency vulnerabilities with a viable exploit path

Out of scope:
- Denial of service against self-hosted instances
- Social engineering
- Issues in upstream dependencies without a Depthmark-specific exploit path
