
OUT OF DATE

Let's take a good dive into how MegaBar gets data onto pages. You'll want to have cloned the repo and mounted it onto another app before starting.

Mega Bar stores information on how the data for a given piece of data will **look** in four main tables in your database: mega_bar_models, mega_bar_fields, mega_bar_model_displays and mega_bar_field_displays. It will take that meta-information and format a page and then put your data in it.

There are additional tables involved that provide details on how to format specific displays like select pulldowns, radio buttons, and text boxes. 

And finally there are 'record_format' classes that dictate how to display 'grids' vs. 'profile tables' and other pretty ways to display the records you get from your table. 

But.. Let's start from the top. And lets pretend we're working on a model called Friend. If you created this thru the MegaBar gui, you'll automatically have created a Model record, Model Display records, model and controller files and run a migration. Your model will also have a resource associated with it in your config/routes.rb file that looks like this:

```resources :friends, defaults: {model_id: 34}. ```

That means that for any route like /friends/3/edit or /friends/22, the router will instantiate the friends_controller.rb file in your app directory, sending along the appropriate 'action' and that model_id of 34. 

So say now that you go to a page on your site: http://localhost:3000/friends. The router calls your friends_controller.rb and sends along params in a hash like this: 

```{"model_id"=>1, "action"=>"index", "controller"=>"mega_bar/models"}```

So open up that friends_controller (or any other mega_bar controller) and see what its like. 

You'll see something like this:

```
module MegaBar
  class FriendsController < MegaBar::ApplicationController
    include MegaBarConcern
  end
end

```

Let's say you added three fields: first_name, last_name and known_since. IF you did that thru the GUI, you'd now also have some Field records and some Field Display records as well as having created and run some migrations. 

to be continued.

