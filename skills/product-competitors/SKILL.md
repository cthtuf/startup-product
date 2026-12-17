---
name: product-competitors
description: Find and analyse the product's competitors on the web — who they are, what they offer, how they price it — and, after confirmation, fill Competitive Analysis. Gives product-resources-plan its price benchmark. Activates on «найди конкурентов», «анализ конкурентов», «сколько берут конкуренты», «обнови конкурентов»; "find competitors", "competitive analysis", "competitor pricing".
argument-hint: [optional: competitor names or URLs to include; --refresh to re-check prices of existing records]
---

# Product: competitors and their prices

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

> **Demo / public install.** Databases missing from `notion-itsm.md` follow `notion-itsm.md` § «Databases absent in this workspace».

After `product-start` and `product-new-idea` the founder knows *what* to build. This skill answers *against whom* and *for how much*:
who already solves the same problem, how they position themselves, and what customers pay them. The price
range it finds is the input `product-resources-plan` needs to set a subscription price and estimate payback.
Run it again whenever the market moves (`--refresh`).

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`. Databases —
`notion-itsm.md`.

**The person decides; the agent proposes.** Nothing is written before confirmation. Every price and claim has
a source link; what could not be found is written as unknown, never estimated silently.

## Step 1 — Read
- The Product (Problem, Target Audience, Solution, Key Features, Competitive Advantages, Business Model) and
  Vision & Strategy. Empty → say so and offer `product-start` first: without the problem and the audience the
  search returns noise.
- Competitive Analysis — existing records (match by name and website, never duplicate).
- Ideas and User Research — competitor names customers mentioned.

## Step 2 — Search
Web search, several angles (the problem in the users' words, the solution category, "alternatives to <known
competitor>", local market terms in the content language). Collect 5–12 candidates and sort them:
- **Direct** — same problem, same audience;
- **Indirect** — same problem, different way (spreadsheets, agencies, a general tool);
- **Substitute** — what customers do today instead (manual work, in-house).

For each direct and the strongest indirect ones open the site and the pricing page: what it is, key features,
who it targets, plans and prices (currency, per seat / per month / per usage, free tier, annual discount),
strengths and weaknesses against our Key Features. Price not public → `on request` and note what signals the
level (enterprise sales, "contact us").

## Step 3 — Draft and confirm
Show:
1. **Map** — table: competitor → type → audience → key features → entry price / month → price model → source.
2. **Price benchmark** — the range of entry and typical plans of direct competitors (min / median / max in one
   currency, conversion rate and date stated), and where our product could sit (budget / mid / premium) with a
   reason from our Competitive Advantages.
3. **Gaps** — what nobody covers well (a candidate advantage) and where we are behind (a risk).

Ask once: "Write" / "Edit" / "Drop some". Never write a competitor the founder rejected.

## Step 4 — Write
- Competitive Analysis, one record per confirmed competitor: `Competitor`, `Website`, `Key Features`,
  `Strengths`, `Weaknesses`, `Price Point` (Budget / Mid-range / Premium / Enterprise / Freemium), `Pricing`
  (plans and prices as found), `Entry price / month` (number, in the plan's currency stated in `Pricing`),
  `Pricing source` (the pricing page URL), `Last Updated` = today. Existing record → update only changed fields
  and leave a comment «checked <date>: <what changed>».
- The Product → «Competitive Advantages»: offer (separately confirmed) to add the gaps found in Step 3.
- Price benchmark → a short block on the Competitive Analysis page top «Price benchmark (<date>)», the one
  `product-resources-plan` reads.

## Guardrails
- No price without a source; no invented market share — leave `Market Share %` empty unless a source states it.
- Public information only: no logins, no trials signed up for, no personal data of competitors' staff.
- Never delete records; a competitor that closed → comment and `Last Updated`, the founder decides.

## What's next — mandatory handoff
Finish with a **"What's next"** block per the `handoff.md` canon:
- **Artifacts:** Competitive Analysis (full link), the price benchmark, changes to The Product.
- **Send:** to whoever owns marketing and sales — the map and the gaps.
- **Next steps:** check the problem and the price with 5–10 potential customers, each interview transcript →
  `[skill: product-custdev]`; who is needed to build it → `[skill: product-team-plan]`; what it costs and when it pays
  back → `[skill: product-resources-plan]` (it uses the benchmark); an advantage worth building →
  `[skill: product-new-idea]`.
- **Needs a human:** prices «on request» — ask the vendor or a customer who knows; the positioning choice.
