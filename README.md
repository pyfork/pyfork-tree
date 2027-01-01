# Pyfork Tree

**A predictable project structure for humans and AI agents.**

Your AI agent shouldn't need to remember your whole conversation history to understand your project. The repository should hold the knowledge it needs to continue the work.

Pyfork Tree is a reference structure that makes a software project easy to understand, navigate and work on, whether you are a developer, a team or an AI agent. It sets clear conventions for where information belongs, how it relates to other information, and how it moves from a first idea to a built and accepted feature.

The goal isn't more documentation. It is to make the documentation and structure you already need predictable.

Jump to: [Why](#why-pyfork-tree) · [Principles](#core-principles) · [The mental model](#the-mental-model) · [Where does it go?](#where-does-it-go) · [Rules](#rules) · [Tree](#tree) · [Stack layouts](#stack-layouts)

## Why Pyfork Tree?

An AI agent is only as good as its understanding of the project. When a repository has unclear responsibilities, mixed naming, duplicated documents and no single source of truth, the agent spends its effort finding out how things work. That leads to:

- the same files explored again and again
- documents that duplicate or contradict each other
- wrong guesses about what the product must do
- new decisions that contradict old ones
- poor handoffs between sessions and agents
- dependence on chat history

A predictable repository removes this friction. The project itself carries the context, so nobody has to remember it. **The repository becomes the project's lasting memory.**

You want the agent to spend its effort on your problem, not on finding where your problem lives.

## Core principles

1. **One responsibility, one place.** Every file and folder has one purpose. Information lives where you would expect to find it, and nowhere else.
2. **One source of truth.** Every important fact has one home. Other files point to it; they never keep a second copy.
3. **Explicit over implicit.** Folder purposes, names, workflows and rules are written down. Nobody, person or agent, has to guess.
4. **Knowledge apart from code.** Product needs, technical decisions, plans and code serve different purposes, so each is kept, reviewed and changed on its own.
5. **Information has a lifecycle.** Raw input becomes a brief, the brief becomes stories, stories become specs, specs guide the code, and checks prove the code does what was asked.
6. **Built for continuity.** A new developer or agent can join and see where the project stands without rebuilding old conversations.
7. **Enforced where possible.** Important rules don't depend on memory. Scripts, hooks, guards and checks enforce them.

## How to use this repo

The tree below is a reference. A project may differ from it, except in the paths that guards read. This repo holds the conventions: where files go and how changes are named. How work is reviewed and gated lives in [doorman-loop](https://github.com/pyfork/doorman-loop). Set its guards up before the first agent PR: the layout alone stops nothing.

## The mental model

### Three kinds of knowledge, three homes

| Question | Home | Wins when they disagree |
|---|---|---|
| What is the product now? | `docs/product/brief.md` | on the product |
| How is it built? | `docs/adr/` | on the technology, once accepted |
| What changed, and why? | `specs/decisions/` | never: it is history only |

### How information moves

```
docs/uploads/                  raw material; nothing here is decided
      |  agent proposes, owner says yes
      v
docs/product/brief.md          what the product is now
      |
      v
docs/owner/stories/            what the owner wants, one story per file
      |
      v
specs/features/                what to build, slice by slice
      |
      +-------------------+
      v                   v
plans/                  acceptance/
how and in what order   locked checks that prove it works
      |                   |
      +---------+---------+
                v
code                           built on a branch, merged by PR
                |
                v
docs/owner/stories-accepted/   live, checked, and tried by the owner
```

Each step has its own rule under [Rules](#rules). An accepted story is a record: a later change starts a new story at the top.

### Who reads what

- People read `docs/`. It is private by default: in a public repo `.gitignore` ignores `docs/*` and adds the public folders back by name.
- Guards and CI read `specs/`, `plans/`, `acceptance/` and `.github/guard-data/`. These are public, because the checks must see them in every clone.
- `.gitignore` is not a security boundary. A secret must never be committed, and a file already in git history stays there after you ignore it. The pre-commit secret scan in `.githooks/` is the check.

### Fixed and free

- Fixed: every path a guard reads (`specs/`, `plans/`, `acceptance/`, `.github/guard-data/`, `.claude/hooks/`, `.claude/settings.json`) and the README naming rule. Move one and the guards stop working.
- Free: everything else is a reference. Leave out the folders you don't need yet, and add them together with their README when you do.

### Agent rules in a fresh clone

`CLAUDE.md` is never in git, so a fresh clone has no agent rules file. What every clone does get: the rule files (`.claude/README-<rule>.md`), the hooks that check them (`.claude/hooks/`) and `settings.json`, which runs the hooks. The rules are enforced even before anyone writes a local `CLAUDE.md`. The owner writes `CLAUDE.md` on each machine, with one line per rule file.

## Where does it go?

Search for a file with the same purpose first. Update that file; never start a second copy.

| You have | Put it in |
|---|---|
| A document, chat or idea, as received | `docs/uploads/` |
| What the product is now | `docs/product/brief.md` |
| Something the owner wants built | `docs/owner/stories/` |
| A technical decision | `docs/adr/` |
| A product decision, as history | `specs/decisions/<area>.md` |
| What one slice must do | `specs/features/<feature>/` |
| The order of the work, for machines | `plans/<feature>-plan.md` |
| The why and order, for people | `docs/plans/<feature>.md` |
| A check that proves a slice works | `acceptance/*.sh` |
| How to deploy and operate | `docs/runbooks/` |
| A quick test of an idea | `docs/spikes/<slug>/` |
| Where the last session stopped | `docs/owner/handoffs/` |
| A threat, legal question, price or campaign | its ledger folder (see [Rules](#rules)) |
| A script | `scripts/` |

File names: lowercase words joined by hyphens. The exceptions are fixed: the root `README.md`, every other README as `README-<description>.md`, a ledger as `README-<folder>-ledger.md`, and numbered files where the table in [the one-liner section](#the-one-liner-in-each-readme-and-how-the-next-file-is-named) says so.

## Rules

Rules are numbered within six groups. A new rule goes at the end of its group; renumbering happens only in a PR of its own.

### 1. Repository documentation

**Rule 01 — Root README.** `README.md` at the root says what this is and how to run it. It is the first file anyone reads.

**Rule 02 — README names.** Every other README is named `README-{description-in-lowercase}.md`.

**Rule 03 — A README in every docs folder.** Every folder in `docs/`, nested ones included, is created together with its `README-<folder>.md`: one line saying what goes there. Exceptions:
- Inside `spikes/`, each spike folder has its one README; the folders within a spike need none.
- A ledger folder's one README is the ledger itself, `README-<folder>-ledger.md`.
- Private folders are not in git, so a fresh clone does not have them until they are created there.

**Rule 04 — Docs are for reading.** `docs/` holds only what people read. Anything that runs, and anything a script or CI reads, lives outside it; scripts go in `scripts/`. A spike is the exception: it is a quick, self-contained test of an idea, so its code and data stay in its own folder under `docs/spikes/`. Once the idea is accepted into the product, the work continues on a branch and its scripts go in `scripts/`.

### 2. Privacy and security

**Rule 05 — What `docs/` git tracks.** In a public repo, `docs/` is private by default: `.gitignore` ignores `docs/*` and re-includes the public folders by name. In a private repo, `docs/` is tracked, except these, which stay on the owner's machine:
- `owner/`, `uploads/`, `spikes/`, `mocks/`, `archive/`

In both, a folder that a kit or tool copies into `docs/` is ignored by name as well.

**Rule 06 — No real hosts.** A tracked file never holds a real host, address or client name. It carries a label such as `<app name>`; the real value stays on the server or in an ignored file.

**Rule 07 — Guard data.** Files that guards read live in `.github/guard-data/`. There is no `docs-public/`.

**Rule 08 — One home for security notes.** `docs/security/` holds threat notes, residuals and accepted risks, and nowhere else does. A private repo tracks it. A public repo never does.

**Rule 09 — Ledgers.** The ledger folders are `security`, `legal`, `marketing`, `seo`, `ads` and `sales`. A ledger file holds either the ledger itself or a pointer to it in a private notes repo, never both. A public repo never tracks either.

**Rule 10 — One ledger per item.** Each item lives in one ledger only.

**Rule 11 — `SECURITY.md`.** `SECURITY.md` at the root is the public security page. It never lists a residual, an accepted risk or a host.

### 3. Sources of truth

**Rule 12 — Public for guards, private for people.** `specs/`, `plans/` and `acceptance/` live at the repo root and are public, because guards and CI read them. `docs/` keeps the private side: the human plan, the product brief, the owner's stories.

**Rule 13 — Uploads are raw material.** Nothing in `docs/uploads/` is decided. The owner drops a file in; an agent proposes where each part belongs (product brief, story, decision, ADR, design); the owner says yes; the agent writes it there. The upload stays as received. `README-uploads.md` lists each file and where its parts went, so a file with no row is still to do. A file kept only for reference or discussion goes nowhere and is marked `reference only`.

**Rule 14 — One question, one file.** The brief says what the product is now, `specs/decisions/` what changed and why (history only), `docs/adr/` how it is built ([table](#three-kinds-of-knowledge-three-homes)). If they disagree, the brief wins on the product and the accepted ADR wins on the technology. A product decision updates the brief and the log together.

**Rule 15 — Follow the lifecycle.** Information moves as the [diagram](#how-information-moves) shows. An accepted story is a record; a later change is a new story.

### 4. Traceability and history

**Rule 16 — Stories by id.** A pointer from a public file to a story uses its id, never its path or title. An id is never reused. The acceptance point number joins a locked check to a story; nothing in `acceptance/` points at a story file.

**Rule 17 — Archiving stories.** A superseded story moves to `docs/owner/stories/archive/` and gains a line `Archived: <date>; replaced by <id>` or `Archived: <date>; dropped`. This is not `docs/archive/`, which holds other superseded files.

**Rule 18 — Handoffs.** Handoffs go in `docs/owner/handoffs/` only. `README-handoffs.md` there carries one "Latest:" line.

### 5. Shared conventions

**Rule 19 — Same folders, same meaning.** `docs/`, `scripts/` and `config/` mean the same in every stack. A project's `CLAUDE.md` names the stack layout it takes.

### 6. Agent configuration

**Rule 20 — `.claude/` holds agent rules and hooks.** Git ignores it except what every clone needs:
- each rule file, `README-<rule>.md`
- `hooks/`, each hook beside its test
- `settings.json`, which runs the hooks

Personal settings and worktrees stay out of git. `CLAUDE.md` keeps one line per rule file, naming and importing it.

**Rule 21 — `CLAUDE.md` is never in git.** Agent rules stay private, in a public repo above all. The hooks still run in every clone, because `settings.json` is tracked.

**Rule 22 — Device hooks stay on the device.** A hook that guards the device and not one project (for example the agent's commit identity) lives in `~/.claude/`, installed once per device. It is never in a repository.

## Tree

```
.claude/
  README-<rule>.md      an agent rule a hook checks, for example README-model-gate.md
  hooks/                each hook with its test
  settings.json         runs the hooks; personal settings stay in settings.local.json, not in git
.github/
  guard-data/
    risk-map.txt        risky paths; the owner merges PRs that touch them
    locks/              one fingerprint file per plan, for the locked checks
  CODEOWNERS            one owner line per risk-map line, in the same order; this is what makes a risky PR wait for the owner
  pull_request_template.md   the PR body: Why, Verified, Risk, signature
.githooks/              hooks git runs in a clone, for example the pre-commit secret scan; turned on once per clone
acceptance/             public: locked check scripts, `*.sh`, each saying which acceptance point it proves
config/                 settings that change per machine or environment
deploy/                 files installed on the server: service units, proxy config, backup jobs
docs/
  adr/                  public
  ads/                  ledger
  archive/              superseded files, kept for history
  architecture/         public: numbered chapters, unnumbered appendices, topic subfolders
    failure-modes/      the unhappy-state audit, one file per boundary
  legal/                ledger
  marketing/            ledger
  mocks/
  owner/
    handoffs/
    stories/            stories not yet accepted; `archive/` holds superseded ones
    stories-accepted/   stories built, checked, live, and accepted by the owner
  plans/                private: `<feature>.md`, the human plan (why, stories, order)
  product/              private: brief.md, brief-vN.md
  design/               design.md, design-vN.md
  runbooks/
  sales/                ledger
  security/             ledger
  seo/                  ledger
  spikes/
  uploads/
plans/                  public: `<feature>-plan.md`, the machine plan (`## Slice N`, story ids, `LOCKED:` lines)
scripts/                small helper commands (setup, seed data, deploy)
specs/                  public: `features/<feature>/brief.md`, `features/<feature>/S-NNN.md` (one brief per slice), `decisions/<area>.md` (product decisions, history), `glossary.md`
.env.example            the settings the app needs, with no real values
.gitignore              files git must never save (secrets, build output)
CHANGELOG.md
CLAUDE.md               agent rules; not in git
README.md               what this is, how to run it
SECURITY.md             public: how to report, what is protected, each feature with what it stops and its test
```

## .gitignore

Public repo:

```
docs/*
!docs/adr/
!docs/architecture/
```

Private repo:

```
docs/owner/
docs/uploads/
docs/spikes/
docs/mocks/
docs/archive/
```

Both:

```
.claude/*
!.claude/README-*.md
!.claude/hooks/
!.claude/settings.json
CLAUDE*.md
```

## risk-map.txt, first version

```
# <DATA|ACCESS|SHARED> <path glob>, one per line.
SHARED  .github/**
SHARED  .claude/**
```

`.claude/` is on the list because it holds the agent rules and the hooks that check them.

## The one-liner in each README, and how the next file is named

For a ledger folder, the one-liner is the first line of its ledger.

| Folder | `README-<folder>.md` says | Next file |
|---|---|---|
| `adr` | One technical decision per file, numbered. | `0001-stack-and-shape.md` |
| `archive` | Superseded files, kept for history. | none |
| `architecture` | Numbered chapters on how it is built, plus unnumbered appendices (for example `traceability.md`) and topic subfolders, each with its own README. | `01-context-and-goals.md` |
| `architecture/failure-modes` | The unhappy-state audit: per boundary, its states, each failure scored (severity, likelihood, detection), and how it is detected, contained, recovered and told. Each row names its test. Accepted security risks go to `security`, never here. | `<boundary>.md`, for example `database.md` |
| `mocks` | Clickable mock-ups. | `index.html` |
| `owner` | Files the owner writes or signs off. | none |
| `owner/handoffs` | Session handoffs, newest linked on the "Latest:" line. | `README-HANDOFF-<TOPIC>-001-<slug>.md` |
| `owner/stories` | Stories not yet accepted, each with a top `State:` line. A superseded one moves to `archive/` here. | `<n>-<slug>.md` |
| `owner/stories-accepted` | Stories on main with their checks passed, live, and accepted by the owner after trying them. | moved in from `stories` |
| `plans` | The human plan per feature: why, stories, order. Counterpart of `plans/<feature>-plan.md` at the root: same name, same `## Slice N` numbers. | `<feature>.md` |
| `product` | The product brief, the source of truth for what the product is now. | `brief.md` |
| `design` | The design spec: how it looks and behaves, every screen in each of its states (empty, loading, partial, error, ideal). It includes the design system: how tokens and components are used. The token values live in the code's tokens file, which is their one source. | `design.md` |
| `runbooks` | How to deploy and operate. | `README-runbook-deploy.md` |
| `security` | Threats, accepted risks and open security items. | rows in `README-security-ledger.md`; threat notes as separate files |
| `legal` | Law questions, legal decisions and what is put off. | rows in `README-legal-ledger.md` |
| `marketing` | Message, headlines, audience and campaigns. | rows in `README-marketing-ledger.md` |
| `seo` | Search pages and keywords. | rows in `README-seo-ledger.md` |
| `ads` | Paid advertising, bought or sold. | rows in `README-ads-ledger.md` |
| `sales` | Prices, plans, offers and buyers' objections. | rows in `README-sales-ledger.md` |
| `spikes` | One subfolder per experiment, self-contained. | `<spike-slug>/` |
| `uploads` | Files the owner drops in, and a table of where each one's parts went. | none |

## Pull requests

- Branch: `type/short-description`, for example `feat/health-screen`.
- Title: `type: summary (#issue)`, for example `fix: Stop keeps the partial reply (#40)`.
- Types are the Conventional Commits ones: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.
- The body follows `.github/pull_request_template.md`: Why, Verified, Risk, then the signature line.
- About 700 lines or fewer. Never push to `main`. Where the plan allows it, protect `main` with a ruleset so the rule is enforced: no deletion or force push; squash only; a pull request with 0 approvals and review from code owners required; the guards' checks required. Without the code-owner review and the required checks, the ruleset lets any PR merge unread.

## Stack layouts

Each adds these rows to the tree above.

### Go

```
go.mod           the build file; module root, no src/ folder
Makefile         the commands: test, release, hooks
cmd/<app>/       main packages, one folder per binary
internal/        the real code that ships; other modules cannot import it
migrations/      SQL migrations, plus one small Go file that embeds them
web/             the frontend app, with its own package.json (when there is one)
tests/           end-to-end and load tests only; unit tests sit next to the code as *_test.go
```

Why no `src/`: it is left over from the GOPATH days; Go modules put `go.mod`, `cmd/` and `internal/` at the root.

### Java (Maven)

```
pom.xml              the build file
src/main/java/       the real code that ships
src/main/resources/  files the code loads (config defaults, SQL migrations)
src/test/java/       code that checks the code
src/test/resources/  test fixtures
```

### Python (the `src` layout)

```
pyproject.toml   the build file: metadata, dependencies, tool settings
src/<package>/   the real code that ships (one importable package)
tests/           code that checks the code (pytest)
```

Why `src/<package>/`: tests run against the installed package, so a file missing from the package shows up in tests. `.gitignore` also lists `.venv/`.

### Node (TypeScript)

```
package.json        the build file: scripts, dependencies
package-lock.json   the pinned dependency tree (commit it)
tsconfig.json       TypeScript settings
src/                the real code that ships
tests/              code that checks the code (or *.test.ts next to the code)
```

`.gitignore` also lists `node_modules/` and `dist/`.
