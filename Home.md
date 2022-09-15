# made-to-measure
# Walking Tour: Made to Measure

Idea: Customisable walking tour built out of pre-made blocks.

### More to learn!
This project is mainly about learning Python, and so (after consulting with an experienced programmer) I will be taking things in a different direction.

## V2: New direction
The "Old Direction" had an issue: it was a relatively simple concept, which soon stopped being about Python and programming, and became more about writing the right data to construct the tours from. In a way, I got back to where I started - to being a tour guide.

The "New Direction" is about learning, and trying to do things different from what I know and have done in the past.

What does that mean exactly?
1. Move from rigid pre-planned tours with minor modifications to a more modern, modular approach: create a "cloud" or "swarm" of stops, and allow the user to pick a start point, and then - either end point, or distance, or duration. For the tour, they would choose their preferred topics. The app would then look in the DB and try to create a tour for them.
2. Modify the Models accordingly, whatever that's going to mean exactly.
3. Explore GeoDjango, because working with location data otherwise feels silly - we will need functions to find stops in an area, measure distances, plan routes along stops and more.
4. GeoDjango need some new kind of database, so that's more to learn.
5. More that gets discovered along the way!

***
# V1 description below

## Basic description: 
1. User comes to a website and chooses a pre-made "base tour" (e.g.: "Historical tour of the Old Town", "Prague in the 20th Century", "Prague Castle: 2000 years distilled"...)
2. User selects modifiers to add to the base tour (e.g.: "more music", "child-friendly stories")
3. Back-end builds a tour according to chosen parameters
4. User receives the finished tour in their chosen format

## Necessary components:
### Front-end
1) User access - choice of tours, parameters
2) Admin access - adding, modifying, removing tours and stops
### Back-end
1) SQL database to keep tour blocks in
2) Python logic for tour construction out of blocks
3) Simple API to communicate with FE

## Planned steps:
### 1) Build a Tour Construction prototype in Python:
1) One Location: Old Town Square, max. 5 stops
2) No SQL, tour data stored directly in code
3) Parameters specified via console
4) Output by printing to console, stop-by-stop

### 2) Move to Django
1) Set up Models, Views
2) Carry over Tour generation functionality, now with Django
3) Look up more options Django offers (GeoDjango, Tags, files...)

### 3) Add Front End

## About the author
Hi! I'm Filip. This is my first Python project that's not straight out of a book!

**My background:** 9 years of tour guiding, bachelor's in Tourism Management.

**My programming background:** Hobbyist Java (Android) programming, ancient PHP and JavaScript experience, some HTML and CSS from back in 2008.

**My goal:** Get to a Junior level in Python

## Possible future features:
1) Add pre-recorded voice lines, merged in code into a single file per stop
2) Modernise front-end
3) Actually fill the tour with real data
4) Consider "removals" as well as additions, e.g.: "don't tell me about food at all"
5) User authentication for repeated access