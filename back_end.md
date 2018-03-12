# Core_http_process

Derived from BaseHTTPRequestHandler. Used for handling requests from user. For now can handle only GET requests. Constructor arguments: **self**, **a**, **b**, **c**. All arguments are derived from superclass, user mustn't pass any of them.

### do_GET()

Handles GET requests. Can handle pattern templates like `/<any>/page/<any>` and etc. Arguments: **self**.

# _request()

This class create simple API of browser html for user. Arguments: **self**, **path**, **method**, **headers**, **body**.
**path** - represents path of browser request. **method** - method which has been used to send the request. **headers** - headers of the request (Not implemented yet). **body** - body of the http request (Not implemented yet)

# functions (module)

Contains service functions which is provided to simplify API

### make_name() 

Creates special name which will be added to [Core_http_process](#core_http_process) attributes. Because names are built from http requests they contain '/', this function repleces it with '_aa'. Arguments: **address**. **address** - url of http request. Not imported to front_py package. Not for user usage

### serve()

Binds function to url which has to be served. Arguments: **address** - request itself, for example, if you want to serve "http://localhost:8000/test" you have to pass only "/test". Usage: as decorator for function that will create some response

###  run_app()

Runs the server. Arguments: **address**, **server**, **handler**, **port**. **address** - ip address to be served, default is 'localhost'. **server** - server class which will serve the application, default is HTTPServer. **handler** - class that will handle requests, default is [Core_http_process](#core_http_process). **port** - port to be served, default is 8000


***
There are some functions which names are hashes. They are used to load scripts and styles, one of them is used for unittests