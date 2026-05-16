# Initial site build plan: Chief of Staff Briefing

## Request
Create a static GitHub Pages site that demonstrates a chief-of-staff briefing generated from public-safe AgentSite data: requests, roadmap, runs, atlas, and search index. It should show top three next actions, risk flags, stale or blocked work, recent verified wins, and the recommended recipe to apply next without live monitoring, private tickets, raw chats, auth, analytics, or a database.

## Audience
- AgentSite chief-of-staff agents
- Autonomous orchestrators
- Technical reviewers evaluating static maintenance loops

## Site sections
- The chief-of-staff view starts with decisions (briefing-loop)
- Static signals replace vague status chatter (source-signals)
- No live monitoring or private intake (briefing-boundaries)

## Proof/artifacts
- Briefing builder: scripts/build-briefing.mjs generates src/data/briefing.json from public-safe static sources.
- Briefing QA: scripts/check-briefing.mjs validates top actions, risk flags, wins, recommendation, and source counts.
- Briefing UI: src/components/ChiefOfStaffBriefing.astro renders the executive panel and source evidence links.

## Assumptions
- The site remains static and deploys to GitHub Pages.
- No analytics, payments, fake customers, fake metrics, or unsupported claims are included.

## Scope
- Generate a safe first-pass landing page and repo guardrails.

## Non-goals
- Payment, analytics, custom domains, server runtime, and unsupported claims.

## Files expected to change
- `AGENTS.md`
- `.agent/**`
- `.github/workflows/deploy.yml`
- `package.json`
- `scripts/**`
- `src/**`

## Acceptance criteria
- Hero and core sections reflect the brief.
- Contracts exist and payment remains disabled/no-payment.
- `npm run qa` passes locally.
- GitHub Pages deploy succeeds and live URL contains `Chief of Staff Briefing`.

## QA commands
```bash
npm run qa
npm audit --audit-level=moderate
```

## Deploy/verify
```bash
LIVE_URL="https://castiliad.github.io/agentsite-chief-briefing-generated-20260516022220/" EXPECT_TEXT="Chief of Staff Briefing" REPO="castiliad/agentsite-chief-briefing-generated-20260516022220" npm run verify:deploy
```
