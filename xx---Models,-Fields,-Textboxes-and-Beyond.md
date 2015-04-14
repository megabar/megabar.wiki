
OUT OF DATE

Seems reasonable that Models would have Fields, right?

So what you see here is our list of models:  
http://localhost:3000/mega-bar/models  
those are stored in mega_bar_models table.

What you see here is our list of fields:  
http://localhost:3000/mega-bar/fields  
those are stored in mega_bar_fields table

Each field there has a corresponding model_id. 

So well, say I go to 
http://localhost:3000/mega-bar/textboxes

What first happens (in master) is that the textboxes route in the routes file passes along a model_id to the MegaBar::ApplicationController
It then queries the mega_bar_models table and gets the record for 'textboxes'  (#6)
That record has a classname property of 'Textbox'.
So from that we can instantiate a controller.
Then megabar queries the mega_bar_fields table and says, 'oh here are the fields of the mega_bar_textboxes table'.
(id, field_display_id, size)
Then (ignoring some stuff about field_displays) with that in hand, it can say 
'get all the records from the mega_bar_textboxes table and split em up by field' (aka Textbox.all)
With that info, it can make that grid you see on the textboxes page.. 
one row for each record, one column for each field

Do you pretty much follow? Get how any new model, say 'Booger' is going to have a record in the model table, fields in the fields table, and then a path like http://localhost:3000/boogers that lists one row for each record in the boogers table and one column for each field associated with the booger model.