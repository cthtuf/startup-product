# Product Requirements — git mirror in `<docs repo>`

Product Requirements are **written** by the Product Owner in Notion (database in `notion-itsm.md`) and
**mirrored** into `<docs repo>` (`notion-itsm.md` § Scope) so developers, agents and the PR review bot read them from git (no `docs repo` in this workspace → no mirror:
Notion is the only copy, see `notion-itsm.md` § «Databases absent in this workspace»), with
history and review. Every skill that creates, supersedes or deprecates a requirement follows this file.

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

`requirements/README.md` holds the index table (ID → title → status → domain → products); regenerate
it in the same PR.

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
3. Developers review feasibility in the PR; the Product Owner keeps the final say on the wording, which
   is changed in Notion first and re-synced into the PR.
4. **Merge = activation.** After the merge set the Notion record `Status = Active` (and the superseded one
   to `Superseded`) — `dev-implement`/`dev-plan`/`dev-self-review` treat only merged files as binding. A plan
   that lists the REQ in its header cannot merge before this PR: the reviewer bot blocks it (plan merge gate,
   `plans/README.md` of `<docs repo>`), so a plan waiting on a requirement means its `req:` PR is next to merge.
5. Name the PR in the handoff.

**Sync invariant.** A Notion requirement with `Status = Active` has a filled `Mirror PR`, and its file is
on the default branch of `<docs repo>`. Empty `Mirror PR` on an Active record = not synced:
`product-monitor` finds it and opens the missing PR by this flow.

## Norm records (`spec/` in `<docs repo>`)
Format, profiles and lifecycle: `spec/README.md` of `<docs repo>`.
- **New norm.** When the requirement defines observable computed or behavioural rules (a number, a unit,
  a choice rule, a state the user sees), add `proposed` records in `spec/<product>/<domain>/` in the
  **same** `req:` PR: observable behaviour in domain words, with examples and counterexamples, no
  mechanism; `basis: [{req: REQ-n}]`. `dev-plan` checks them against the code and activates them.
- **New version of a requirement.** List the records whose `basis` cites the superseded REQ
  (`grep -rnw "req: REQ-<old>" spec/`, whole words: `REQ-2` is not `REQ-24`) in the PR body under
  **«Norm records to review»**, with their status and the services that bind them (the `records` of the REQ's
  row in `spec/<product>/matrix.<service>.json`). The PR does not edit them: an `active` record's `definition` changes only by a human decision,
  as a superseding record.
- Run `spec-check norm --docs .` (`tools/spec-check` of `<docs repo>`) before pushing; CI runs it too.

Never edit `requirements/` or `spec/` by hand outside this flow, and never edit an active file's MUST text
in place — supersede it.
