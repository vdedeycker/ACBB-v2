# Change 026: Simplify the 2026-2027 Affiliation Page

## Date

2026-12-09

## Objective

Remove duplicated re-affiliation information from `/rejoindre` and make the
approved 2026-2027 first-affiliation letter available from the existing
affiliation documents area.

## Changes

- Removed the standalone re-affiliation section while keeping the main
  step-by-step affiliation procedure.
- Preserved the re-affiliation-specific dossard communication and the existing
  re-affiliation letter link.
- Added a button that opens the approved first-affiliation letter in a new tab.
- Moved the supplied PDF unchanged to the public affiliation documents
  directory.
- Left affiliation data, fees and procedures unchanged.

## Files Affected

### Created

- `docs/changes/026-simplify-affiliation-page-2026-2027.md`

### Modified

- `src/pages/rejoindre.astro`

### Moved

- `incoming-assets/lettre nouvelle affiliation 2026-2027.pdf` to
  `public/documents/affiliation/lettre-nouvelle-affiliation-2026-2027.pdf`

### Deleted

None.

## Technical Implementation

The letter link uses a descriptive French label, opens in a new tab, and
includes `rel="noopener noreferrer"`. The PDF was moved without document
extraction or conversion. The re-affiliation-only dossard instructions and
existing re-affiliation letter remain in the documents area; duplicated fees,
payment details and LBFA/Twizzit validation instructions were removed with the
standalone section.

## Validation

- Run `npm run build` once after implementation.
