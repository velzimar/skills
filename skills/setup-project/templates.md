# Templates

The files `/velzimar:setup-project` writes. `<Name>` is the project's name and `<Sentence>` its one-sentence description. Other text in angle brackets says what to write there. Leave out a line about a part the project doesn't have.

## `CLAUDE.md`

````markdown
# <Name>

<Sentence>

Status: phase 0.5 (<the foundation, or the practices>) is built. Phase 1.0 (<its name>) is next, and is not grilled yet. <Limits in force, such as: everything runs locally, with no deployment and no hosted database.>

## Docs

- `CONTEXT.md`: domain glossary. Name code, tests and tickets with its terms.
- `CODING_STANDARDS.md`: the rules every change follows; code review checks against it.
- `docs/adr/`: why decisions were made. Read the ones touching an area before changing it.
- `docs/plan.md`: product, features and the phase index. Read it before planning, grilling or speccing a phase.
- `docs/phases/`: one file per phase, `phase-<major>.<minor>.md` (`phase-1.0.md`, never `phase-1.md`, so the explorer lists them in order), with its status, scope, decisions and open questions. Read the phase's file before grilling, speccing or building it.
- `docs/ideas.md`: ideas raised for later and not yet grilled. Add one with `/velzimar:idea`; grill one before it joins a phase.

Decisions recorded in `docs/adr/` and `CODING_STANDARDS.md` are settled: build on them, and raise a conflict with the user before working around one.

## Commands

```sh
<each command, with what it needs or where it answers; include how to run one test>
```

## Workflow

Each phase goes through the mattpocock-skills plugin: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` per ticket. Docs-only changes ship with `/velzimar:ship-docs`.

## Branches

A phase's tickets merge into a phase branch, never straight into the default branch.

- The phase branch is named after the phase: `phase-<major>.<minor>`, such as `phase-1.0`. Create it from the default branch when the phase's first ticket starts, if it doesn't exist yet.
- A ticket's branch starts from the phase branch, and its pull request targets the phase branch.
- Once every ticket of the phase is closed, one pull request merges the phase branch into the default branch.
- Work that isn't one of a phase's tickets, such as a docs change, still goes to the default branch.
````

Then the **Agent skills** section from the mattpocock-skills templates.

In a project of several repos, say in the first paragraph what each repo is and where it sits, and that the docs and issues of all of them live here. Each other repo's `CLAUDE.md` is that paragraph, a pointer to these docs by relative path, and its own commands.

## `CONTEXT.md`

```markdown
# <Name>

<Sentence>

## Language

Each term the product uses, added as it is grilled, in this form:

**Term**:
What it means, and what it is not.
_Avoid_: synonyms not to use
```

For an existing project, add the terms its code and screens already use. Where they use two words for one thing, pick one and list the other under _Avoid_.

## `CODING_STANDARDS.md`

```markdown
# Coding standards

Rules every change in this repo follows, each with its reason; decisions that need more say why in `docs/adr/`. The vocabulary is in `CONTEXT.md`.
```

Then **Repository layout** (the real folders, one line each) and **Toolchain** (where versions are pinned, and why any is held back), then one section per chosen code practice, as step 4 says.

## `docs/plan.md`

```markdown
# <Name> plan

Product, features and the phase index. Each phase's scope, decisions and open questions are in its own file in `docs/phases/`. Settled decisions are in `docs/adr/` and `CODING_STANDARDS.md`; this file does not repeat them.

## Product

<Sentence>

## Features

<What exists, for an existing project. Otherwise: To be decided while grilling the first phase.>

## Phases

Each phase goes through the main flow: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` per ticket. Phases are built in the order below.

| Phase                                                                     | Status  |
| ------------------------------------------------------------------------- | ------- |
| [0.0: <what existed before; existing projects only>](phases/phase-0.0.md) | Built   |
| [0.5: <the foundation, or the practices>](phases/phase-0.5.md)            | Built   |
| [1.0: <name>](phases/phase-1.0.md)                                        | Planned |
```

Add a row and a short file for each later phase the user has already described; invent none.

## `docs/ideas.md`

```markdown
# Ideas to grill

Ideas raised for later, not yet decided. Each one goes through `/grill-with-docs` before it joins a phase in `docs/phases/`. The notes under each are where it touches `CONTEXT.md` and `docs/adr/`, so the grilling starts from there.

An idea that an existing phase already covers, wholly or in part, doesn't go here: the covered part stays with that phase, and anything it leaves open becomes an open question in that phase's file in `docs/phases/`.
```

## `docs/phases/phase-0.0.md`

Existing projects only: a short, honest record of what was there before, what worked and what didn't.

## `docs/phases/phase-0.5.md`

```markdown
# Phase 0.5: <The foundation, or The practices>

Status: built on <date> by the agent alone, on the `phase-0.5` branch. No spec or tickets.

## Scope

<One or two sentences. No new features.>

## Decisions

<One line each, naming its ADR if it has one, and marking those the user should confirm.>

## Left for later

<Each baseline line not met, each risk found, each proposal that would change what users see, with its reason.>
```

## `docs/phases/phase-1.0.md`

```markdown
# Phase 1.0: <Name>

Status: not started. Drafted on <date> by the agent; to be grilled with `/grill-with-docs`.

## Scope, as proposed

<What a user can do once it is built, in a few sentences.>

## Where it stands

<What the code does today that this phase changes. Existing projects only.>

## Open questions, each with a suggested answer

1. **<Topic>**: <question> _Suggested: <answer>._

## Tickets, drafted

1. <A thin slice through every layer first, then the rest, then which follows which.>
```

## `docs/adr/`

One ADR per decision taken in phase 0.5 that is hard to reverse or that someone would question, in the form the ADRs practice gives. The first records the stack and the repos. If there is none to write, a `.gitkeep` keeps the folder.

## `README.md`

For a person who has just cloned the repo: what it is, what to install, and the commands from clone to running app. Keep an existing one's true parts.
