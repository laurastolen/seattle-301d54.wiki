## jQuery
* definition: jquery is a library that allows us to perform JS tasks more efficiently and consistently across browsers
* function: with jquery we can:
    * select element using css-style selectors (rather than DOM queries)
    * perform tasks like updating the DOM, animate/show/hide elements, and loop
    * handle events without the need for fallback code
    * all of these tasks are performed by jquery methods
* the function `jQuery()`, often abbreviated `$()`, finds elements on the page. It takes one parameter, a CSS-style selector, and it creates an _object_ called jQuery which holds a reference to the selected element(s)
* the jQuery object has numerous built-in methods that we use to manipulate the selected elements:
    * the desired method is added with a member operator, and each method takes parameters that affect its purpose
    * examples of jquery methods are: .addClass(), removeClass(), on(), click(), text()...
    * methods effect all elements that are selected without having to loop
* minification: the process of removing unnecessary spaces and characters from a file, decreasing download times but increasing difficulty of reading the file
* 4 strong reasons to use jQuery:
    1. selecting elements is much simpler than traditional DOM methods
    2. frequently-performed tasks (eg loops, event handling, and adding/removing elements) can be done with far less code
    3. compatibility - jQuery uses feature detection to find the best way of performing a task based on the user's browser, meaning that we don't have to write fallback code
    4. version 2.0 is smaller and faster than previous versions
* getting & setting: some methods both find and update information ('get and set'), however it's important to note that if the jQuery selector returns more than one element, _all_ of those elements will be updated. (To update only one, use methods to traverse or filter the selection or write more specific selectors)
* Note that a jQuery selection doesn't create a copy of the selected elements, rather it holds a reference to the elements in the DOM
    * This means that we can _cache_ a jQuery object by storing it in a variable
    * This is best practice in order to conserve memory and processing time, if that jQuery object will be used more than once
* **implicit iteration**: the process of updating all selected elements without having to explicitly loop through them
* **chaining**: using several methods on the same element(s), separated by dot notation. 
    * can be used for methods that update, but not methods that retrieve information
    * the chain will break if only one method does not run
* the .ready() method checks that the DOM has finished loading before running. An alternative to this is .load() which checks for readiness of all resources such as images and CSS. Another way is to place your script tag just prior to the closing body tag, at which point the DOM will have loaded.
    * a shorthand way to write `$(document).ready()` is simply `$(function(){...});`
* methods that update the content of elements: .html(), .text(), .replaceWith(), .remove()
* methods to insert new elements: .before(), .after(), .prepend(), .append()
* methods to get and set attribute values: .attr(), .addClass(), .removeAttr(), .removeClass()
* the .css() method allows us to access and change the values of elements' CSS properties:
    * to get the value: `var color = $('li').css('background-color');` (this will store an RGB value in the color variable)
    * to change the value: `$('li').css('background-color', '#272727');`
    * .css() also allows us to update CSS rules
* the .each() method allows a loop-like behavior on a group of elements. It takes a single parameter, which is the function you want run on each element.
* the .on() method is the jQuery event handler. It adds an event listener to the element selected, and it takes two parameters:(1) the event to respond to (eg 'click'), and (2) the code you want run on that event (whether a named or anonymous function)
    * some of the most common events are: input, keydown, keyup, click, mouseover, hover, submit, select, ready, error...
* the _event object_ has properties and methods that provide info about the event itself.
### Including jQuery
* In addition to having a jQuery file hosted in your site, you can include a version hosted by a CDN, which uses a server nearer to user's location in order to minimize distance data travels
* Script tags should be placed just prior to the closing body tag, because when a browser starts downloading a JS file, it will pause page layout and other downloads until the script is complete.
    * Furthermore, for a script to access HTML content, the HTML has to have been loaded. If a script tries to access an element before it's loaded, an error will occur.


Attribution: from 'Javascript and jQuery: Interactive Front End Web Development', by Jon Duckett