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

## Functional Programming
* defined: it's a style of building programs that 'avoids changing-state and mutable data'
### Pure Functions
* A pure function returns the same results if given the same arguments (ie immutable results), and it doesn't cause unplanned side effects
* an impure function might use a global object or variable in the function, but without passing it in as a parameter. This is problematic because if that variable changes, the function's output will change even with the same arguments passed in
* a better solution is making a parameter for that variable
* a function that reads external files is impure, as the files can change
* a function that includes a random number generator is impure
* if a function changes a global object, it is impure. This includes something like incrementing a counter variable
* **"mutability is discouraged in functional programming"**
* code is easier to test
### Immutability
* data that is immutable cannot be changed, once created
* the solution for "immutability in iteration is recursion"
* recursion: a function calling itself
* function composition/function chaining: the solution to mutating the input. It entails using the result of a function as input for the next function, without modifying the original input
* a cool example: 
```javascript
const string = " I will be a url slug   ";

const slugify = string =>
  string
    .toLowerCase()
    .trim()
    .split(" ")
    .join("-");

slugify(string); // i-will-be-a-url-slug
```
* a _referentially transparent_ function consistently gives the same output for the same input. This happens if it's a pure function and immutable data
* treating functions as _first class entities_ means using them as values, and passing them like data
### Higher Order Functions
* means that a function either takes functions as arguments, or returns a function as its result
* eg: filter, map, and reduce
* imperative vs declarative approaches
    * the idea is (with declarative approach) to create many smaller and compartmentalized functions that do a tiny thing, and which can then be combined to achieve your end goal


Attributions: 
* Refactoring JS for Performance and Readability by Andrew Healey, https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec
* Promise API from https://javascript.info/promise-api
* Concepts of Functional Programming in Javascript from https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa