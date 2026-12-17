---
name: product-team-plan
description: Team and resource plan for the product (people and AI agents) — roles per stage, company structure, Roles and Assignments, RASCI and gaps. Activates on «спланируй команду», «какие нужны роли», «заполни RASCI», «структура компании»; "team plan", "fill RASCI".
argument-hint: "[optional: --stage MVP|Launch|Growth|Scale] — without an argument: all stages, focus on the nearest"
---

# Product: team plan (people + agents per stage)

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

After `product-start` and `product-new-idea` the founder knows *what* to build. This skill answers *with whom*: which roles the
product needs, at which stage, what each one does and must know, and which part of it the agent skills of
this plugin take over. The result is the Team, Roles and Responsibilities page filled from the product, not
from the generic template, and a clear list of gaps — the founder's resource plan.

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`, plus Company
Overview (The Product, Vision & Strategy, Team, Roles and Responsibilities). Databases — `notion-itsm.md`.

**The person decides; the agent proposes.** Nothing is written before confirmation. Salaries, hiring
budgets and named candidates are never invented.

## Step 1 — Read
- The Product and Vision & Strategy. Empty or mostly "to be found out" → say so and offer `product-start`
  first; a plan on an empty description is a guess.
- Ideas (open, by Priority), Service Catalog, SLA (what was promised), Support / Infra shifts if any.
- Roles and Assignments, Responsibilities (RASCI), the Company Structure diagram — what already exists.
- Notion users (who is on the team now).

## Step 2 — Profile the product
Derive, then confirm in one `AskUserQuestion` round (Codex: `hosts.md` § Questions) only what the pages do
not say — each with 2–4 options, the recommended one first:

| Dimension | Options | Drives |
|---|---|---|
| Delivery | SaaS / on-premise / both / open-source | infra, release, support roles; on-prem → deployment & customer-site support |
| Market | B2B / B2C / B2G | sales vs. marketing weight, account management, tenders |
| Users | tens / thousands / millions | support load, SRE, analytics |
| Openness | closed (invite / contract) / open signup | onboarding, abuse, support channels |
| Data & compliance | none / personal data / regulated (finance, health, gov) | security & compliance roles, DPO |
| Availability | business hours / 24×7 | shifts (infra, support) |
| Stage now | idea / MVP / launched / growing | which stage the plan starts from |
| Team now | solo / 2–5 / more | how many hats one person wears |

## Step 3 — Propose roles
Start from the template roles (Company Structure + Roles and Assignments) and keep only what the profile
needs; add a missing one only with a reason. Per role:
- `Department`, `Role Level`, `Needed from` (MVP / Launch / Growth / Scale), `Load` at that stage;
- `Responsibilities` — 3–6 lines tied to this product ("answer customers of on-prem installations…"), not
  generic;
- `Required Skills` — qualification: hard skills, domain knowledge, seniority; what can be learned on the job;
- `Performed by` and `Agent skills` — which plugin skills / monitors carry the routine of the role
  (`support-triage`, `support-monitor`, `infra-monitor`, `infra-incident`, `dev-plan`, `dev-implement`,
  `product-monitor`, `marketing-monitor`, `security-monitor`, `handle-meeting-notes` …; name the plugin of each
  in the table by its installed name — `<base>`, `<base>-product`, `<base>-product-ops`, `<base>-dev` or
  `<base>-ops` (`config.md` § Plugin names), and what stays
  human: approvals, prod changes, customer promises, hiring, money. `Agent` alone only for roles whose
  work is fully routine and reversible; everything else is `Human + Agent`. Approval and accountability
  are always a person.
- Merge for small teams: "at MVP: CTO = Tech Lead = DevOps" — one person, several roles, by the template
  rule (subordinate roles are assigned to their head while there is nobody else).

## Step 4 — RASCI
Keep only Responsibilities rows for work this product really does at the planned stage (deploy, incident,
release acceptance, customer reply, content publication, access grant…); add missing ones with a reason.
Fill R/A/S/C/I with **roles**, not people; exactly one `Accountable`, and it is a role with a person.
Rows whose `Responsible` role is `Agent`-performed keep a human `Accountable`.

## Step 5 — Draft and confirm
Show:
1. **Profile** — the confirmed dimensions in one block.
2. **Roles table** — role → stage → load → performed by → agent skills → who now (person / vacant) →
   short responsibilities and skills.
3. **Structure** — the mermaid diagram (template style: subgraphs by department, same colours), only the
   roles of the plan; vacant roles dashed.
4. **RASCI** — task → R / A / S / C / I.
5. **Gaps** — per stage: vacant human roles, overloaded people (more than one full-time role), rows with no
   Accountable person. Offer a Product Task per gap the founder must act on (hire, find a contractor,
   decide) — `Assign` = founder, `Deadline` by the stage.

Ask once: "Write" / "Edit". Changes to already filled roles or RASCI rows are listed separately and
confirmed separately — others may rely on them.

## Step 6 — Write
- Roles and Assignments: create / update the roles of the plan; `Status` = `Vacant` / `Filled Part-time` /
  `Filled Full-time` / `Covered` (held by someone else's role); roles the profile drops → `On Hold`, never
  deleted.
- Responsibilities: rows and their role relations.
- Team, Roles and Responsibilities page: replace the Company Structure mermaid with the new diagram; add
  below it "Team plan (product-team-plan <date>)": profile, gaps per stage, links to the Product Tasks.
- Product Tasks for the confirmed gaps.

## Guardrails
- Never assign a person without the founder naming them; never invent salaries, budgets or candidates.
- Never make an agent Accountable; never mark a role `Agent` if it approves, spends money, changes prod or
  speaks for the company.
- Never delete roles or RASCI rows — `On Hold` / a separate confirmation.
- No personal data beyond the Notion user link.

## What's next — mandatory handoff
Finish with a **"What's next"** block per the `handoff.md` canon:
- **Artifacts:** the Team, Roles and Responsibilities page (full link), the roles table, RASCI, Product
  Tasks for the gaps.
- **Send:** to people — their roles and RASCI rows (via @ in Notion).
- **Next steps:** what this team and the product cost and when they pay back → `[skill: product-resources-plan]`
  (no competitor prices yet → `[skill: product-competitors]` first); close the nearest stage's gaps `[founder]`; enable the roles' agent skills —
  monitors via `setup` `[you]`; new ideas → `[skill: product-new-idea]`; technical launch →
  the recipe skill from `extensions.md` § Recipes, if there is one (otherwise `[developer]`).
  Skills of other plugins (the technical-launch recipe and the monitors) — name them only if that plugin is installed (the recipe — only if its `extensions.md` has it); otherwise
  the roles' agent skills stay a plan on the team page and the technical launch is `[developer]`'s.
- **Needs a human:** hiring and assignments, who is Accountable; the budget is planned in `product-resources-plan`.
