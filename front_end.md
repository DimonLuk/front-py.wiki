# Core_meta
Metaclass which provdes service methods for [Core_element](https://github.com/DimonLuk/front-py/wiki/front_end#core_element)

### _replace  

Replaces "|||"(replacement expression) with some defined content. Arguments: **self**, **it**, **content**, **index**. **it** - object from the framework that is derived from [Core_element](https://github.com/DimonLuk/front-py/wiki/front_end#core_element). **content** - content to be inserted. **index** - shows which "|||"(replacement expression) has to be replaced, starts from 0, in [Core_element](https://github.com/DimonLuk/front-py/wiki/front_end#core_element) indexes are contained in the **_indexes_list** object

### _clean

Cleans all "|||"(replacement expression). Arguments: **self**, **it**,**index**. **it** - object from the framework that is derived from [Core_element](https://github.com/DimonLuk/front-py/wiki/front_end#core_element). **index** - **index** - shows which "|||"(replacement expression) has to be cleaned.

### _generate_trigger

Generates classname for html element which will act as the trigger for the event. Arguments: **self** - this method can be found only in object derived from [Core_element](https://github.com/DimonLuk/front-py/wiki/front_end#core_element).

### _generate_target

Generates classname for html elements which will act as the targets of the event

# Core_element

It's the main class which aim is creating python representation of html elements. Its metaclass is [Core_meta](https://github.com/DimonLuk/front-py/wiki/front_end#core_meta).