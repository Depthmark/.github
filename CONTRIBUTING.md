# Contributing to Depthmark

Thank you for your interest in contributing. Depthmark is an open-source ecosystem focused on securing the GitHub SDLC toolchain, and contributions from the community help make it better.

## Getting Started

1. **Find something to work on** — Check the issues in the relevant project repository. Issues labeled `good first issue` are a great starting point.
2. **Open an issue first** — For non-trivial changes, open an issue to discuss your approach before writing code. This avoids wasted effort.
3. **Fork and branch** — Fork the repository and create a feature branch from `main`.

## Development Standards

All Depthmark projects follow consistent standards:

### Code

- **Go projects** — Follow standard Go conventions, run `make lint` before submitting
- **Node.js/TypeScript projects** — Follow the ESLint config in each repo, run `npm run lint`
- **Helm charts** — Pass `helm lint`, include unit tests, run `helm-docs` for README generation

### Commits

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add org-scope token support
fix: prevent JTI replay on Redis reconnect
docs: clarify trust policy syntax
chore: bump Go to 1.26
```

This drives automated versioning and changelog generation via Release Please.

### Pull Requests

- Keep PRs focused — one logical change per PR
- Include tests for new functionality
- Update documentation if behavior changes
- Ensure CI passes before requesting review
- A person who committed to the PR cannot approve it (enforced by `vcs-pr-peer-review`)

### Security

- Never commit secrets, tokens, or credentials
- Pin GitHub Actions to full commit SHA (not tags)
- Use `github-sts` for token exchange — never PATs
- Follow least-privilege: request only the permissions your code needs
- Run `make ci` locally before pushing (includes security scanning where configured)

## Local Development

Most projects include a `Makefile` with standard targets:

```bash
make ci        # Full CI pipeline locally
make test      # Run tests
make lint      # Run linters
make docker    # Build container image
make act       # Run GitHub Actions locally via act
```

## Code of Conduct

All participants are expected to be respectful and constructive. Harassment, discrimination, and disruptive behavior will not be tolerated. Maintainers reserve the right to remove contributions or ban participants who violate these expectations.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT unless otherwise noted).
