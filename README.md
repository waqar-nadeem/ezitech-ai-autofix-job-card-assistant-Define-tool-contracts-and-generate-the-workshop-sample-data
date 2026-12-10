# AutoFix Workshop Job-Card Assistant (Task 1: Tool Contracts & Sample Data)

> **Disclaimer:** All workshop notes, vehicle labels, parts SKUs, and labour figures in this repository are **100% synthetically generated** (`is_synthetic = True`). No real customer names, phone numbers, VINs, or vehicle registration plates are used anywhere.

## Overview
AutoFix Workshop's front desk writes repair job cards by hand and frequently omits replacement part SKUs, standard labour-hour estimates, and mandatory workshop safety precautions. This repository establishes the **Tool Contracts** and **Synthetic Dataset** (Task 1 of 6) for an AI job-card assistant that drafts structured, advisor-editable job cards using safe, read-only tool calls.

---

## Repository Structure
```text
├── contracts/
│   └── tool_contracts.md           # Formal contracts (inputs, outputs, errors, prohibitions)
├── data/
│   ├── job_card_notes.csv          # 40 generated front-desk job-card notes (CSV)
│   ├── job_card_notes.json         # 40 generated job-card notes with metadata (JSON)
│   └── parts_labour_reference.csv  # Synthetic parts catalog & standard labour table
├── scripts/
│   └── generate_sample_data.py     # Reproducible script to regenerate all sample data
├── .gitignore                      # Standard Python ignore rules
├── requirements.txt                # Python dependencies (pandas, Faker)
└── README.md                       # Project documentation & contract summary
```

---

## Tool Contracts Summary
Full JSON schemas and edge-case specifications live in [`contracts/tool_contracts.md`](contracts/tool_contracts.md).

### 1. `parts_lookup`
* **Purpose:** Searches the synthetic AutoFix reference catalog for replacement parts matching a component keyword or SKU.
* **Inputs:** `query` (string, required), `vehicle_category` (`sedan | suv | hatchback | light_truck | universal`), `max_results` (int, 1–10).
* **Outputs:** `status` (`ok | not_found | ambiguous`), `matches` (list of `{sku, part_name, system, unit_price_usd, stock_status}`), `disclaimer`.
* **Error Cases:**
  * `INVALID_QUERY`: Empty or `< 2` character query returns a validation error.
  * `PART_NOT_FOUND`: Returns `status: "not_found"` with empty matches rather than guessing.
  * `AMBIGUOUS_PART`: Broad queries (e.g., `"filter"`) return top candidates with `status: "ambiguous"`.
  * `CATALOG_UNAVAILABLE`: Raises `ToolExecutionError` if the reference file cannot be read.
* **Must Never Do:** Never invent SKUs or prices, never place supplier orders or mutate inventory, never infer customer PII, and never recommend safety-critical cross-class substitutions.

### 2. `labour_hour_estimate`
* **Purpose:** Retrieves standard book-time labour hours and estimated labour costs for a repair operation.
* **Inputs:** `operation_code` (string, required), `vehicle_category` (enum), `severity` (`standard | seized_or_corroded`).
* **Outputs:** `status` (`ok | unknown_operation | requires_inspection`), `operation_code`, `operation_name`, `estimated_hours`, `hourly_rate_usd`, `estimated_labour_cost_usd`, `requires_advisor_approval`.
* **Error Cases:**
  * `UNKNOWN_OPERATION`: Unmapped task returns `0.0` hours and sets `requires_advisor_approval: true`.
  * `UNCLEAR_FAULT_INSPECTION`: Vague symptoms (e.g., `"weird noise"`) default to a `1.0 hr` diagnostic inspection instead of guessing repair time.
  * `INVALID_CATEGORY`: Rejects unsupported vehicle categories with a `400` validation error.
* **Must Never Do:** Never issue binding customer quotes/invoices, never guess hours for major engine/transmission rebuilds, never waive diagnostic time on unclear faults, and never override shop labour rates.

### 3. `safety_checklist`
* **Purpose:** Provides mandatory PPE, pre-work lockout/isolation steps, and post-repair checks for the target vehicle subsystem.
* **Inputs:** `system` (`brakes | electrical_battery | high_voltage_hybrid_ev | engine_cooling | suspension_steering | fuel_exhaust | general_maintenance`), `vehicle_powertrain` (`ice | hybrid | ev | unknown`).
* **Outputs:** `status` (`ok | escalate_certified_tech`), `system`, `risk_level`, `ppe_required`, `pre_work_checks`, `post_work_verification`, `mandatory_signoff`.
* **Error Cases:**
  * `UNSUPPORTED_SYSTEM`: Falls back to `general_maintenance` with a manual review warning.
  * `HIGH_VOLTAGE_ESCALATION`: Hybrid/EV high-voltage jobs return `status: "escalate_certified_tech"` with `risk_level: "critical"`.
  * `HAZARDOUS_REQUEST_REFUSAL`: Immediately refuses requests to bypass ABS, airbags, SRS, or emissions controls.
* **Must Never Do:** Never sign off a vehicle as road-safe on behalf of a mechanic, never provide instructions to bypass safety interlocks, and never omit high-voltage precautions.

---

## Regenerating the Sample Data
To rebuild `data/job_card_notes.csv`, `data/job_card_notes.json`, and `data/parts_labour_reference.csv` from scratch:

```bash
pip install -r requirements.txt
python scripts/generate_sample_data.py
```

The dataset includes **28 clear job cards** and **12 deliberately messy/edge-case job cards** (missing parts, vague symptoms, incomplete shorthand, hybrid/EV high-voltage escalations, and an unsafe bypass request) to thoroughly test downstream error handling and guardrails in Tasks 2–4.
