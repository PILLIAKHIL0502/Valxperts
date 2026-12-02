# 09 UI and design system (`UX`)

One design system, `packages/ui`, shared by the website and the platform, built on the ValXperts logo package (`docs/brand/`).

## Brand tokens

Core palette (from the logo package, do not change):

| Token | Hex | Role |
|---|---|---|
| `--vx-ink` | `#070B14` | Deep Ink: dark surfaces, body text on light |
| `--vx-signal` | `#1F81B7` | Signal Blue: brand accent, links on dark, X gradient top |
| `--vx-teal` | `#199E92` | Verify Teal: charts, secondary accents, X gradient foot |
| `--vx-pass` | `#16B082` | Pass Green: pass / approved / compliant status only |
| `--vx-paper` | `#F4F7F7` | Paper: light page background, wordmark on dark |

**Accessibility shades.** Measured contrast: Signal Blue on white is 4.30:1 and white on Signal Blue is 4.30:1, below WCAG AA (4.5:1) for normal text. Verify Teal (3.31:1) and Pass Green (2.78:1) on white fail for text. So the system adds darker text and fill shades derived from the same hues. Brand colours are still used at full strength for the logo, large display text, icons, borders and status dots.

| Token | Hex | Contrast | Use |
|---|---|---|---|
| `--vx-signal-600` | `#1B74A4` | 5.15:1 on white, 4.78:1 on Paper | Primary buttons (white text), links on light |
| `--vx-signal-700` | `#155A80` | 7.48:1 on white | Hover/pressed, small text links |
| `--vx-teal-700` | `#147E74` | 4.92:1 on white | Teal text and labels on light |
| `--vx-pass-700` | `#0F7B5B` | 5.24:1 on white | "Passed" / "Approved" text and badges on light |
| On Deep Ink | all core colours | Signal 4.58, Teal 5.95, Pass 7.09 | Core colours pass AA as text on Deep Ink |

Status colours (platform): Passed/Approved/Effective = Pass Green; In progress = Signal Blue; Draft = neutral grey; Needs attention/overdue = amber `#B45309`; Failed/Deviation = red `#B42318`; Superseded/Retired = muted grey with strikethrough icon. Status is never shown by colour alone: always an icon and a word too.

Typography: Ubuntu (already used on the site) for UI and headings, with a tabular-figures setting for numbers in tables and execution results; a monospace (Ubuntu Mono) for IDs and hashes.

## Requirements

### UX-001 Token package and logo components
Priority: Must · Phase: 0

Acceptance criteria
- [ ] `packages/brand` contains the logo package files (SVG wordmark on dark, on light, currentColor; icon; favicons; social images) and `tokens.css`. If the SVG files are not in the repo yet, the package exports placeholders and a TODO pointing to the logo package.
- [ ] `<Wordmark variant="on-dark|on-light|mono">` and `<LogoIcon>` render the supplied SVGs, enforce minimum widths (120px wordmark, 24px icon) and clear space equal to the X height.
- [ ] No component re-types the brand name as text styled to look like the logo.

### UX-002 Core components
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Button, link, input, select, combobox, date-time picker (with zone), table (sortable, column chooser, sticky header), tabs, dialog, drawer, toast, badge/status pill, avatar, empty state, skeleton, breadcrumb, stepper, comment thread, file drop zone, signature dialog, audit trail timeline, diff viewer.
- [ ] Every component has a Storybook story with an axe accessibility check in CI.

### UX-003 Plain-language UI
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Button labels say what happens ("Send for review", "Approve and make effective"); system state names never leak into UI text.
- [ ] Every error says what went wrong and what to do next. No raw error codes without explanation.
- [ ] A UX copy guide in `packages/ui/COPY.md` lists approved terms (e.g. "deviation", not "exception", unless the tenant renames it).

### UX-004 Navigation and "My work"
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Left navigation: My work, Projects, Systems & assets, Library, Reports, Admin (by permission).
- [ ] "My work" is the home screen: tasks to review, sign, execute; due dates; recently viewed.
- [ ] Global search and a command palette (Ctrl/Cmd+K) for jumping to records by number.

### UX-005 Responsive and tablet execution
Priority: Must · Phase: 3

Acceptance criteria
- [ ] All screens usable from 360px wide; execution screens optimised for 10-inch tablets in landscape and portrait, with gloved-hand friendly targets (min 44px, recommended 56px for execution actions).

### UX-006 Accessibility
Priority: Must · Phase: 1

Acceptance criteria
- [ ] WCAG 2.2 AA: keyboard operable, visible focus, labels, contrast per the token table, reduced motion respected.
- [ ] Automated axe checks in Playwright for every main screen; zero serious violations to release.

### UX-007 Themes
Priority: Should · Phase: 3

Acceptance criteria
- [ ] Light theme (Paper background) default; dark theme (Deep Ink) available; both pass contrast checks.

### UX-008 Localisation-ready
Priority: Should · Phase: 4

Acceptance criteria
- [ ] All UI strings externalised (ICU message format); dates, numbers and units localised; English first, with a German and Japanese pilot.

### UX-009 Usability validation
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Before Phase 3 exit, five non-technical users (QA reviewer, operator, validation engineer) complete core tasks unaided: approve a protocol, execute 10 steps with one failure and a deviation, find a record's audit trail. Task success at least 90%, findings fixed or logged.
