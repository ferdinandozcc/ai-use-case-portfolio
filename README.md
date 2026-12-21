# Shared AI use-case portfolio

<a href="https://ferdinandozcc.github.io/ai-use-case-portfolio/"><img src="docs/header.gif" alt="A short tour of the portfolio: scoring, reuse across countries, maturity by country and the forum pack" width="100%"></a>

When a group with several business units and countries wants one AI strategy, finding ideas is the easy part. The hard part is deciding with the same criteria everywhere. This demo shows how I would organise that.

**[▶ Open the live demo](https://ferdinandozcc.github.io/ai-use-case-portfolio/)** · no install · Aurora Health Group does not exist, and every unit, score and KPI is fictional

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/scorecard-dark.svg"><img src="docs/readme/scorecard-light.svg" alt="18 AI use cases, one list, from 6 business units in 5 countries. 6 criteria, scored 1 to 5, move the weights and the list re-sorts. 6 ideas proposed by several units, built once, then adapted for the rest. 4 high risk under the EU AI Act, sent to governance review before any pilot." width="100%"></picture>

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img src="docs/readme/flow-light.svg" alt="From an idea to a decision at the forum. An idea (any unit proposes it, in the same form), Six scores (value, feasibility, reuse, scale, data and risk), Fixed rules (high risk goes to governance, weak data waits), Reuse (the same idea in several units is built once), Forum pack (decisions requested, only with figures from the data)." width="100%"></picture>

## Use it for your group

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/adapt-dark.svg"><img src="docs/readme/adapt-light.svg" alt="Your units. Business units, countries and use cases sit inside the page as plain data anyone can read and change. Your weights. Six weights on screen. Change what matters most and see what moves, before anyone argues a case. Your rules. Recommendations follow fixed, explainable rules, so two countries get the same answer for the same case. Your playbook. Four maturity levels by country, each with what to do next, from exploring to leading for the group." width="100%"></picture>

## Try it

Open `docs/index.html` in a browser. The data lives inside the file, so anyone can read it and change it.

## The detail

<details><summary><b>What it does</b></summary>

- **Portfolio and scoring.** Every use case is scored from 1 to 5 on value, feasibility, reuse, scalability, data readiness and risk. The weights are adjustable and the portfolio re-sorts instantly.
- **Fixed, explainable recommendation rules.** A high-risk tier under the EU AI Act sends the case to AI Governance review. Weak data readiness means preparing the data before any pilot. A use case with a KPI off target is not scaled until it is fixed.
- **Reuse.** When several units propose the same thing, it is built once with the most mature unit and adapted for the rest.
- **Maturity by country.** Four levels based on data, team, governance and use cases in production, and the playbook that fits each level.
- **KPI tracking.** Target against actual, deviations and data that has not arrived.
- **Leadership forum pack.** Agenda, decisions requested, cases for AI Governance, KPIs and open agreements, generated from the data with no figures that are not in it.

</details>

<details><summary><b>How it is built</b></summary>

One HTML page with plain JavaScript, no dependencies or server, published with GitHub Pages from the `docs` folder. The data lives inside the file so anyone can read it and change it. CI runs `python tools/check_page.py`, which fails if a file the page points at is missing, if the link preview is missing, if an inline script doesn't parse or if the page stops saying its data is fictional. The images in this file are drawn by `tools/readme_art.py` from the data inside the page, with a check in CI.

</details>

Aurora Health Group does not exist. Business units, use cases, scores and KPIs are fictional. The method is the point.

Built by [Ferdinando Zanardi](https://www.linkedin.com/in/ferdinandozanardi).
