# AGENTS.md

## What this repo is

`superbenefit/.github` holds the SuperBenefit GitHub organization's profile and its default community health files. GitHub serves these files to every repo in the org that doesn't have its own. The repo must stay public for that to work.

## What it holds

- `profile/README.md`: the public organization profile shown at github.com/superbenefit.
- `ISSUE_TEMPLATE/`: issue forms (`01-bug.yml`, `02-feature.yml`, `03-task.yml`) and `config.yml`, which turns off blank issues and adds contact links.
- `pull_request_template.md`: the default pull request template.
- `CONTRIBUTING.md`: the default contributing guide.
- `docs/agents/`: notes for agent skills: `issue-tracker.md` (issues live in GitHub Issues; use the `gh` CLI) and `domain.md` (how to read `CONTEXT.md` and `docs/adr/` when a repo has them; this repo has neither).

There is no build, no tests, no workflows and no deploy.

## How GitHub uses these files

- A repo's own files win. GitHub falls back to this repo only when a repo has no file of that kind in its `.github/` folder, its root or its `docs/` folder.
- If a repo has anything in its own `.github/ISSUE_TEMPLATE/` folder, none of the templates here apply to it.
- Issue forms add labels by name, and GitHub does not create missing labels. The forms here use `bug`, `triage`, `enhancement` and `task`; a label only gets applied in repos where it already exists.
- Keep the numeric prefixes on issue form filenames (`01-`, `02-`) so they sort in order.

## Rules

- `profile/README.md` is public copy. It follows the content standard in sb-website's `docs/relaunch/brief.md` (branch `feature/relaunch`), and every factual claim in it needs a source.
- A change here changes the defaults for every repo in the org. Keep templates generic and short.
- Use the issue templates' wording and labels as they are unless the change is the point of the PR.
