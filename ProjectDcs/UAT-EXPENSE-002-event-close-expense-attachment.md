# UAT-EXPENSE-002 — Attach event spend to a new or existing report

@BABOK Related: UAT-EXPENSE-002, UC-EXPENSE-007-001, BR-007, FR-EXPENSE-007-001

| | |
|---|---|
| ID | UAT-EXPENSE-002 |
| Status | Draft — not executed |
| Module | ksf_FA_TravelExpense |
| Environment | FA 2.4.19 + ksf_FA_TravelExpense, MySQL |

## Use Cases

- `ksf_FA_TravelExpense/ProjectDcs/UC-EXPENSE-007-001-new-or-existing-expense.md`

## Test Cases

### UAT-EXPENSE-002-001-new-report

**Given** a closed event with spend,
**When** the attendee chooses NEW report,
**Then** a header is created from DTO metadata and lines saved against it.

### UAT-EXPENSE-002-002-existing-report

**Given** an open travel request,
**When** the attendee chooses EXISTING,
**Then** event lines append to it via add_expense().

## Relationships

**Use Cases:** `ksf_FA_TravelExpense/ProjectDcs/UC-EXPENSE-007-001-new-or-existing-expense.md`

**Parent:** `ksf_FA_TravelExpense/ProjectDcs/UC-EXPENSE-007-001-new-or-existing-expense.md`
**Requirements covered:** BR-007, FR-EXPENSE-007-001
**Tests:** _none_
