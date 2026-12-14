# Product Requirements — git mirror in `<docs repo>`

Product Requirements are **written** by the Product Owner in Notion (database in `notion-itsm.md`) and
**mirrored** into `<docs repo>` (`notion-itsm.md` § Scope) so developers, agents and the PR review bot read them from git (no `docs repo` in this workspace → no mirror:
Notion is the only copy, see `notion-itsm.md` § «Databases absent in this workspace»), with
history and review. Every skill that creates, supersedes or deprecates a requirement follows this file.

## Recording an answer: class, decision, requirement

One procedure for every skill that turns a person's answer into product knowledge (`product-new-idea`,
`product-custdev`, `product-review`, `product-answer-questions`). Nothing is written
before the decision maker confirmed the answer in this session.

**Class** — propose it; the person can override it:
- **Clarification** (Answer) — explains the existing intent, changes nothing for future work → the answer only.
- **Decision** — changes or fixes how the product behaves for all future work → also a Decision Log entry.
- **Requirement change** — adds a binding rule or changes an Active one → also a requirement record.

**Write, in this order:**
1. **Decision Log** (Decision): title = the decision in one line; Status Approved; Date today; Decision
   Maker(s) = the person who decided; Category; body — context, the chosen option, rejected alternatives and
   why. Link `Product Questions` to the question, if there is one.
2. **Product Requirements** (Requirement change):
   - new rule → new record, `Status = Proposed`, Statement in MUST form, Rationale, Domain, `Services` (empty =
     whole product), `Decisions` = the entry from 1, `Questions` = the question, if any;
   - change of an Active rule → **new record** with `Supersedes` = the old one; the old one becomes
     `Superseded` after the mirror PR is merged. Never rewrite an Active requirement in place — plans and PRs
     cite its ID.
   Show the exact Statement text before creating it. Open the mirror PR in `<docs repo>` per this file — one PR
   for all requirement changes of a session is fine; the skill sees it through to the merge (§ Lifecycle, step
   3), and the requirement becomes Active when it is merged. In the
   same flow: `Mirror PR` on every record the PR adds or flips; `proposed` norm records in the same PR when the
   answer defines observable computed or behavioural rules (§ Norm records); on a new version, the norm records
   whose `basis` cites the superseded REQ go into the PR body under «Norm records to review».
3. **QA Test Case** — for each new requirement with empty `Verified by`, at creation and again when it becomes
   Active: `Status = Draft`, the scenario in words (preconditions, steps, expected result citing the
   Statement), linked via `Verified by`. Shown together with the Statement; `dev-e2e` later
   makes it runnable.

If the person is not the PO, the requirement becomes Active only after the PO approves the mirror PR — say so
in the handoff.

## Layout
`requirements/<product>/REQ-<n>.md` — one file per requirement (`<product>` = `all` for
platform-wide ones, otherwise the fork/product slug from `components.md`). One file per requirement keeps
diffs and supersede chains clean; a requirement that applies to several products lives under `all/` and
lists them in `products`.

```markdown
---
id: REQ-12
title: Billing refusal is informative
status: active            # proposed | active | superseded | deprecated
domain: Billing & limits
products: [all]
owner: <name>
notion: <full Notion page url>
decisions: [<Decision Log page url>]
supersedes: REQ-7         # optional
superseded_by:            # filled when a newer version lands
verified_by: [<repo>/e2e/cases/<case>.yaml]   # optional
---

**MUST:** <Statement from Notion, verbatim>

**Why:** <Rationale>
```

## Lifecycle = PR
1. The skill creates or updates the Notion record (`Status = Proposed`) and opens a PR in `<docs repo>`
   on branch `req/<REQ-n>-<kebab-title>`:
   - new requirement → new file, `status: active`;
   - change → new file with `supersedes`, and the old file flipped to `status: superseded` +
     `superseded_by` in the **same** PR;
   - deprecation → the file flipped to `status: deprecated`.
   PR title `req: REQ-n <title>`; body: the Notion link, the decision link, the question that caused it,
   and "What this changes for development" (one line on which code/plans are affected).
2. **Right after opening the PR, put its URL into the record's `Mirror PR` property** (each record the PR
   adds or flips). The skill that opens the PR fills it; nobody ticks it by hand.
