To-Do list to keep track of what's been done, what's next, and what's a "Someday-Maybe" type thing.

## Done
* Moved to Django
* Established Models
* Created basic Templates (Pure HTML, no CSS)
* Established basic functionality (Tour keywords and generation)

## Next steps
* Rewrite Tour Generation - currently generates 1 list of blocks without Stop data, we need a list of Blocks in a list of Stops, so that each stop can be designated and described (location and stuff)
* Add 2nd tour data
* Add a custom admin interface for Tour Creation (to better deal with stop and block ordering and more).
* Add user accounts, authentication, saved preferences etc.


## Someday, Maybe
* Think about "negative keywords" - now we have positive keywords, i.e. "things to add", negative keywords would be "things to remove", such as "violent stories", "non-factual elements (legends, urban myths)", etc.
* Utilise GeoDjango for location related stuff
* Add an audio element to generated tours
* Connect User Location (GPS, on mobile) with Tour for a more automated playback.
* Prettify things with CSS (possibly look up Bootstrap, what it is and how it's used)
