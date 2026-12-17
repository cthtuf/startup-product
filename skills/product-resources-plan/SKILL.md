---
name: product-resources-plan
description: Resource and financial plan up to break-even — time to MVP and launch, people, infrastructure, third-party services, monthly costs and revenue in three scenarios, the money needed until self-sufficiency and when it comes (max 36 months). Asks the founder for price and assumptions. Activates on «спланируй ресурсы», «сколько нужно денег», «когда окупимся», «финансовый план», «бюджет до самоокупаемости»; "resources plan", "financial plan", "break-even", "runway".
argument-hint: [optional: --currency USD|EUR|RUB …; --refresh to recalculate after changes]
---

# Product: resources and financial plan (to break-even)

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

> **Demo / public install.** Databases missing from `notion-itsm.md` follow `notion-itsm.md` § «Databases absent in this workspace».

The last step of the founder's start: `product-start` (what) → `product-new-idea` (which ideas, in what scope) → `product-competitors` (against whom, for how
much) → `product-custdev` (does anyone need it, at what price) → `product-team-plan` (with whom) → **this skill (with what money and how long)**. It turns the team
plan, the product scope and the price benchmark into: how many months to MVP and to launch, what it costs per
month, when revenue covers costs, and how much money is needed until then — in three scenarios, with every
assumption visible.

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`. Pages and
databases — `notion-itsm.md`.

**The person decides; the agent proposes.** A plan is a model, not a forecast: numbers come from the
founder's answers and from cited sources; nothing is invented to make the model look complete. Nothing is
written before confirmation.

## Step 1 — Read and check the inputs
- The Product (Business Model, Key Features, Product Roadmap MVP / after, Target Audience, Market), Vision &
  Strategy (goals 1 y / 2–3 y).
- Team, Roles and Responsibilities + Roles and Assignments: roles per stage, `Needed from`, `Load`, who is
  vacant, `Performed by` (Human / Agent / Human + Agent).
- Competitive Analysis: the «Price benchmark» block and `Entry price / month` of direct competitors.
- User Research: what interviewed customers said about the problem's cost, current spend and price — it beats
  the benchmark when they disagree. No interviews yet → offer `product-custdev` first; price and growth stay
  explicit assumptions.
- `--refresh` after launch: real price, customers per month, churn and acquisition cost replace the assumptions.
- Ideas (MVP scope by Priority), Service Catalog, SLA.
- Missing input → name it and offer the skill that makes it: no product description → `product-start`; no
  roles → `product-team-plan`; no competitor prices → `product-competitors`. The founder may continue anyway —
  then the gap becomes an explicit assumption.

## Step 2 — Ask for the assumptions
One `AskUserQuestion` round (Codex: `hosts.md` § Questions), 2–4 options each, the recommended one first,
derived from the pages and the benchmark — ask only what the pages do not answer:

| Assumption | Options built from | Why it matters |
|---|---|---|
| Currency and region of costs | the founder's market | salaries and prices |
| Price per customer / month (and model: per seat, per company, usage) | benchmark min / median / max, our position | revenue |
| Customer acquisition: new paying customers per month after launch, growth | market size, channels, B2B/B2C | revenue curve |
| Churn per month | B2B ~1–3 %, B2C ~5–10 % (state as a typical range, not a fact) | revenue curve |
| People cost: salaries or rates per role, or founders unpaid until X | region, role level | biggest cost line |
| Founders' own money / funding already available | — | how much is missing |
| Start date | — | calendar of the plan |

## Step 3 — Estimate resources
- **Time.** MVP scope (Key Features / top Ideas) → rough effort in person-months per area (product, design,
  backend, frontend, infra, QA), divided by the team of the MVP stage; the agents' share reduces routine, not
  approvals. Result: months to MVP, to launch (first paying customer), with a ±range.
- **People.** From the team plan: role × stage × load × monthly cost; vacant roles from the month they are
  needed; part-time as a share.
- **Infrastructure and services.** Hosting / cloud, domain, email, analytics, monitoring, payments (fee %),
  AI APIs and AI-agent subscriptions per seat, design and dev tools, legal and accounting. Prices from public
  pages (link + date), scaled by users per scenario.
- **Go-to-market.** Marketing budget and CAC assumption if the founder gave one; otherwise a line «not
  planned» — never a silent zero.

## Step 4 — Model three scenarios
Pessimistic / base / optimistic differ only in the assumptions that move the result most (timeline, customers
per month, churn, price) — say which. For each, month by month for the first 12 months, then by quarter, until
break-even or 36 months:
- costs (people, infrastructure & services, go-to-market, one-off), revenue (customers × price − payment
  fees), net, cumulative cash;
- **break-even month** — first month revenue ≥ costs and stays so; not reached by month 36 → say so plainly;
- **money needed** — the deepest point of cumulative cash (minus the founders' money) plus a buffer the
  founder chooses (default 3 months of costs);
- unit economics where computable: price, gross margin per customer, CAC (if known), payback per customer.
Do the arithmetic with a script (Python / a spreadsheet formula), not in the head; show totals rounded to
meaningful precision.

Then the **verdict**, from the base and optimistic scenarios — exactly one of:
- **Viable in the base scenario** — break-even within 36 months in the base scenario;
- **Viable only in the optimistic scenario** — break-even within 36 months only there;
- **No break-even within 36 months** — in none of the scenarios.
Add the 3–5 assumptions the verdict depends on most (from the sensitivity in Step 5).

## Step 5 — Draft and confirm
Show:
0. **Verdict** — first line, with the assumptions it depends on.
1. **Bottom line** — per scenario: months to MVP / launch, break-even month, money needed, year-1 costs and
   revenue.
2. **Assumptions** — table: assumption → value → source (founder / benchmark link / typical range) → how
   much it moves the result (sensitivity: ±20 % of it → break-even shifts by N months).
3. **Resources** — people by stage, services list with prices and sources, timeline.
4. **Tables** — monthly / quarterly per scenario.
5. **Risks and levers** — what would make the plan fail; what moves break-even earliest (price, scope, a role
   done by agents, a channel).
Ask once: "Write" / "Edit assumptions" (recalculate) / "Edit text".

## Step 6 — Write
- Company Overview → **Resources & Financial Plan** page: replace its body with the plan (verdict first, then bottom line,
  then assumptions, resources, tables per scenario, risks), header «product-resources-plan <date>». The
  previous version goes into a toggle «Previous plan <date>» — never lost.
- The Product → «Investment Information»: offer (separately confirmed) the money needed and break-even of the
  base scenario with a link to the plan.
- Assumptions the founder could not answer → Product Questions (one per assumption, `Raised by` = founder) so
  they are answered later, not forgotten.

## Guardrails
- Never present the model as a forecast or advice to invest; it is a decision aid with stated assumptions.
  The verdict is the model's conclusion under those assumptions, not a recommendation.
- Never invent salaries, prices or growth: a value without the founder's word or a source is not used — it
  becomes a question.
- No personal data: roles, not named people's salaries.
- Recalculation keeps the previous version.

## What's next — mandatory handoff
Finish with a **"What's next"** block per the `handoff.md` canon:
- **Artifacts:** Resources & Financial Plan (full link), Product Questions for missing assumptions, changes to
  The Product.
- **Send:** to co-founders and advisers — the bottom line and the assumptions (copy-ready text).
- **Next steps by verdict:** viable in the base scenario → verify the riskiest assumptions (Product Questions
  above), share the plan with co-founders or investors `[founder]`, then build; viable only in the optimistic
  scenario → a lever from «Risks and levers» (smaller MVP, an agent instead of a hire, an earlier paid pilot):
  change the scope with `[skill: product-new-idea]` and rerun this skill; no break-even within 36 months → more
  interviews `[skill: product-custdev]` (price and segment are the usual cause), a pivot in
  `[skill: product-start]`, or stop — record go / pivot / stop in the Decision Log `[founder]`.
- **Then:** answer the open assumptions → `[skill: product-answer-questions]`, then
  `product-resources-plan --refresh`; the cheapest lever → `[skill: product-new-idea]` or a scope cut in Ideas
  `[founder]`; prices changed → `[skill: product-competitors]` `--refresh`.
- **Needs a human:** the price, the funding decision, hiring.
