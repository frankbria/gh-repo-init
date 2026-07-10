# gh repo-init

One-command bootstrap for a fresh GitHub repo: installs both PR review workflows, their secrets, and a starter pre-commit config.

```sh
gh extension install frankbria/gh-repo-init
```

## Usage

```sh
gh repo create my-new-repo --public --source . --push   # the git/gh part
gh repo-init                                            # the review-infra part
```

Installs (skipping anything that already exists — safe to re-run):

| File | Purpose |
|------|---------|
| `.github/workflows/glm-review.yml` | GLM-5.2 inline bug-hunting review ([frankbria/glm-review](https://github.com/frankbria/glm-review)) |
| `.github/workflows/claude.yml` | `@claude` comment responder |
| `.github/workflows/claude-code-review.yml` | General Claude PR review (quality/security/tests) |
| `.pre-commit-config.yaml` | Starter hooks (yaml, whitespace, private keys, actionlint) |

Secrets:

- `ZHIPU_API_KEY` — taken from `$ZHIPU_API_KEY` or the local opencode auth store (`~/.local/share/opencode/auth.json`).
- `CLAUDE_CODE_OAUTH_TOKEN` — taken from `$CLAUDE_CODE_OAUTH_TOKEN`, or prompted interactively (generate with `claude setup-token`).

New files are committed and pushed to the current branch. The GLM caller is fetched from `glm-review/caller.yml` and the Claude templates from this repo's `templates/`, so improvements propagate to future inits without reinstalling the extension.
