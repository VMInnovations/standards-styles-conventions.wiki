## Organization
We like to keep ourselves organized for two primary reasons:

1. Speed up development time by knowing where to look for items.
2. Cut down on code bloat and prevent multiple resources from being included in the project.

###Globals
While we like to keep our code base modular and believe in strong separation of concerns, there are certain items we need on every page.  This is organized in our scripts folder which is a child of our root.  There are two main parts here, plugins and custom modules built by us (some of which you can find under our GitHub account).
```
├── vm/
│   ├── scripts/
│   │   ├── vm.js
│   │   ├── vm/
│   │   │   ├── vm.settings.js
│   │   │   ├── vm.modal-util.js
|   |   |   ├── vm.notify.js
|   |   |   ├── vm.ajax.js
|   |   |   ├──    ...
│   │   ├── plugins/
│   │   │   ├── underscore.js
│   │   │   ├── amplify.js
|   |   |   ├──    ...
```
The idea behind our the structure of our vm.js file and the folder of "add-ins" is how we namespace our global modules.  vm.js at its most basic just creates the initial namespace `var vm = vm || {};`.  All other modules are then attached to the _vm_ namespace and will be referrenced throughout the application as `vm.module-name.doSomething()`.

The plugins are NOT attached to our namespaced and are referenced on the global namespace.

### Utilities

1. **vm.settings.js**: This is where we like to keep all of our configurations and settings.  This is the most included model and serves nearly every module.

2. **vm.modal-util.js**: A plugin written to extend bootstrap's modal functionality allowing for quick and easy modals using knockouts template engine and view models.  More information can be found on our modal-util git hub repo.

3. **vm.notify.js**: A wrapper utility we use to wrap a third party library and call it throughout our system.  This will allow for easy migration from third party notifications to our own custom notifications.

4. **vm.ajax.js**: A support utility for creating ajax calls.  With our membership authentication this will wrap requests and auto handle errors for us.

**Reminder**: These are global utilities and will be used on every page.

We use utility modules in two situations: 

1. **Repeated Code** - whenever there is code we find ourselves reusing in multiple pages we often move this to its own utility (often inside vm.utilities.js).  Some examples of this are CustomBindings for knockoutjs, formatters for price, date, percent; and loading modules to display loading dialogs on a consistent basis.

2. **Third-Party Libraries** - we often rely on third party applications accomplish tasks throughout our system.  Whenever we identify a need we believe can be fulfilled by another service we like to wrap it in our own logic and use our utility throughout the system.  When the library is updated or changed we can do that in one place as our application calls our own utility.  A perfect example of this is our vm.notify utility which wraps and call a bootstrap notification library.

### Page Scripts

We've discussed where to find script files available to all pages throughout our system.  But we also like to follow conventions whenever possible on individual pages.  We do this both at the folder and file structure, opting to create smaller compartmentalized concerns whenever possible (i.e. models, view helpers, data communications).  We then create a file concerned with managing the page and how all components work together using knockoutjs.

```
├── PageA/
│   ├── js/
│   │   ├── page-a.manager.js
│   │   ├── models/
│   │   │   ├── user.js
│   │   │   ├── comment.js
|   |   |   ├──    ...
│   │   ├── viewmodels/
│   │   |   ├── sidemenu.js
|   |   |   ├──    ...
│   │   ├── css/
|   |   |   ├──    ...
│   ├── Default.aspx
```

## Practices
We like to layout out our individual javascript files following a few "best practices" widely accepted throughout the community.  

### Self-Executing-Anonymous
The most common practice we like to follow is the **self-executing-anonymous-function:**
```
(function() {
  // code scoped to this file only
})();
```

We practice to make sure we are not attaching random variables and functions to the global scope of the page, ensuring when another team member adds functionality or a new javascript file they can be sure they will not run into any existing functionality.

### Models

```
(function(vm, settings) {
  
  // (1)

  var Model = function() {
    var self = this;  (2)
    
    // properties
    // (3)

    // computeds
    // (4)

    // functions
    // (5)

    // initializer
    init();  // (6)

    // privates
    // (7)  
  };
  
  // attach public entities to global namespace
  vm.Model = Model;

})(window.vm, window.vm.settings)
```

1.  If additional models are only used within this main module there is no reason to create another file and expose them to the global namespace.  This is also an excellent area to write more complicated ko.mapping.fromJS(...)  mappings for your model.

2.  It is a good idea to assign this to self and refer to self rather than this throughout the models functions.

3.  Here is where we like to assign any properties (ko.observables) our model will be displaying.

4.  We believe in more computed properties vs building the correct display in html.  If there is logic in your html remove it and create a computed property for it.

5.  Any public functions needed when interacting with the interface.  (clicks, selecting rows, sorting, etc.)

6.  Code which needs to run on creation.  Some examples include calling ajax services to load needed information or applying bindings when using knockoutjs.

7.  If the interface or managing object does not require direct interaction with the function it should not be accessible.  We like to keep these "private" functions organizationally separate to declutter our code.  A convention we prefer is to name these with the convention `function funcName() { }` rather than the public `self.funcName = function() { }`.

**Note:** When creating a knockout View Model we pass in the element at creation, but like to default to the intended element should one not be present.
```
var pageView = new vm.PageView(document.getElementById('pageViewId');

// With the PageView init function containing:
function init() {
  element = element || document.getElementById('expectedId'); // where element was passed in the PageView constructor
}
```

## Libraries

At VMInnovations we use a number of different plugins throughout our systems, here are a few we find great value in and have made global throughout our entire solution:

* [jQuery](http://jquery.com/) - The one stop shop for DOM manipulation and ajax calls.
* [knockoutjs](http://knockoutjs.com/) - A library to data-bind our DOM elements with javascript objects in an MV* fashion.
* [underscorejs](http://underscorejs.org/) - This is a library we use very frequently, it has many nice functions for manipulating, searching, and filtering arrays, objects, and strings.
* [amplifyjs](http://amplifyjs.com/) - Amplify handles all of our event driven needs.
* [momentjs](http://momentjs.com/) - An excellent library for dealing with times and dates.  Able to consume .NET serialized dates, and format them in a multitude of ways.
* [Bootstrap](http://getbootstrap.com/) - We use both the style and javascript components.  We have written our modal-utility plugin discussed later around bootstraps modal css and javascript code.
* [d3js](http://d3js.org/) - While we don't include all components globally we use d3js extensively for our plotting, graphing, and figure creation.