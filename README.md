# Kids' Shinny – Toronto Outdoor Rinks

A one-page app that lists kids' shinny times at City of Toronto outdoor rinks in the west end. Set a starting point (address, intersection, postal code or your location; Park Lawn & The Queensway by default), then filter by age, distance, shinny type and day.

Live at https://tdothockey.github.io/kids-shinny-finder/

## Files

- `index.html`: the page (layout, styles and filtering logic)
- `favicon.svg`: the tab icon (hockey stick and puck)
- `data.json`: rink list and session schedule from City of Toronto Open Data (drop-in programs feed)
  - `updated`: date the times were pulled
  - `through`: last date the City has published times for
  - `rinks`: id, name, address, lat/long, optional note
  - `s`: sessions as `[rinkId, category, minAge, maxAge, daysOfWeek, start, end, from, to, holidayFlag]`

## Address search

The "Starting from" box takes a street address (house number first), the browser's location, or one of the rinks. Addresses are looked up on OpenStreetMap's free Nominatim service, with no key; its usage policy allows light use like this and requires the OpenStreetMap credit shown on the page. An exact house-number match is used as-is. If OpenStreetMap only knows the street, a side street is accepted as approximate and a main road is refused, since it could be kilometres off. Intersections and postal codes aren't supported yet.

Rink positions in `data.json` come from the City's Outdoor Artificial Ice Rinks open data (rink pad locations).

## Run it locally

The page loads `data.json` with `fetch`, so opening `index.html` by double-clicking won't work. Serve the folder instead:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Updating the schedule

This happens on its own. The **Update rink times** GitHub Action (`.github/workflows/update-data.yml`) runs every day at about 5 am Toronto time. It runs `scripts/update_data.py`, which pulls the City's drop-in feed, rebuilds the sessions in `data.json`, and commits the result. GitHub Pages then republishes the site.

- The rink list (names, addresses, map points, notes) is kept as-is; only times change. To add a rink, add it to `rinks` in `data.json` with its City location ID.
- To run it now: GitHub → Actions → Update rink times → Run workflow. Tick *dry run* to see what would change without committing.
- If the City's feed is down or empty, the run fails, nothing is changed, and GitHub emails you.
