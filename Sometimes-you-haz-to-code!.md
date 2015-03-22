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

* Create a custom action for a resource.