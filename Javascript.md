## Structure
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

The plugins are NOT attached to our namespaced and are referenced off of the global namespace.

## Libraries

At VMInnovations we use a number of different plugins throughout our systems, here are a few we find great value in and have made global throughout our entire solution:

* [jQuery](http://jquery.com/) - The one stop shop for DOM manipulation and ajax calls.
* [knockoutjs](http://knockoutjs.com/) - A library to data-bind our DOM elements with javascript objects in an MV* fashion.
* [underscorejs](http://underscorejs.org/) - This is a library we use very frequently, it has many nice functions for manipulating, searching, and filtering arrays, objects, and strings.
* [amplifyjs](http://amplifyjs.com/) - Amplify handles all of our event driven needs.
* [momentjs](http://momentjs.com/) - An excellent library for dealing with times and dates.  Able to consume .NET serialized dates, and format them in a multitude of ways.
* [Bootstrap](http://getbootstrap.com/) - We use both the style and javascript components.  We have written our modal-utility plugin discussed later around bootstraps modal css and javascript code.
* [d3js](http://d3js.org/) - While we don't include all components globally we use d3js extensively for our plotting, graphing, and figure creation.

## Utilities