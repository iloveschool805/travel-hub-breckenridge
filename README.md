# Trip Hub · Breckenridge

Planner for the Alpha School student field trip to Breckenridge, Colorado (Thu Feb 4 – Sun Feb 7, 2027): itinerary, map, activities, restaurants, booking choices, budget and safety plan, built around the research question on beetle kill and wildfire.

It is a static site with no build step: open `index.html` in a browser, or serve the folder (for example `python3 -m http.server`) so the map tiles load.

- `index.html`: the whole app (data, styles and scripts)
- `img/`: photos and the beetle-spread map
- `lib/`: Leaflet 1.x for the map
- `tiles/`: USGS The National Map topo tiles (public domain)

Choices made in the Book and Trip tabs are saved in the browser's local storage.
