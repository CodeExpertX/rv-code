# DESIGN.md — RV design system (v0)

**Direction: calm & minimal, dark-first.** Graphite/slate surfaces, soft borders,
one accent color, deliberate whitespace over density. Dark is the reference
theme (`RV Dark`); light (`RV Light`) mirrors the same structure.

## Principles

1. **Space over density** — one spacing scale, generous chrome, few competing lines.
2. **One accent** — soft azure, only for interaction (focus, active, links, progress).
3. **Soft separation** — surface steps + hairline borders do the work; no heavy shadows.
4. **Muted text hierarchy** — foreground → muted → faint; never pure white/black.

## Color tokens

| Token | Dark (`RV Dark`) | Light (`RV Light`) | Used for |
|---|---|---|---|
| `bg-deep` | `#13161C` | `#E9EDF3` | titlebar, activity bar, status bar, tab strip |
| `bg-base` | `#171A21` | `#F1F4F9` | side bar, panel |
| `bg-editor` | `#1A1E25` | `#FAFBFD` | editor, active tab, terminal |
| `bg-raised` | `#1F242D` | `#FFFFFF` | menus, inputs, dropdowns, quick input, widgets |
| `bg-hover` | `#222831` | `#E9EDF4` | list/menu hover, inactive selection |
| `bg-selected` | `#2A3646` | `#CDE0F6` | active selection, focus |
| `border-subtle` | `#272C35` | `#D7DDE6` | part borders, tab dividers |
| `border-strong` | `#333A45` | `#C2CAD6` | widget/input borders |
| `fg` | `#C7CDD7` | `#2B313B` | primary text |
| `fg-strong` | `#E4E9F0` | `#1D2530` | focused/selected text |
| `fg-muted` | `#8B93A1` | `#626B78` | secondary text, status bar |
| `fg-faint` | `#5D6675` | `#8A93A1` | disabled, deemphasized |
| `accent` | `#6BA3E8` | `#2E75C9` | focus border, active indicators, badges |
| `accent-strong` | `#4479C9` | `#2E75C9` | buttons, badges (white text) |
| `accent-hover` | `#4C84D8` | `#3A83D8` | button hover |
| `error` | `#DE737B` | `#C2454F` | errors |
| `warning` | `#D9B268` | `#B8862B` | warnings |

## Space scale (8pt rhythm, 4px half-steps)

`4 · 8 · 12 · 16 · 24 · 32 · 48` — everything new must land on this scale.

Chrome sizing (classic layout, `normal` density):

| Element | Size | Where |
|---|---|---|
| Activity bar width / action height | **52 px** (was 48) | `activitybarPart.ts` |
| Editor tab row height | **38 px** (was 35) | `editorTabsControl.ts` |
| Tab left padding | **12 px** (was 10) | `multieditortabscontrol.css` |
| Status bar height | **26 px** (was 22) | `statusbarpart.css` |
| Sidebar title | normal case, `0.01em` tracking (was UPPERCASE) | `sidebarpart.css` |

Compact density stays compact (unchanged on purpose).

## Type

- UI text: 13 px (unchanged for now — M3 revisits the type scale).
- Sidebar title: normal case, gentle tracking.

## Implementation map (where the design lives)

| Concern | File(s) |
|---|---|
| Theme colors | `extensions/theme-defaults/themes/rv-dark.json`, `rv-light.json` (extend `2026-*` via `include`) |
| Default themes | `src/vs/workbench/services/themes/common/workbenchThemeService.ts` (`ThemeSettingDefaults`, `COLOR_THEME_*_INITIAL_COLORS`) |
| Chrome sizing | `src/vs/workbench/browser/parts/*/media/*.css`, `editorTabsControl.ts`, `activitybarPart.ts` |
| Product identity | `product.json` (name, app ids, protocols — done) |
| Design preview | `design/preview/index.html` — interactive workbench mockup built from these exact tokens (dark/light toggle) |

Our themes layer on top of upstream `2026-dark/light.json` via `include`, so
upstream syntax-color work keeps flowing in and our diff stays reviewable.

## Rules for new UI

- Use tokens above; no ad-hoc hex values in new code.
- Accent is for interaction only — never decorative panels.
- Borders always come from `border-subtle` / `border-strong`.
- New spacing lands on the 4/8 scale. Anything else needs a note here.
