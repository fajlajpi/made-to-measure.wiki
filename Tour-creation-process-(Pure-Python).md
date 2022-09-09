_This page is me thinking out loud._

# Tour Creation Process

A tour is composed of three levels:

1) Tour object  - contains the start point, categories chosen by the user, and the first Stop object
2) Stop object  - contains the location of the Stop, categories, description, a list of Blocks, and the next Stop object in the itinerary
3) Block object - contains the individual fragments that make up a Stop as well as the actual content of the stop in textual form

## Questions to answer first

1) Are Tours static or dynamic? **Static.** Tours are fixed, because each tour is pre-made and has a given structure that is only partially modified based on the users choices.
2) Are Stops static or dynamic? **Static, for now.** In theory, there could be optional stops, or a total time element, but it's hard to create a good, structured tour programmatically. Therefore, for each Tour, the list of Stops should also be pre-defined.

## Structure of Tour Data to draw from

Based on the questions answered above, this means:

* We should have a fixed list of Tours, each with a starting point. By default, they can have no Stops (initially, we just pull Tours and descriptions, not individual stops), as well as no Categories (they begin in their most basic state).
* When the user chooses a Tour to go on, one Tour object will be created. It will then contain Categories chosen by the user, and after the user chooses them, it constructs individual Stops with them.
* Each Stop belongs to a Tour. Stops shouldn't be shared between Tours, because even in the same Stop, a different Tour would say completely different things
* Therefore, each Block should belong to a Stop as well.
* Could Blocks be shared across Tours? Let's not worry about that now. Even if they could, it would be a good idea to always tailor it to the tour subject in question.

## Tour creation in steps

All steps open to change.

1) The code pulls a list of available tours from DB, each with a start point (and some other parameters in the future, e.g. price, length, difficulty)
2) The user chooses a tour via console
3) Code creates the Tour and its Stops, empty for now. It pulls all the Blocks the Stops in question could contain, and pulls out their Categories for the user to choose from.
4) The user chooses additional categories. Care should be taken in writing Blocks that the categories are relatively few in number (like keywords).
5) The code goes through the Stops again, now actually building their content out of Blocks based on chosen Categories.
6) The finished Tour with fleshed out Stops is ready to be printed to console.