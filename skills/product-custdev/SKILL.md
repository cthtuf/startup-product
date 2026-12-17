---
name: product-custdev
description: Analyse a customer development interview from its transcript and, after confirmation, file research, CRM, feature requests, questions and ideas in Notion. Does not transcribe audio. Activates on «разбери кастдев», «итоги интервью с клиентом», «кастдев → Notion»; "custdev", "customer interview".
argument-hint: <transcript file | Notion meeting note link> [interview goal / hypotheses]
---

# Product: customer development interview

> **Secrets.** Keep secret values out of tool output and chat. A confirmed exposure requires an
> **Incidents** record with `Type = Security` in the project's mapped Notion database. Follow
> [Secret handling and exposure](../../secret-handling.md) before further work.

> **Language.** Talk to the user in the user's language: questions, options, drafts, text written to Notion / PRs and the "What's next" block. Section and field names quoted in this file are canonical; render them in the user's language unless they are database properties or values.

> **Project config.** `notion-itsm.md` and `extensions.md` below are this project's files, in the folder the session's `project config:` line names — `.startup/` of the project folder, written by `/<base>:setup` (`config.md` § Session line: no new search, each file read once per session; no such line → `config.md` § Lookup, plugin root). No map → stop before touching Notion and send the person to `/<base>:setup`. IDs come only from the map, never from a search by name.

A custdev conversation holds more than its notes: how the customer works today, what hurts and what it costs,
who buys and how, what we promised. This skill turns one transcript into linked records so the evidence reaches
ranking (`product-monitor`), answers (`product-answer-questions`), the deal (CRM) and the next meeting.

What to read when reasoning — `notion-itsm.md` § «Reading map by role», row `product-*`.

**Product Tasks.** When a decision needs work before it can be made (research, numbers, interviews, a competitor check), propose a Product Task (`Idea`, `Product Questions`, `Assign` = PO, `Deadline`) instead of guessing; its `Result` later goes into the Answer or the Idea.

**The PO decides; the agent extracts, checks and drafts.** Nothing is written before the PO confirms the plan
(Step 6). Databases and pages — `notion-itsm.md`: User Research, Clients (CRM), Feature Requests, Product
Questions, Ideas, Product Requirements, Decision Log, § Reference pages (name directory, official facts). Fetch
each data source before the first write: options may have changed. Report layout — `references/report.md`.

**Language.** Everything the skill writes — chat messages, questions, the plan, Notion records, comments, the
report's headings and labels — is in the content language from `notion-itsm.md` § Scope (`Content language`);
no such key → English. Labels quoted in this file («[?]», «paraphrase», «not discussed», fact statuses) are
written in that language too. Database property and option names are used exactly as the schema has them.

## Step 1 — Input
- Local file (`.txt`, `.md`, `.vtt`, `.srt`, `.docx`) → read it; a Notion meeting note → `notion-fetch` with
  `include_transcript: true`; pasted text → as is.
- **Audio or video** (`.mp3`, `.m4a`, `.wav`, `.ogg`, `.webm`, `.mp4`) → do not transcribe. Ask once for a
  transcript (Notion AI Meeting Notes or any transcription service) and stop.

## Step 2 — Context (one question, only what the transcript does not say)
Ask once via `AskUserQuestion` (Codex: `hosts.md` § Questions):
- who was interviewed: **potential** or **existing** customer, role, kind of company; the CRM card if it exists;
- date; who from our side and in which role (lead, demo, technical questions);
- what we wanted to learn — hypotheses or questions (optional).

## Step 3 — Read the transcript honestly
Automatic transcripts garble names, numbers and terms. These rules come before any analysis:
1. **Proper names** — partners, companies, people, brands, products — are checked against the product's **name
   directory** (§ Reference pages). A match → the directory spelling. Not in the directory and unclear in the
   transcript → keep it as heard with **[?]**; never correct it by guessing the meaning. Each [?] goes to «To
   clarify» and to the plan as a proposed directory row (the PO confirms the spelling).
