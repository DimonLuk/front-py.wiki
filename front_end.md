# Core_meta
Metaclass which provdes service methods for [Core_element](#core_element)

### _replace()  

Replaces "|||"(replacement expression) with some defined content.
    
Arguments: **self**, **it**, **content**, **index**
    
**it: object that derived from Core_element**

    - determines element which _template has to be changed
    
**content: string**

    - content to be inserted.
  
**index: int**

    - shows which "|||"(replacement expression) has to be replaced,
        starts from 0, in Core_element indexes are contained in
        the _indexes_list object

### _clean()

Cleans all "|||"(replacement expression).
    
Arguments: **self, it,index**
   
**it: object that is derived form the framework**

    - object where "|||"(replacement expression) has to removed

**index: int**

    - shows which "|||"(replacement expression) has to be cleaned.

### _generate_trigger()

Generates classname for html element which will act as the trigger for the event.
    
Arguments: **self** - this method can be found only in object derived from Core_element.
    
**Returns: string**

### _generate_target()
Generates classname for html elements which will act as the targets of the event.
    
Arguments: **self, trigger**
    
**trigger: string**

    - key that is used to generate target key

**Returns: string**
# Core_element

It's the main class which aim is creating python
    representation of html elements.
    Its metaclass is Core_meta.
    Constructor arguments: **self, element, is_closing,
    is_add_attrs, attributes**
    
**element: string, default: ""**

    - shows which html element represents current object,
        but you should pass for example "p", "img" and etc.
**is_closing: boolean, default: True**

    - shows if the html element has to be
        closed(for example <p\></p>) or not(<img ...attrs />).

**is_add_attrs: boolean, default: True**

    - shows if some attributes has to be placed into html element.
**attributes: string[]**

    - array of strings with names of attributes to be added,
        for example ["style","class","id","myattr"]
        to element "p" will result as <p style="" class="" myattr=""></p>.
        If you haven't added attributes when the object has been created
        you won't be able to add values and attributes later

### \_\_str\_\_() 
Creates deepcopy of object, renders it with _render and
        returns _template of object which is html representation of object.
        
Arguments: **self**

**Returns: string**

### \_\_call\_\_()

Creates deepcopy of object, put content into copy and return rendered _template.
        It's an implementation of wrapping syntax.
        
Arguments: **self, \*content**
        
**\*content: any number of strings and object that
        are derived from Core_element**

    - content to be placed into the object
      
**Returns: string**

### _add_style()

Adds value to html attribute style if the object has it.
        
Arguments: self, styles.
        
**styles: object (see example)**
    
    - JSON object with css3 style notation,
            for example {"text-align":"center","color":"#ff003b"}

### _add_class()

Adds value to html attribute class if the object has it.

**Arguments: self, \*cls**
        
**\*cls: string[]**
    
    - classnames to be added,
            for example some_object._add_class("col-lg-12","MyClass")

### _add_attr_value()

Adds content to html element if it can be added,
        content can't be changed after it has been put to object.
        
Arguments: **self, \*content**

**\*content: any number of strings and objects from framework**
    
   - content to be put into object

### _link_elements()

Links elements as target for events in browsers. Arguments: **self**, **targets**. **targets** - array of objects from the framework which will act as a targets of the event, object which has called this method also can act as a target.

### _add_script()

Adds some javascript to special file which will be sent to browsers. Arguments: **self**, **toDo** - javascript, you can use libraries such libraries: jquery and hljs

### _render()

Renders the `_template` field by using [_clean](#_clean) method. Arguments: **self**.

### add_content()

Adds content to html element if it can be added, content can't be changed after it has been put to object. Arguments: **self**, ***content**. ***content** - content to be put into object, can be both objects derived from [Core_element](#core_element) and strings.

### on_click()

Binds event on object. Arguments: **self**, **toDo**, **targets**, **params**. **toDo** - string which describes the action which will be done during the event, now it can be chosen from this list: 

* `"change_color"`. Avaliable **params**: `{"color":"css3_color"}`

**targets** - are targets for the event(object derived from [Core_element](#core_element)) object that has called this method can be passed as a target too. **params** - special parameters for each case in list

# Page

Derived from [Core_element](#core_element) but it's special element, which has additional html code. Constructor's arguments: **self**, **title**, **encoding**, **background**. **title** - title of the page will be displayed at the tab of browser, for example if you pass into this argument "Your title" it will result as `<title>Your title</title>` in html inside `<head></head>`. **encoding** - sets the encoding of the page, default it's utf-8. **background** - JSON object with css3 rules to define background of all page, for example `{"background-color":"#abcdef"}`

### set_title()

Changes previous title of the page. Arguments: **self**, **title**. **title** - title of the page will be displayed at the tab of browser, for example if you pass into this argument "Your title" it will result as `<title>Your title</title>` in html inside `<head></head>`.

### set_background()

Changes previous background of the page. Arguments: **self**, **background**. **background** - JSON object with css3 rules to define background of all page, for example `{"background-color":"#abcdef"}`.

Also you can change title and background in this way `page.title = "Another title"` `page.background = {"background-image":"url(image_name.image_format)"}`. To add image just place it into **media** folder of your project that by default has this path: (suppose you're in the folder where app.py is placed) application/static/media.

### add_element()

Adds element to page, elements can be both objects derived from [Core_element](#core_element) and strings. Arguments: **self**, ***content**. ***content** - content to be placed to the page.