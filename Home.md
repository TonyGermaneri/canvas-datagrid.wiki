# Mission

Canvas datagrid was created to change the way people look at large amounts of tabular data on the web.  We don't think twice about downloading a 2mb image, but for some reason displaying the same amount of tabular data is taboo.  But why?

### DOM is slow.

The primary reason we are today limited is the DOM.  DOM is slow, a lot of DOM is very slow.  Adding the number of DOM elements required to produce a full featured datagrid is impossibly slow when you reach a certain number of records, just a few hundred.  And in some browsers, displaying tables that are even the height of thousands of rows is simply impossible as the DOM elements literally cannot stretch that far.

### Paging to the rescue.

So since the beginning of the internet we have relied on paging.  As pointed out earlier, paging on the client is required to keep the number of DOM elements low.  Nobody _likes_ paging, do they?  But we do it because we know we should.  As backend engineers we know paging cuts down on network traffic.  Or does it?  

### Everyone knows that you can't send _all_ the data to the client.

All good production systems have caching mechanisms for large datasets.  The way it usually works is a request is made, the GET URL is added to a cache server as a cache key and a request is made to the origin server by proxy.  When the GET URL changes or expires a new request to the origin server is made.  So a typical service will receive a single request per unique URL per cache expiration window.  That means a URL with `?page=1` has a different cache record than a URL with `page=2`.  

That means for a given dataset your cache server is going to be a fraction as efficient than if you were to not have a `page=x` parameter.  That means paging causes many times more hits to the origin server than not paging.  So although the responses are much smaller, the overhead is much higher.  On modern devices there's really no bandwidth issue transferring a few mb, so the old paradigm of creating very small datasets per request is now at odds with the capabilities of the network.

### But isn't the data too large to display in the DOM?

That's where [canvas-datagrid](https://github.com/TonyGermaneri/canvas-datagrid) comes in.
  [This is 32k rows](https://tonygermaneri.github.io/canvas-datagrid/tutorials/demo.html).  The data size 1.7mb and took 1.54seconds to download and 2ms to render onto the page.  Performance of mobile devices is just as good as desktop devices.  So yes, Amazon, give me _all_ 1.5mb of the results please.

### This Changes Everything.  No more paging!

There are a number of paradigm shifts with this approach.  First, there is no paging.   That doesn't just mean no paging code, consider the source of this data for a moment.  There is no application server, this is a public file server.  Because we don't rely on paging to show the data, we just _show the data_ then let the client sort it.

### The age of the client side tools.

Second, now that _all_ the data is here, our client side reporting tools become much more important.  Not only does filtering, sorting and editing become painless, but it unlocks the full potential of the client platform, for example, we can now show aggregations on the client that were before only possible using server side aggregations.  We can then display this data in canvas based graphs, like [D3](https://d3js.org/), directly in the grid.  Again, all without a server application.

### Scale with a fraction of the overhead.

Third, if it wasn't apparent before, scale.  Because you no longer need farms of application servers to serve up aggregations or numerous paging hits the cost of running your application is less.  Because you don't need to write paging code _ever again_ the cost of writing your application is less.  Because you can deal with all of this data on the client side, your tool kits are much larger and your potential vectors for a successful project increase.

### [Canvas-datagrid](https://github.com/TonyGermaneri/canvas-datagrid) as the core application component.

There are many more benefits that have not yet been touched upon in this article.  Certainly detractors can point out flaws in this argument.  Maybe you find this theory just not to your liking.  But think about the user experience of never having to page for data again.  Imagine going to a forum and it didn't say "1 2 3 ... 2247" when you know you needed something around page 1288... _you think_.  Imagine just hitting the forum's often cached index.json, and just scrolling down to row 38200.  Or better, using a client side filter and sorter to jump to topics and sort by criteria that are based on your needs, not what the developer created controllers for.

Check out the [tutorials](https://tonygermaneri.github.io/canvas-datagrid/docs/tutorial-sample.html) page for more examples of how to use the grid.  Happy coding!
