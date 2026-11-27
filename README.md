# Nexus Medical Center — AI-Powered Hospital Management System

A working, single-file Hospital Management System (HMS) demo with a built-in **agentic AI assistant (Nexa)** that plans, calls tools over your live data, observes the results, and responds with analysis and recommendations.

> **No install. No server. No build step.** Just open `index.html` in any modern browser. All data lives in your browser's `localStorage`, so every add / edit / delete survives a page reload.

---

## Quick start

1. Download and unzip this project.
2. Open `index.html` in Chrome, Edge, Firefox, or Safari (desktop or mobile).
3. On the login screen, pick any role (Admin, Doctor, Receptionist, Pharmacist, Accountant, Nurse) and click **Sign In** — any password works in this demo.
4. Explore the sidebar modules, or click **✦ Nexa AI** in the top bar to use the agentic assistant.

To reset all data back to the seeded demo state: open **Settings → Reset Demo Data**.

---

## What's inside

### Modules (17 nav items)
| Group | Module | What it does |
|---|---|---|
| Main | **Dashboard** | Live stat cards, 12-month visits chart, doctors-by-department donut, bed occupancy bars, plus an operations-at-a-glance panel (front office, ambulance, blood bank) |
| Main | **Appointments** | Schedule & queue, full CRUD |
| Clinical | **Patients** | Patient master records (PT-####) |
| Clinical | **Doctors** | Doctors & specialists directory (DR-##) |
| Clinical | **Departments** | Clinical departments |
| Clinical | **Bed Management** | Ward & bed occupancy with live % bars |
| Operations | **Front Office** | Enquiry / visitor / complaint / feedback log (FO-####) |
| Operations | **Ambulance** | Fleet roster with driver, phone, status (AMB-####) |
| Operations | **Blood Bank** | Per blood-group inventory, auto stock status (BB-####) |
| Support | **Pharmacy** | Inventory & dispensing, auto low/out-of-stock (MED-###) |
| Support | **Pathology / Lab** | Test requests & results (LAB-###) |
| Support | **Billing** | Invoices & payments with paid/outstanding totals (INV-####) |
| HR & Finance | **Staff / HR** | Non-doctor staff master (EMP-####) |
| HR & Finance | **Payroll** | Monthly salary records with paid/pending totals (PAY-####) |
| Intelligence | **Nexa AI** | Agentic assistant chat + real LLM-generated Daily Briefing |
| System | **Reports** | 9 pre-built MIS report cards |
| System | **Settings** | Hospital config + data reset |

Every module supports **Add / Edit / Delete** through a modal form, and changes persist in `localStorage`.

### Roles
Six login roles — **Admin, Doctor, Receptionist, Pharmacist, Accountant, Nurse**. The role seeds the avatar and is surfaced in the header. (Role-based view restrictions are a planned enhancement — see `docs/roadmap.md`.)

### Nexa — the agentic AI
Nexa is not a canned chatbot. Each message runs a real **agent loop**:

1. **Plan** — the planner inspects your question and selects the tools needed.
2. **Act** — each tool is called over the **live** store, and the result is shown as a reasoning trace.
3. **Synthesize** — the observations are combined into a plain-language answer with recommendations.

One tool, `scheduleAppointment`, is a **write-action**: it creates a real appointment that persists in the store.

Try the suggestion chips, or ask things like:
- *"How is the hospital doing today?"* (multi-tool overview)
- *"Any blood bank shortages?"*
- *"Ambulance fleet status"*
- *"Schedule appointment for Priya with Dr. S. Kapoor"*

The **Daily Briefing** tab shows a real LLM-generated operations briefing produced by Nexa over the live snapshot. See `docs/nexa-ai-briefing.md`.

---

## Project structure
```
nexus-medical-center/
├── index.html                  # the entire app (HTML + CSS + JS, self-contained)
├── README.md                   # this file
├── LICENSE                     # MIT
└── docs/
    ├── features.md             # per-module feature breakdown
    ├── architecture.md         # how the app is built (store, views, CRUD, agent loop)
    ├── agent-tools.md          # reference for all 13 Nexa tools + example queries
    ├── nexa-ai-briefing.md     # today's AI-generated Daily Briefing
    └── roadmap.md             # what's planned toward full demo-site parity
```

---

## Tech notes
- **Single self-contained HTML file** — inline CSS and vanilla JavaScript, no frameworks, no bundler, no dependencies. It runs from `file://` with zero setup.
- **Persistence** — `localStorage` under the key `nexus_db_v3`. Bumping the key forces a clean re-seed when the schema changes.
- **Responsive** — tested at 375px (mobile portrait), tablet, and 1440px desktop. No horizontal overflow on any module.
- **Charts** — pure inline SVG (donut) and CSS bars; no chart library.
- **No backend / no network calls** — fully offline. The Daily Briefing was generated once by an LLM and is embedded as static content; the in-app agent reasons locally.

## Browser support
Any evergreen browser (Chrome, Edge, Firefox, Safari). Works on desktop and mobile.

## License
MIT — see `LICENSE`. Seeded names and figures are fictional demo data.
