# Bootstrap

For a more descriptive guide on how to install bootstrap follow the link [here](http://getbootstrap.com/getting-started/).

* Installing with bower:
 
`$ bower install bootstrap`

* Installing with npm:

`$ npm install bootstrap@3`

Taken from the bootstrap getting started page which can be clicked on the link above :

"require('bootstrap') will load all of Bootstrap's jQuery plugins onto the jQuery object. The bootstrap module itself does not export anything. You can manually load Bootstrap's jQuery plugins individually by loading the /js/*.js files under the package's top-level directory.

Bootstrap's package.json contains some additional metadata under the following keys:

* less - path to Bootstrap's main Less source file
* style - path to Bootstrap's non-minified CSS that's been precompiled using the default settings (no customization)"

* You can also install bootstrap with composer:

`$ composer require twbs/bootstrap`

* Once downloaded unzip the folder to view the structure which should look something like this:
```
    bootstrap/
    ├── css/
    │   ├── bootstrap.css
    │   ├── bootstrap.css.map
    │   ├── bootstrap.min.css
    │   ├── bootstrap.min.css.map
    │   ├── bootstrap-theme.css
    │   ├── bootstrap-theme.css.map
    │   ├── bootstrap-theme.min.css
    │   └── bootstrap-theme.min.css.map
    ├── js/
    │   ├── bootstrap.js
    │   └── bootstrap.min.js
    └── fonts/
        ├── glyphicons-halflings-regular.eot
        ├── glyphicons-halflings-regular.svg
        ├── glyphicons-halflings-regular.ttf
        ├── glyphicons-halflings-regular.woff
        └── glyphicons-halflings-regular.woff2
```