2. **Every fact gets a status**: **customer** (the respondent said it), **us** (our side said it, the respondent
   did not confirm), **unclear** (the transcript is unclear), **inference** (the agent's interpretation).
   Numbers, dates, deadlines and budgets — always with the status and the time code. The speaker comes from the
   speaker labels; with no labels, decide by context and say «by context».
3. **Quotes** are verbatim, with a time code (`[hh:mm:ss]`). A phrase restored by meaning is marked
   **«paraphrase»** and is never formatted as a quote. No time codes in the transcript → quote verbatim and say
   «no time code».
4. **Unclear** and **inference** facts never go to Key Findings as facts; they go to «To clarify» with the
   question that would settle them.

## Step 4 — Extract (sections of `references/report.md`)
- **Context:** current process, tools, who does the work, volumes.
- **Pains in money:** for each pain — frequency, cost (downtime, repair, fine, overpayment), owner of the problem,
  what they already tried. Every empty field becomes a question for the next meeting.
- **Buying process:** decision maker and budget holder, budget cycle, how they bought something similar
  (systems and vendors they named), procurement procedure, whether a national software registry listing is
  required. Not discussed → a row «not found out» and a question.
- **What we said:** our claims about the product, pilots and numbers, and promises to the customer. Each is
  checked against the **official facts** page (§ Reference pages): matches / differs (how) / not on the page
  («not confirmed»). Empty page → «not checked: the official facts page is empty».
- **Access and risks:** counterparty check before documents and platform access (needed? done?), information
  security requirements (closed perimeter, where data is stored), self-service access to the product or only to
  a project we prepared. Not discussed → «not found out» and a question.
- **Requests, objections, hypotheses, blank spots:** requests in the customer's words; objections, competitors
  and workarounds; each hypothesis confirmed / refuted / not checked, with the fact behind it.
- **Partner topics:** a need that overlaps a partner's product (the partner comes from the directory or the CRM
  `Channel` / `Partner`) is marked **«partner topic: <partner>»**.
- **Team on the call:** time split (questions / demo / discussion, minutes), share of speech us / customer (from
  time codes or word count — say which), who led which part. Then «what worked» / «what went wrong» and the
  score table (see the report). Figures without time codes are marked «estimate».
- **Product fit:** need → importance for the customer → what the product has → fit (✅ / 🟡 / ❌).
- **Next meeting:** date (if agreed), participants by role, questions grouped by role (only open items: empty
  money fields, «not found out», [?], blank spots), the CRM card link.

- **Before the MVP (problem interview, nothing to show yet):** a verdict for this interview — problem
  *confirmed* / *weak* / *not confirmed* — with the quote it rests on; today's workaround and what it costs; price
  signals (what they pay now, what they would pay, who decides the budget). Never count politeness («sounds
  useful») as confirmation — only past behaviour and money spent count. With 5+ problem interviews in User
  Research, add a short tally to the handoff: how many confirmed, the price range heard.

## Step 5 — Check against what exists (read-only)
- **Ideas** (all statuses incl. Rejected — say why it was rejected), **Feature Requests**, active **Product
  Requirements**, open **Product Questions**, **Decision Log**, earlier **User Research** of the same segment,
  the customer's **CRM** card.
- Classify each finding:

| Finding | Where it goes |
|---|---|
| Explicit request, a matching Feature Request exists | link it to the research (adds demand) |
| Explicit request, nothing matches | new **Feature Request** |
| Need that matches an existing Idea (even worded differently) | **no new Idea**: link the research to it (`Related User Research`; the `Interviews` rollup counts the sources) and comment with the quote |
| Need that no Idea covers | proposed new **Idea** (RICE below) |
| Blank spot: requirements and ideas do not say how the product behaves | **Product Question** |
| Contradicts an active requirement or decision | **Product Question** (`Gap in = Requirement`), stating «contradicts REQ-n» |
| Partner topic | the Idea or request is marked, plus a **Product Question** «border with <partner>: do we complement or compete?» — unless one is already open |
| Context, money, buying, access, team | the User Research body and the CRM card, nowhere else |

