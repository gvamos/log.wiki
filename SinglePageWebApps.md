Single Page Web apps

Overview

TODO:
* Videos for JQuery, QUnit, Backbone, "single page web apps"
** It seems an anchor can refer to a javascript function instead of a regular URL.
* Find out:  How are methods in "required" modules referred to?


Books
* Single Page Web Applications: JavaScript end-to-end
* Developing Backbone.js Applications
* Rapid Prototyping with JS: Agile JavaScript Development: Start learning Backbone.js, 
Node.js and MongoDB
* Backbone.js Testing


Tools (always)
* JQuery
* QUnit
* Require.js

Tools (sometimes)
* Handlebars
* Backbone

Other

Quotes:
* Handlebars is a template framework, Backbone is a MVC framework.  Some projects use both.)

CJ Practice:
* Use require JS (http://requirejs.org/docs/api.html) to manage dependencies.  This is also used to contain the QUnit tests
* Test framework QUnit acts as yet another anonymous function returned from REQUIRE.js, but it is the test function.  
* QUnit refers to modules under test by name and argument has, such as DeveloperPortal({{container:view}})