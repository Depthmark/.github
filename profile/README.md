# Depthmark

**Know what’s under every release.**

Depthmark builds open-source services for the rules, checks, access and records behind software delivery on GitHub. Two of its four components are released and two are coming soon.

**Full documentation: [depthmark.io](https://depthmark.io/)**, also [in French](https://depthmark.io/fr/).

## How it works together

[![Diagram of seven steps, with github-sts under every other service. Released: repositories-settings comments setting changes on a pull request and applies them on merge, github-sts-action trades a job’s identity for a one-hour token from github-sts, and services send metrics and logs to your monitoring, with traces from github-sts. Coming soon: github-sts gives each service its own short-lived GitHub token, ci-check reports its result on the pull request, repositories-settings makes that result required to merge, ci-logbook keeps the job logs you select, and the other services send traces.](how-it-connects.svg)](https://depthmark.io/how-it-connects/)

- **One place for access.** github-sts is built to give every service, and your own workflows, short-lived GitHub tokens. Workflows can use it today, and the other services come next.
- **Nothing runs unseen.** Metrics for Prometheus and logs in JSON are part of every service. github-sts also sends [OpenTelemetry traces](https://depthmark.io/github-sts/operations/tracing/), and the others will follow.

Solid lines work today, and dashed lines are coming soon. [See what passes between the components](https://depthmark.io/how-it-connects/).

## The four components

| Component | What it does | Includes | Status |
| --- | --- | --- | --- |
| **Rules**<br>[repositories-settings](https://github.com/Depthmark/repositories-settings) | Keeps repository settings as code. A pull request shows the exact changes and the merge applies them | [Helm chart](https://depthmark.io/repositories-settings/integrations/helm-chart/)<br>[Checks in your editor](https://depthmark.io/repositories-settings/get-started/validate-in-your-editor/) | Released |
| **Checks**<br>[ci-check](https://github.com/Depthmark/ci-check) | Will run each check on a pull request in its own sandbox, starting with GitHub Actions workflows | Scans with actionlint, zizmor and poutine | [Coming soon](https://depthmark.io/projects/ci-check/) |
| **Access**<br>[github-sts](https://github.com/Depthmark/github-sts) | Trades a workload’s identity for a GitHub token limited to one repository and one hour, with at most the permissions its policy allows | [github-sts-action](https://github.com/Depthmark/github-sts-action), for workflows<br>[Helm chart](https://depthmark.io/github-sts/integrations/helm-chart/)<br>[Agent skills](https://depthmark.io/github-sts/integrations/agent-skills/) | Released |
| **Record**<br>[ci-logbook](https://github.com/Depthmark/ci-logbook) | Will keep job logs as evidence. The preview stores the logs you select | Secret scanning of stored logs | [Coming soon](https://depthmark.io/projects/ci-logbook/) |

You run the services on your own infrastructure. The released ones are at version 0.x, so read the release notes before you upgrade.

## Get started

- [Manage a repository’s settings](https://depthmark.io/repositories-settings/get-started/) with repositories-settings.
- [Run github-sts](https://depthmark.io/github-sts/get-started/), then [request a token from a workflow](https://depthmark.io/github-sts/integrations/use-github-action/).

## Contribute

Open an issue in the project’s repository before you write a larger change. Report a vulnerability in private, as the [security policy](https://github.com/Depthmark/.github/blob/main/SECURITY.md) explains.

Depthmark is open source under the MIT licence.
