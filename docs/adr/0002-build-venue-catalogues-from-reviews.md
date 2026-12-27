# ADR 0002: Build Venue Catalogues From Reviews

## Status

Accepted. Supersedes the extraction worker and private image storage requirements of [ADR 0001](0001-adopt-mobile-first-modular-monolith.md) for v0.1. The mobile-first modular monolith and the rest of that decision stand.

## Context

The [first milestone](../../VISION.md) starts with one diner reviewing something they ordered. Linking that review to the right branch lets the next diner find it at the venue or by searching nearby. Neither path requires a complete menu.

### Evidence from Italy

On 27 December 2026 we compared [Overture Maps Foundation, Places](https://docs.overturemaps.org/guides/places/) release `2026-12-16.0` with named food and drink entries from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) inside the same municipal boundaries. We excluded Overture records marked permanently closed.

| Municipality | Overture records | OpenStreetMap entries | Name matches within 100 m |
| --- | ---: | ---: | ---: |
| Milan | 14,673 | 6,468 | 3,651 (56.4%) |
| Bologna | 3,820 | 1,723 | 1,036 (60.1%) |
| Fano | 673 | 279 | 167 (59.9%) |

Each OpenStreetMap entry counted at most once. We allowed for differences in common business labels and spelling. Neither dataset is a census. Restricting Overture to restaurants lost 41% of the 4,854 name matches. Requiring explicit open status lost 34%.

Separately, we linked 1,547 pairs by phone numbers that appeared once in each dataset within a city. We simulated a diner 25 m north, south, east and west of each OpenStreetMap point. Among candidates within 100 m, the linked record appeared in the top three in 71.3% of the 6,188 trials when sorted by distance. Prioritizing a correctly typed four-character name hint when available raised that to 94.7%. This tests retrieval for already linked records. Actual coverage and diner success still need field testing.

The study also found stale names and duplicate listings. In Fano, two high-confidence records shared a restaurant name and phone number, yet their pins were 5.9 km apart. Distance and confidence alone cannot identify a branch.

## Decision

- Use a manually imported local subset of Overture Places as the initial source of venue suggestions. Include the `food_and_drink` hierarchy, allow unknown status and avoid a hard confidence threshold. OpenStreetMap was a comparison source only.
- Combine nearby suggestions with text search, explicit branch selection and manual entry. Give each Menu `Venue` its own UUID. External references are optional.
- Reuse existing venues and offerings. Create missing ones when a diner publishes a review. Keep feedback specific to the offering at that branch. Use offering names for product search across venues.
- Keep imports, reviews and discovery in Django and PostgreSQL/PostGIS. Defer menu images, structured menu publication, AI extraction and their supporting infrastructure.

## Consequences

- A first contribution works without a menu, a live places service or an external listing. Each catalogue is partial and reflects past orders. We cannot promise current availability.
- Staff must handle corrections and confirmed duplicates. Import changes cannot transfer reviews to another branch or a successor business.
- Local lookup keeps diner searches away from place providers and avoids per-request charges. The hard-zero budget still limits import size and hosting. Preserve provenance and satisfy [source-specific licensing and notice requirements](https://docs.overturemaps.org/attribution/).

## Alternatives Considered

- **Require a structured menu first.** This adds capture, correction, storage and processing before the first useful review.
- **Rely on manual entry alone.** Every first reviewer must enter venue details, increasing effort and the risk of duplicates.
- **Use provider IDs as Menu venue IDs.** Upstream duplicates, removals and rebrands would determine where feedback lives. Manual entries would also need a separate identity scheme.
- **Query a live places API.** This introduces runtime availability, data-use and spending constraints. External directions need only a destination link.
