# Change 025: 2026-2027 First Affiliation

## Date

2026-12-06

## Objective

Update the public first-affiliation procedure and the seasonal structured
data for the 2026-2027 season. Replace the incorrect athlete information PDF
with the corrected supplied form while preserving its public URL.

## Changes

- Added separate 2026-2027 first-affiliation seasonal data and fees.
- Updated the first-affiliation steps for submission, payment, clothing and
  LBFA/Twizzit validation.
- Preserved the 15 October 2026 deadline as historical seasonal data without
  stating that affiliation is impossible after that date.
- Removed the expired 15 October 2026 deadline from the first-affiliation
  visitor-facing payment instructions.
- Aligned re-affiliation fees with first-affiliation fees using one shared
  seasonal fee schedule.
- Replaced the athlete information PDF at its existing public URL after a
  successful LibreOffice DOCX-to-PDF conversion and visual page validation.
- Preserved re-affiliation procedure and administrative fields unchanged.
- Intentionally excluded the source first-affiliation letter from the public
  GitHub repository because it contains personal and contact information.
- Left the source letter in `incoming-assets/` for manual external archival
  and did not delete any source document.

## Files Affected

### Created

- `docs/changes/025-season-2026-2027-first-affiliation.md`

### Modified

- `src/data/affiliation.ts`
- `src/pages/rejoindre.astro`
- `public/documents/affiliation/fiche-renseignements-athlete-acbb.pdf`

### Deleted

None.

### Moved or Renamed

None.

## Technical Implementation

First-affiliation fees and seasonal procedure values are kept in
`src/data/affiliation.ts`, separate from the page presentation.
`src/pages/rejoindre.astro` consumes those values inside the existing
five-step first-affiliation journey.

The re-affiliation export and first-affiliation export consume one shared
seasonal fee array. The re-affiliation procedure and administrative fields
retain their existing markup and bank details. The corrected athlete PDF keeps
the existing public filename and URL.

The 2026-2027 first-affiliation letter is not published under `public/` and
is not stored under `docs/sources/`. It remains in `incoming-assets/` because
it contains personal and contact details that must not be added to the public
GitHub repository. It will be archived manually outside the repository.

## Validation

- The corrected DOCX was converted with LibreOffice into a staged PDF.
- The staged PDF was rasterized locally and visually checked for layout,
  fields, table areas and signature lines.
- The validated staged PDF replaced the existing public athlete form.
- `npm run build` completed successfully once with all 9 static routes built.
