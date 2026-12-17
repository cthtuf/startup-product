---
name: product-new-idea
description: Talk through and file a new idea — checks duplicates and requirements, asks questions with options until complete, proposes RICE, then creates it in Ideas. Activates on «есть идея», «новая идея», «давай заведём идею», «хочу предложить фичу»; "new idea", "product idea".
argument-hint: [optional: the idea in one phrase or a link to a Feature Request / ticket]
---

# Product: new idea

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

> **Demo / public install.** Databases missing from `notion-itsm.md` (Development Tasks, QA Test Cases, Support Tickets, Content Calendar…) follow `notion-itsm.md` § «Databases absent in this workspace»: skip them when reading; never file their records elsewhere — list them in the handoff and suggest the full Notion template or the user's own process.

Ideas used to appear only by typing into Notion — half-formed, duplicated, without the "why". This skill
is the conversation that turns a thought into a good Idea record: clear problem, who benefits, how we
measure it, what it touches, and an honest first RICE — so `product-monitor` can rank it and
`dev-plan` can plan it later.

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`.

**Product Tasks.** When a decision needs work before it can be made (research, numbers, interviews, a competitor check), propose a Product Task (`Idea`, `Product Questions`, `Assign` = PO, `Deadline`) instead of guessing; its `Result` later goes into the Answer or the Idea.

**The person decides; the agent asks, checks and drafts.** Nothing is written before the person confirms
the draft (Step 5). Databases — `notion-itsm.md` (the project's map).

**Questions are settled now, not filed.** The person is in the conversation while the idea is being
created: every question that comes up — from the person's story, the duplicate check, a requirement
conflict — is asked right here and its answer goes into the Idea (and, if it changes a rule, into
requirements). A Product Question is filed only when the person explicitly says the answer needs someone
who is not here (Step 3).

## Step 1 — Listen
Take the idea as it comes (one line, a voice transcript, a link to a Feature Request or Support Ticket).
Do not interrupt with a form. Restate it in one sentence and ask if that is it.

## Step 2 — Check against what exists (read-only)
Do it before asking, so the questions include what the check found:
- **Duplicates:** Ideas (all statuses incl. Rejected — say why it was rejected), Feature Requests,
  open Development Tasks. A match → a question in Step 3: comment on the existing record or a new Idea.
- **What it touches:** Service Catalog — an existing service, a **new service** on an existing product,
  or a **new product** altogether; components/repos when obvious (`components.md` of your docs repo, if there is one).
- **Rules:** Active Product Requirements and Decision Log entries in the same domain and `Services`.
  A conflict is stated, not hidden ("contradicts REQ-12: …") and becomes a question in Step 3.
- **Demand:** linked Feature Requests (`Requests count` where the property exists — no Support Tickets database means count the linked requests themselves) and Support Tickets (where that database exists).

## Step 3 — Ask and decide now
Ask everything the record needs and the person has not said, plus every question from Step 2:
- **Problem** — what hurts today, for whom (segment/role, not a customer's name);
- **Outcome** — how we will know it worked (a metric or an observable change);
- **Scope edge** — what it is *not*;
- **Urgency/evidence** — who asked, how often (links to tickets/requests are enough);
- **Duplicate** — merge into the existing record or keep separate, and why;
- **Rule conflict** — change the requirement, adjust the idea, or drop the conflicting part;
- any design choice the idea cannot be recorded without (who sees it, what happens on the edge case).

How:
- `AskUserQuestion` (Codex: `hosts.md` § Questions), up to 4 questions per call; each with 2–4 options
  built from the context (existing requirements, decisions, similar ideas), the recommended one first
  with a one-line reason. Free text is always possible.
- Repeat rounds until the record is complete; the next round may come from the previous answers. Do not
  ask what the context already answers — state it in the draft instead.
- Every option set includes **"Defer — someone else will answer"**. Only that answer, with who will answer
  (PO, customer, developer, data), turns the question into a Product Question in Step 5. "Don't know"
  without a person to ask → the record says "to be found out" and the metric/RICE reflects it; never invent numbers.
- Each answer is classified per `requirements-mirror.md` § «Recording an answer»: **Answer** (only this idea),
  **Decision** (changes how the product behaves → Decision Log) or **Requirement change** (a new binding
  rule or a change of an Active one → Product Requirements). Propose the class; the person can override it.

## Step 4 — Draft
Show one block, in the person's language:
```
Idea: <name>
Problem: …   For whom: …   Outcome/metric: …   Out of scope: …
Touches: <service / new service "…" / new product>   Requirements: REQ-n (ok / changing → new version)
Demand: N requests, M tickets (links)
RICE (initial): Reach … Impact … Confidence … Effort … — why
Similar: <links> → new record / comment on the existing one
Settled in the conversation: <question → answer> (class: answer / decision / requirement)
Requirements to record: <exact Statement text of new and superseding requirements>
Deferred: <question → who will answer> (or "none")
```
RICE: Reach/Impact/Confidence/Estimated Effort only, with a one-line reason each; Confidence low when
evidence is thin. Priority is the founder's manual override — never set it; the ranking is the `Calculated Priority Index` formula.

## Step 5 — Confirm and write
Ask once via `AskUserQuestion`: "Write" / "Edit". Then:
1. **Ideas**: new record (or a comment on the matched one) — name, the draft as the page body with a
   section "Decisions" (each question, the answer, who decided, today's date), RICE fields, `From` = the
   person, links to Feature Requests (+ their Ideas relation) and Support Tickets.
2. **Decisions and requirements** from Step 3 — exactly as `requirements-mirror.md` § «Recording an answer»:
   Decision Log entry (Decision Maker = the person), requirement as a new `Proposed` record (a change of an
   Active one → `Supersedes`), QA Test Case draft, one mirror PR in `<docs repo>` per `requirements-mirror.md`
   with `Mirror PR` filled and the `proposed` norm records (and «Norm records to review» on a new version).
   Link the Idea to them (`Product Requirement Documents`, and the decision link in "Decisions"). If the person is not the PO,
   say in the handoff that the requirement becomes Active only after the PO approves the mirror PR.
3. **New service** (only if Step 2 said so, and the person confirmed): a **Service Catalog** record —
   Name, Description (what it does, for whom), `Service Status = In development`, `Importance` (person's call),
   `Responsible` = the person or the PO they name, `Live users` unchecked, `Agent Autonomy = Advise`.
   Link it from the Idea body. The record becomes `Active` (+ `Live users`) when the PO says real
   customers use it — not before. (`Planning` is only for records created by hand.)
   A **new product** is not created here: note it and hand off to `[skill: product-start]` (Company
   Overview), then the technical-launch recipe from `extensions.md` § Recipes, if there is one
   (otherwise `[developer]`).
4. **Deferred questions** — only those the person sent to someone else in Step 3 → Product Questions
   (`Gap in = Idea`, linked, the person who will answer in the body). None deferred → none created.
5. Comment on matched Feature Requests / Support Tickets: "idea created <link>".

No personal data or customer names in the Idea — "customer from ticket #N" and the link.

## Guardrails
- Never write before confirmation; never set Priority; never change existing Ideas' fields (comments
  only) — re-ranking is `product-monitor`'s job.
- Do not plan or estimate in detail here — that is `dev-plan`.
- Do not file a Product Question for something the person can answer in this conversation — ask it.
- Never rewrite an Active requirement in place — supersede it (`notion-itsm.md`).
- A Service Catalog record is created only for a confirmed new service, as `In development`.

If this run opens a requirements mirror PR, run `requirements-mirror.md` § Lifecycle through the
review, merge and Notion status update in this session. Report any unresolved gate in the final handoff.

## What's next — mandatory handoff
Finish with a **"What's next"** block per the `handoff.md` canon:
- **Artifacts:** the idea (full link) or a comment on the matched one; decisions in the Decision Log and new
  requirements (Proposed) with the mirror PR; the Service Catalog record, if a new service; deferred questions, if any.
- **Send:** to the PO — the link to the idea for prioritization, if the PO did not create it.
- **Next steps:** `[skill: product-monitor]` will include it in ranking; after the PO's decision, take it into work
  → `[skill: dev-plan]`; a new product → `[skill: product-start]`, then the technical-launch recipe from `extensions.md`, if any; questions →
  `[skill: product-answer-questions]` (deferred only).
  Skills of other plugins (`product-monitor`, `dev-plan`, the technical-launch recipe) — name them only if that plugin is installed (the recipe — only if its `extensions.md` has it); otherwise
  the idea waits in Notion for `[PO]` ranking and `[developer]` planning / technical launch.
- **Needs a human:** priority (the PO's decision); the requirements mirror PR only if it still waits (a reviewer, the
  PO's approval — `requirements-mirror.md` § Lifecycle, step 3); answers to deferred questions.
