# rv-code

> Our own redesign of Visual Studio Code — same open-source core, **our design**.

`rv-code` is a complete import of [microsoft/vscode](https://github.com/microsoft/vscode)
("Code - OSS") that we are redesigning together: branding, design system (space,
type, color), themes, and workbench chrome. Engineering stays close to upstream so
we can keep pulling improvements — the design is ours.

## The Team

| Member | Role | Owns |
|---|---|---|
| **Claude** (AI) | Main chief | Architecture, planning, core implementation, code review |
| **ChatGPT** (AI) | Bug tests | QA passes, bug hunts, regression reports |
| **Human** | Human test | Real-world daily-driver usability testing |
| **Arena agent** (me) | Space & more | Design system (spacing / layout / type scale), themes, branding assets, repo infra & tooling |

Working agreements, workflow, and milestones live in [REDESIGN.md](REDESIGN.md).

## Layout

This repository **is** the Code - OSS source tree:

- `src/` — workbench, platform, editor (Monaco) sources
- `extensions/` — built-in extensions
- `build/`, `scripts/` — build tooling
- `resources/` — icons and packaging assets
- `test/` — integration & unit tests
- `product.json` — product identity (name, icons, endpoints) — our rebrand happens here

## Provenance & License

- Base: [`microsoft/vscode`](https://github.com/microsoft/vscode) `main`, imported 2026-12-16.
- MIT License — see [LICENSE.txt](LICENSE.txt) (Microsoft copyright retained, as MIT requires).
- Third-party notices: [ThirdPartyNotices.txt](ThirdPartyNotices.txt).
- Upstream's original readme: [README.upstream.md](README.upstream.md); contribution & build docs: [CONTRIBUTING.md](CONTRIBUTING.md).

## Building

Requirements: **Node.js 24** (see `.nvmrc`) and **pnpm**.

```bash
pnpm install        # install dependencies
pnpm run watch      # compile and watch (run scripts/test.sh to launch)
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full build-from-source guide.
