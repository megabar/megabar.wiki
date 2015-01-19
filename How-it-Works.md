Rails ActiveRecord based MVC development consists 3 basic parts Models, Views and Controllers, and a Router.

* The router directs requests to controllers. 
* Models are aware of which fields they controls in the database
* Controllers take requests from the router, get what they need from the db thru the model, and pass this and other needed information on to the view. 
* Views that take that information and render things: html for web pages, json for api's, etc.

MegaBar supports MVC based Rails development thru a GUI. If you Model.create thru the GUI, you'll create not only a new record in the mega_bar_models table, a custom generator will create a new model file and a custom controller file. In addition, a migration will be created and run to create a new table if it is needed. Whenever you create a new 'Field' for your model thru the GUI it will create a migration to add that field to the database. 

All MegaBar made Controllers inherit from the MegaBar::ApplicationController and include the MegaBarConcern. Other than that, the model and controller files created by MegaBar are completely empty and ready for you to customize should you need to do so. The MegaBar::ApplicationController specifies that all basic actions, index, edit, new and show, be rendered by the generic mega_bar.html.erb view. You'll never have to touch views, tho you can override and provide your owns if you are dying to write some html.

MegaBarConcern holds generic index, new, edit and show methods that dry them up and keep them out of your controllers unless you need to override them for some reason. 

So give it a try. Follow the installation instructions on the Github page and go ahead and create a model thru the GUI. 

Starting from the top, the Routes that the mega_bar_model generator writes in your /config/routes.rb identify the controller and specify a model_id to get from the mega_bar_models table in the database. As a controller runs, the MegaBar::ApplicationController has a before_action that initializes the required Model and another before_action that then gets all the 'meta' information it will need to send to a view. 

This 'meta' information includes:
* a record from the model table, 
* a record from the mega_bar_model_displays table that corresponds to the model and the action ie ('index') and define what records_format to display the record or records.
* records from the fields table associated with the model
* records from the field_displays table associated with those fields and the current action (ie 'index') that hold the field's header.
* records from various display tables like 'textboxes', 'textareas', 'selects', 'checkboxes' 'textreads' etc that define exactly how to display data.  





As MegaBar writes files to your file system, production systems should have Git installed so that these files can be committed back to your repo. At present this honestly makes this Engine unsuitable for environments like Heroku where your ability to control and write to a production server environment is limited. In the future, we'll provide methods to 
MegaBar powered controllers