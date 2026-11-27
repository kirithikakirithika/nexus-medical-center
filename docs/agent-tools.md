# Nexa AI — Agent Tools Reference

Nexa runs an agent loop: **Plan → Act (call tools over live data) → Synthesize**. Tools read the in-memory store (`DB`) directly, so answers always reflect the current state of the app — including records you just added.

## Tool inventory

| Tool | Type | Returns | Purpose |
|---|---|---|---|
| `getStats` | read | patients, appointments, doctors, beds, occupied, billed | Hospital-wide snapshot |
| `bedOccupancy` | read | per-ward occ/tot/pct | Ward load & critical-capacity detection |
| `lowStockMeds` | read | medicines not "In Stock" | Pharmacy restock alerts |
| `outstandingBills` | read | count + total + items | Revenue collection / insurance follow-up |
| `listAppointments` | read | today's appointments | Schedule & queue |
| `doctorAvailability` | read | per-doctor status/dept | Roster / coverage |
| `searchPatients` | read (takes a query) | matching patients | Lookup by name, phone, or ID |
| `scheduleAppointment` | **write** | created appointment (or failure) | Books a real, persisted appointment |
| `frontOfficeLog` | read | total, open, recent items | Front-office activity & unresolved items |
| `ambulanceStatus` | read | total, available, fleet | Fleet readiness |
| `bloodBankStatus` | read | total units, low/critical groups, all groups | Blood inventory & shortage detection |
| `staffSummary` | read | total, active, on-leave, role counts | Headcount & coverage |
| `payrollStatus` | read | total, pending, count, items | Salary disbursement status |

## Planner routing (`planTools`)

The planner inspects the lowercase query and selects tools. Order matters — write-intent and patient search short-circuit early; targeted domain keywords are checked before the generic overview fallback.

| Keyword(s) in query | Tool(s) selected |
|---|---|
| `schedule … appointment` / `book … appointment` | `scheduleAppointment` (only) |
| `find`/`search`/`lookup` + a name | `searchPatients` (only) |
| `bed` / `occup` / `ward` / `icu` / `ccu` / `capacity` | `bedOccupancy` |
| `stock` / `medic` / `pharmac` / `restock` / `out of stock` | `lowStockMeds` |
| `bill` / `outstanding` / `revenue` / `invoice` / `insurance` / `payment` | `outstandingBills` |
| `appointment` / `queue` | `listAppointments` |
| `doctor` / `specialist` / `coverage` | `doctorAvailability` |
| `front office` / `enquiry` / `visitor` / `complaint` / `reception` / `feedback` | `frontOfficeLog` |
| `ambulance` / `vehicle` / `fleet` / `dispatch` | `ambulanceStatus` |
| `blood` / `donor` / `plasma` / `transfusion` | `bloodBankStatus` |
| `staff` / `hr` / `employee` / `headcount` / `nurse` / `technician` | `staffSummary` |
| `payroll` / `salary` / `wages` / `compensation` | `payrollStatus` |
| (none matched) + overview-style phrasing (`how is`, `today`, `status`, `briefing`, …) | multi-tool overview: `getStats`, `bedOccupancy`, `lowStockMeds`, `outstandingBills`, `bloodBankStatus`, `staffSummary` |
| (none matched) | `getStats` |

## Example queries (also in the suggestion chips)

- **"How is the hospital doing today?"** → multi-tool overview with bed occupancy, pharmacy alerts, outstanding bills, blood bank, and staff.
- **"Show bed occupancy"** → per-ward breakdown + critical-ward callouts.
- **"Any low stock medicines?"** → low/out-of-stock list + restock recommendation.
- **"Any blood bank shortages?"** → total units + low/critical groups + donor-drive recommendation.
- **"Outstanding bills summary"** → outstanding amount, invoice list, insurance follow-up.
- **"Ambulance fleet status"** → available vs total + per-vehicle status.
- **"Find patient Rahul"** → matching patient records.
- **"Schedule appointment for Priya with Dr. S. Kapoor"** → creates a Confirmed appointment (persisted).

## Synthesis

`synthesize(q, plan, obs)` converts each observation into a sentence, adds bold callouts for critical items, and appends a concrete recommendation where relevant (restock within 24h, arrange donor drive, process salaries, insurance follow-up, discharge-planning review). The per-tool reasoning trace is rendered inline above the final answer.
