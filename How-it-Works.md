OUT OF DATE

(was written before the layout engine)

Rails ActiveRecord based MVC development consists 3 basic parts Models, Views and Controllers, and a Router.

* The router directs requests to controllers. 
* Models are aware of which fields they controls in the database
* Controllers take requests from the router, get what they need from the db thru the model, and pass this and other needed information on to the view. 
* Views that take that information and render things: html for web pages, json for api's, etc.

MegaBar supports MVC based Rails development thru a GUI. If you Model.create thru the GUI, you'll create not only a new record in the mega_bar_models table, a custom generator will create a new model file and a custom controller file. In addition, a migration will be created and run to create a new table if it is needed. Whenever you create a new 'Field' for your model thru the GUI it will create a migration to add that field to the database. 

All MegaBar made Controllers inherit from the MegaBar::ApplicationController and include the MegaBarConcern. Other than that, the model and controller files created by MegaBar are completely empty and ready for you to customize should you need to do so. The MegaBar::ApplicationController specifies that all basic actions, index, edit, new and show, be rendered by the generic mega_bar.html.erb view. You'll never have to touch views, tho you can override and provide your owns if you are dying to write some html.

MegaBarConcern holds generic index, new, edit and show methods that dry them up and keep them out of your controllers unless you need to override them for some reason. 

So give it a try. Follow the installation instructions on the Github page and go ahead and create a model thru the GUI. We'll use 'Wheel' as an example class.

Starting from the top, the Routes that the mega_bar_model generator writes in your /config/routes.rb identify the controller and passes a model_id. A before_action in the MegaBar::ApplicationController determines the model constant based on the controller specified in the route. Another before_action then gets a bunch of 'meta' information it will need to send to a view. 

This 'meta' information includes:
* a record from the mega_bar_model table
* a record from the mega_bar_model_displays table that corresponds to the model and the action ie ('index'), provides a header like 'Your Wheels'. It also defines what records_format to display the record or records.
* records from the mega_bar_fields table associated with the Wheels
* records from the field_displays table associated with those fields and the current action (ie 'index') that hold the field's text header.
* records from various display tables like 'textboxes', 'textareas', 'selects', 'checkboxes' 'textreads' etc that define exactly how to display the data coming from those fields.  

All this meta information gets stored in an instance variable called @mega_bar. 

After that, the controller calls action specific methods (ie index) in the MegaBarConcern, gets all the records required, and renders them with the mega_bar.html.erb and partials. Sorting for columns in the grid format is provided for all models by the MegaBar module's application_helper. The MegaBar::MegaBarModelConcern helps genericize paths and routes. 

That's about it! Dive into the files mentioned above to see the nitty gritty details, but well, generally you shouldn't have to, unless you are looking to enhance MegaBar itself. 



As MegaBar writes files to your file system, production systems should have Git installed so that these files can be committed back to your repo. If that is not an option for your organization, you can limit yourself to creating new Models and Controllers in a development environment, and properly preparing your mega_bar.seeds.rb file for deployment. 