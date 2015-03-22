We'll keep a running list of things that actually take code to do.

* Adding a flat html page. 
If creating a page that only includes some flat html in a block, you'll have to enter the page 'path' as a route to your routes file. That'd look like: 
     get '/some-path', to: 'flats#index'
* Populate a select menu based on a query
* Create a custom action for a resource.