# EJS Partials
* Partials in EJS are used when we want to reuse some HTML across multiple views.
    * they can be thought of as functions
    * make large sites more maintainable
    * it's a defined 'reusable bundle of code'
    * some use cases: a nav bar or footer that will appear the same on many pages of different content
* create partials in the views/partials/ directory
* create an EJS file for whatever your purpose (eg, navbar.ejs)
    * this file should contain only the HTML for the 'reused' piece (eg, your nav bar HTML)
* make as many partial ejs files as needed: one for navbar, one for footer, etc
* once you have those partial files made, you can use them in your home.ejs and post.ejs templates (yay)
* syntax for including a partial:
    * `<%- include('PARTIAL_FILENAME') %>`
    * don't forget to use the correct filepath
    * the `<%- %>` tags are allowing us to display 'the unescaped content onto the page...important when using the include() statement since you don't want EJS to escape your HTML characters' (eg the `<` and `>`)

Attribution: 'EJS Partials' by Hensle Joseph, https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433