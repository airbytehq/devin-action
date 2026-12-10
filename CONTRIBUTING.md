# Contributing

Thank you for your interest in contributing!

## GitHub Actions

Use exact release tags in workflows and composite actions (for example, `actions/checkout@v4.4.0`). Use `$/` for this repository's root composite action so it runs at the workflow's own commit. [`.github/workflows/actions.lock`](.github/workflows/actions.lock) resolves action tags to commit SHAs.

After adding or changing a `uses:` reference, run `gh actions-lock --no-narrow` and commit the workflow or action change together with the lockfile. Install the extension with `gh extension install github/gh-actions-lock`. See [GitHub's workflow dependency lockfile documentation](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles).

## 🚀 Releasing

This project uses [`semantic-pr-release-drafter`](https://github.com/aaronsteers/semantic-pr-release-drafter) for automated release management. To release, simply click "`Edit`" on the latest release draft from the [releases page](https://github.com/airbytehq/devin-action/releases), and then click "`Publish release`". This publish operation will trigger all necessary downstream publish operations.

ℹ️ For more detailed instructions, please see the [Releasing Guide](https://github.com/aaronsteers/semantic-pr-release-drafter/blob/main/docs/releasing.md).
