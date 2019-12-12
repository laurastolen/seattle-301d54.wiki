## Refactoring JS
* writing good code is a balance between writing fast code and readable code
* iterating through an array frequently is a red flag, performance wise
    * a better choice is using a hash function/hash table which has keys at specific locations in the table
### general strategies
* a function should do one thing
* return as early as possible from a function
    * eg: `if (condition that makes this function irrelevant) { return; }`
* cache variables (ie name and store them) to increase readability
* check to see if there's a web API that does the function you're trying to create, before creating it anew yourself
* it's hard to convince higher-ups of the value of refactoring code. Therefore, spend the time doing it right the first time


Attribution: Refactoring JS for Performance and Readability by Andrew Healey, https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec