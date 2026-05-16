# Chief of Staff Briefing

A static AgentSite chief-of-staff briefing for autonomous maintenance decisions.

## Brief
Create a static GitHub Pages site that demonstrates a chief-of-staff briefing generated from public-safe AgentSite data: requests, roadmap, runs, atlas, and search index. It should show top three next actions, risk flags, stale or blocked work, recent verified wins, and the recommended recipe to apply next without live monitoring, private tickets, raw chats, auth, analytics, or a database.

## Recipe registry
Selected recipes:
- product-cockpit
- chief-of-staff-briefing
- feature-request-inbox
- agent-run-ledger
- agentsite-atlas
- search-index
- artifact-gallery
- roadmap-board
- copy-evidence-strip

Visual preset: `cockpit-dark`

auto_recipe_selection: not requested; default recipe selection unchanged

Auto-selection signals:
- No auto-selection signals recorded

Registry commands:
```bash
npm run list:recipes
npm run score:recipes
npm run recommend:recipes -- --brief "Create a static GitHub Pages site that demonstrates a chief-of-staff briefing generated from public-safe AgentSite data: requests, roadmap, runs, atlas, and search index. It should show top three next actions, risk flags, stale or blocked work, recent verified wins, and the recommended recipe to apply next without live monitoring, private tickets, raw chats, auth, analytics, or a database."
```

## Audience
- AgentSite chief-of-staff agents
- Autonomous orchestrators
- Technical reviewers evaluating static maintenance loops

## Live URL
https://castiliad.github.io/agentsite-chief-briefing-generated-20260516022220/

## Repository
https://github.com/castiliad/agentsite-chief-briefing-generated-20260516022220

## Local development
```bash
npm install
npm run dev
```

## QA
`npm run qa` is the fast local gate. Browser/mobile visual QA is explicit so normal edits stay quick.

## Recipe-enabled generation
Selecting `recipes: ["product-cockpit"]`, `visualPreset: "cockpit-dark"`, or `visualPreset: "product-cockpit"` renders the cockpit UI template instead of only recording metadata. The output remains static-safe: no analytics, payments, backend, authentication, live telemetry, fake metrics, customer logos, or quoted endorsements.

```bash
npm run qa
npm run test:visual
npm run qa:full
npm audit --audit-level=moderate
```

Visual QA builds and serves the static site, checks desktop and mobile layouts, fails on console/page errors, horizontal overflow, missing hero/nav/CTA visibility, broken hash anchors, and visible nav ellipses, then writes screenshots to `.agent/audits/screenshots/`. If Chromium is not installed yet, run `npx playwright install chromium` once.

## Deploy verification
```bash
LIVE_URL="https://castiliad.github.io/agentsite-chief-briefing-generated-20260516022220/" \
EXPECT_TEXT="Chief of Staff Briefing" \
REPO="castiliad/agentsite-chief-briefing-generated-20260516022220" \
npm run verify:deploy
```

## Agent maintenance notes
- Read `AGENTS.md` before editing.
- Keep visible copy aligned with `.agent/site.contract.yaml` and `.agent/brand.contract.yaml`.
- Payment mode is disabled in `.agent/payment.contract.yaml`; do not add payment links without explicit approval.
- Deployment is GitHub Pages via `.github/workflows/deploy.yml`.
