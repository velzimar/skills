---
name: setup-project
description: "Set up a new or existing project, in any language, on velzimar's practices: its docs, its code foundation (phase 0.5) and a drafted phase 1.0, ready to grill."
argument-hint: "[project name]"
disable-model-invocation: true
---

# Set up a project

Bring a project to the point where its first feature phase can be grilled: docs written, code on the **baseline**, phase 1.0 drafted. The user answers one round of questions, then you work alone until the report.

- The practices are in `../../practices/` from this file; its `README.md` is the index.
- [baseline.md](baseline.md) is what the code must reach, in any language.
- [templates.md](templates.md) holds the documents to write.
- `stacks/` holds one file per stack: read [typescript.md](stacks/typescript.md) when any part is JavaScript or TypeScript, [go.md](stacks/go.md) when any part is Go, both when it has both. For another language, work from the baseline alone and that language's usual tools.

## 1. Survey

Change nothing yet. Read the code, not only its docs, and find:

- **Kind**: _new_ (no code worth keeping) or _existing_. A product spread over sibling repos is one project: find them all.
- **Stack**: each part's language, framework, database, package manager, tests and CI.
- **State**: run the build, lint, types and tests as they are, and note what fails. This is the "before" that the report compares with.
- **Gaps**: each baseline line, met or not.
- **Risks**: uncommitted or untracked files, secrets in tracked files or git history, a branch whose push deploys, hosted databases named in env files. Name where a secret is; never print its value.
- **Docs**: which files in [templates.md](templates.md) already exist.

Settings may name a hosted database, and starting an app may migrate it: read them before running anything that connects, and connect only to a local one.

Done when every baseline line has a verdict and every risk is listed.

## 2. Ask, once

Send one message: a few lines on what you found, then only the questions the survey left open, each with a suggested answer, so that "yes to all" works.

- The name (default: the argument, else the folder's name) and one sentence on what the product is.
- New project: the stack, and one repo or several. Existing project: its stack stays; ask only if the user has hinted at changing it.
- Two or more JavaScript repos: whether to merge them into one Turborepo.
- Existing project: is anyone using it? If so, what they would notice (routes, answers, stored data) stays as it is, and each such change becomes a proposal in a later phase.
- Uncommitted work: commit it first, or leave it out.
- The code practices: the index's **Code** table as a numbered list, suggesting all that fit the stack. Point out a chosen practice that needs an unchosen one: Routes in the contracts needs Zod contracts; Timeout and retry needs One error body, Client ids and Routes in the contracts.
- Where issues live (suggest GitHub Issues when the remote is GitHub), and whether you may create the triage labels there.

The process practices are not a question: every project follows them.

Done when each is answered. From here, decide alone: take the reversible option, and write the decision in an ADR or the phase's file for the user to confirm.

## 3. Branch

Create the phase branch from the default branch, with the same name in every repo of the project: `phase-0.5`, or, when the project already has phases, the next free minor number after its last built one. Commit locally, in steps that can be read alone.

Stay within these limits, whatever the answers so far:

- Pushing, merging, deploying and changing anything hosted each wait for the user's explicit yes.
- Git can restore a tracked file, so replace those freely and list them in the report. It cannot restore an untracked one: leave it on disk, or ask.
- Stop only processes and remove only containers and data that you created.

## 4. Write the docs

Write each file in [templates.md](templates.md). Where one exists, keep what is still true in it and add what is missing.

For `CODING_STANDARDS.md`, add one section per chosen code practice, in the index's order, from that practice file's **Rule**, then its **Why** as a paragraph starting `**Why:**`. The rules are written for TypeScript. In a TypeScript project copy them, adjusting only paths. In another language keep each rule's intent and restate it with that stack's tools and real paths, as its stack file maps them; drop a line that has no meaning there.

With several repos, the docs live in one, the API's if there is one, and each other repo's `CLAUDE.md` points to it.

For `docs/agents/`, use the templates in the mattpocock-skills plugin's `setup-matt-pocock-skills` folder, with the user's answer on issues, the five default labels, and `CONTEXT.md` recorded as the glossary. Create labels only if the user said yes. If the plugin isn't installed, skip this and have the report say to run `/plugin install mattpocock-skills@claude-plugins-official`, then `/mattpocock-skills:setup-matt-pocock-skills`.

Done when every template is written, and `CODING_STANDARDS.md` has a section for exactly the chosen practices and describes only what the code will do after step 5.

## 5. Build the foundation

Close every gap against [baseline.md](baseline.md), using the stack files.

- **New**: a walking skeleton. One health route that reaches the database, one page that calls it if there is a web app, one integration test, CI. No invented domain: the first real table belongs to phase 1.0.
- **Existing**: align the code, with no new features. Move code before changing it, in separate commits. Replace a test that exercises fakes with one that exercises the app.

Take versions from the registry or the official docs, not from memory.

Done when each baseline line is met, or is listed in the phase's file under **Left for later** with its reason.

## 6. Prove it

From a clean install and an empty database, run the format check, lint, types, tests, build, migrations, and the demo data twice. Start everything with the documented commands, call the API through the web app if there is one, and look at the main pages. Break each boundary lint rule on purpose once, see it fail, and undo it.

Fix what fails and run it again. Done when every command in `CLAUDE.md` has been run and passes, or its failure is in the report.

## 7. Draft phase 1.0

Write `docs/phases/phase-1.0.md` from its template: the smallest slice a real user would notice. For an existing project, take it from what is fake, broken or unfinished in the code; for a new one, from the product sentence. Leave its status as not grilled: its questions are the user's to answer.

## 8. Report

Keep it short, in this order:

1. The decisions you took that the user should confirm, most expensive to reverse first.
2. What changed, against the "before" of step 1, and what was deleted or replaced.
3. What was checked, and what was not.
4. Risks found, such as a secret in git history or a push that deploys.
5. What to do next: approve merging the phase branch, then, in one session, `/grill-with-docs` on phase 1.0, `/to-spec` and `/to-tickets`, then `/implement` per ticket, each in a fresh session.
