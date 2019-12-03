## jQuery
* definition: jquery is a library that allows us to perform JS tasks more efficiently and consistently across browsers
* function: with jquery we can:
    * select element using css-style selectors (rather than DOM queries)
    * perform tasks like updating the DOM, animate/show/hide elements, and loop
    * handle events without the need for fallback code
    * all of these tasks are performed by jquery methods
* the function `jQuery()`, often abbreviated `$()`, finds elements on the page. It takes one parameter, a CSS-style selector, and it creates an _object_ called jQuery which holds a reference to the selected element(s)
* the jQuery object has numerous built-in methods that we use to manipulate the selected elements:
    * the desired method is added with a member operated, and each method takes parameters that affect its purpose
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
* 


Attribution: from 'Javascript and jQuery: Interactive Front End Web Development', by Jon Duckett