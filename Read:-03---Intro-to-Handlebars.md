## Handlebars
* handlebars.js is a templating engine, which allows the separation of HTML generation and cleaner JS code 
* add handlebars either by including a downloaded version in a script tag, or a link to the CDN version in a script tag
* in order to use handlebars, we start by writing templates in the HTML in a script tag, which contain a `type="text/x-handlebars-template"` attribute, and Handlebars expressions wrapped in {{}}
    * then in the JS file, we get the template, .compile() it, and pass in the data object to it, before adding the compiled HTML back to the page
* {{{}}} triple curly braces can be used to print raw HTML to the page
* Handlebars has the concept of _context_ regarding the object in which properties referenced in handlebars expressions
    * every template has a context
    * helpers `#each` and `#with` modify the object, allowing us to access either the individual items or properties of the object
* helpers within the template can be functions, passed in as expressions, to allow more complex templates
* _block helpers_ have opening and closing tags, to modify the content they enclose.
    * create a block helper via `Handlebars.registerHelper()` with two parameters: the name of the helper, and the function
