# startup-product

Product skills of **Startup with AI Dev** for founders and product owners. Part of the
[startup-skills](https://github.com/cthtuf/startup-skills) marketplace; requires the base plugin `startup`.

| Skill | What it does |
|---|---|
| `product-start` | Starting point: fills «The Product» and «Vision & Strategy» in Notion through questions, extracts ideas |
| `product-new-idea` | Talks an idea through, checks duplicates and requirements, proposes RICE, files it in Ideas |
| `product-competitors` | Finds competitors on the web, their features and prices, fills Competitive Analysis and a price benchmark |
| `product-custdev` | Analyses a customer interview transcript, files research, CRM, feature requests, questions and ideas |
| `product-team-plan` | Team and resource plan — people and AI agents per stage, company structure, roles, RASCI, gaps |
| `product-resources-plan` | Time, people, infrastructure and services → costs and revenue in three scenarios, money needed and the break-even month (≤ 36 months) |
| `product-review` | Product review and acceptance — sorts remarks into accepted / bug / idea / requirement / question |

The founder's start: `product-start` → `product-new-idea` → `product-competitors` → `product-custdev` (problem interviews, before building) → `product-team-plan` → `product-resources-plan`.
Together they take an idea to a verdict — is it worth doing, with whom, for how much money and when it pays back.

Answering open Product Questions once the product is in development (`product-answer-questions`) is part of
`startup-product-ops`. The recording rules it shares with these skills (answer class, Decision Log, requirement
version, QA case) live in [requirements-mirror.md](requirements-mirror.md) § «Recording an answer».

Where the work continues into development (`startup-dev`) or the running product (`startup-product-ops`), the
skills hand off to those plugins if installed; otherwise they leave the record in Notion in the right status.
Those repositories are private — contact the author for access.

## Install

Install the base plugin `startup` and run its `setup` in a project folder with the link to your duplicate of the
Notion template: it installs `startup-product` and saves the map of your duplicate to `.startup/` of that folder
(`config.md`). One install serves any number of projects — one folder and one duplicate each.
Steps for Claude Code and Codex — the [startup-skills README](https://github.com/cthtuf/startup-skills#install).

## Forking

To fork this repository for your product or sync a fork with upstream — follow [FORKING.md](FORKING.md).

## License

[CC BY-NC 4.0](LICENSE) © Sergey Yarlov ([github.com/cthtuf](https://github.com/cthtuf)).
Use and adapt it for your own startup, share it with credit — «Startup with AI Dev by Sergey Yarlov» with a link
to this repository, and say what you changed. Selling it, or using it in a paid product or course, is not allowed
without the author's permission.
