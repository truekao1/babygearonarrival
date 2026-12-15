# Adding a city page (BabyGearOnArrival)

1. Pick a family-travel city not yet in `data/cities/`. Candidates: San Diego, Anaheim, Honolulu, Miami, Phoenix/Scottsdale, Denver, Myrtle Beach, Destin.
2. List only local rental companies with their own website that publishes what they rent, the delivery area, and fees or minimums. Copy from their pages and date it.
3. Never invent a business, address, phone, hours or price. Most rental companies are delivery-only, so use `locationNote` instead of a street address unless the site publishes one.
4. Don't give safety advice or rank gear. Don't list individual BabyQuip providers (BabyQuip is the CTA).
5. Create `data/cities/<st>-<city-slug>.json` from `scripts/city.template.json`. `npm run check` must pass. Commit as `BabyGearOnArrival <editor@babygearonarrival.example>`, push `main`, run `npm run indexnow`.
