# The Javascript Call Stack
### defined
* the JS callstack 'is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script'
* this is needed any time there are more than one function being called. It's how the interpreter keeps track of which function is currently running, which functions are contained within the current function, etc.
* sequence of events:
    * when a script calls a function, the interpreter adds it to the stack and begins to execute the function
    * any functions that are called _by that function_ are added to the call stack (higher up) and run when their calls are reached 
    * when the currently-being-executed function is finished, the interpreter removes it from the stack and resumes execution of the script where it last left off in the code 
    * a **stack overflow** error results when the stack takes up more space than it had assigned to it
* whenever we invoke a function, it gets added to the call stack until all lines of code within that function have been executed, at which point it is removed from the call stack
## Understanding the Call Stack
* the JS engine is found in the browser and is a single-threaded interpreter made up of a heap and a call stack
* AJAX, the DOM, and timers are all web APIs
* the call stack is a data structure that temporarily stores and manages function calls.
    * function execution is done one at a time from top to bottom of the stack (ie, the stack is synchronous)
* however, sometimes JS is asynchronous, like when we have a callback function. In these asynchronous situations, the callback fx is addressed by the call stack after it's been pushed to the stack by 'the event loop'
* LIFO principle: last in first out. That is, the last function pushed into the stack must be the first to pop off.
* a 'stack trace error' occurs when code does not properly indicate the order of the function calls
* the 'stack frame' is a temporary memory location in the stack that stores a function, its parameters and variables _during the time is it being invoked_
* 'stack overflow' occurs when a _recursive function_ (ie a function that calls itself) has no exit point. The browser reaches its maximum stack call, then throws a stack error.
* here's an important point to remember: even though JS has asynchronous functions, _code execution is synchronous_

## Error Messages and Debugging
* we spend a lot of time debugging so it's necessary to understand what we're doing
### types of error messages
* reference errors: occur when using variables not yet defined or out of scope
    * the _Temporal Dead Zone_ or TDZ
    * fix: declare variables before using (but within the correct scope/code block)
* syntax errors: occur when you have something in the code that can't be parsed or made sense of (eg, trying to use JSON.parse on an object that is not JSON)
    * fix: correct the syntax of course
    * note that some syntax errors can be handled without an error, depending on the browser
* range errors: occur if you try to manipulate an object and give it an invalid length
    * one thought is that you shouldn't be manipulating your variables much anyway (remember what we learned about functional programming?)
* type errors: occur when the data type you're trying to use is incompatible, eg, trying to access the length of a Boolean, or trying to get the property of an undefined
    * fix: make sure that the thing exists first, then access it
### debugging
* just console.log it! 
* maybe use a breakpoint
    * select the breakpoint, and when you load the page, you can see what has happened up to the breakpoint, try to evaluate the next line and check to see if all relevant values are what you expect
    * you can add a _debugger_ statement! In your code, you can add a conditional so the program will stop only if condition is met
        * super useful if for example you want to stop in the middle of a huge loop
    * use the debug tab in VSCode and run by F5 as needed
### call stack
* is displayed in the error messages! It shows the path your program has taken to reach the point where an error occurred
* in the dev tools, the 'call stack' shows the history of functions run up to your breakpoint, as well as their parameters (in the 'scope'), and you can step through to see what is being called and with what arguments to help determine where things are going wrong
    * this is easier to do with named fxs versus anonymous fxs
* another way to see the _stack trace_ at any point in your code is to `console.trace()` wherever you want to see it!
### handling errors
* if errors are not handled correctly, anything in the code after the error will not be executed
* this is why we use `try` and `catch` - to control what happens (for example, a 404 error/page) as opposed to everything just breaking
    * is preferred over extensive type checking which is cumbersome to read and maintain
### tools to avoid runtime errors
* JS is not compiled. This means that errors happen only at runtime, so you only see them when you actually run your code
    * there are a variety of tools to help with this, like 'quokka' and linters, also TypeScript (a way to make JS less loosely-typed)
* don't forget to remove all the debugging stuff before you ACP!!


Attributions:
1. 'Call Stack' - MDN Web Docs, https://developer.mozilla.org/en-US/docs/Glossary/Call_stack
2. 'Understanding the JavaScript call stack' by Charles Freeborn, https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/
3. 'JavaScript error messages && debugging' by Diogo Spínola, https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c