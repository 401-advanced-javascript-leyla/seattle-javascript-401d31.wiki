* Routing refers to how an application’s endpoints (URIs) respond to client requests.

* You define routing using methods of the Express app object that correspond to HTTP methods; for example, app.get() to handle GET requests and app.post to handle POST requests.

* These routing methods specify a callback function (sometimes called “handler functions”) called when the application receives a request to the specified route (endpoint) and HTTP method. In other words, the application “listens” for requests that match the specified route(s) and method(s), and when it detects a match, it calls the specified callback function.

* In fact, the routing methods can have more than one callback function as arguments. With multiple callback functions, it is important to provide next as an argument to the callback function and then call next() within the body of the function to hand off control to the next callback.

* app.all(), used to load middleware functions at a path for all HTTP request methods. 

* Route parameters:
    Route parameters are named URL segments that are used to capture 
  the values specified at their position in the URL. The captured 
  values are populated in the req.params object, with the name of the 
  route parameter specified in the path as their respective keys.
  * To have more control over the exact string that can be matched by 
    a route parameter, you can append a regular expression in 
    parentheses (()):

        Route path: /user/:userId(\d+)
        Request URL: http://localhost:3000/user/42
        req.params: {"userId": "42"}
   *Since the hyphen (-) and the dot (.) are interpreted literally, 
    they can be used along with route parameters for useful purposes.

        Route path: /flights/:from-:to
        Request URL: http://localhost:3000/flights/LAX-SFO
        req.params: { "from": "LAX", "to": "SFO" }
        Route path: /plantae/:genus.:species
        Request URL: http://localhost:3000/plantae/Prunus.persica
        req.params: { "genus": "Prunus", "species": "persica" } 

* An array of callback functions can handle a route. For example:

    var cb0 = function (req, res, next) {
      console.log('CB0')
      next()
    }

    var cb1 = function (req, res, next) {
      console.log('CB1')
      next()
    }

    var cb2 = function (req, res) {
      res.send('Hello from C!')
    }

    app.get('/example/c', [cb0, cb1, cb2])

* app.route:
    app.route('/book')
  .get(function (req, res) {
    res.send('Get a random book')
  })
  .post(function (req, res) {
    res.send('Add a book')
  })
  .put(function (req, res) {
    res.send('Update the book')
  })

* express.Router() can create an instance of the router, if run it 
  several times, it will define groups of routes

* app.route() is a shortcut to the Router to define multiple requests 
  on a route, which makes your code cleaner


    



