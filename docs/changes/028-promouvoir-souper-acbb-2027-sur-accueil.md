# Change 028: Promote the Souper ACBB 2027 on the Homepage

## Date

2026-12-19

## Objective

Promote the confirmed Souper de l'ACBB 2027 immediately after the Homepage
club-presentation block without creating a duplicate event promotion.

## Changes

Moved the existing reusable Homepage Events section directly after the club
presentation. It displays the first upcoming event from shared event data,
hides when there is no upcoming event, and uses the event poster when supplied.
Added the official Souper poster to its existing event record and enabled it on
the dedicated event page. Corrected poster presentation so the shared
`EventCard` renders an event's optional poster on both the Homepage and global
Events page. Tightened the reusable dedicated-event hero, facts and section
spacing for a more compact practical page.

## Files Affected

### Created
- `docs/changes/028-promouvoir-souper-acbb-2027-sur-accueil.md`

### Modified

- `src/data/events.ts`
- `src/components/EventCard.astro`
- `src/pages/index.astro`
- `src/pages/evenements/souper-acbb-2027.astro`
- `src/styles/global.css`

### Moved

- `incoming-assets/Souper ACBB 2027.png` to `public/images/events/souper-acbb-2027.png`

### Deleted

None.

## Technical Implementation

The Homepage filters `sortedEvents` through `getEventStatus()` and selects at
most one upcoming event. The existing Events section is rendered only when
that event exists and is placed after the club-presentation section. The
reusable `EventCard` renders a poster when the shared `poster` field is set,
using `sitePath()` and placing it beside the event information on desktop and
after the information and CTA on mobile. The same component is used by the
global Events page. Homepage previews without event posters retain the
existing generic event image.

The existing Souper event record retains its confirmed date, location, menu,
prices, registration deadline and URL. The dedicated page consumes the same
poster field and uses `sitePath()` for its public asset URL.

Dedicated event pages use shared `.event-detail-hero` and
`.event-detail-space` spacing. The compact section rhythm and grouped event
facts preserve the existing content order, poster presentation and both
registration actions.

The poster is a PNG image measuring 1080 × 1350 pixels.

## Validation

- `npm run build` completed successfully.
- The same poster path from the Souper's shared `event.poster` record loads on
  the Homepage, `/evenements/` and the dedicated Souper page.
- `EventCard` displays the optional poster on the Homepage and global Events
  page; the dedicated page continues to display it from the same event record.
- The Homepage contains one Souper promotion, with its event CTA linking to
  `/evenements/souper-acbb-2027/`.
- The global Events page renders the Souper poster through `EventCard`.
- The existing event data remains the source for event details and poster.
- Responsive layouts were checked at 390px and 1280px. Event details and CTA
  precede the poster on mobile, the poster is beside event information on
  desktop, and all three pages have no horizontal overflow.
- The dedicated event page was rechecked at 390px and 1280px: hero padding
  measures 24px and 28px, event-section padding 20px and 28px, and the facts
  gap 12px. Both registration CTAs remain present, the poster dimensions are
  unchanged, and neither viewport has horizontal overflow.
