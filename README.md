# GitHub Self-Hosted Runner & Branch Protection Assignment

- **Repository:** `https://github.com/patilshrey1714-cell/surgeTraining`
- **Local Workspace:** `C:\Users\patil\IdeaProjects\surgeTraining`
- **Default Branch:** `main`
- **Workflow:** `.github/workflows/dummy.yml` (`runs-on: self-hosted`)

## Completed Steps & Proof Artifacts
| # | Task | Status & Evidence |
|---|---|---|
| 1 | Create a private repository on GitHub | Created `patilshrey1714-cell/surgeTraining` |
| 2 | Clone it on the local machine | Cloned in Windows Command Prompt (`proof/01-git-clone-local.png`) |
| 3 | Apply a branching policy blocking direct changes on `main` | Ruleset `PR required` created in Settings (`proof/02-ruleset-configuration.png` — ensure Target branch `main`, PR rule, and status `Active` are saved) |
| 4 | Create a dummy workflow | Added workflow via `dummy-workflow` branch and merged PR #1 (`proof/03-pr-merged-workflow.png`) |
| 5 | Configure a self-hosted runner on laptop | Opened Windows x64 runner setup under Settings -> Actions -> Runners (`proof/04-self-hosted-runner-setup.png`) |
| 6 | Run the dummy workflow from self-hosted runner | Trigger workflow on `self-hosted` runner and add final run/idle screenshots if desired |
