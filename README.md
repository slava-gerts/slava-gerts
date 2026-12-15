[README.md](https://github.com/user-attachments/files/36397585/README.md)
# Slava Gerts

Senior frontend and full-stack engineer in Belgrade. For 10+ years I've built web apps, mostly in healthcare: portals for physicians and patients and the back-office tools behind them. I'm usually the tech lead on the features I work on. I take a business request, write the design, get the owners of every affected system to agree on it, and then build it with a small team, frontend and backend.

My main tools are React and TypeScript. About half of my time goes to the backend: Python/Django, Kafka, Elasticsearch.

## Selected work

| Project | My role | What changed |
| --- | --- | --- |
| Couples genetic screening | Tech lead, 5–6 engineers, 7 months | Shipped two weeks early; 1,000+ couples tested per month |
| Settings from ~10 systems in one place | Tech lead and sole developer, 3 months | One backend and UI; new setting takes minutes to add; no regressions |
| Physician dashboard on Elasticsearch | Co-implementer | 6s for 10 rows became 2s for 100 rows |
| Shared UI kit | Standardization group, components team | 40+ components, used by about 10 apps |
| One API over 5 risk services | Tech lead, 2 engineers, 2 months | Clients call one endpoint; partial results when a service fails |
| lodash and moment removal | Sole developer, AI-assisted | 6 apps, 100+ files, one week, no production regressions |

<details>
<summary><b>Couples genetic screening</b>: adding "a couple" to a system built for one patient</summary>

<br>

Everything in the platform assumed one patient per order. Couples screening needed two linked patients, two lab results merged into one report with consent from both, and notifications to both patients and every physician on the order. That meant changes to the backend, Kafka events, report generation, three UIs and Salesforce.

I took the feature over as tech lead a month in, after the first lead left. Before any code was written, API and event contracts were in the tickets, so frontend and backend worked in parallel from day one. Instead of bending the old report service further, I pushed for a new one that reads from Kafka; other features run on it now. The tricky part was one result arriving without the other: a 24-hour timer escalates incomplete pairs to back office, and processing is idempotent per order. Dashboards, Slack alerts and a runbook were ready on release day.

</details>

<details>
<summary><b>Settings from ten places</b>: one backend, one UI, migrated organization by organization</summary>

<br>

After several acquisitions, settings lived in about ten systems, and back office had to remember which one held what. I mapped all of them, wrote the migration plan, and built the new backend and UI myself.

The UI is config-driven: a new setting is a few lines of configuration, and other developers add settings without reading the code behind it. Data moved with a mapping script that was rehearsed on a production copy and safe to run any number of times. Organizations switched over one at a time behind a feature flag, so rolling back was one click. It also includes an editor for patient SMS and email templates with placeholders filled in at send time.

</details>

<details>
<summary><b>10x the rows, 3x faster</b>: fixing a slow table by changing where the data comes from</summary>

<br>

A physician's patient table grew from basic info to statuses and test results from many tables. Even 10 rows took 6 seconds, and customers complained. Memoization or frontend caching would only hide the problem.

A colleague proposed a precomputed Elasticsearch index built just for this view. I backed the idea, helped build it, and helped convince management it was worth more time than a quick cache. The index stays fresh through model signals that queue reindexing after commit, a periodic reconciliation job and a manual reindex. A short delay is acceptable because users land on order details, not the dashboard, after creating an order. Now 100 rows load in about 2 seconds, with search, filters and sorting at the same speed.

</details>

<details>
<summary><b>Shared UI kit</b>: four UI libraries down to one</summary>

<br>

Acquisitions left apps on Bootstrap, Material UI and copy-pasted components. A few of us from different teams set up a standardization group: shared components, configs and ESLint rules, published as internal packages every project installs. I worked on the components: 40+ of them, built with SCSS modules and documented in Storybook, with semantic markup, ARIA and keyboard navigation from the start. Select, date picker and input masking wrap proven libraries; the rest is our own code. Apps moved over gradually, each by the person who knew it best. We never remove props, only deprecate them, so no app was forced into a breaking upgrade. Removing Bootstrap from my team's app cleared several dozen security alerts.

</details>

## How I work

- **Design before code.** A written design with diagrams and contracts, agreed with every team it touches, before the first ticket.
- **Small, reversible rollouts.** Feature flags, gradual migrations, scripts that are safe to run twice.
- **Ready for production on day one.** Dashboards, alerts and a runbook ship with the feature, not after the first incident.
- **AI with guardrails.** I write tests that pin down current behavior before changing code. One model writes the change, another reviews it, I review last. PRs stay small.

## Tools

React, TypeScript, Next.js, Redux Toolkit, Zustand, Storybook · Python/Django, Kafka/Avro, Elasticsearch, Celery, PostgreSQL · React Testing Library, MSW, Vitest, Cypress · Claude Code, Codex, MCP, LangChain, LangGraph

## Right now

- Going deeper into system design and architecture of distributed systems
- Applying AI tools to real business problems: RAG, MCP, agents with a human in the loop, and checking that the output is actually right
- Building an MCP server that gives coding agents a short structural summary of React components instead of the whole file

## Contact

[LinkedIn](https://www.linkedin.com/in/slava-gerts/) · [Website](https://slava-gerts.vercel.app/) · vyacheslavgerts@gmail.com
