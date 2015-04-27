## Sass

At VMInnovations we have begun using Sass for our styling needs.  Sass is one of the most popular css pre-processor extension.  It allows you to write your styles in an object-oriented fashion and easily organize your application styles.  More information can be found at [Sass's](sass-lang.com) website.  It is encouraged to have a basic understanding of Sass before you continue reading.  While reading the documentation you may see there is two different flavors of Sass syntax (.sass vs .scss).  We use the .scss as we feel it closer resembles css and allows for an easier transition into the language.

### Prerequisites

Before you start using Sass and all of its great features you need a tool to process the sass files into css files.  We currently use [Web Essentials](http://vswebessentials.com/) (as of writing this they are currently on update 4).  Web essentials will work out of the box, generating the css files in the same folder as the scss files.

**Note:**  Web Essentials can either be installed through a download link on the website linked above, or through the Extension Manager in Visual Studios under Tools > Extensions and Updates...

### Organization

Our organization of styles is closely related to that of our javascript.  We try to keep well declared and repeated styles global while having individual folders and files for styling each page and module separately.

```
├── styles/
|   ├── site.scss                # (1)
│   ├── layout/                  # (2)
│   │   ├── _taskbar.scss
│   │   ├── _header.scss
|   |   ├──    ...
│   ├── helpers/                 # (3)
│   │   ├── _variables.scss
│   │   ├── _functions.scss
│   │   ├── _mixins.scss
|   |   ├──    ...
```

1. **site.scss:**  This file should not contain any styles itself.  It is simply a mechanism to bring in all other modules and generate one .css file the application will use.  It will consist only of import statements.

2. **layout:**  These files will contain all additional styles for layout elements found throughout the application.  They can be custom elements or overriding bootstrap stylings.

3. **helpers:**  The helpers will not actually generate any styles on their own and will not be included in site.scss.  They are to be pulled into your individual modules discussed below.

### Modules

### File Structure

