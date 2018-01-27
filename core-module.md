This is the documentation of all objects and functions that can be found in core.py file that is in the frontpy/core package.

***


### Constants
They encode names of the scripts and stylesheets which are used to create web page to hide names of the files from user
* **JQUERY_3_2_1_MIN_JS**
* **BOOTSTRAP_MIN_JS**
* **SCRIPT_JS**
* **BOOTSTRAP_CSS**

**INVALID_INSERTION_MESSAGE** - used to show message if user tries to call addElements or addContent methods to add to framework's objects some objects that are not from the framework

***


### Exceptions
* **Invalid_insertion** - use it in pair with **INVALID_INSERTION_MESSAGE**
* **Empty_web_page** - If user hasn't added any elements to the WebPage object (no calls of method addElements)
* **Unlinked_elements_error** - shows that trigger and target pair (target can be trigger and it can be more then one target) are not linked
* **Missing_parametr_error** - if some required parameter has been missed during creating of _\<Name\>Element from elements module
* **Unsupported_feature** - shows if user tries to use some feature that can be realised later

***
### Classes
* **Core_meta** - python **metaclass** which describes useful functions for inserting, cleaning after inserting, generating names for html objects that will be triggers or targets for the events
* **Page** - describes object that will be used as the template for future page
* **Core_element** - it is the template for creating objects that represent html elements
* **Core_http_process** - it is class that handles http requests from user. In the current version 0.0.1 (pre-alpha) it can handle only GET requests but it supports patterns for requests like "/page/\<any\>" for example will handle "/page/123", "/page/front-py" and etc.
* **_request** - is used for incapsulating request that has been to the back-end part of the framework to make it simpler for user to process the request

***
### Functions
These functions could be incapsulated into some class but to make their use easier for user they are just functions without any classes. Here I've included functions that can't be found as the part of some class
* **make_name** - creates name from the request string "/page/123" to "_aapage_aa123" to give avaliability to use the request as the name for function that has to handle with the request
* **serve** - is for creating paths that has to be handled for the server. **It must be used as the decorator** for the user-definded function that creates the response
* **je3202aea761d3d587dfcfc43c6982565** - loads bootstrap4.css. It's name so difficult to not make the conflict with user functions
* **j234c8514654bb7ed8a60ea905b6f98f0** - the same but for jquery-3.2.1.min.js
* **j13b2a30e265e18a6fd0792cc3fd7a09c** - for bootstrap.min.js
* **j9a9569e9d73f33740eada95275da7f30** - for scripts that are defined by the front-py
* **run_app** - it starts the server by the default at "localhost:8000/"