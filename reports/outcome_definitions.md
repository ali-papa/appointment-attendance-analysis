# Outcome Definitions — Person 1 (Stage 01)

**Project:** Analyze Public-Service Appointment Attendance
**Deliverable:** `data/appointments_raw.csv`, `notebooks/01_definitions_and_data.ipynb`

## 1. Dataset

A synthetic dataset of **8,200 appointment records** (after planted
duplicates — 8,000 "clean" base records before duplication) was generated
with a fixed random seed (42) for reproducibility. Columns:

| Column | Description |
|---|---|
| `appointment_id` | Anonymous record identifier, e.g. `APT00001`. |
| `pseudo_client_id` | Pseudonymous client code, e.g. `C0123`. Not a real identifier; reused across appointments to simulate repeat visits. |
| `appointment_type` | One of: Document Renewal, Inquiry, New Registration, Fee Payment. |
| `booking_date` | Date the appointment was booked. |
| `scheduled_date` | Date the appointment was scheduled for. |
| `scheduled_time` | Time slot of the appointment (09:00–15:45, 15-minute slots). |
| `status` | Raw outcome text: Attended / Missed / Cancelled / Rescheduled (kept intentionally messy — see below). |
| `outcome_group` | Clean, derived classification (see §3). |

No real personal identifiers (name, phone, email, address, national ID)
exist anywhere in the file — checked programmatically in the notebook.

## 2. Outcome definitions

| Status | Meaning |
|---|---|
| **Attended** | Client showed up for the appointment. |
| **Missed** | Client did not show up, and did **not** cancel beforehand. |
| **Cancelled** | Client cancelled before the appointment. Kept completely separate from *Missed*. |
| **Rescheduled** | Appointment was moved to a different date/time — not a missed visit. |

## 3. What counts toward the attendance rate

```
attendance_rate = Attended / (Attended + Missed)
```

`Cancelled` and `Rescheduled` are **excluded from the denominator**. A
cancellation is a communicated, deliberate action, and a reschedule is the
same visit happening at a different time — neither represents a failure to
show up, so folding them into "missed" would distort the rate and
unfairly characterize ordinary administrative behavior.

This rule is encoded in the `outcome_group` column:

| `outcome_group` value | Derived from `status` |
|---|---|
| `Counted-Attended` | Attended |
| `Counted-Missed` | Missed |
| `Excluded-Cancelled` | Cancelled |
| `Excluded-Rescheduled` | Rescheduled |
| *(missing / `NaN`)* | status missing or unrecognized — flagged for Person 2 |

`outcome_group` is derived from a case/whitespace-normalized reading of
`status`, so the classification itself is correct even though the raw
`status` text was left intentionally messy (see below) for the data-quality
stage to clean up.

## 4. Data-quality issues planted on purpose

These are **not** bugs — they were deliberately introduced so Stage 02
(Person 2 and Person 3) has real, realistic problems to find, decide on,
and document. Counts reflect the rows affected at each stage of generation. The first three issues were planted in the 8,000 base records before duplication. Duplicate and near-duplicate rows were then appended, and impossible date orderings were planted afterward in the combined dataset.

| Issue | Rows affected |
|---|---|
| Inconsistent case / stray whitespace in `status` (e.g. `"attended"`, `"ATTENDED"`, `" Attended "`) | 480 |
| Inconsistent case in `appointment_type` (e.g. `"inquiry"` instead of `"Inquiry"`) | 320 |
| Missing `status` values | 200 |
| Exact duplicate rows appended | 120 |
| Same client/date/time/type booked twice under a different `appointment_id` (near-duplicate bookings) | 80 |
| Impossible date ordering — `booking_date` after `scheduled_date` | 49 |

Final row count after duplication: **8,200**.

## 5. Privacy note

All identifiers are synthetic and pseudonymous. The notebook checks programmatically that no columns with forbidden personal-data names (such as name, phone, email, address, or national ID) are present. It does not perform a full scan of cell values for personal information.

## 6. Scope note

This stage only defines outcomes and produces the base dataset — it does
not draw any conclusions about attendance patterns or client behavior.
That analysis happens in later stages, and per the project's guiding
principle, conclusions should stay at the level of operational questions
(e.g. reminder timing), never person-level judgments.
