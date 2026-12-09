# Human-readable Russian-language prose — engineering standards

Russian-language prose that a **human reads** in our artifacts must sound as if a human
wrote it, not as if a model generated it. The rule is single; the skills that write prose
(`startup-dev`: `dev-plan`, `dev-bugfix-plan`, `dev-bug-research`, `dev-bugfix-verify`, `dev-respond-review`, `dev-implement`,
`dev-design-with-figma`) point here and do NOT duplicate the details.

## What we humanize
Only **coherent Russian text for a human**:
- plans `plans/*.md` (section bodies) and `plans/<slug>/visual-plan.md`;
- sections we write **into Notion** (root cause in `dev-bug-research`, verdict in `dev-bugfix-verify`);
- the **PR body** and **replies in review threads** (`dev-respond-review`);
- large Russian-language docstrings/comments explaining "why".

## How
Before you **commit / publish / send** an artifact, run its prose through the
`humanizer-ru:humanize` skill (external plugin `ilyautov-plugins`) — it removes bureaucratese, calques and
AI-generation clichés and returns the rewritten text. For a quick self-check without edits — `humanizer-ru:audit`
(returns a list of markers found and a "cleanliness" score); edit if the score is low.

## Boundaries — what NOT to apply it to
`humanizer-ru` works **only with Russian prose**. Do NOT run through it:
- **code, configs, YAML/terraform/Helm, commands, identifiers, paths, URLs** and **machine-readable
  plan headers** (`# Plan:`, `- **Slug:** …`) — the skill excludes code itself, but do not feed it that either;
- **Mermaid blocks** and tables with links (Grafana/Langfuse deeplinks) — there is nothing to humanize, and it is easy
  to break the markup;
- English text — the original `humanizer` is for that.

## Do not lose facts (fact-lock)
The skill does not invent facts, but **re-read after the run**: paths, `file:line`, SHAs, names, numbers,
acceptance criteria and deeplinks must stay **verbatim**. Humanizing changes the *wording*,
not the *content*. If an edit touched a fact — put the fact back as it was.

## Do not inflate
Humanizing is no reason to make things longer. Plans and Notion sections stay **short and scannable**
(bullets where they fit); comment density in code — per `code-quality.md` (no more and no
less than in the surrounding code).

## If the plugin is not in the environment
If `humanizer-ru` is not installed — do not block: write the prose in a human way by hand (without «в
современном мире…», «стоит отметить, что…», «является», bureaucratese and long dashes in place of a thought) and
note in the handoff that the skill was not run. To install: add the marketplace `ilyautov/humanizer-ru`
(Claude Code — `/plugin marketplace add ilyautov/humanizer-ru`, Codex — `codex plugin marketplace add ilyautov/humanizer-ru`) and install the plugin.
