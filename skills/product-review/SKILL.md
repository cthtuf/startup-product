---
name: product-review
description: Product review and acceptance with the Product Owner — splits their remarks, classifies them (accepted / bug / idea / requirement / question) and files records after confirmation. Activates on «продуктовое ревью», «приёмка», «мои замечания по продукту»; "product review", "acceptance review".
argument-hint: [optional: product, period or links to Development Tasks; then — the PO's remarks as free text]
---

# Product review (acceptance with the Product Owner)

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

> **Demo / public install.** Databases missing from `notion-itsm.md` (Development Tasks, QA Test Cases, Support Tickets, Content Calendar…) follow `notion-itsm.md` § «Databases absent in this workspace»: skip them when reading; never file their records elsewhere — list them in the handoff and suggest the full Notion template or the user's own process.

Code review checks the code; `dev-e2e` checks the scenarios; **product review** checks whether what was
built is what the product needs — and catches what the PO only sees once a step of the product is real:
small polish, bugs, gaps, and new ideas. The PO talks; the agent listens, sorts, de-duplicates and does
all the bookkeeping, so every remark lands in exactly one right place and nothing is lost.

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`.

**The PO decides; the agent proposes and records.** Nothing is created, closed or changed in Notion before
the PO confirms the triage (Step 4). Databases and links — `notion-itsm.md`; requirements mirror —
`requirements-mirror.md` (`startup-product` plugin).

## Step 1 — What is up for review
Unless the PO named the scope, gather it and show a short list:
- Development Tasks in `Deployed`, or in `In review` with `Deployed at` and successful rollout E2E evidence (and `Done` over the period the PO names), grouped by product, with the plan
  brief, Plan PR and `Deployed at`;
- the Release Calendar entries for the period ("what changed for the user");
- open bugs and Product Questions on the same ideas — so the PO doesn't re-report what is known.
Offer the order to walk through (per product, per idea) and where to look (prod URL, sandbox account).
The agent does not click through the product for the PO here — for scripted checks there is `dev-e2e`.

## Step 2 — Take the PO's remarks as they come
The PO may speak in one long stream: a voice transcript, chat messages, screenshots, links. Do not
interrupt with forms. Collect everything until the PO says they are done (or a natural pause), then work.
Ask back only what blocks understanding — "where exactly?", "on which product?" — never ask the PO to
fill fields.

## Step 3 — Split, match, classify (read-only)
1. **Split** the stream into atomic remarks: one remark = one thing that should change, be kept, or be
   decided. Keep the PO's own words as a quote for each.
2. **Match** each remark against existing records — Ideas, Development Tasks (all open statuses + Deployed),
   bugs, Product Questions, Active requirements (`requirements/` in `<docs repo>` + Proposed ones in Notion), Decision
   Log. A remark that repeats an existing record is a **comment on that record**, not a new one.
3. **Classify:**

| Class | When | What gets created / changed |
|---|---|---|
| **Accepted** | PO is satisfied with a deployed item | Development task → `Done`, `Done at` = now + comment «accepted by PO» |
| **Bug** | behaviour contradicts the plan, an Active requirement, or the obvious intent | Development task `Type = Bug`, `Status = Reported`, PO quote + screenshot, link to the deployed item and `Violates requirements` if any; the deployed item → `Reopened` if the bug is in its scope |
| **Polish** | small change to what was just built, inside the same idea | Development task `Backlog` with the same `Idea` (it still goes through `dev-plan`); if the original item is not Deployed yet — a comment on it instead |
| **New idea** | a capability nobody described yet ("now I see we could…") | new record in **Ideas** in the PO's words: problem, who benefits, first thoughts; linked to the item that inspired it |
| **Requirement** | the PO states a rule for everything, not one feature ("always…", "never…", "any refusal must…") | Decision Log entry + requirement (`Proposed`) + mirror PR, per `requirements-mirror.md` |
| **Question** | the PO is unsure, or it needs someone else's input | Product Question with `Ideas`/`Development Tasks` links, `Source = Other`, `Raised by` = PO |

A remark can produce two records (a bug **and** a requirement that would have prevented it) — say so.

## Step 4 — Show the triage, get one confirmation
One table, in the user's language:

```
| # | Remark (PO's words) | Class | Where | Match / link |
|---|---|---|---|---|
| 1 | "the export button is not visible on mobile" | Bug S3 | new development task | to the task "PDF export" (Deployed) |
| 2 | "we could send the report by email right away" | New idea | Ideas | inspired by "PDF export" |
| 3 | "any payment refusal — with a reason" | Requirement | REQ (Proposed) + PR | duplicate of REQ-12? — no, broader |
```

Then the items to close: "Accept and close: <list>". Ask once via `AskUserQuestion` (Codex: `hosts.md` § Questions): "All correct —
Write" / "Edit" (free text). Apply the PO's corrections and show only the changed rows again.

## Step 5 — Write back
In this order, keeping the PO's quote in every new record:
1. Decision Log entries and requirements (+ the mirror PR in `<docs repo>`, one PR per review session,
   per `requirements-mirror.md`: `Mirror PR` filled, `proposed` norm records, «Norm records to review»).
   For each new requirement with empty `Verified by` — at creation, and again when it becomes Active
   (mirror PR merged) — create a **QA Test Case** with `Status = Draft`: the scenario in words
   (preconditions, steps, expected result citing the Statement), linked via `Verified by`.
2. Ideas.
3. Bugs and polish development tasks (link `Idea`, `QA cases` if the remark maps to a case; `Severity` is a
   first guess — `dev-bug-research` refines it). For a Deployed item that got a bug in its scope →
   `Reopened` and a comment linking the bug.
4. Product Questions.
5. Comments on matched existing records ("repeated PO remark of <date>: …").
6. Accepted items → `Done`, `Done at` = now (feeds lead/cycle time metrics). The last linked development task
   of an Idea accepted (all its Development Tasks Done / Cancelled) → the Idea → `✅ Done`, comment «accepted by PO: <items>». Done development tasks are what `marketing-monitor` reads next.
Write prose in the user's language; for Russian run `humanizer-ru:humanize` per `code-of-conduct/humanize-ru.md` (PO quotes stay
verbatim).

- **Linked Support Tickets:** when this skill resolves a record that Support Tickets point at, hand each open ticket back to support per `notion-itsm.md` § «Ready to reply» (status + comment with a mention of the assignee, else the ticket creator).

## Guardrails
- Nothing is written, closed or reopened without the PO's confirmation of the triage.
- Do not plan or fix anything here — the next steps are `dev-bug-research`, `dev-plan`,
  `product-answer-questions`. No code, no plan PRs; the only PR is the requirements mirror.
- Never create a duplicate: when unsure whether a remark matches an existing record, show both to the PO.
- Customer names and personal data from screenshots do not go into Ideas or requirements.

If this run opens a requirements mirror PR, run `requirements-mirror.md` § Lifecycle through the
review, merge and Notion status update in this session. Report any unresolved gate in the final handoff.

## What's next — mandatory handoff
Finish with a **"What's next"** block per the `handoff.md` canon:
- **Artifacts:** the final "remark → class → record (full link)" table; closed tasks; the requirements
  PR in `<docs repo>`, if there was one.
- **Send:** bugs — to QA/the developer; new ideas — to the prioritisation queue; the requirements PR — to
  developers for review.
- **Next steps:** bugs → `[skill: dev-bug-research]`; polish and new ideas → `[skill: dev-plan]`
  after the priority is assessed; questions → `[skill: product-answer-questions]`; the requirements PR
  is merged in this session once the checks pass and the bot approves (`requirements-mirror.md` § Lifecycle,
  step 3); if it still waits → `[developer]` / `[PO]` review it; QA Test Case drafts → `[skill: dev-e2e]` (make them runnable) /
  `[QA]` review the case.
  Skills of other plugins (`dev-bug-research`, `dev-plan`, `dev-e2e`) — name them only if that plugin is installed; otherwise
  leave the records in Notion in the status above for `[developer]` / `[QA]`.
- **Needs a human:** priority of new ideas, the requirements PR only if it still waits (`requirements-mirror.md`
  § Lifecycle, step 3), remarks the PO postponed.
