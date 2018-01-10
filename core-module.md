This is documentation of all objects and functions that can be found in core.py file that is in the core package.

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
* **InvalidInsertion** - use it in pair with INVALID_INSERTION_MESSAGE
* **EmptyWebPage** - If user hasn't added any elements to the WebPage object (no calls of method addElements)
* **UnlinkedElementsError** - shows that trigger and target pair (target can be trigger and it can be more then one target) are not linked
* **MissingParametrError** - if some required parameter has been missed during creating of _\<Name\>Element from elements module
* **UnsupportedFeature** - shows if user tries to use some feature that can be realised later

***
### Classes
* **CoreMeta** - python **metaclass** which describes useful functions for inserting, cleaning after inserting, generating names for html objects that will be triggers or targets for the events
* **WebPage** - describes object that will be used as the template for future page
* **CoreElement** - it is the template for creating objects that represent html elements
* **CoreHttpProcess** - it is class that handles http requests from user. Now it can handle only GET requests but it supports patterns for requests like "/page/\<any\>" for example will handle "/page/123", "/page/front-py" and etc.