In MVC architectures, controllers and views can get fat when trying to serve html pages that contain information outside the scope of the model the controller was originally created for. For example, if you are trying to serve a store page, things are great if all you want to do is to show information about the store. 

As soon as you want to list associated sales, products, managers, the facebook feed, and related articles, your controller will have to access those models as well as the store model. 

Your view will end up having to process this other data to list the deals, products and other stuff, so it's going to get fat too. 

The MegaBar Layout Engine is middleware that brings scalability to all this by allowing routes to call more than one controller per request. The store controller and view can contain just the minimum to get the store listing and get it onto the page. Next the deals controller will handle getting the deal data and displaying that. etc.

The middleware first gets a list of pages from the database. It then matches the proper page record with the request. The middleware then queries to get Layouts assigned to that Page. Once it knows the proper layout, it queries one more time to get a list of 'blocks', which have a one-to-one relationship with controllers, to run for that layout. 

Best of all, this control is completely managed thru the GUI, so non coders can easily create sites full of pages. The MegaBar Layout engine easily supports deeply nested routes. Just follow the installation instructions and you will be set to build your site.