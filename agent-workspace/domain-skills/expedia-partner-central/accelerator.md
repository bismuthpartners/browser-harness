# Expedia Partner Central — Accelerator (visibility boost)

EPC = `apps.expediapartnercentral.com`. Auth rides the user's Chrome session. Each building is one
property (`htid`). See also `.agents/skills/expedia-publishing` (room types / Guesty mapping) — its
`scripts/expedia_building_index.json` maps buildings → htid.

## URL patterns (htid required on all)

- `/` → redirects to `/lodging/multiproperty/MultiProperty.html` (account property list, alphabetical).
- Property home: `/supply/home?htid=<HTID>` — NOT `/lodging/home/home.html` (Whitelabel 404) and NOT `/lodging/home?htid=` (404).
- Accelerator list: `/lodging/accelerator?htid=<HTID>` — Active/Expired/Deleted tabs + lifetime Performance header.
- Accelerator report: `/lodging/reporting/accelerator?htid=<HTID>&xlrId=<ID>` — sort order / page views / impressions each "vs. est. without Accelerator", plus Spend to date, Bookings, GBV, Revenue, Net room nights.
- Accelerator edit: `/lodging/sponsoredcontent/sponsoredlisting/cpa/<ID>?htid=<HTID>&xlrId=<ID>`.
- Promotions hub: `/lodging/promotions/viewAnalyticsPage.html?htid=` → redirects to `/supply-promotions/hub?htid=` (per-promo production cards).
- Other nav hrefs: bookings `/lodging/bookings?htid=`, opportunities `/supply/opportunities-hub?htid=`, rate insights `/supply/rate-insights?propertyId=`, data hub `/supply/data-insights-hub?propertyId=`, TravelAds `/supply/travelads?propertyId=`.

## Framework quirks (uitk / React)

- Left-nav sections (Marketing, Administration, …) are `<button>`s, not links — `.click()` them via js(), then re-scan anchors for the revealed sub-links.
- Expandable cards (e.g. "Advanced visibility settings") hide their trigger in `button.uitk-card-link` (visually-hidden span) inside the card div. Click that; it opens a right-side dialog (`?pwaDialog=...` appears in URL). Dialog has Save/Cancel — Cancel is safe.
- Compensation dropdowns are REAL `<select>` elements: options are integers 1–25 (%).
- Tooltips on the (i) icons are hover-only and not in DOM otherwise; don't bother scraping them.

## Accelerator facts (field-tested 2026-06)

- One accelerator object per date-window; editing % keeps the same `xlrId` — the list's "Created" date is the ORIGINAL creation (can predate your management of the property).
- **"Download history" on the list page is the source of truth**: downloads `Accelerator change history - <htid>.csv` with every change (date, start/end, days, rate plans, %, user). Use CDP `Browser.setDownloadBehavior {behavior:"allow", downloadPath:...}` then click — works.
- The report page's lifetime metrics (Spend to date / GBV / Revenue / nights) accumulate over the accelerator's WHOLE life, across operator changes and % edits — do not read them as current-config or current-operator production.
- Advanced settings allow per-day-of-week % (each day its own select + checkbox to exclude) and rate-plan scoping (Standalone / Package). Stay-date window + optional blockout dates + "No end date".
- "Stay dates" header on the report = current config's window, not the metrics' window.

## Editing an accelerator (field-tested 2026-06)

- Day checkboxes in the advanced dialog: plain `input[type=checkbox]` in DOM order Mon…Sun then rate plans — `.click()` toggles React state correctly. Per-day `<select>`s follow the same order; an unchecked day's select greys out.
- **Two-step commit**: the dialog's "Save" only stages (main-page card bullets update); you must then click the main page's **Update** button. Success = redirect to the list page with an "Accelerator updated successfully" banner.
- **Editing resets the config's check-in start date to the edit day** (new change-history row with start = today). Harmless for an already-running accelerator, but expect it in the CSV.
- Verify edits via the change-history CSV download, not the UI summary — it's the audit log.
