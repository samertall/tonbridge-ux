# TONBridge UX

**A bilingual, accessible DeFi onboarding and token-swap experience for the TON ecosystem.**

> **Status: independent concept prototype, v0.1.** This repository contains a working educational simulation, not a live decentralized exchange. STON.fi SDK/API and TON Connect integration are proposed development milestones. No grant approval or affiliation is claimed.

## Why this project?

First-time DeFi users can face unfamiliar wallet workflows, complex terminology, unclear transaction previews, and limited language support. TONBridge UX explores how an approachable, mobile-first experience with English and Arabic localization could reduce these barriers and support informed participation in STON.fi's ecosystem.

## Try the prototype

Open `index.html` in a modern browser. No installation, external dependencies, wallet, or funds are required. Alternatively, serve this directory locally:

```bash
python -m http.server 8000
```

Open http://localhost:8000 and try the simulated onboarding, token selection, quote preview, wallet connection, and confirmation flow. Switch to Arabic to preview RTL support.

**Every amount, fee and rate is illustrative.** No network calls, live wallet authorization, or blockchain transactions occur. Never use the demo for trading decisions.

## Current capabilities and roadmap

| Capability | Status |
| --- | --- |
| Responsive educational swap interface | Prototype implemented |
| English / Arabic and RTL switching | Prototype implemented; language QA pending |
| Simulated wallet onboarding and transaction confirmation | Prototype implemented |
| Mock quote, example fee and minimum received | Prototype implemented |
| Quote validation unit tests | Implemented |
| Live STON.fi SDK/API integration | Planned |
| TON Connect integration | Planned |
| Network compatibility, accessibility and security validation | Planned |
| Privacy-conscious analytics and usability testing | Planned |
| Public production launch | Conditional on readiness and applicable requirements |

## Development resources

- [Grant proposal](docs/grant-proposal.md): problem, solution, measurable validation targets, proposed budget.
- [Technical architecture](docs/architecture.md): current prototype and proposed production boundary.
- [Eight-week roadmap](docs/roadmap.md): milestones and acceptance criteria.
- [Security and responsible use](SECURITY.md): limitations and future safeguards.
- [STON.fi developer documentation](https://docs.ston.fi/): official integration reference.
- [TON Connect documentation](https://docs.ton.org/): official TON developer reference.

### Run calculation tests

Node.js 22 or later is recommended:

```bash
node --test tests/quote.test.cjs
```

The tests cover simulated rate/fee arithmetic, reverse pairs, invalid amounts, unsupported assets and slippage. They do not validate real DEX behavior, browser accessibility or integration security.

## Proposed grant

- Applicant: Samer Tallauze, independent product designer and front-end developer.
- Project: TONBridge UX.
- Funding requested: USD 8,000, subject to approval.
- Proposed duration: eight weeks, following grant approval and technical/regulatory review.
- Portfolio: [samertall.com](https://samertall.com/).

This repository is a project concept and technical starting point. All milestones and adoption figures are proposed, not completed work or guaranteed outcomes. Project naming, funding, licensing, and production deployment remain subject to review. No open-source license is selected yet.
