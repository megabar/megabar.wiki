Models have model displays for each action: index, edit, new, and show. Models also have fields. Fields have field displays for index, edit, new and show too. Field Displays end up with an associated data display record; at this point either a 'textbox', or 'textread'.

And yes, after you create a model you'd want to go create four model displays. After you create a field, you'd want to go create four field displays. After you create those field displays, you'd want a data display record for each of those.

That's how things were in the beginning, and it worked.

But it's pretty doggone hard to keep up with that, so already I've built some magic.
On the new model screen:
http://localhost.com:3000/mega-bar/models/new
You'll see four index_model_display, edit_model_display, new_model_display, show_model_display fields. Those are "Virtual Attributes" http://railscasts.com/episodes/167-more-on-virtual-attributes

In megabar/app/models/model.rb you'll see these that enable them to work even tho these aren't real fields and data isnt stored in the db
`attr_accessor :model_id, :new_model_display, :edit_model_display, :index_model_display, :show_model_display`


Ok so while we're lookin there in model.rb... you'll see these:
`after_create :make_model_displays`

`after_create :make_all_files`

`after_save :make_model_displays`

So after you create or save a model, it'll check whether you put a 'y' in any of those virtual attribute fields, check whether a corresponding model_display exists for that action, and then ModelDisplay.create it if it is supposed to.

About the same thing happens when you create a field. It'll check for field_displays and create them automagically for you if they don't. So really when you create a model, you get the model displays created for you for free and when you create a field you get all your field displays created for you for free. 

So when mvcgui was first being built, that magic wasn't in place. So its likely to come across an existing model without all four its model displays or an existing field without all four of its field displays.  Some mildly inteligent defaults are in place now that weren't necessarily in place earlier as well. 

When we were looking at that http://127.0.0.1:3000/mega-bar/field_displays/34
we were going to see if all the fields for the field_display model had a show field_display set. The first one we looked at DID, but it had a bad header. So try to follow the trail to see if there is a show field_display for the 'format' field of the field_display model. (there isn't). So create it... either by using the magic virtual attributes in the record for that field, or by manually going to the field_display page and using the 'new' link at the bottom. Since there are a couple fields missing their show field_displays for that model, try it both ways.

There's some magic that creates those 'data display' records too, but we'll see that when we get deeper into the selects project.

Ok, so while we have that models.rb file open, and mentioned the after_create :make_all_files... that's some more pretty serious magic too. I've created custom generators! Just kinda learned how to do it over the holidays. You'll see in models.rb this line:
system 'rails g mega_bar:mega_bar_models ' + self.classname + ' ' + self.id.to_s


ultimately that mega_Bar:mega_bar_models generator creates a model file, a controller file,  a Migration and and also adds a line in your routes file. The next line runs the migration: ActiveRecord::Migrator.migrate "db/migrate"

the Fields model has a similar hook that creates a add_column kind of migration. 