**RICE** (Ideas): Reach — share of the product's target organisations (the segment, not users); state the base
in the reason line. Impact — the schema's 0.25–3 scale. Confidence — **not above 30 %** while the evidence is
one interview; an existing Idea's Confidence is revisited by `product-monitor`, not here. Estimated Effort —
agent sessions (the schema's scale); a rough person-weeks figure may follow in the reason line.
Priority is the founder's manual override — never set it; the ranking is the `Calculated Priority Index` formula.

## Step 6 — Plan for confirmation
Show in chat, write nothing yet:
- **User Research** — title, Key Findings (3–5 lines, **customer** facts only), Business Impact with a reason;
- **CRM** — the card to create or update: stage, channel / partner, next step, next contact date, counterparty
  check; contacts' names and positions (only here, never in other records);
- **Feature Requests**, **Product Questions** (incl. partner borders), **Ideas** — new and linked existing;
- **Name directory** — proposed rows for [?] names (spelling to confirm);
- **To clarify** and the next-meeting questions.

Ask once: write / I will correct. Apply the PO's edits literally.

## Step 7 — Write
Order: research → CRM → the rest, one `notion-create-pages` call per database (`allow_async: false`, the URLs
are needed for links). Do not pass `template_id` — write the body.
1. **User Research:** `Title` = «Custdev: <role, kind of company> — <date>» (in the content language), `Type` =
   Interview, `Status` = Analysis while «To clarify» is not empty, else Completed; `Date`, `Respondent` (role and
   kind of company), `Target Audience`, `Key Findings`, `Business Impact`, `Source`, `Assigned To` = the PO,
   `Client` = the CRM card. Body — `references/report.md`.
2. **CRM** (Clients): create or update `Company`, `Deal stage`, `Channel`, `Partner`, `Client contact`,
   `Contact title`, `Last contact` = the interview date, `Last contact outcome` (one line),
   `Next step`, `Next contact`, `Our owner`, `Counterparty check`, `User Research`.
3. **Feature Requests:** `Feature Title`, `Describe Your Request` (customer's words), `Status` = New,
   `Date Requested`, `Category`, `Business Value`, `User Research`. Existing → link + a comment «one more request».
4. **Product Questions:** `Question`, `Status` = Open, `Source` = Customer, `Raised by` = «custdev <date>,
   <role>», `Gap in`, `Ideas` / `Requirements`, `Decision owner` = the PO, `User Research`.
5. **Ideas:** new ones as in `product-new-idea` Step 5.1 with the RICE above, `Related User Research`,
   `Feature Requests`; existing ones → `Related User Research` + a comment with the quote and time code.
6. **Name directory:** only the rows the PO confirmed.

## Personal data
Names, phones, e-mails and messengers of people live **only** in the CRM card and the name directory (both with
restricted access). User Research, Ideas, Feature Requests and Product Questions describe people by role and
company type; quotes are stripped of names. The company name stays out of User Research titles and Key
Findings; it is in the CRM card the research links to. The transcript is never copied into Notion as a whole.

## Guardrails
- Never write before confirmation; never set an Idea's Priority or change existing records' fields other than
  relations — only links and comments (CRM card fields are the exception: this skill maintains them).
- One interview is one data point: say «one respondent» next to every conclusion drawn from it.
- Nothing is planned or estimated in detail here — that is `dev-plan`.

## Handoff — "What's next" (`handoff.md`)
End with the handoff block per `handoff.md`, in the content language:
- **Artifacts:** User Research, the CRM card, created and linked Feature Requests, Product Questions, Ideas — a
  table with links; rows added to the name directory.
- **Send:** the next-meeting questions to whoever leads it; the research link to the PO if someone else ran it.
- **Before the MVP:** with enough confirmed interviews → `[skill: product-team-plan]` and
  `[skill: product-resources-plan]` (it takes the price signals from User Research); mostly *not confirmed* → back to
  The Product with `[skill: product-start]` — change the problem or the audience before building.
- **Next steps:** `[you]` the next meeting with these questions; `[skill: product-answer-questions]` — the
  questions, incl. partner borders; `[skill: product-monitor]` counts demand and `Interviews` in ranking (without it — `[PO]` re-ranks by hand);
  `[you]` fill in the official facts page if the check could not run.
- **Needs a human:** answers to the questions, Idea priority, spelling of [?] names.
