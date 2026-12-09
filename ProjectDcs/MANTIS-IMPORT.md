# MANTIS-IMPORT — Imported Mantis items for ksf_FA_TravelExpense

**Repo:** `ksf_FA_TravelExpense`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 1 total (1 active, 0 resolved historical) — Idea 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Ideas / Proposals

### Mantis #0000061 — Expense Claim module
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000061 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=61
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Remember IBM and CPR online expense claim tools?
> 
> Single Entry accounting for common items (Hotel, car, plane, train, meals, etc) and place to attached scanned receipts.
> 
> Notes/Comments so we can record meals - who was there. Or justification for the receipts for other than hotel/plane ticket
> 
> Backend that recognizes common items and places into appropriate GLs.
> 
> Need way to select which business entity (KSF) and user
> 
> AGS - need way to select member, common expense type, project.
> 
> Could be a Contact Form 7 tie-in. Does CF7 allow us to choose projects?

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000061](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=61) | UC | [`UC-TE-001-expense-claim-module.md`](UC-TE-001-expense-claim-module.md) |
