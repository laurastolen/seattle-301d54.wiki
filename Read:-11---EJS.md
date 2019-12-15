# EJS
## Getting Started With EJS
* EJS: embedded javascript templates
* `let app = express();` is "creating an instance of the express library"
* we concatenate our current root directory with a folder called 'views' to allow us to render files from either the root dir or the views dir
* the view engine must be set to 'EJS', an npm package
* create a route to render from that views directory
## Injecting Values into the EJS View
* we're going to take a root route and render the index file from the views dir
    * the response.render takes arguments of the filename as a string, and an object of variables that will be available inside the EJS view (plus an optional callback)
* angular is comparable to handlebars
* syntax for inserting variables is `<%= variablename %>`
## How to Iterate Over Arrays
* same process for inserting variables into your response.render, except instead of inserting and object of variables, we're inserting an object that contains a property whose value is an array (which itself contains objects)
* in the HTML, syntax is a for loop within the EJS tags: `<%= for(let item of arrayname) { %>` prior to where you want content to display
    * for each item you want displayed: `<%= name.property %>`
    * don't forget the closing curly brace: `<%= } %>`
## Using If/Else Statements
* similar to loops
* wrap opening if statement in EJS: `<%= if (some condition) { %>`
* include EJS tags in any HTML content you want executed, within that if block
* then don't forget your else or closing bracket: `<%= } %>`
## 
