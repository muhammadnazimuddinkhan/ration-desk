# Plan: 01 Families

- Spec: specs/01-families/spec.md

> A plan says HOW. Do not add new rules here. If a rule is missing, add it to the spec first.

## 1. Approach
All 35 acceptance criteria across R1–R10 are validated before any family data is saved. Input fields validated: head of family name (required), CNIC format 5-7-1 (e.g., 42101-1234567-1), phone 11 digits starting with 03, area from approved list (Naya Nazimabad, Orangi, Korangi, Lyari, Malir), family members a whole number 1–20, whole-number income in rupees. Income per person = total income ÷ members determines eligibility tier: ≤8000 eligible, >8000 and ≤12000 review, >12000 not eligible. CNIC uniqueness enforced to prevent duplicate registrations. CNIC masked as 42101-*******-1 on display. On any validation failure, the entire save is rejected and clear error messages are shown for all invalid fields.

## 2. Files
| File | New or changed | What it does |
|---|---|---|
| `lib/ration-desk.ts` | changed | Business rules: CNIC format validation, phone format validation, income-per-person eligibility calculation, CNIC uniqueness check, CNIC masking. Two functions exist but are stubs (throw "Not built yet"): `maskCNC` and `createRationDesk`. Four functions are genuinely missing and need to be built: `validateCNIC`, `validatePhone`, `calculateEligibility`, `isCNICDuplicate`. |
| `specs/01-families/spec.md` | unchanged | Specification and 35 acceptance criteria (already completed, 35 criteria across R1–R10) |
| `app/families/registration-page.tsx` | proposed | React page for family registration with validation (not yet created; app/ currently has only globals.css, layout.tsx, page.tsx) |
| `tests/families.test.ts` | proposed | Vitest test file for all R1–R10 criteria (not yet created; tests/ currently has only setup.test.ts) |

## 3. Data
### Family record shape
```typescript
interface Family {
  id: string;
  headOfFamily: string;
  cnic: string;        // formatted as 42101-1234567-1
  phone: string;       // 11 digits starting with 03
  area: string;        // one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir
  members: number;     // 1-20, whole number
  income: number;      // whole rupees (monthly income of whole family)
  eligibility: 'eligible' | 'review' | 'not-eligible';
  createdAt: Date;
}
```

### Example
```json
{
  "id": "fam-001",
  "headOfFamily": "Ahmed Khan",
  "cnic": "42101-1234567-1",
  "phone": "03001234567",
  "area": "Korangi",
  "members": 5,
  "income": 25000,
  "eligibility": "eligible",
  "createdAt": "2026-12-14T10:30:00Z"
}
```

## 4. Functions in `lib/ration-desk.ts` — Existing vs Missing
| Function | Status | Input | Output | Rules |
|---|---|---|---|---|
| `maskCNC(cnic: string): string` | **Existing** (stub) | full CNIC | masked as `42101-*******-1` | R9 |
| `createRationDesk(saved?: DeskData): RationDesk` | **Existing** (stub) | optional saved data | RationDesk object | all rules |
| `validateCNIC(cnic: string): boolean` | **Missing** | CNIC string | `true` if matches `5-7-1` format | R2 |
| `validatePhone(phone: string): boolean` | **Missing** | Phone string | `true` if 11 digits and starts with `03` | R3 |
| `calculateEligibility(income: number, members: number): 'eligible' \| 'review' \| 'not-eligible'` | **Missing** | income, members | eligibility tier based on income per person | R8 |
| `isCNICDuplicate(existing: Family[], newCnic: string): boolean` | **Missing** | existing families, new CNIC | `true` if CNIC already registered | R7 |

## 5. Screens
- **Registration form**: Fields for head of family name, CNIC, phone, area selector, family members count, monthly income. Submit button saves only if all validations pass. Error messages shown for each invalid field; on failure, no data is saved.
- **Family list page** (proposed): Would display all registered families with masked CNIC (`42101-*******-1`), head of family name, area, members, income, and eligibility status. Summary counts per eligibility tier. Not yet implemented — app/ has no family pages yet.

