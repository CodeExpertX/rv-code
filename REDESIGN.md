# REDESIGN.md — the mission, the team, the plan

We are redesigning Visual Studio Code as **our own product** — same open-source
core (Code - OSS, MIT), a completely new design: space, type, color, chrome,
brand.

## The Team

| Member | Role | Responsibilities |
|---|---|---|
| **Claude** (AI) | **Main chief** | Architecture, planning, core implementation, code review, merges |
| **ChatGPT** (AI) | **Bug tests** | QA passes, bug hunts, regression reports on every change |
| **Human** | **Human test** | Daily-driver usability testing — how it *feels* to use |
| **Arena agent** | **Space & more** | Design system: spacing scale, layout, type scale, themes, branding assets; repo infra & tooling |

## Workflow

1. **Plan** — the chief (Claude) updates the milestone checklist below or files issues.
2. **Build** — small, focused branches + PRs against `main`. Prefer token/theme/CSS
   changes and `product.json` over forking core logic, so upstream merges stay cheap.
3. **Bug pass** — ChatGPT runs the test scripts and hunts regressions on the PR.
4. **Human pass** — the human runs it for real and reports feel/UX issues.
5. **Ship** — chief merges; tagging/releases handled with the arena agent.

Every visible change gets both a bug pass and a human pass before merge.

## Design pillars ("our own design")

1. **Space & rhythm** — one spacing scale (8pt-based) applied consistently across
   the whole workbench; deliberate whitespace over density.
2. **Type** — a clear type scale for the UI; tuned editor font defaults.
3. **Color** — our own dark + light themes built on semantic color tokens.
4. **Chrome** — calmer titlebar / activity bar / side bar / status bar / tabs:
   lighter borders, fewer competing accents.
5. **Brand** — new name, logo, icon set, splash; all wired through `product.json`.

The concrete token values and file map live in [DESIGN.md](DESIGN.md).

## Milestones

- [x] **M0** — Import upstream Code - OSS into this repo (done 2026-12-16)
- [x] **M1** — Design tokens (space, type, color) + brand + base dark/light themes (done 2026-12-16: [DESIGN.md](DESIGN.md), **RV Dark / RV Light** default themes, product renamed to **RV Code**)
- [ ] **M2** — Workbench chrome: titlebar, activity bar, side bar, status bar, tabs (first slice 2026-12-16: calm chrome colors everywhere + airier tab / activity / status bar spacing + calmer sidebar title; titlebar polish pending)
- [ ] **M3** — Editor typography & spacing polish
- [ ] **M4** — Branding sweep: icons, splash, about dialog (`product.json` identity already done)
- [ ] **M5** — Bug-test + human-test hardening pass, first release

## Ground rules

- Keep diffs reviewable and upstream-rebaseable.
- No change is "done" until ChatGPT (bugs) and the human (feel) have signed off.
- Decisions and rationale get recorded here so all three AIs and the human stay in sync.
