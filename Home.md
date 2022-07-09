# made-to-measure
# Walking Tour: Made to Measure

Idea: Customisable walking tour built out of pre-made blocks.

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

### 2) Build the SQL database
1) Plan the database layout
2) Set up a local mySQL database accordingly
3) Upgrade Python code to draw data from DB

### 3) API & FE
1) Build a simple HTML form front-end
2) Use Flask API to connect to back-end

### 4) ...

### 5) Profit!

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