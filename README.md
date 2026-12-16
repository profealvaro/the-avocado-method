# The Avocado Method — SAP S/4HANA Sales (`C_TS462`) Lab

Practical Order-to-Cash (O2C) and SD–FI integration configuration notes, test runs, and controlled error-recovery drills built around the **`AF26`** (*Alvaro Freight Year 26*) scenario.

## Scope & Baseline
- **Enterprise Structure:** Company Code `1710` | Sales Organization `1710` | Distribution Channel `10` | Division `00` | Plant `1710`
- **Master Data:** Customer `1000853` (`Cust.Pric.Proc` `1`) | Material `TG11`
- **Custom Pricing Signature (`AF26`):**
  - Condition Type: `AF00` (Gross Weight calculation basis)
  - Pricing Procedure: `ZAF26`
  - Pricing Procedure Determination (`/nOVKK`): `1710 | 10 | 00 | A | 1`

## Verified End-to-End O2C Runs
1. **Baseline O2C Flow:** `7029` (Sales Order) → `80007666` (Outbound Delivery) → `4900010260` (Goods Issue) → `90006152` (Billing Document) → `9400000113` (FI Journal Entry)
2. **Controlled `VKOA` Sabotage & Recovery Drill:**
   - **Baseline (`001` | `V` | `KOFI` | `YCOA` | `1710` | `01` | `01` | `ERL`):** G/L Account `41000000`
   - **Fault Injection:** Removed/broke the revenue G/L mapping, executed order `7030` → delivery `80007685` → goods issue `4900010276` → billing document `90006167` saved with `error in account determination` (SD invoice created; FI accounting posting held).
   - **Resolution & Release:** Restored G/L `41000000` in `/nVKOA` and released billing document `90006167` to accounting via `/nVF02` / `/nVFX3`, generating FI Journal Entry `9400000128`.

## Repository Rules
- Keep only verified configuration specs, documented test cycles, and controlled troubleshooting notes.
- Exclude scratch notes, temporary exports, and unverified sandbox experiments.
