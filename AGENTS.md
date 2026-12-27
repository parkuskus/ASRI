# Agent notes

- This workspace contains IF3151 IMK milestone/design deliverables, not an application source tree. No build, test, or lint commands are defined here; don't invent them.
- For UG3 (queue screens), use `MS-2/design-reference/Panduan-Development-Desain.md` and `Pemetaan-Layar.md` as the current screen/style references. The `layar/` folder contains screen exports; PDFs are source deliverables.
- UG3 queue state is per doctor and practice session, with the facility as the location. Never combine queue counts, position, or ETA across doctors/sessions. The QR scan direction is unresolved in the references; don't change it by assumption.
- Preserve screen IDs/names from `Pemetaan-Layar.md`; its notes identify navigation-diagram labels that conflict with the canonical mapping. Preserve source task/function codes where they conflict rather than silently renumbering.
- `MS-1/Rangkuman-Hasil-Kerja.md` summarizes requirements and flags source inconsistencies; treat it as a summary, not independent verification. `MS-3/Ref/` contains evaluations of reference prototypes (SyncTax and KosKosan), not requirements for the ASRI healthcare design.
