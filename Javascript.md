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
│   │   ├── plugins/
│   │   │   ├── underscore.js
│   │   │   ├── amplify.js
```
The idea behind our the structure of our vm.js file and the folder of "add-ins" is how we namespace our global modules.  vm.js at its most basic just creates the initial namespace `var vm = vm || {};`.  All other modules are then attached to the _vm_ namespace and will be referrenced throughout the application as `vm.module-name.doSomething()`.

The plugins are NOT attached to our namespaced and are referenced off of the global namespace.
## Libraries