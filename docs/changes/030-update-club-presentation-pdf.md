# Change 030: Update the Official ACBB Club Presentation PDF

## Date

2026-12-23


## Objective

Replace the published ACBB club presentation PDF with the updated official
version while preserving its existing public filename, URL and Homepage CTA.


## Changes

Replaced the existing published PDF with the supplied PDF unchanged. The
Homepage CTA remains untouched and continues to open the presentation in a
new tab.


## Files Affected

### Created

- `docs/changes/030-update-club-presentation-pdf.md`

### Modified

- `public/documents/club/presentation-acbb.pdf`

### Deleted

- `incoming-assets/211226Présentation acbb.pdf` (moved unchanged to the
  permanent public path)


## Technical Implementation

The source PDF was moved to the existing public path without extracting,
rewriting or modifying its contents. Its public filename and URL remain
`presentation-acbb.pdf` and `/documents/club/presentation-acbb.pdf`.

The Homepage CTA in `src/pages/index.astro` was not modified. Astro generates
the deployment copy under `dist/`; it was not copied there manually.


## Validation

- The source was a PDF 1.4 file, 55,839,177 bytes, with a PDF header and EOF
  marker. Chrome's PDF viewer opened it and reported 35 pages.
- The moved public PDF has the same SHA-256 hash as the source:
  `9364EE21923D1D16C1859E050D19C4C44E7F42BAE5AE55FAE799FFFC9AC2DD24`.
- Chrome rendered the first and final pages of the public PDF; the final page
  is shown as page 35 of 35.
- The public filename and URL are unchanged.
- The generated Homepage link still targets
  `/documents/club/presentation-acbb.pdf`, with `target="_blank"` and
  `rel="noopener noreferrer"`.
- `npm run build` completed successfully once. The generated
  `dist/documents/club/presentation-acbb.pdf` matches the published PDF by
  SHA-256 hash.