3. **See the PR through to the merge, in the same session.** Follow `handoff.md` § Own the PR through review and the requirement-specific gates below:
   - **Wait for the review.** The PR's checks and the review of its **current head commit** by the review bot
     (`notion-itsm.md` § Scope `review bot`; none → the reviews the repository requires). GitHub:
     `gh pr checks <n> -R <docs repo> --watch`, then `gh pr view <n> -R <docs repo> --json
     reviewDecision,mergeStateStatus,reviews,comments`; Forgejo: `forge` of the dev or product-ops plugin when
     installed, else the PR's page. Look every minute or two, up to 30 minutes; tell the person once what you
     wait for.
   - **Comments or changes requested** → process actionable feedback with `dev-respond-review` in caller mode
     (or its equivalent in `handoff.md` when the dev plugin is absent). The wording or meaning of the rule is the
     Product Owner's: ask in this session (or name who decides), change the Statement in Notion first, then
     re-sync the file. Form (front matter, layout, norm records, «Norm records to review», a failing
     `spec-check`) → fix it in the PR. A remark you disagree with → reply in the PR with the reason. Repeat the wait on each new head. At most 3 rounds; then stop and hand the open points to a human.
   - **Merge** when all hold: the checks passed; the review bot approved the head commit (or
     `reviewDecision = APPROVED`); no change request of a person is open; the PR is mergeable; the PO approved
     the rule — the person in this session is the PO, or the PO approved the PR (§ Recording an answer).
     `gh pr merge <n> -R <docs repo> --merge --delete-branch` (Forgejo: `forge`; without it the person merges on
     the PR page). Never merge over a failing check or an open change request, never with admin rights.
   - **No verdict within the wait** (the bot is silent, a person must review, the PO has not approved) → do not
     merge; say the PR waits and for whom. `product-monitor` sees it through on its next pass (its
     requirements sync step).
4. **Merge = activation.** Right after the merge set the Notion record `Status = Active` (and the superseded
   one to `Superseded`) — `dev-implement`/`dev-plan`/`dev-self-review` treat only merged files as binding. A plan
   that lists the REQ in its header cannot merge before this PR: the reviewer bot blocks it (plan merge gate,
   `plans/README.md` of `<docs repo>`), so a plan waiting on a requirement means its `req:` PR is next to merge.
5. Name the PR and its outcome in the handoff: merged (and the records activated), or waiting — for whom.

**Sync invariant.** A Notion requirement with `Status = Active` has a filled `Mirror PR`, and its file is
on the default branch of `<docs repo>`. Empty `Mirror PR` on an Active record = not synced:
`product-monitor` finds it and opens the missing PR by this flow.

## Consolidate equivalent requirements

Start from the active records in scope. Before changing them, show the PO the replacement statement and
a mapping from each predecessor to the replacement clause and affected checks. Preserve identifiers and
history. Require explicit PO agreement if the new wording changes applicability, limits or exceptions.

Create the replacement in Notion as Proposed. In one docs PR add the replacement and mark every
predecessor superseded with its `superseded_by` pointing at the new REQ. Preserve reciprocal traceability
using the schema the target docs repo and Notion currently support. If the repo only accepts a single
`supersedes` value, do not switch it to a list speculatively. Verify whether multiple forward links and
a complete predecessor mapping are supported by the validator, using the PR and the Notion record to
retain the full mapping. If the validator requires reciprocal links that cannot express the group, stop
and report the schema dependency before opening the compaction PR.

Check the reviewer consumes only active requirements. Audit downstream references, including pending
plan headers, norm basis, QA cases and test selectors. Include the migration map in the PR, migrate
references that are required at merge, and preserve historical IDs in merged plans and test evidence.
Follow Lifecycle through review and merge. After verifying the docs merge, activate the replacement
in Notion and mark all predecessors Superseded. If interrupted, reconcile these statuses from the
merged PR on the next run.

## Norm records (`spec/` in `<docs repo>`)
Format, profiles and lifecycle: `spec/README.md` of `<docs repo>`.
- **New norm.** When the requirement defines observable computed or behavioural rules (a number, a unit,
  a choice rule, a state the user sees), add `proposed` records in `spec/<product>/<domain>/` in the
  **same** `req:` PR: observable behaviour in domain words, with examples and counterexamples, no
  mechanism; `basis: [{req: REQ-n}]`. `dev-plan` checks them against the code and activates them.
- **New version of a requirement.** List the records whose `basis` cites the superseded REQ
  (`grep -rnw "req: REQ-<old>" spec/`, whole words: `REQ-2` is not `REQ-24`) in the PR body under
  **«Norm records to review»**, with their status and the services that bind them (the `records` of the REQ's
  row in each bound service's `spec/matrix.json` — services whose `spec-binding.yaml` names this docs repo; the matrix
  lives in the service repo). The PR does not edit them: an `active` record's `definition` changes only by a human decision,
  as a superseding record.
- Run `spec-check norm --docs .` (`tools/spec-check` of `<docs repo>`) before pushing; CI runs it too.

Never edit `requirements/` or `spec/` by hand outside this flow, and never edit an active file's MUST text
in place — supersede it.
