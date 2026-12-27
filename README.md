# gh repo-init

> A `gh` extension that sets up AI pull-request review and pre-commit hooks in a new GitHub repo, in one command.

Every new repo needs the same plumbing before its first pull request: review workflows, the secrets they
read, and a pre-commit config. `gh repo-init` adds them to the repo you're in, sets the secrets it can find,
and commits and pushes the result. Files that already exist, and secrets the repo already lists, are skipped,
so you can run it again on a repo that's partly set up (see [Secrets](#secrets) for the one exception).

## Install

Requirements: the [GitHub CLI](https://cli.github.com) (`gh`), signed in, plus `git` and `curl`. `jq` and
[`pre-commit`](https://pre-commit.com) are optional (see below).

```sh
gh extension install frankbria/gh-repo-init
```

## Usage

From the root of a local repo that already has a GitHub remote:

```sh
gh repo create my-new-repo --public --source . --push   # if the GitHub repo doesn't exist yet
gh repo-init
```

> [!WARNING]
> `gh repo-init` takes no options and has no `--help`. It ignores any arguments, so `gh repo-init --help`
> runs the full setup, including the commit and push. It commits to and pushes **the branch you have
> checked out**, without asking. Run it on the branch you want the files on.
>
> **Start with nothing staged** (`git status` shows no "Changes to be committed"). The commit is a plain
> `git commit`, so anything you had already staged goes into it along with the new files.

Each step prints one line. A first run in an interactive terminal on an empty repo looks like this, with
`<owner>/<repo>` standing in for your repo (the lines come from the script; this isn't a captured run):

```text
Bootstrapping <owner>/<repo>
add:    .github/workflows/glm-review.yml
add:    .github/workflows/claude.yml
add:    .github/workflows/claude-code-review.yml
add:    .pre-commit-config.yaml
secret: ZHIPU_API_KEY set (from env)
Paste CLAUDE_CODE_OAUTH_TOKEN from 'claude setup-token' (empty to skip):
secret: CLAUDE_CODE_OAUTH_TOKEN set
hook:   pre-commit installed
done:   committed and pushed 4 file(s)
```

On a second run, the same items print `skip:` and it ends with `done:   nothing to commit — already bootstrapped`.

## What it adds

| File | What it does |
|---|---|
| `.github/workflows/glm-review.yml` | Bug-hunting review with inline comments, from [frankbria/glm-review](https://github.com/frankbria/glm-review). It runs on PRs opened and pushed by people, not bots, that change 5+ files, or add 20+ lines, or delete 20+ lines. PRs that only touch Markdown files or `.gitignore` don't trigger it. |
| `.github/workflows/claude.yml` | Answers `@claude` mentions in issues, PR comments and reviews. |
| `.github/workflows/claude-code-review.yml` | A general Claude review (quality, bugs, performance, security, tests) on PRs with 5+ files or 20+ changed lines. It skips PRs that only touch Markdown, `.github/`, `.gitignore` or `pyproject.toml`. |
| `.pre-commit-config.yaml` | Hooks for YAML syntax, large files, end-of-file and trailing whitespace, and [actionlint](https://github.com/rhysd/actionlint) for workflow files. |

A file that already exists is never overwritten. `glm-review.yml` is downloaded from glm-review's `main`
branch when you run the command, so it is always that repo's current `caller.yml`. The other three files
ship inside this extension. To get newer versions of them, run `gh extension upgrade repo-init`.

## Secrets

The command sets two repository secrets. It checks `gh secret list` first and skips a secret that's listed.
If that list can't be read, it treats both secrets as missing. It can then overwrite an existing value, but
only if it finds a replacement value (below) and you have permission to set secrets.

| Secret | Where the command looks for it | If it finds nothing |
|---|---|---|
| `ZHIPU_API_KEY` | The `ZHIPU_API_KEY` environment variable. Failing that, the `zai-coding-plan` key in opencode's auth store (`~/.local/share/opencode/auth.json`), which needs `jq`. If that file exists but has no such key, the command stops with an error instead of warning. | Prints a warning. glm-review's GLM reviewer is skipped, but its Codex or Kimi reviewer still runs if you set `OPENAI_API_KEY` or `KIMI_API_KEY` (below). |
| `CLAUDE_CODE_OAUTH_TOKEN` | The `CLAUDE_CODE_OAUTH_TOKEN` environment variable. Failing that, in an interactive terminal only, it asks you to paste one (input hidden). Create one with `claude setup-token`. | Prints a warning. The two Claude workflows fail until you set it. |

To set either one yourself:

```sh
gh secret set ZHIPU_API_KEY            # paste the value when asked
gh secret set CLAUDE_CODE_OAUTH_TOKEN
```

The glm-review caller can also use `OPENAI_API_KEY` and `KIMI_API_KEY` for its Codex and Kimi reviewers.
`gh repo-init` doesn't set those; add them with `gh secret set` if you have them. See
[glm-review](https://github.com/frankbria/glm-review) for how its reviewers take turns.

## What else it does

- **Pre-commit**: if `pre-commit` is installed, it runs `pre-commit install` to add the git hook, on
  every run. If that fails, setup carries on without the hook.
- **Commit**: it runs `git add` on the files it added, then a plain `git commit` with the message "Bootstrap
  review workflows and pre-commit config (gh repo-init)". The commit also includes anything that was already
  staged (see the warning above). If the first commit fails, for example because a pre-commit hook fixed a
  file, it stages its files again and retries once.
- **Push**: a plain `git push`, so it follows your git config. It can fail if the branch has no upstream yet, depending on your git config.
  If the push fails, the commit already exists locally: push it yourself (`git push -u origin <branch>`).
  Running `gh repo-init` again won't push it, because the files now exist and it has nothing to add.
- **Stops on errors**: the script exits on the first failing command, with three exceptions: a failed
  `gh secret list` (both secrets are treated as missing), a failed `pre-commit install`, and a failed first
  commit attempt (which triggers the retry).
  If both commit attempts fail, the new files are left staged for you to commit by hand.

## License

No license file yet.
