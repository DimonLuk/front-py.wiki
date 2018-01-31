# Core_http_process

Derived from BaseHTTPRequestHandler. Used for handling requests from user. For now can handle only GET requests. Constructor arguments: **self**, **a**, **b**, **c**. All arguments are derived from superclass, user mustn't pass any of them.

### do_GET

Handles GET requests. Can handle pattern templates like `/<any>/page/<any>` and etc. Arguments: **self**.

# _request

This class create simple API of browser html for user. Arguments: **self**, **path**, **method**, **headers**, **body**.
**path** - represents path of browser request. **method** - method which has been used to send the request. **headers** - headers of the request (Not implemented yet). **body** - body of the http request (Not implemented yet)