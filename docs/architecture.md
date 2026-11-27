# Architecture

Nexus Medical Center is a single self-contained HTML file: markup, CSS, and vanilla JavaScript with **no framework, no bundler, no dependencies, and no network calls**. It runs from `file://`.

## Runtime data model

```
SEED  ──(first load)──▶  DB (in-memory)  ──(saveDB)──▶  localStorage["nexus_db_v3"]
                              ▲                              │
                              └────(loadDB)──────────────────┘
```

- `SEED` is a constant object holding the initial demo data for every collection.
- `loadDB()` reads `localStorage["nexus_db_v3"]`; if absent or corrupt, it deep-clones `SEED`.
- `saveDB()` serializes `DB` back to `localStorage`.
- `nextId(coll, prefix)` generates IDs like `PT-1008` from the current collection length.
- The store key is versioned (`_v3`) so schema changes force a clean re-seed instead of crashing on missing collections.

Collections: `patients, doctors, appointments, departments, beds, pharmacy, lab, billing, frontOffice, ambulance, bloodBank, staff, payroll`.

## Rendering pipeline

```
NAV (grouped) ──▶ renderNav() ──▶ sidebar
go(id) ──▶ VIEWMAP[id]() ──▶ #content.innerHTML
```

- `NAV` — grouped nav definition (Main, Clinical, Operations, Support, HR & Finance, Intelligence, System).
- `VIEWMAP` — maps each nav id to a view function (`vDashboard`, `vPatients`, …).
- `go(id)` — sets the active nav item, renders the view, updates the breadcrumb.
- Helpers: `table(heads, rows, acts)` renders a sortable-style table with action buttons; `pill(status)` maps a status string to a color class; `toolbar(title, key, label)` renders a section header with an **Add** button wired to the correct collection key.

## CRUD

```
openAdd(coll) / openEdit(coll, item)  ──▶  formFor(coll, item)  ──▶  modal
saveModal()  ──▶  reads fields[coll]  ──▶  derives status/id  ──▶  push or merge  ──▶  saveDB()  ──▶  go(CURRENT)
delRec(coll, id)  ──▶  filter  ──▶  saveDB()
```

- `formFor(coll, item)` returns module-specific form HTML; selects for patient/doctor/department/role/blood-group/staff are populated from the live store, with existing values pre-selected on edit.
- `saveModal()` reads each module's field list, derives computed fields (e.g. pharmacy status from stock, blood-bank status from units, appointment department from doctor), assigns an ID, then either merges into the existing item or pushes a new one.
- The `toolbar(title, key, label)` signature intentionally takes the **collection key** separately from the display label, so the Add button calls `openAdd(key)` correctly. (An earlier version passed the label as the key, which silently created orphan records — fixed.)

## Login

Six role buttons seed `ROLE` and the avatar; `doLogin()` reveals the app shell and renders the dashboard. Any password is accepted in the demo.

## Nexa agentic AI — the agent loop

```
sendAI(q)
  │
  ├─ planTools(q)          ──▶  ["bloodBankStatus", ...]      (keyword routing)
  ├─ trace: "Plan: …"
  └─ step() chain (setTimeout-paced):
        for each tool t:
           args = extractArgs(q, t)        (only for searchPatients / scheduleAppointment)
           res  = TOOLS[t](...args)        ──▶ reads/writes LIVE DB
           obs[t] = res
           trace: "Tool: …  {result}"
        synthesize(q, plan, obs)           ──▶  final answer
```

- **TOOLS** — 13 functions, each operating on the live store. Twelve are read-only inspectors; `scheduleAppointment` is a write-action that pushes a real appointment and calls `saveDB()`.
- **planTools(q)** — keyword router. Targeted domain keywords are checked first (bed, pharmacy, billing, front office, ambulance, blood, staff, payroll…); only if nothing matches does it fall back to the multi-tool overview. Write-intent (`schedule/book appointment`) and patient search return early.
- **synthesize(q, plan, obs)** — turns each observation into a sentence, with bold callouts and recommendations (e.g. "arrange a donor drive", "process salaries to close the month").
- The reasoning trace (plan + per-tool results) is rendered inline so you can see the agent think.

## Daily Briefing

`REAL_BRIEFING` is a static, LLM-generated operations briefing produced once by a large language model reasoning over the seeded snapshot. It is embedded as HTML and shown in the **Daily Briefing** tab and mirrored in `docs/nexa-ai-briefing.md`.

## Styling & responsiveness

- CSS variables drive the palette; status pills reuse a small color map.
- Layout uses CSS grid with module columns; `.stats`, `.charts`, and `.ops` grids collapse at 1024px and 760px breakpoints.
- Tables are wrapped in `overflow-x: auto` containers so wide tables scroll inside their panel instead of stretching the page.
- Verified: no horizontal overflow at 375px / 768px / 1440px.
