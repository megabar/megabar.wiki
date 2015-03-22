We'll keep a running list of things that actually take code to do.

* Adding a flat html page. If creating a page that only includes some flat html in a block, you'll have to enter the page 'path' as a route to your routes file. That'd look like: 
     ````get '/some-path', to: 'flats#index'````

* Populate a select menu based on a query. If you've a form with a select menu that needs to have its options populated from a query, add a get_options method to your controller that looks kinda like this:

    ````ruby
      def get_options
        @options[:mega_bar_fields] =  {
          model_id: Model.all.pluck("name, id"), 
        }
      end
    ````

* Create a custom action for a resource. Let's say I have a Deals resource, but want to add a custom action for 'featured deals' at /deals/featured and on that page list deals where the featured field in the Feature model is set to 'y'. When the Deal model was created, MegaBar created a resource in your routes file. You'd want to edit your routes file and make the resource look like this:

    ````ruby
      resources :deals do 
        get 'featured', on: :collection
      end
    ````
    Then you'd add a 'featured' method to your DealsController that looks like this:

    ````ruby
      def featured
        @conditions.merge!({"featured"=>"y"});
        index
      end
    ````
   Of course in the GUI, you'd also have to create a ModelDisplay for the Deals model setting the 'action' to 'featured'. And you'd have to make a FieldDisplay for each field you want displayed on your featured deals page. 
* Nested Resources. MegaBar makes creating nested resource pages pretty easy. Most of the instructions are with the 'Create New Block' form. With a properly configured block on a properly configured page, you'll still have to edit your routes file and add the nested models there in a rails standard way.

    ````ruby
      resources :stores do
        resources :deals
      end
    ````