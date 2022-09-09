_So in Django, things have to be similar, but different. Once again, me thinking out loud here._

Main page -> Tour List -> User clicks a tour name to open a detail view
Tour detail -> More info on single tour, below that a form to "customize" - checkboxes for categories to add to the base
Submit form -> GET method -> Tour generated page - should be a page with the text of the tour, with added extras as chosen.

What do we need to know?

On Main Page, it's easy, just listing the tours with basic info and links. I can do that.

On Tour Detail page, it gets trickier. Details of the tour are easy, but to fill the form, we need to know the keywords that apply to this Tour, because not all keywords in database apply to all tours.

Which keywords are relevant to the tour? We can only find that from the individual blocks that belong to the Stops that belong to the Tour. We need to dig two steps down.
I.E.: A Tour has many Stops, a Stop has many Blocks, and Blocks have keywords.

So we need to get the Stops and then Blocks and then unique Keywords.

Those we then arrange in some order (alphabetical most likely) and from that generate checkboxes for the user to pick.

The choices then get sent via GET method and the Generate page uses those to filter out the blocks we want. And serve only the content of the blocks we wanted.

***

Great. Now, where do we do this. I mean, the code to get all this info, would it be at the Model level, at the View level, at the Template level?

I don't think it's a Template thing.

And Models I guess shouldn't know the particulars. From the tutorials I feel Models should know things to do with the database, but not the actual viewing and manipulating of an existing instance of the Model.

So I guess it's a View thing. A View knows which tour it's on, and can ask about stops, and blocks. And then the View passes the data it crunches on to the Template, makes sense.

Let's try it then...