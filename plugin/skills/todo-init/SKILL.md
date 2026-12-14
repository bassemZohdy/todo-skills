---
name: todo-init
description: Bootstrap and report on the todo backlog workspace. Use for /todo-init [--plan] [--ci] or when the user wants to set up or check TODO.md and CHANGELOG.md. Scans README.md, docs/, TODO.md and CHANGELOG.md, creates the missing backlog files, detects git, runtime, package manager and test command, offers to migrate the old three-section format to the task tree, and reports the tree. Points to /todo-plan for planning and optionally sets up CI (or a local pre-push fallback) running the backlog lint and the tests. Idempotent.
argument-hint: "[--plan] [--ci]"
---

# /todo-init

First load the `todo` core skill (tree format, invariants, guardrails). If you cannot load a skill by name, read `../todo/SKILL.md`.

## Steps

1. Check git (`git rev-parse --is-inside-work-tree`). If this is not a repository, print the core's no-git warning (once) and say the skills will run in no-git mode. Do not run `git init` unless the user asks.
2. Look for `README.md`, `docs/`, `TODO.md`, `CHANGELOG.md`.
3. Bootstrap only what is missing:
   - Leave the new files uncommitted: they are backlog files (core), which the first tree claim commits.
   - `TODO.md`:
     ```markdown
     # Active Backlog

     ## 🛤️ Lanes

     - main: the default track

     ## 🌳 Task Tree
     ```
   - `CHANGELOG.md`:
     ```markdown
     # Changelog

     All notable changes to this project will be documented in this file.

     The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
     and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

     ## [Unreleased]
     ```
   - If CHANGELOG.md exists without an Unreleased heading, add `## [Unreleased]` above the newest version section (or at the end when there is none) and change nothing else, including its intro.
   - If TODO.md is in the tree format but has no `## … Lanes` section, offer to add it above the Task Tree: `- main: the default track` plus one line per `Lane:` a root already uses, described from that root's title (show the lines first; written on the user's yes). A migration writes the section too.
   - If TODO.md exists in the **old format** (sections `In Progress`, `Ready`, `Blocked`; fields Scope, Out of Scope, Validation, Progress), do not overwrite it. Report that and offer a migration. On the user's yes, convert each task to a root: Scope becomes the header sentence, Validation becomes `Done when:` (criteria plus the command), Ref/Depends/From become `Links:`, Progress is dropped (report it), the three blocker fields become one `Blocked:` line, `[ ]` and `[!]` markers are kept, and `[/]` becomes `[ ]` with `State: attempts 0/3; next: resume` (an old active task has no branch). Rate each one's complexity (core table; `mid` when unsure) and give it its old priority (else P1); ask when unsure. A Validation without a runnable test command: list those tasks and ask for each command (or propose one from the detected test command and wait for a yes); write the migration only when every `Done when` passes lint. **Out of Scope has no place in the new format:** ask whether to move each one into a `docs/` note or drop it, and never drop it silently. Re-run lint afterwards.
   - If TODO.md uses the earlier format with only a size (`· S ·` where the complexity now goes; lint names it), offer to migrate: rate each node's complexity with the core table and put it before the size (`· mid · S ·`; `mid` when unsure), show the list, write it on the user's yes. Re-run lint afterwards.
   - If TODO.md has any other structure (for example a free-form list), do not overwrite it. Report the mismatch and offer to move it aside to `TODO.legacy.md` (on the user's yes; the new `TODO.md` is then created as above).
   - Never create README.md or docs/. Report them as missing.
4. Detect runtime, build tool and test command by marker file (in a monorepo list one per package):

   | Marker | Test command |
   |---|---|
   | `pom.xml` | Maven's `test` goal |
   | `build.gradle(.kts)` | the `test` task, through the Gradle wrapper in the project |
   | a Node manifest with a `test` script | that script, run with the Node tool whose lock file is present |
   | another ecosystem's build manifest | that ecosystem's standard test command |
   | `pyproject.toml`, `pytest.ini`, `setup.cfg` | `pytest`, run through the project's Python runner when its lock file exists |
   | `go.mod` | `go test ./...` |
   | `*.csproj` / `*.sln` | the .NET `test` command |
   | `Gemfile` | RSpec if `spec/` exists, else the Rake `test` task, both through Bundler |
   | `Makefile` with a `test` target | `make test` |

   Without a marker file, report the runtime the test command implies (else "unknown") and no build tool. Precedence: the README `Tests:` line, then a command stated in README.md or CONTRIBUTING.md, then the CI config's command, then the first matching row above. When the command comes from somewhere other than the table (for example a README sentence giving the unittest runner), name that source. If none is stated, report "unknown" and ask the user once; never invent one. Also report the test command CI runs (`.github/workflows`, `.gitlab-ci.yml`, `Jenkinsfile`), so the regression command can match it, and flag a mismatch. If README has no `Tests:` followed by the command (a `Tests:` inside a sentence counts as that line; a sentence that names the command without `Tests:` does not count), offer to add a `Tests:` line (`Tests: \`<command>\``) so every later run uses the same command; write it only on the user's yes. Place it under an existing `Tests` heading, or at the end of the first section if no such heading exists; preserve unrelated text. That line is a backlog file (core): the first tree claim commits it, so it does not block the clean-tree check.

   **Smoke.** With no `Smoke:` line in README, read `reference/test-tiers.md`, "Detecting a smoke command". Offer `Smoke: \`<command>\`` only for a detected command, placed like the `Tests:` line and written on the user's yes; never invent one. That line is a backlog file (core).

   Do not run the suite (the `--ci` step runs `.todo/check.sh` once, as `reference/ci.md` says). Apart from the optional `Tests:` and `Smoke:` lines and `.todo/check.sh` (`--ci`), do not persist the detected command. It is reported, and reused as the default regression command and when `todo-add` proposes `Done when` lines.
5. In a git repo, report the base branch (core "Git mode", which says when to offer the README `Base:` line) and whether the tree is clean.
6. Check for a heading named exactly `Definition of Done` followed by a checklist (list items) in README.md, CONTRIBUTING.md or `docs/`; a heading that only describes the feature does not count. Report where it is, or that none exists. Never create one.
7. Run the invariant check (core). Prepare the report: what was created, git or no-git mode, base branch, runtime / package manager / test command and its source, doc files found, Definition of Done location, whether `.todo/todo-lint.sh` exists and whether `.todo/check.sh` exists, the tree summary (roots with `children done/total`, active node, blocked IDs; "empty" for an empty tree) and any invariant violations. Do step 9 first (its writes on a yes), then print the report once, with what it wrote.

8. **Planning** (only with `--plan`, or when both hold: the tree is empty and the user's `/todo-init` message states a project goal). Ask nothing and write nothing: point to `/todo-plan` with the goal, which asks the questions and proposes the lanes and the tree.
9. **CI** (only with `--ci`, or when the user asks for it). Read `reference/ci.md` from the core's folder (`../todo/reference/ci.md`) and follow it: `.todo/check.sh` (lint + tests), the CI job that fits the repository, or the local pre-push fallback. Every file only on the user's yes. Without `--ci`, mention it once in the report if `.todo/check.sh` does not exist.

Apart from a confirmed migration (step 3), do not add, start or modify tasks. For a read-only view without bootstrapping, use `/todo-status`.
