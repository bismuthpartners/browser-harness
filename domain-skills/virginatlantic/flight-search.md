# virginatlantic.com — flight & reward search

## Deep-link URL (skip the homepage form entirely)

Round trip:

```
https://www.virginatlantic.com/en-US/flights/search/slice?passengers=a2t0c0i0&origin=JFK&origin=FLR&destination=FLR&destination=JFK&departing=2027-04-20&departing=2027-04-28
```

- Repeated `origin`/`destination`/`departing` params = slice 1, slice 2. Both must be present — a single-slice (one-way) version of this URL returns the generic "problem processing your request" error for ANY date, even valid ones. Don't conclude a date is bad from the one-way shape.
- `passengers=a2t0c0i0` → adults/teens/children/infants.
- Add `awardSearch=true` for reward-seat pricing — this immediately redirects to Flying Club login (`identity.virginatlantic.com` B2C). Cash searches need no login.
- Results page has a "Show prices in: Money | Points" toggle.

## Booking window ≈ 330 days

Dates beyond ~330 days from today aren't loaded in the engine:

- in-window round trip → results
- straddling/over-window → either spinner that never resolves ("Finding your flights") or the red "We're sorry, there was a problem processing your request" banner.

A round trip is only searchable once the RETURN date is within ~330 days. Verified 2026-06-09: May 5 2027 (330 d) worked, May 6 2027 hung, May 9+ errored.

## Homepage search form traps (if you must use it)

- The "Search for Reward Seats" toggle is `input#switch-checkbox` — the visible pill ignores coordinate clicks; `input.click()` via JS works.
- `#flights_from` / `#flights_to` are React comboboxes: set value via the native `HTMLInputElement` value setter + dispatch `input` event, then click the `[role=option]` suggestion (plain `.click()` works for options).
- The date picker mounts MULTIPLE calendar instances (one popup strip + another lower on the page) and the popup is a horizontal strip — most months are mounted but offscreen (x > viewport).
- Day cells and the next-month arrow ignore plain `.click()` AND raw CDP coordinate clicks; they need a full synthetic sequence: `pointerdown, mousedown, pointerup, mouseup, click` with real `clientX/clientY` from the element's rect.
- Day-cell clicks are DROPPED if the cell is offscreen (rect.x outside viewport). Scroll the strip into view first — or just use the deep link above.
- The strip's next-arrow stalls after ~2 advances regardless of waits. Don't fight it; use the deep link.
- Arrow buttons have no aria-label; find them as text-less buttons inside the popup region. Heuristics that sort all page buttons by x can grab the hamburger Menu button and open the nav overlay.
