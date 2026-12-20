<a href="https://ferdinandozcc.github.io/ai-use-case-portfolio/"><img src="docs/header.gif" alt="A short tour of the portfolio: scoring, reuse across countries, maturity by country and the forum pack" width="100%"></a>

# Shared AI use-case portfolio

**Live demo:** https://ferdinandozcc.github.io/ai-use-case-portfolio/

When a group with several business units and countries wants one AI strategy, finding ideas is the easy part. The hard part is deciding, with the same criteria everywhere, what to scale, what to reuse, what needs its data prepared first and what has to go through governance before it touches a customer. This demo shows how I would organise that.

## What it does

- **Portfolio and scoring.** Every use case is scored from 1 to 5 on value, feasibility, reuse, scalability, data readiness and risk. The weights are adjustable and the portfolio re-sorts instantly.
- **Fixed, explainable recommendation rules.** A high-risk tier under the EU AI Act sends the case to AI Governance review. Weak data readiness means preparing the data before any pilot. A use case with a KPI off target is not scaled until it is fixed.
- **Reuse.** When several units propose the same thing, it is built once with the most mature unit and adapted for the rest.
- **Maturity by country.** Four levels based on data, team, governance and use cases in production, and the playbook that fits each level.
- **KPI tracking.** Target against actual, deviations and data that has not arrived.
- **Leadership forum pack.** Agenda, decisions requested, cases for AI Governance, KPIs and open agreements, generated from the data with no figures that are not in it.

## How it is built

One HTML page with plain JavaScript, no dependencies or server, published with GitHub Pages from the `docs` folder. The data lives inside the file so anyone can read it and change it. CI runs `python tools/check_page.py`, which fails if a file the page points at is missing, if the link preview is missing, if an inline script doesn't parse or if the page stops saying its data is fictional.

## Note

Aurora Health Group does not exist. Business units, use cases, scores and KPIs are fictional. The method is the point.

Built by [Ferdinando Zanardi](https://www.linkedin.com/in/ferdinandozanardi).
