# Project Review: CNBE2026 S17 - Module A (ReClaim REST API)

## Summary

Process 1 (content) and Process 2 (marking scheme conversion) are largely complete and **MITS-compliant** on disk. Required files and section order are present; `marking-scheme.json` totals **34** and matches the mark distribution table. Remaining issues are mostly clarity/duplication in the project description, dual Bruno collections under `assets/`, and minor naming inconsistencies between the guide, description, and JSON WSOS labels. No blocking structural defects were found for integration once working files are cleaned up.

## Issues Found

### Critical Issues

None.

### Important Issues

1. **Overlapping setup guidance in `project-description.md`**  
   Base URL mounting, asset locations, JSON-only responses, and Bruno assessment are stated in both **General Description of Project and Tasks** and **Requirements → Setup / Testing your work**. Competitors can follow either block, but the repetition adds length and slight risk of drift if one place is edited later. Prefer keeping operational detail under **Requirements** and a shorter overview in **General Description**.

2. **Two Bruno collections in `assets/`**  
   Both `assets/api-tests/` and `assets/api-test-new/` exist. The task text correctly points only to `assets/api-tests/`. The extra folder is not referenced and may confuse competitors or markers about which suite is authoritative. Recommend removing or clearly documenting `api-test-new` outside the assessed materials (not as a new requirement).

3. **WSOS label wording inconsistency**  
   - Guide template: “Work organization and **self-management**”, “**Front-End** / **Back-End** Development”  
   - `project-description.md` mark table: “Work organization and **management**”, Front-End / Back-End  
   - `marking-scheme.json` `wsosSections`: “Frontend Development”, “Backend Development” (no hyphens)  
   Meaning is clear and points align; for polish, align labels with the MITS guide (or with the Excel source) consistently across description and JSON.

4. **Editor vs disk risk**  
   The IDE may still show an older unsaved `project-description.md` (original `dist/` wording). On disk the MITS version is correct (`assets/`, required `##` sections). Confirm the file is saved/reloaded before publishing.

### Minor Issues

1. `totalMark` is stored as `34.0` (float). Prefer integer `34` for consistency with other schemes.
2. Mark distribution rows for WSOS 1, 3, and 4 are **0**. Accurate for Module A-only marks, but unusual visually; optional note that this module awards only sections 2 and 5.
3. `metadata.json` `url` points at `https://github.com/marketable-it-skills/s17-cnbe2026-module-a` — verify the remote exists when publishing.
4. README uses a typographic apostrophe in “Airport’s”; fine for Markdown, ensure encoding stays UTF-8 on publish.

## Content Quality Issues

### Duplicate Content

| Topic | Where repeated | Suggestion |
| ----- | -------------- | ---------- |
| Bruno suite / assessment | Introduction, General Description, Testing your work, Assessment | Keep full Bruno instructions under Testing + Assessment; shorten Introduction to one sentence |
| 30 endpoints | General Description, General requirements | Keep once in General Description; General requirements can say “as specified above” |
| API base URL / mount path | General Description, Setup | Keep detailed wording in Setup only |
| JSON-only responses | Setup, General requirements | Keep under General requirements; Setup can omit |

No harmful contradiction was found between duplicates (after `dist/` → `assets/` remap).

### Language and Clarity

- Overall language is clear and technical; endpoint contracts remain precise.
- Seed-data `#### Terminals` vs later `### Terminals` (endpoints) is structurally valid but easy to confuse when skimming; optional rename of the seed heading to “Terminal seed data” (wording-only, no requirement change).
- No significant grammar defects spotted in README/metadata.

## Compliance Checklist

- [x] README.md structure (title, description, skill domain, origin, links, MITS blurb)
- [x] project-description.md header hierarchy (`#` / `##` / `###` / `####`)
- [x] All required sections present and in order
- [x] metadata.json valid and complete
- [x] marking-scheme.json valid (9 sub-criteria, 69 aspects, total 34)
- [x] Assets organized (`database`, `data`, `api-docs`, `api-tests`; optional cleanup for `api-test-new`)
- [x] No broken image references (none used)
- [ ] No unnecessary duplicate content (see Important #1 — recommended cleanup)
- [x] Clear and grammatically correct language (minor polish only)

## Recommendations

1. Optional content pass: trim duplicated setup/assessment wording in `project-description.md` without removing any endpoint or business rule.
2. Decide fate of `assets/api-test-new/` (remove from competitor package or keep only for authors).
3. Align WSOS section display names across description and `marking-scheme.json`.
4. After fixes (or if accepting current state), run the final clean-up of working files listed below.

## Mark alignment check

| Source | Total |
| ------ | ----: |
| `project-description.md` Mark distribution | 34 |
| `marking-scheme.json` `totalMark` / aspect sum | 34 |
| WSOS 2 / 5 | 1 / 33 |

---

## Proposed final clean-up (awaiting confirmation)

Per Process 3, the following working files can be removed after you confirm. Standardized deliverables will be kept.

**In the project folder:**

- `projectplan.md`
- `marking/marking_scheme.xlsx` (Excel source already converted to JSON)

**In the converter folder** (`.claude/skills/mits-project-task-updater/scripts/xlsx-to-json/`):

- `marking-scheme-raw.json`
- `marking-scheme-structured.json`
- `new-marking-scheme.json`

Reply **yes** to delete these, or say which to keep.
