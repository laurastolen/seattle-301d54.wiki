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

## The Promise API
* there are five 'static methods' in the class `Promise`
1. `Promise.all(promises)`
    * the most common Promise method
    * waits for all promises to resolve and returns an array of their results. If any of the promises reject, they become an error and all other results are ignored
2. `Promise.allSettled(promises)`
    * waits for all promises to settle and returns their results as an array of objects with properties of `state` and either `value` or `reason`, the values of which are either `fulfilled` or `rejected` (for `state`) and the value itself if fulfilled or the reason for rejection
3. `Promise.race(promises)`
    * waits for the first promise to settle, and its result (or error) becomes the overall outcome
4. `Promise.resolve(value)`
    * makes a resolved promise with the passed in value
5. `Promise.reject(error)`
    * makes a rejected promise with the passed in error

Attributions: 
* Refactoring JS for Performance and Readability by Andrew Healey, https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec
* Promise API from https://javascript.info/promise-api