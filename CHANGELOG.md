# CHANGELOG

All notable changes to CricketSettle are documented here.

---

## [2.4.1] - 2026-03-18

- Fixed an edge case in moisture-adjusted weight calculations where batches coming in above 18% moisture were occasionally rounding down instead of up on the final invoice line (#1337). This was silently underpaying farms for about six weeks before anyone noticed.
- Corrected the EU Novel Food Regulation cross-check to handle the updated Annex IV formatting — the old parser was choking on multi-species entries and just... passing them through. Not great.
- Minor fixes.

---

## [2.4.0] - 2026-02-04

- Added support for black soldier fly larvae grading curves alongside the existing cricket and mealworm profiles. The protein-content thresholds are configurable per contract now instead of being hardcoded, which several feed manufacturers had been asking about for a while (#892).
- Forward contract settlement now generates a proper audit trail PDF instead of the half-baked CSV export we had before. Still not pretty but it's better than faxing.
- Bumped the moisture-content tolerance bands for dried mealworm lots to bring them in line with what's actually coming off the dehydrators right now. The old defaults were too tight.
- Performance improvements.

---

## [2.3.2] - 2025-10-29

- Hotfix for a crash in the shipment reconciliation flow when a lot weight came back as null from the scale API integration (#441). This was blocking invoice generation for two farms entirely and I'm not sure how it slipped through staging.
- Tweaked the protein-grading UI so the grade band labels don't overlap on smaller screens. Small thing but it was driving me insane.

---

## [2.3.0] - 2025-08-11

- Rebuilt the forward contract intake form to support split-delivery schedules. Farms can now specify multiple delivery windows against a single contract, which is how most of these deals are actually structured in practice. Previous workaround of creating duplicate contracts was a mess.
- The EU Novel Food cross-check now runs asynchronously in the background instead of blocking the whole invoice save. Cuts average invoice finalization time from around 4 minutes down to under 30 seconds on typical shipment sizes.
- Added a configurable alert threshold for lot moisture readings that fall outside the contracted spec. Sends an email, does not yet do anything smarter than that.
- Minor fixes.