Models have many ModelDisplays (for each action: index, edit, new, and show.)
Models have many Fields
ModelDisplays have many FieldDisplays. 
FieldDisplays have many of a number of different data display objects like Textbox or Select.


And yes, after you create a model you'd want to go create four model displays. After you create a field you'd want to go create four field displays and assign them to the proper model_displays. After you create those field displays, you'd want a data display record for each of those.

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

About the same thing happens when you create a field. It'll check for field_displays and create them automagically for you if they don't already exist. So really when you create a model, you get the model displays created for you for free and when you create a field you get all your field displays created for you for free. 

So when megabar was first being built, that magic wasn't in place. So its likely to come across an existing model without all four its model displays or an existing field without all four of its field displays.  Some mildly intelligent defaults are in place now that weren't necessarily in place earlier as well. 

There's some magic that creates those 'data display' records too. Any time you change the 'format' field of a field_display, it will run a after_save function in the FieldDisplay model file that runs the make_data_display function. That inserts it into the right table. If you enter 'select' it enters it into the selects table, if you enter 'textbox', it enters it into the textboxes table, 'textread' and it goes in the textreads table.

Ok, so while we have that models.rb file open, and mentioned the after_create :make_all_files... that's some more pretty serious magic too. MegaBar has custom generators! You'll see in models.rb this line:

`system 'rails g mega_bar:mega_bar_models ' + self.classname + ' ' + self.id.to_s`

Those generators are in megabar/lib/generators/mega_bar.

ultimately that `mega_Bar:mega_bar_models` generator creates a model file, a controller file, a migration and and also adds a line in your routes file. The next line runs the migration: `ActiveRecord::Migrator.migrate "db/migrate"`

the Fields model has a similar hook that creates a add_column kind of migration. 
