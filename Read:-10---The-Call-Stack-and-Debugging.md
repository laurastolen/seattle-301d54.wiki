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
* the JS engine is found in the browser
* 

## Error Messages and Debugging
* 

Attributions:
1. 'Call Stack' - MDN Web Docs, https://developer.mozilla.org/en-US/docs/Glossary/Call_stack
2. 'Understanding the JavaScript call stack' by Charles Freeborn, https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/
3. 'JavaScript error messages && debugging' by Diogo Spínola, https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c