## 6. Test plan — All 35 acceptance criteria (R1–R10)
| Test name | Criterion | Check |
|---|---|---|
| R1-a: valid head of family name | R1 | name stored on submit |
| R1-b: empty head of family name | R1 | no data saved, error "Head of family name is required" shown |
| R2-a: valid CNIC format | R2 | CNIC accepted and stored masked |
| R2-b: invalid CNIC (missing digit) | R2 | rejected, error "CNIC must be in format 5-7-1 format" shown |
| R2-c: invalid CNIC (extra digit) | R2 | rejected, error "CNIC must be in format 5-7-1 format" shown |
| R3-a: valid phone | R3 | phone accepted and stored |
| R3-b: phone too short | R3 | rejected, error "Phone must be 11 digits starting with 03" shown |
| R3-c: phone not starting with 03 | R3 | rejected, error "Phone must start with 03" shown |
| R4-a: valid area — Korangi | R4 | area stored |
| R4-b: valid area — Naya Nazimabad | R4 | area stored |
| R4-c: valid area — Orangi | R4 | area stored |
| R4-d: valid area — Lyari | R4 | area stored |
| R4-e: valid area — Malir | R4 | area stored |
| R4-f: invalid area — Gulshan | R4 | rejected, error "Area must be one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir" shown |
| R4-g: invalid area — Invalid Area | R4 | rejected, error "Area must be one of: Naya Nazimabad, Orangi, Korangi, Lyari, Malir" shown |
| R5-a: valid members (5) | R5 | family created with 5 members |
| R5-b: members 0 | R5 | rejected, error "Family members must be between 1 and 20" shown |
| R5-c: members 25 | R5 | rejected, error "Family members must be between 1 and 20" shown |
| R5-d: members 1 | R5 | family created with 1 member |
| R5-e: members 20 | R5 | family created with 20 members |
| R5-f: members 21 | R5 | rejected, error "Family members must be between 1 and 20" shown |
| R5-g: members 1.5 (fractional) | R5 | rejected, error "Family members must be a whole number" shown |
| R6-a: valid income (20000) | R6 | income stored |
| R6-b: income −500 (negative) | R6 | rejected, error "Income must be a whole number of rupees" shown |
| R7-a: duplicate CNIC | R7 | second registration rejected, error "CNIC already exists" |
| R8-a: eligible (≤8000 per person, 4 members, income 25000 → 6250/p) | R8 | eligibility tier correct |
| R8-b: review (4 members, income 40000 → 10000/p) | R8 | eligibility tier correct |
| R8-c: not eligible (4 members, income 60000 → 15000/p) | R8 | eligibility tier correct |
| R8-d: exactly Rs 8000 per person (1 member, income 8000) | R8 | eligible (<=8000) |
| R8-e: exactly Rs 12000 per person (1 member, income 12000) | R8 | review (>8000 and <=12000) |
| R8-f: Rs 8001 per person (1 member, income 8001) | R8 | review (>8000 and <=12000) |
| R8-g: Rs 12001 per person (1 member, income 12001) | R8 | not eligible (>12000) |
| R9-a: CNIC masking | R9 | displayed as `42101-*******-1` |
| R10-a: multiple invalid fields (invalid CNIC + empty income) | R10 | no data saved, clear error message shown |
| R10-b: multiple invalid fields (invalid CNIC + empty income + empty members) | R10 | no data saved, error messages for all invalid fields shown |

## 7. Risks
- **Invalid CNIC formats**: Mitigated by `validateCNIC` function with test coverage for too short, too long, missing dashes.
- **Phone number validation**: Mitigated by `validatePhone` function with test cases for too short and wrong prefix.
- **Income per person boundary conditions**: Mitigated by exact boundary tests at Rs 8000 (eligible), Rs 12000 (review), Rs 8001 (review), Rs 12001 (not eligible).
- **Duplicate CNIC**: Mitigated by `isCNICDuplicate` function with test for second registration with same CNIC.
- **Family size boundary**: Mitigated by tests for members=1 (valid), members=20 (valid), members=21 (rejected), and fractional 1.5 (rejected).
- **Empty fields / multiple invalid inputs**: Mitigated by comprehensive validation that rejects the entire save and shows all relevant error messages; no data is saved until all fields are valid.