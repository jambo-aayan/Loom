---
name: "project-doc-set"
description: "Structure a project into a 7-document planning set (scope, roadmap, design, features, first build, open questions), for new projects or retrofitting messy existing work."
---

# Project document set

Turn a project into a small set of documents that each answer one question, then keep them true through recorded reviews. Works for a new project or for retrofitting one that already has unstructured work behind it.

## The rules that make it work

- **One home per fact.** A fact lives in exactly one document. Others refer to it by ID ("open, see Q7"), never copy it.
- **Status on every decision:** Proposed, Agreed [date], Open (Qn), Closed [date]. Anything unmarked is a proposal.
- **Gates, not dates.** Every phase ends with a test that proves it's done. Dates come later, if at all.
- **Decisions are logged with their reason**, so the why survives.
- **Plan for AI-assisted build speed.** Don't default to estimating in weeks or months.
- **Plain words.** Define project terms once (glossary in 00 or 03) and use them consistently.

## Step 0 · Pick the mode and the home

Ask only what you can't work out:
- **Mode:** New project, or Retrofit (work already exists: code, notes, chats, docs).
- **Solo or team:** a team review becomes a recorded meeting; solo becomes a short decision session with the owner.
- **Where the docs live:** markdown in the project repo (`docs/plan/`) by default for code projects; Word for SharePoint; or a Claude Doc with one tab per document for live review. Keep one source of truth and generate the others from it.

## Step 1a · New project: learn the domain

If the owner is new to the domain, teach the few concepts the decisions depend on (short, visual, check understanding) so they can decide rather than just accept. Skip if they already know it.

## Step 1b · Retrofit: audit what exists

Read the existing work before writing anything:
- Code: structure, what runs, what's stubbed, what's dead. README, configs, deployment.
- Notes, past chats, tickets, commit history.
- Separate three things: **what was decided** (evidence in code or notes), **what was built** (works today), **what was left hanging** (half-done, contradictory, or never decided).
- Don't invent decisions. Anything unclear becomes an open question.

## Step 2 · Map the decisions

List every decision the project needs before it can be built or finished. For each: the question, options, recommendation, what it blocks, owner. Resolve the ones you can with research or the owner; the rest become open questions. For big projects keep these as one ticket per decision (e.g. with the wayfinder skill); for small ones a table is enough.

## Step 3 · Write the document set

Build in stages: outline first, then each document. Use diagrams where they explain flow or structure.

| # | Document | Answers | Must contain |
| --- | --- | --- | --- |
| 00 | Index | What each doc answers and when it's updated | Doc table, the rules above, how we work, where docs live |
| 01 | Scope | Who it's for, what's in and out, what "done" means | Goal, users/roles table, in/out table, assumptions, measurable "done" |
| 02 | Roadmap | Phases and gates | Phase table (what, gate, depends on), diagram, next steps |
| 03 | High-level design | How it works | Architecture diagram, data/file flow, key decisions table with status, security and data handling |
| 04 | Features list | Every feature | ID, feature, release, status, owner, "done means" |
| 05 | First build plan | The smallest thing that proves the core works | The question it answers, setup, test data, measures, how the round runs, what's not tested |
| 06 | Open questions and decisions | Everything undecided, and everything decided | Open table (ID, question, why it matters, blocks, owner, status), what-waits-on-what, decision log (ID, question, answer, date, landed in) |

For a retrofit, add a short **"Where it stands"** section to 00: what works today, what's half-done, what to do next. Mark 04 statuses from the audit (Done, In build, Proposed).

Don't duplicate the product spec if one exists; link to it.

## Step 4 · Review session

Walk the documents in order with the owner (and team). Encourage deciding out loud; for a meeting, record and transcribe it. Bring the open questions that block the next phase first.

## Step 5 · Update everything from the review

Read the whole transcript or notes, not a summary. Then:
- Close answered questions and move them to the decision log with the date and where they landed.
- Add new questions with new IDs; never reuse an ID.
- Mark decisions Agreed [date]; change any that were overruled and say why.
- Update diagrams so they match.
- Regenerate every copy (repo, Word, Claude Doc) from the source.
- Report back **per document**: what changed. Flag anything you inferred, any decision that broke an earlier one, and any suggestion of your own.

## Step 6 · Build the first slice, then loop

Build what 05 describes and measure it against its gate. After each phase, repeat Steps 4 and 5. The documents are the project's North Star: if the build changes a decision, the docs change first.

## Done when

- Every decision the next phase needs is Agreed or tracked as an open question with an owner.
- Each document answers its one question without repeating another.
- The owner can read 00 and know where the project stands and what happens next.