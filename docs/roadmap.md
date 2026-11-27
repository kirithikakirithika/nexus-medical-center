# Roadmap — toward full demo-site parity

This build covers the core clinical, operational, support, and HR/finance surface of a Hospital Management System plus an agentic AI assistant. The items below are the remaining surfaces from a typical commercial HMS demo site, in suggested priority order.

## High priority
- **Role-based access control** — restrict modules/actions per logged-in role (e.g. Receptionist cannot access Payroll; Pharmacist cannot access Billing). The role is already captured at login; the view layer needs per-role NAV filtering and action gating.
- **HR leave & attendance** — leave requests, approval workflow, and daily attendance打卡, feeding into Payroll.
- **Insurance / TPA claims** — claim creation, pre-auth tracking, insurer-wise aging, and linkage to IPD billing.
- **Radiology / imaging queue** — modality-wise (X-ray / USG / CT / MRI) request queue with reporting status, separate from the lab module.

## Medium priority
- **Assets / Biomedical equipment** — equipment register, AMC/CMC tracking, maintenance schedule, calibration due dates.
- **Electronic Medical Record (EMR) per patient** — visit notes, vitals, prescriptions, diagnoses (ICD-10), allergies, and a longitudinal timeline per patient.
- **Pharmacy dispensing & billing integration** — issue against a prescription, auto-deduct stock, and post a pharmacy invoice.
- **IPD management** — admissions, bed allotment, discharge summary, and daily room charges flowing into billing.
- **Doctor consultation notes & e-prescription** — structured Rx with drug-interaction checks against the pharmacy catalog.

## Lower priority / polish
- **Front-office call log & visitor pass printing.**
- **Ambulance dispatch trip log** — pickup/drop, mileage, and per-trip billing.
- **Blood donor registry & camp management** — donor eligibility, last donation date, and camp drives replenishing the blood bank.
- **Reports export** — real PDF/Excel generation (currently stubbed) for the nine MIS cards.
- **Multi-hospital / branch support** — switchable hospital context in Settings.
- **Notifications** — in-app alerts for low stock, critical beds, pending payroll, and overdue claims.

## Agent (Nexa) enhancements
- **More write-actions** — admit/discharge a patient, restock a medicine, mark an invoice paid, dispatch an ambulance — each as a verified agent tool.
- **Live LLM backend** — wire the chat (and on-demand briefing regeneration) to a real model via the z-ai SDK, replacing the static embedded briefing.
- **Cross-domain reasoning** — let the agent chain tools itself (e.g. "if ICU is full, which doctors are available to fast-track discharges?") rather than relying on a fixed planner.
- **Proactive alerts** — a startup self-scan that surfaces the top risks without being asked.
