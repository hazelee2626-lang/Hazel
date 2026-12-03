# CLAUDE.md — Hazel

## Project Overview

**Hazel** (also called "Check Manager") is a single-page personal task manager with a Korean-language UI and a hacker/terminal dark aesthetic. It is a zero-dependency, no-build-step web app that runs entirely in the browser.

- **Language:** Vanilla HTML5 + CSS3 + JavaScript (ES6+)
- **Framework:** None
- **Build tool:** None
- **Dependencies:** None (no npm, no CDN imports)
- **UI language:** Korean

## Repository Structure

```
Hazel/
├── index.html   ← the entire application (1,209 lines)
└── README.md    ← minimal title only
```

There is no `src/`, `dist/`, `node_modules/`, or any other directory. Everything lives in one file.

## Internal Layout of index.html

The file has three major sections:

| Lines | Section | Contents |
|-------|---------|----------|
| 1–238 | `<head>` / CSS | CSS custom properties (`:root` color tokens) + all component styles inlined |
| 239–401 | `<body>` HTML | Static layout: 4 tabs, overlays, modals, action bar |
| 402–1209 | `<script>` | All application logic, divided by banner comments |

### Script Sections (banner-comment delimited)

Each logical area is separated by a visual banner:
```js
// ══════════════════════════════════════════
// 유틸
// ══════════════════════════════════════════
```

Sections in order:
1. **유틸 (Utilities)** — date/time helpers (`pad`, `getMMDD`, `getYYYYMMDD`, `getDateFull`, `getTS`, `fmtKey`)
2. **스토리지 (Storage)** — constants and load/save pairs for the 3 localStorage keys
3. **히스토리 (History)** — daily snapshot logic, date-rollover check at startup
4. **렌더 (Render)** — `render()`, progress bar, section list, settings tab
5. **CRUD** — `toggleTask`, `addTask`, `deleteTask`, task editing
6. **그룹 (Group ops)** — add/rename/delete groups
7. **잔디 탭 (Grass tab)** — GitHub-style heatmap rendering on `<canvas>`
8. **히스토리 탭 (History tab)** — past snapshots display
9. **탭 전환 (Tab switching)** — tab click handlers
10. **포커스 모드 (Focus / Pomodoro)** — countdown timer (25/15/10/5 min)
11. **인증서 / 목록 (Certification / List-up)** — copy completed tasks as text
12. **토스트 (Toast)** — temporary bottom notification
13. **알 엔진 (Egg engine)** — Tamagotchi-style LCD pixel egg, 6 evolution stages, canvas renderer
14. **컨페티 (Confetti)** — canvas-based confetti on 100% completion
15. **Init** — date bar + `render()` call

## State Management

A single global object `D` holds the entire runtime state:

```js
let D = loadData();
// Shape: {
//   date: "MMDD",
//   groups: [{
//     id: number,
//     name: string,
//     tasks: [{ id: number, name: string, done: boolean, doneAt: string|null }],
//     grassEnabled: boolean
//   }]
// }
```

**Pattern: mutate → render**. Every action mutates `D` directly, then calls `render()`. `render()` calls `saveData()` and rebuilds the DOM.

```js
function toggleTask(gid, tid) {
  const t = D.groups.find(g => g.id === gid).tasks.find(t => t.id === tid);
  t.done = !t.done;
  t.doneAt = t.done ? getTS() : null;
  render();
}
```

Additional module-level state vars manage overlay/animation state (focus timer, grass tab, egg animation).

## Data Persistence

Three `localStorage` keys:

| Constant | Key | Contents |
|----------|-----|----------|
| `TODAY_KEY` | `hazel_today_v3` | Current day's groups + tasks (the `D` object) |
| `HISTORY_KEY` | `hazel_history_v3` | Past daily snapshots keyed by `YYYYMMDD`, max 365 entries |
| `GRASS_KEY` | `hazel_grass_v3` | Per-group daily completion percentages for the heatmap |

Grass store structure:
```js
// { YYYYMMDD: { gid: { name, total, done, pct }, ... }, ... }
```

All storage reads are wrapped in `try/catch` with silent fallback to defaults — no user-visible errors on parse failure.

## Development Workflow

1. Edit `/home/user/Hazel/index.html`
2. Open (or refresh) the file in any modern browser
3. No build step, no server, no install required

To verify a change, open DevTools console and check for JS errors; inspect `localStorage` under Application → Storage to verify data persistence.

## Coding Conventions

- **Event handlers:** Inline `onclick="fn()"` in HTML attributes, not `addEventListener`
- **Arrow functions:** Preferred for short callbacks (`const pad = n => ...`)
- **Variable names:** Short in tight loops (`g`, `t`, `d`, `el`), descriptive for functions
- **Scope:** Everything is globally scoped — no modules, no IIFE, no closures around the script
- **Comments:** Section banner comments only; minimal inline comments; Korean labels
- **CSS:** Heavily compressed (many rules per line); custom properties on `:root` for the color palette
- **IDs:** Kebab-case HTML `id` attributes used as DOM anchors (`getElementById`)
- **No TypeScript, no linting** — no tooling enforces style

## UI / Korean Terminology

| Korean | Meaning |
|--------|---------|
| 할일 | Tasks (main tab) |
| 잔디 | Grass / heatmap tab |
| 히스토리 | History tab |
| 설정 | Settings tab |
| 체크리스트 | Checklist |
| 그룹 | Group / section of tasks |
| 완료 | Complete / done |
| 인증서 | Certification (export completed tasks) |
| 포커스 | Focus / Pomodoro mode |

## Known Constraints

- **No backend** — all data is browser-local; clearing site data wipes everything
- **No tests** — no test runner or test files exist
- **No CI/CD** — no GitHub Actions or other automation
- **Single-file convention** — do not split into multiple files; the project intentionally lives in one `index.html`
- **No external dependencies** — do not add CDN imports or npm packages; keep the app self-contained
- **Korean UI** — keep all user-visible text in Korean to match the existing style
