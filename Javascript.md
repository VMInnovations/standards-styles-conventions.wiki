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

### View Models

```
(function(vm, settings) {
  
  // (1)

  var ViewModel = function(element) {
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
  vm.ViewModel = ViewModel;

})(window.vm, window.vm.settings)
```

## File Structure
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



###Page Scripts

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

## Libraries

At VMInnovations we use a number of different plugins throughout our systems, here are a few we find great value in and have made global throughout our entire solution:

* [jQuery](http://jquery.com/) - The one stop shop for DOM manipulation and ajax calls.
* [knockoutjs](http://knockoutjs.com/) - A library to data-bind our DOM elements with javascript objects in an MV* fashion.
* [underscorejs](http://underscorejs.org/) - This is a library we use very frequently, it has many nice functions for manipulating, searching, and filtering arrays, objects, and strings.
* [amplifyjs](http://amplifyjs.com/) - Amplify handles all of our event driven needs.
* [momentjs](http://momentjs.com/) - An excellent library for dealing with times and dates.  Able to consume .NET serialized dates, and format them in a multitude of ways.
* [Bootstrap](http://getbootstrap.com/) - We use both the style and javascript components.  We have written our modal-utility plugin discussed later around bootstraps modal css and javascript code.
* [d3js](http://d3js.org/) - While we don't include all components globally we use d3js extensively for our plotting, graphing, and figure creation.