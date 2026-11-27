# Features — per module

All modules support **Add / Edit / Delete** via a modal form. Records persist in `localStorage` (`nexus_db_v3`) and survive reloads. Status pills are color-coded (ok / info / warn / danger / mute).

## Dashboard
- **Stat row 1 (clinical/financial):** Total Patients, Appointments, Active Doctors, Total Billed.
- **Stat row 2 (operations):** Total Staff (active count), Ambulances Ready (of fleet), Blood Units (low-group count), Pending Payroll (unpaid count + amount).
- **12-month visits** bar chart (OPD + IPD).
- **Doctors by Department** donut chart (inline SVG) with legend.
- **Bed Occupancy** per ward with colored progress bars (green / amber / red by load).
- **Today's Appointments** table.
- **Operations at a glance:** Front Office recent entries, Ambulance fleet status, Blood Bank group cards.

## Appointments
ID format `AP-####`. Fields: Patient (select), Doctor (select), Time, Status (Confirmed / Pending / Completed / Cancelled). Department is auto-derived from the selected doctor.

## Patients
ID format `PT-####`. Fields: Name, Phone, Age, Gender, Department (select), Status (Active / Admitted / Discharged), Last Visit.

## Doctors
ID format `DR-##`. Fields: Name, Specialization, Department (select), Fee (₹), Phone, Status (Available / On Leave / In Surgery).

## Departments
ID format `D-#`. Fields: Department Name, Head, Beds, Location. Doctor count preserved on edit.

## Bed Management
Summary stats (Total / Occupied / Available / Occupancy %) plus per-ward table. Ward fields: Ward Name, Type (General / Private / ICU / Critical), Total, Occupied.

## Front Office
ID format `FO-####`. Fields: Type (Enquiry / Visitor / Complaint / Appointment / Feedback), Name, Phone, Time, Purpose, Status (Open / In Progress / Resolved).

## Ambulance
ID format `AMB-####`. Summary stats (Fleet / Available / On Duty+Maintenance). Fields: Vehicle, Driver, Phone, Status (Available / On Duty / Maintenance).

## Blood Bank
ID format `BB-####`. Visual group cards + table. Fields: Blood Group (A+/A-/B+/B-/O+/O-/AB+/AB-), Units. **Status is auto-derived:** 0 units → Critical, <5 → Low, otherwise Adequate. Summary shows Total Units, Groups, Low/Critical count.

## Pharmacy
ID format `MED-###`. Fields: Medicine, Category, Stock, Price (₹), Supplier. **Status auto-derived:** 0 → Out of Stock, <50 → Low Stock, else In Stock.

## Pathology / Lab
ID format `LAB-###`. Fields: Patient (select), Test, Department (Biochemistry / Hematology / Radiology / Cardiology), Price (₹). Collected date and Pending status set on create.

## Billing
ID format `INV-####`. Summary stats (Total Billed / Collected / Outstanding / Invoices). Fields: Patient (select), Type (OPD Consultation / IPD / Lab Tests / Pharmacy), Amount (₹), Mode (Cash / UPI / Card / Insurance). Date and Pending status set on create.

## Staff / HR
ID format `EMP-####`. Fields: Name, Role (Nurse / Technician / Receptionist / Pharmacist / Driver / Security / Admin), Department (select), Phone, Salary (₹), Status (Active / On Leave).

## Payroll
ID format `PAY-####`. Summary stats (Total Payroll / Paid / Pending / Employees). Fields: Employee (select from staff), Month, Basic (₹), Net (₹), Status (Pending / Paid / Processed).

## Reports
Nine pre-built MIS report cards: OPD Daily, IPD Discharge Summary, Revenue Collection, Pharmacy Sales, Lab Turnaround, Bed Occupancy, Doctor Performance, Patient Demographics, Insurance Claims. (Generation is stubbed for demo.)

## Settings
Hospital name, currency, timezone, appointment slot, Nexa AI enable toggle, data-store indicator, and **Reset Demo Data** (clears `nexus_db_v3` and re-seeds).

## Nexa AI
- **Chat tab:** agentic loop with live reasoning traces (Plan → Tool calls → Synthesis).
- **Daily Briefing tab:** real LLM-generated operations briefing covering bed occupancy, pharmacy alerts, revenue, appointments, and prioritized recommendations.
