# HelpDesk Lite – starter

Starter repo for the **Weapon of Choice: Agentic Software Engineering** course.

HelpDesk Lite is a small support-ticket service. This repo has **docs only and no code**. You build the app in your own Weapon of Choice stack (language, framework, database and AI tool), starting from the [product brief](docs/product-brief.md) and the user stories in [`docs/user-stories.md`](docs/user-stories.md). The draft API contract and data model in `docs/` are **very incomplete on purpose**: extending them, and recording your design decisions as ADRs, is part of the course.

---

## Setup

By the end of this you'll have your own repo and a project board holding all 18 user stories as GitHub issues.

### 1. Install the GitHub CLI

```bash
brew install gh
```

### 2. Sign in to GitHub from the terminal

```bash
gh auth login
```
Choose **GitHub.com → HTTPS → Yes** (authenticate Git) **→ Login with a web browser**.
The terminal shows a one-time code, e.g. `ABCD-1234`. **Copy it before you press Enter**, then paste it on the GitHub page that opens and click **Authorize**.

Then give the CLI permission to manage Projects:
```bash
gh auth refresh -s project
```
Check with `gh auth status`. It should say `Logged in` and list the `project` scope.

### 3. Create your repo from this template

```bash
gh repo create helpdesk-lite --template eyss1234/helpdesk-lite-starter --private --clone
cd helpdesk-lite
```
You can also click **Use this template → Create a new repository** on GitHub and then `git clone` it.

### 4. Create your project board

1. On GitHub, go to **your profile → Projects → New project**.
2. Under *Start from scratch*, choose **Board**.
3. Name it exactly **`HelpDesk Lite backlog`**. The script finds the board by this name.
4. Click **Create project**.

Check that the name saved:
```bash
gh project list --owner <your-username>
```

### 5. Load the user stories onto the board

From inside your repo folder:
```bash
chmod +x scripts/seed-backlog.sh   # only needed once
scripts/seed-backlog.sh
```
This creates the labels and one issue per user story (US-01 to US-18), then adds the issues to your board. You can run it again safely, because stories that already have an issue are skipped.

Refresh the board. All 18 cards should be in **Todo**.

### 6. Tidy the board view

Click the **▾** next to *View 1*:
- **Sort by → Title**, so the cards run US-01 to US-18.
- **Slice by → Labels**, so you can switch between `must`, `should` and `could`.
- Click **Save**.

Then open **⋯ → Workflows** (top right of the project):
- Check that **Item closed** and **Pull request merged** are on. They move cards to Done.
- Turn on **Auto-add to project** with the filter `is:issue label:story`, so any new stories you add appear on the board.

---

## Working through the backlog

One story per branch, one small PR per story:

```bash
gh issue develop 3 --checkout      # creates and checks out a branch linked to issue #3
# ...write the tests first, then build it with your agent...
git push -u origin HEAD
gh pr create --fill --body "Closes #3"
```

- Move the card to **In Progress** when you start.
- `Closes #3` in the PR closes the issue on merge, and the card moves to **Done** automatically.
- To add a new story, use **Issues → New issue → User story**.

| Priority | Meaning |
|----------|---------|
| `must` (US-01 to US-11) | MVP. Must work end to end with tests passing in CI |
| `should` (US-12 to US-15) | Do these once the must-haves are done |
| `could` (US-16 to US-18) | Stretch work, linked to optional modules |

**The backlog is yours to extend.** You're free to add any features you like on top of the 18 stories. Add each one as a story with acceptance criteria first (Issues → New issue → User story), then build it the same way.

---

## Module guides

There's one guide for each compulsory module. Each guide covers how that part of software engineering changes when an AI agent writes much of the code. The guides give **tips and high-level guidance, not step-by-step instructions**. How you get there is up to you and your Weapon of Choice.

Every guide follows the same structure:
- **Why it matters**: the problem the module solves
- **What done looks like**: what should be in your repo by the end
- **Key ideas**: the principles to work by
- **Tips**: practical advice
- **Watch out for**: common mistakes, especially the agent's
- **Questions to ask yourself**: self-checks that line up with what the panel looks for
- **Go further**: ideas if you finish early

| # | Module | Agentic focus | What done looks like |
|---|--------|---------------|----------------------|
| 01 | [Introduction and Setup](docs/guides/01-introduction-and-setup.md) | Setting up your AI tool, what it may do without asking, using a dev container as a safe space, starting your AI log | Repo and board created, stack chosen, agent configured, first commit |
| 02 | [Agentic Development Fundamentals](docs/guides/02-agentic-development-fundamentals.md) | Context files, planning before coding, small tasks, permissions | Agent context file adapted, first AI log entries |
| 03 | [Requirements and Design](docs/guides/03-requirements-and-design.md) | You design and the agent challenges; the API contract keeps agent code consistent | API contract agreed, ADRs 001–003, first endpoint working |
| 04 | [Building Features with an Agent](docs/guides/04-building-features-with-an-agent.md) | Plan, build, review the diff; knowing when to take over | Must-have stories merged through small PRs |
| 05 | [Testing and TDD](docs/guides/05-testing-and-tdd.md) | Tests first, to steer the agent; spotting weak tests written by AI | Tests for every must-have story, all passing |
| 06 | [Code Review, Debugging and Refactoring](docs/guides/06-code-review-debugging-refactoring.md) | Reviewing AI-generated code yourself, with the agent as a second reviewer | Self-review recorded on at least two PRs, one refactor PR |
| 07 | [CI, Security and Quality Gates](docs/guides/07-ci-security-quality-gates.md) | Never letting the agent weaken a check | Green CI with tests, lint and security scan on every PR |

The **Understanding the Model Context Protocol** module is run as a workshop, so it has no guide here, and you don't need to add MCP to HelpDesk Lite.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Can't find the one-time code during login | It's in the terminal, not the browser. Scroll up, or run `gh auth login` again and copy the code before pressing Enter. |
| `Permission denied` running the script | `chmod +x scripts/seed-backlog.sh` |
| `missing required scopes [project]` | `gh auth refresh -s project` |
| Script made a second, table-style project | Your board's name didn't exactly match `HelpDesk Lite backlog`. Delete the extra one (`gh project delete <number> --owner <you>`), rename your board and run the script again. |
| Cards show in *No Status* | Select them all and set Status to **Todo**. |

---

## Repo contents

```
docs/product-brief.md                   what HelpDesk Lite is, who it's for, MVP scope
docs/user-stories.md                    user stories with acceptance criteria
docs/openapi.yaml                       DRAFT API contract – very incomplete, yours to extend
docs/data-model.md                      DRAFT data model and open design questions
docs/agent-context-sample.md            sample CLAUDE.md / copilot-instructions.md to adapt
docs/ai-log.md                          AI log template – keep it up to date
docs/adr/000-template.md                template for design decisions (ADRs)
docs/guides/                            tips and guidance for each compulsory module
.github/pull_request_template.md        PR description and self-review checklist
.github/ISSUE_TEMPLATE/user-story.yml   form for adding new stories
scripts/seed-backlog.sh                 loads the stories onto your GitHub board
```
