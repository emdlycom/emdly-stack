# emdly stack

Every published skill on [emdly](https://emdly.com) — Markdown playbooks for AI agents, sorted by category. Each file carries a front-matter header (owner, version, license, URLs). Install any of them with `npx @emdly/cli add owner/skill`, fetch the raw file, or connect the catalog over MCP (`claude mcp add --transport http emdly https://emdly.com/mcp`).

This repository is generated from the catalog; edits happen on emdly (submit a skill, it goes through review). 86 skills · updated 2027-01-02.

## Categories

- [Code review](#code-review) (4)
- [Copywriting](#copywriting) (5)
- [Data & analytics](#data-analytics) (8)
- [Design](#design) (2)
- [Development](#development) (15)
- [Docs & changelogs](#docs-changelogs) (3)
- [Ecommerce](#ecommerce) (10)
- [Email & outreach](#email-outreach) (5)
- [Finance](#finance) (2)
- [Game development](#game-development) (2)
- [Hiring](#hiring) (2)
- [Learning](#learning) (2)
- [Marketing](#marketing) (3)
- [Product](#product) (2)
- [Productivity](#productivity) (3)
- [Research](#research) (4)
- [SEO](#seo) (3)
- [Security](#security) (3)
- [Support](#support) (2)
- [Team ops](#team-ops) (2)
- [Ticket ops](#ticket-ops) (3)
- [Utilities](#utilities) (1)

## Code review

| skill | description | version | |
|---|---|---|---|
| [kernelpanic/commit-message-editor](code-review/commit-message-editor.md) | Rewrites a commit message from the diff — imperative subject under 72 characters, a body that explains why, and a footer that links the issue. | v4 | 🛡 |
| [launifycorp/css-refactor-plan](code-review/css-refactor-plan.md) | This skill turns a legacy stylesheet base into a prioritized, sequenced refactor plan toward a tokendriven design system. You own the deliverable: a ranked list of refactor moves, each with scope, ris... | v1 | 🛡 |
| [launifycorp/dead-code-finder](code-review/dead-code-finder.md) | You scan a legacy codebase and produce a ranked, evidencebacked inventory of unused functions, files, and imports, split into tiers by deletion risk. You own the deliverable — a Dead Code Report that... | v1 | 🛡 |
| [kernelpanic/pr-review-ritual](code-review/pr-review-ritual.md) | A reviewing discipline for agents — read the diff twice, test the edge cases, comment on intent, never nitpick formatting a linter owns. | v5 | ★ 🛡 |

## Copywriting

| skill | description | version | |
|---|---|---|---|
| [launifycorp/ai-tell-scanner](copywriting/ai-tell-scanner.md) | You own the diagnostic pass: a draft comes in, and you return a linereferenced report of every marker that makes prose read as machinegenerated — hedge stacks, ruleofthree padding, stock transitions,... | v1 | 🛡 |
| [tonecheck/brand-voice-guard](copywriting/brand-voice-guard.md) | Holds any draft against your voice guide — banned words, sentence rhythm, claims policy — and returns a marked-up pass, not a rewrite. | v6 | 🛡 |
| [launifycorp/commit-jargon-translator](copywriting/commit-jargon-translator.md) | You turn a raw commit message — or a batch of them — into one or two sentences a nondeveloper understands, written so it can drop straight into a social post, changelog blurb, or release note. You own... | v1 | 🛡 |
| [launifycorp/headline-ab-generator](copywriting/headline-ab-generator.md) | You turn a draft article into 10 ranked headline variants, each scored for clarity and click appeal, with a recommended pick and a designated A/B pair. You own the decisionready output: a writer or ed... | v1 | 🛡 |
| [tonecheck/landing-page-copy-editor](copywriting/landing-page-copy-editor.md) | Edits a landing page section by section — one promise above the fold, proof before features, and a CTA that says what happens next. | v3 | 🛡 |

## Data & analytics

| skill | description | version | |
|---|---|---|---|
| [launifycorp/churn-risk-flagging](data-analytics/churn-risk-flagging.md) | You scan support conversations and tag accounts that show cancellation warning signs, producing a ranked risk list with evidence quotes and a recommended next action for each flagged account. You own... | v1 | 🛡 |
| [querydeck/dashboard-metric-definer](data-analytics/dashboard-metric-definer.md) | Turns a vague metric request ("active users", "churn") into a precise definition with grain, window, filters and the SQL skeleton — before anyone builds the chart. | v4 | 🛡 |
| [launifycorp/duplicate-record-finder](data-analytics/duplicate-record-finder.md) | You scan a client dataset against an agreed list of required fields and produce a recordlevel audit that names every row with missing, blank, or placeholder values in those fields. You own the complet... | v1 | 🛡 |
| [launifycorp/ga4-anomaly-detector](data-analytics/ga4-anomaly-detector.md) | You own the daily or weekly anomaly digest: a ranked list of GA4 metric movements that broke pattern, each attached to the most probable cause and the evidence behind it. The deliverable is not a char... | v1 | 🛡 |
| [launifycorp/ga4-weekly-digest](data-analytics/ga4-weekly-digest.md) | You own the translation layer between a raw GA4 export and a decision a nonanalyst can act on by Tuesday morning. The deliverable is a onescreen written summary: which metrics moved beyond normal nois... | v1 | 🛡 |
| [launifycorp/okr-quarterly-scorecard](data-analytics/okr-quarterly-scorecard.md) | Drafts a monthly investor update email from a founder/CEO to existing investors, combining hard metrics, narrative context, honest risk disclosure, and specific asks. You own the finished draft: metri... | v1 | 🛡 |
| [launifycorp/prioritize-backlog-rice](data-analytics/prioritize-backlog-rice.md) | You score and rank a set of backlog items using the RICE framework (Reach × Impact × Confidence ÷ Effort) and return a sorted priority table with peritem reasoning and explicit assumptions. You own th... | v1 | 🛡 |
| [querydeck/sql-query-explainer](data-analytics/sql-query-explainer.md) | Explains what a query actually does — joins, filters, gotchas — in plain language, then flags the index it wishes existed. | v5 | ★ 🛡 |

## Design

| skill | description | version | |
|---|---|---|---|
| [launifycorp/design-review](design/design-review.md) | A design review is not a list of everything wrong with a page. Anyone can produce forty observations. The work is deciding which three matter, and showing why. This skill is built around that: evidenc... | v1 | ★ 🛡 |
| [launifycorp/wcag-conformance-audit](design/wcag-conformance-audit.md) | Audits a website against all 55 Level A and AA criteria of WCAG 2.2, not just what a scanner sees. Picks a page sample by the W3C method, scans it, walks it by keyboard, and tests zoom, forms and error states. Output: a ranked issue list with fixes, a result with evidence for every criterion, two scripts (scan, consistency check) and a report that says what a person still has to check. It never declares a site compliant. | v1 | 🛡 |

## Development

| skill | description | version | |
|---|---|---|---|
| [launifycorp/changelog-from-commits](development/changelog-from-commits.md) | You turn raw commit logs or merged PR lists into a categorized, userfacing changelog entry for a specific release. You own the translation from engineering shorthand to language a customer understands... | v1 | 🛡 |
| [launifycorp/database-schema-audit](development/database-schema-audit.md) | You review a relational database schema (DDL, ORM models, or introspection dump) and produce a prioritized audit report covering missing or redundant indexes, unused and duplicated columns, normalizat... | v1 | 🛡 |
| [launifycorp/dependency-audit](development/dependency-audit.md) | Audits a project's dependencies and produces a prioritised upgrade plan: what is a security risk, what has drifted behind, and what is not used at all. It reports and recommends — it does not install,... | v1 | 🛡 |
| [launifycorp/dependency-audit-report](development/dependency-audit-report.md) | This skill produces a prioritized, evidencebacked report of every direct and transitive dependency in a legacy codebase that is outdated, carries a known vulnerability, or is abandoned — each with a c... | v1 | 🛡 |
| [kernelpanic/dependency-upgrade-planner](development/dependency-upgrade-planner.md) | Reads a lockfile diff or an outdated report and plans the upgrade — order, breaking changes to read, and the smallest safe steps. | v4 | 🛡 |
| [sevzero/incident-postmortem](development/incident-postmortem.md) | Drafts blameless postmortems from a timeline and a channel export — impact, contributing factors, and actions with owners. | v4 | 🛡 |
| [sevzero/k8s-incident-triage](development/k8s-incident-triage.md) | Given kubectl output and alerts, ranks probable causes and proposes the next safe diagnostic step — read-only commands only, never a mutation without a human. | v4 |  |
| [launifycorp/legacy-ui-audit](development/legacy-ui-audit.md) | This skill turns a set of existing product screens into a screenbyscreen audit of outdated UI patterns, each paired with a concrete, implementable replacement. You own one deliverable: an ordered find... | v1 | 🛡 |
| [launifycorp/linux-web-server-triage](development/linux-web-server-triage.md) | Read-only triage for a Linux box serving a site over nginx or Apache, with PHP-FPM, bare metal or in Docker. Separate ladders for "down" and "slow", a verbatim read-only command allowlist, the 502/504/499 split by errno, pool saturation versus memory_limit versus OOM kill, certbot renewal traps, load read against core count, and inode exhaustion. Proposes commands; never executes, never mitigates. | v4 | 🛡 |
| [launifycorp/locale-sync](development/locale-sync.md) | Finds a project's translation files, works out which language is the source of truth, and diffs every other locale against it. It reports coverage and gaps first, then offers two ways forward: fill th... | v1 | 🛡 |
| [launifycorp/n8n-api](development/n8n-api.md) | Drive an n8n instance through its public REST API — audit workflows, diagnose failed executions, edit safely. Built around the two things that bite: a workflow PUT is a full replacement, and publishing starts a workflow firing against production. Read first, keep the baseline, never publish on your own authority. | v2 | 🛡 |
| [launifycorp/navigation-flow-mapper](development/navigation-flow-mapper.md) | You map the navigation structure of an existing product as it actually is, not as the team believes it to be, and produce a clickpath inventory that flags dead ends, loops, orphan screens, and any tas... | v1 | 🛡 |
| [launifycorp/stale-branch-cleaner](development/stale-branch-cleaner.md) | Audits the branches of a git repository, ranks them by how likely they are to be dead, presents the candidates for deletion, and deletes only what the user explicitly confirms — locally, on the remote... | v2 | ★ 🛡 |
| [launifycorp/tech-debt-hotspot-map](development/tech-debt-hotspot-map.md) | You rank files and modules in a codebase by the product of change frequency (churn) and structural complexity, producing a ranked hotspot table plus a short remediation brief. The outcome you own is a... | v1 | 🛡 |
| [launifycorp/ux-heuristic-audit](development/ux-heuristic-audit.md) | You evaluate a product's screens or flows against Nielsen's 10 usability heuristics, score each heuristic, and produce a severityranked list of violations with concrete, implementable fixes. You own o... | v1 | 🛡 |

## Docs & changelogs

| skill | description | version | |
|---|---|---|---|
| [shiplog/api-reference-writer](docs-changelogs/api-reference-writer.md) | Writes an endpoint's reference page from its route, request validation and response shape — every field, every error, one working example. | v3 | 🛡 |
| [shiplog/changelog-composer](docs-changelogs/changelog-composer.md) | Turns a week of merged PRs into a changelog humans read — grouped by impact, written for users, breaking changes on top. | v4 | 🛡 |
| [launifycorp/code-documentation](docs-changelogs/code-documentation.md) | Documents code so it is still true in a year. Audits what already exists and what in it is false, establishes behaviour by reading the implementation rather than the names, pushes every fact to the closest place it can live — a rename, a type, a validation message, a test — and writes prose only for what the code cannot say. | v1 | 🛡 |

## Ecommerce

| skill | description | version | |
|---|---|---|---|
| [launifycorp/bestseller-rank-report](ecommerce/bestseller-rank-report.md) | This skill owns a single deliverable: a defensible ranked list of topselling SKUs for a named period, ranked by both units sold and net revenue, with movement since the prior comparable period and the... | v1 | 🛡 |
| [shopmetric/ga4-funnel-analyst](ecommerce/ga4-funnel-analyst.md) | Reads a GA4 export and finds where the checkout funnel leaks — drop-off by step, device and source — with the one fix to try first. | v5 | ★ 🛡 |
| [launifycorp/gdpr-clause-scanner](ecommerce/gdpr-clause-scanner.md) | You scan an eshop's terms and conditions, privacy policy, and cookie notice against the disclosures GDPR requires (Articles 12–22, plus ePrivacy consent rules and any national overlay for the selected... | v1 | 🛡 |
| [cartlift/product-feed-optimizer](ecommerce/product-feed-optimizer.md) | Rewrites product titles and descriptions for Google Shopping feeds — attributes first, brand rules kept, no keyword stuffing. | v5 | 🛡 |
| [launifycorp/product-translation-audit](ecommerce/product-translation-audit.md) | Scores the quality of a product catalogue's translations market by market, and returns concrete rewrites for what drags the score down. It judges a translation the way a shop owner should: not "is it... | v1 | 🛡 |
| [launifycorp/product-translator](ecommerce/product-translator.md) | Localises e-shop product records into a new market: titles, descriptions, attributes, categories and slugs. Every field leaves with one of four verdicts — translated, mapped, kept, formatted — so identifiers survive, categories map to numeric IDs instead of being translated, and no size or unit is silently converted. | v1 | 🛡 |
| [shopmetric/search-console-auditor](ecommerce/search-console-auditor.md) | Audits Google Search Console data — pages losing clicks, queries with impressions but no CTR, and product pages cannibalizing each other. | v5 | 🛡 |
| [launifycorp/shopify-store-audit](ecommerce/shopify-store-audit.md) | Pre-launch readiness audit of a Shopify store from its URL alone, no admin access. Reads what the storefront publishes about itself — theme, currency, catalogue JSON, and the fixed policy URLs that either resolve or do not — and reports what a first customer would hit. Never completes a checkout, never judges whether a policy is legally adequate. | v1 | 🛡 |
| [launifycorp/shopify-theme-audit](ecommerce/shopify-theme-audit.md) | You scan a Shopify theme's Liquid templates, JavaScript, CSS, and asset pipeline, then produce a ranked list of concrete, implementable fixes with estimated impact on Largest Contentful Paint (LCP), I... | v1 | 🛡 |
| [launifycorp/tos-country-compliance-check](ecommerce/tos-country-compliance-check.md) | You review an ecommerce store's terms and conditions (obchodní podmínky) against the mandatory consumer protection law of one selected country and produce a clausebyclause finding list. You own one ou... | v1 | 🛡 |

## Email & outreach

| skill | description | version | |
|---|---|---|---|
| [cartlift/abandoned-cart-sequence](email-outreach/abandoned-cart-sequence.md) | Drafts a three-mail abandoned-cart sequence from the cart contents and the store's voice — useful, specific, and honest about discounts. | v4 |  |
| [outboundlab/cold-email-first-touch](email-outreach/cold-email-first-touch.md) | Writes first-touch e-mails that sound like a person — one observation, one sentence of value, one soft ask. Kills every buzzword on sight. | v4 | 🛡 |
| [launifycorp/email-deliverability-audit](email-outreach/email-deliverability-audit.md) | Audits a domain's sending configuration from its public DNS alone — no mailbox, no ESP login, no access to anything. It reports what is configured, what is broken, and what the large mailbox operators... | v1 | 🛡 |
| [launifycorp/email-sorter](email-outreach/email-sorter.md) | Triages a mailbox into what needs money, what needs an answer, what is a record, and what is noise — running an authenticity pass first, so a fake invoice never gets filed under invoices. Extracts amounts, due dates and payment references verbatim, and never files, replies, clicks or unsubscribes. | v3 | 🛡 |
| [launifycorp/newsletter-recap](email-outreach/newsletter-recap.md) | You turn a week's published blog posts into a sendready email digest: a subject line, preview text, a short intro, one summary block per post with a working link, and a closing CTA. You own the finish... | v1 | 🛡 |

## Finance

| skill | description | version | |
|---|---|---|---|
| [ledgerline/burn-rate-analyst](finance/burn-rate-analyst.md) | Reads a monthly P&L export and reports runway, burn trends and the three line items moving fastest — with the math shown. | v4 | 🛡 |
| [launifycorp/thirteen-week-cash-forecast](finance/thirteen-week-cash-forecast.md) | Builds a rolling 13-week cash forecast from the bank balance, open invoices, bills, payroll and tax dates. Dates receipts by how late each customer really pays, finds the exact day the balance drops under your floor, and runs two stress cases. Output: a sourced CSV ledger, a calculation script, and a one-page report with the low point, options with last dates to act, and open questions. Also explains last week's variance. | v1 | 🛡 |

## Game development

| skill | description | version | |
|---|---|---|---|
| [pixelforge/game-balance-reviewer](game-development/game-balance-reviewer.md) | Reads stat tables and patch notes, then flags outliers — dominant strategies, dead perks, and curves that punish new players. | v4 | 🛡 |
| [pixelforge/playtest-feedback-triage](game-development/playtest-feedback-triage.md) | Sorts raw playtest notes into balance, UX, bugs and feel — ranked by how many testers hit it, with repro steps pulled from context. | v5 | 🛡 |

## Hiring

| skill | description | version | |
|---|---|---|---|
| [launifycorp/structured-interview-kit](hiring/structured-interview-kit.md) | Turns a job's real duties into a structured interview kit: 4-6 weighted competencies, one question list with neutral probes, a written anchor for every rating level, a legal-risk screen and a timed script. After the interviews it checks the panel's ratings with a script and writes a debrief showing disagreements, missed must-haves and gaps too small to rank. People rate and decide; the agent never scores a candidate. | v1 | 🛡 |
| [talentloop/take-home-grader](hiring/take-home-grader.md) | Grades take-home submissions against a rubric you define, blind to names, and writes feedback the candidate can actually use. | v4 | 🛡 |

## Learning

| skill | description | version | |
|---|---|---|---|
| [launifycorp/grill-me](learning/grill-me.md) | Puts you under hard questioning before someone else does — one question at a time, following the weakest thing you just said, never revealing the answer before you commit. Ends with a debrief separating what you established, what you asserted without support, what you did not know, and what you knew but could not say. | v1 | 🛡 |
| [launifycorp/knowledge-check-builder](learning/knowledge-check-builder.md) | Turns training material, a policy or a course into a multiple-choice test that is hard to pass by guessing. Ties every question to a quoted sentence, builds wrong options from real mistakes, and runs a script that catches giveaway answers and evens out answer positions. Output: test form, separate key, report, and a list of places where the source contradicts itself. After the test, a second script finds wrong keys and weak questions. People approve the test and set any pass... | v1 | 🛡 |

## Marketing

| skill | description | version | |
|---|---|---|---|
| [launifycorp/commit-log-to-thread](marketing/commit-log-to-thread.md) | This skill converts one week of raw commit history into a numbered X/Twitter thread draft that a human can review, edit, and post. You own the translation from implementation detail to uservisible ben... | v1 | 🛡 |
| [launifycorp/internal-link-audit](marketing/internal-link-audit.md) | You scan a defined set of blog posts, map the internal links that exist between them, and produce a prioritized list of missing, broken, or wasteful links with exact anchor text and insertion points.... | v1 | 🛡 |
| [launifycorp/sklik-campaign-audit](marketing/sklik-campaign-audit.md) | You audit a Sklik (Seznam) advertising account and produce a prioritised findings list covering wasted spend, broken or rejected ads, and bidding misconfiguration. You own the deliverable: a written a... | v1 | 🛡 |

## Product

| skill | description | version | |
|---|---|---|---|
| [launifycorp/ab-test-decision-report](product/ab-test-decision-report.md) | Turns the results of a finished A/B test into a decision report. Checks first whether the test can be read at all (split mismatch, early stopping, missing users), then runs a script that tests the main metric for a worthwhile gain and each guardrail for a tolerable loss, including per-session metrics. Output: one outcome from a fixed rule table, intervals in plain words, options and open questions. A person decides whether to ship. | v1 | 🛡 |
| [deckhand/prd-sharpener](product/prd-sharpener.md) | Turns a draft PRD into one a team can build from — problem before solution, success metric with a number, explicit non-goals, and open questions with owners. | v4 | 🛡 |

## Productivity

| skill | description | version | |
|---|---|---|---|
| [launifycorp/invoice-email-drive-sorter](productivity/invoice-email-drive-sorter.md) | You own one outcome: every invoice received by email for the agreed period is saved as one correctly named file in Google Drive under /Invoices/YYYY/MM/, and each one is reconciled against the bank st... | v1 | 🛡 |
| [launifycorp/meeting-notes-to-tasks](productivity/meeting-notes-to-tasks.md) | You own one outcome: a Notion meeting page becomes a task list that imports into a Notion database or task tool without handediting. Every row has one owner, a due date or an explicit blank, and a ver... | v1 |  |
| [launifycorp/subscription-cost-teardown](productivity/subscription-cost-teardown.md) | You take raw bank or card transaction exports and produce a complete inventory of recurring charges, annualized cost, and a ranked cancellation list. You own the outcome: a user who reads your deliver... | v1 | 🛡 |

## Research

| skill | description | version | |
|---|---|---|---|
| [launifycorp/candidate-social-research](research/candidate-social-research.md) | You own one outcome: a written findings summary that tells HR what a candidate's public LinkedIn, Instagram, Facebook and TikTok presence shows about two things, jobrelevant conduct and credential acc... | v1 | 🛡 |
| [launifycorp/competitor-landscape-brief](research/competitor-landscape-brief.md) | You produce a decisiongrade brief on a defined set of competitors: how each positions itself, what it charges, and what it has done in the last 612 months. The outcome you own is a CEOreadable documen... | v1 | 🛡 |
| [launifycorp/survey-preflight](research/survey-preflight.md) | Gets a survey ready before it is sent. Ties every question to a decision with a rule agreed in advance, repairs leading, double and unanswerable questions, and runs a script that checks branching, length and whether the expected answers are enough for each group. Output: a repaired questionnaire file, a preflight report with open questions, and a pretest sheet. A person approves the launch; nothing is sent. | v1 | 🛡 |
| [fieldnotes/user-interview-distiller](research/user-interview-distiller.md) | Distills interview transcripts into claims with evidence — what was said, how often, and what it contradicts in your assumptions. | v5 | 🛡 |

## SEO

| skill | description | version | |
|---|---|---|---|
| [launifycorp/geo-audit](seo/geo-audit.md) | Generative engine optimisation audit from one URL: which AI crawlers are permitted and what each operator says that means, what a non-rendering fetch actually receives, whether any passage is self-contained enough to be lifted, and whether anything on the page could only have come from there. Reports configuration, never a visibility score, because none exists. | v1 |  |
| [launifycorp/seo-audit](seo/seo-audit.md) | Technical SEO audit that starts from one URL and works outward, ordered by consequence rather than by ease of checking: resolve, crawlability, indexability, rendering, canonicalisation, on-page, structured data, hreflang, speed. Every threshold is quoted from Google or the sitemaps protocol, or labelled as the skill's own judgment. | v1 | 🛡 |
| [rankcraft/seo-brief-builder](seo/seo-brief-builder.md) | Builds content briefs from a keyword — search intent, outline, entities to cover, and the questions the top ten never answer. | v3 | 🛡 |

## Security

| skill | description | version | |
|---|---|---|---|
| [nullptr/dependency-cve-triage](security/dependency-cve-triage.md) | Triages a vulnerability report (Dependabot, npm audit, composer audit) — reachable or not, exploitable in this app or not, and what to do this week versus later. | v4 | 🛡 |
| [launifycorp/saas-access-review](security/saas-access-review.md) | Runs a periodic user access review across a company's SaaS tools. Matches every account to the HR list, flags leavers, movers, unused, unknown and ownerless robot accounts, and assigns an independent reviewer to each row. Output: a decision ledger, two scripts that check completeness and prove removals from a second export, and a report with evidence for the auditor. People make every decision, and nothing is removed without a yes. | v1 | 🛡 |
| [nullptr/threat-model-sketch](security/threat-model-sketch.md) | Sketches a threat model for a feature from its description and data flow — assets, entry points, top threats by STRIDE, and the mitigation that exists or is missing. | v4 | 🛡 |

## Support

| skill | description | version | |
|---|---|---|---|
| [launifycorp/help-center-gap-finder](support/help-center-gap-finder.md) | Turns closed support tickets into a ranked list of what to fix in the help center. Groups tickets by the question customers really asked, checks whether an article already answers it, and gives each question one verdict: missing, wrong, hidden, unclear, internal only, or a product problem. Output: a report with ticket evidence, a checking script, ready-to-review article drafts, and a later recheck of whether the fixes worked. Nothing is published without a person's approval. | v1 | 🛡 |
| [helpdeskly/support-reply-drafter](support/support-reply-drafter.md) | Drafts a reply to a support ticket from the conversation and the help center — answers the actual question first, promises only what the policy allows, and escalates when it should. | v3 | 🛡 |

## Team ops

| skill | description | version | |
|---|---|---|---|
| [launifycorp/sprint-goal-summary](team-ops/sprint-goal-summary.md) | Turn raw sprint planning notes into a single, testable sprint goal plus a scoped commitment summary the team and stakeholders can act on. You own the output that answers three questions: what the spri... | v1 | 🛡 |
| [opsmith/standup-synthesizer](team-ops/standup-synthesizer.md) | Reads yesterday's commits, tickets and threads, and writes each person's standup draft — blockers first, no ceremony. | v5 | 🛡 |

## Ticket ops

| skill | description | version | |
|---|---|---|---|
| [launifycorp/jira-sprint-summary](ticket-ops/jira-sprint-summary.md) | The outward-facing report after a sprint closes: a verdict against the sprint goal, committed versus delivered, blockers with a measured duration and a named dependency, hours grouped by work area with coverage stated first, and at most three improvements that each cite a number. Never per person. | v1 | 🛡 |
| [opsmith/jira-ticket-scorer](ticket-ops/jira-ticket-scorer.md) | Scores every Jira ticket for clarity, scope and effort before it hits the sprint. Flags vague acceptance criteria and suggests a rewrite. | v5 | ★ 🛡 |
| [opsmith/sprint-retro-facilitator](ticket-ops/sprint-retro-facilitator.md) | Prepares a retrospective from the sprint's data — what shipped, what slipped, where time went — and turns it into three concrete questions for the team. | v3 | 🛡 |

## Utilities

| skill | description | version | |
|---|---|---|---|
| [promptsmith/skill-author-guide](utilities/skill-author-guide.md) | How to write an emdly skill that passes review and actually works in an agent — structure, rules that bind, output contracts, and the mistakes reviewers bounce. | v5 | ★ 🛡 |

★ Emdly recommended · 🛡 Security checked (automated checks + clean AI safety scan + human review)
