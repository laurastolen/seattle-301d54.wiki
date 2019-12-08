## Node
### What is it?
* (node = node.js) It's a runtime environment! Built on Chrome's open-source JS engine, which is what compiles JS to machine code
* note that Node programs are not executed in the browser, but rather on our computer. "Node.js is a program we can use to execute JS on our computers" which makes it a JS runtime.
* if you've installed node correctly, you can create a js file (with, for example, a console.log message) and then run `node filename.js` and see the output of the file in the terminal
* node also has ES6 support meaning that you can write the most modern syntax without concerns about browser compatibility

### npm 
* npm is a package manager that is bundled and installed with node
* npm is "_the_ package manager for JS." This means, I think, that there are tons of 'packages' of JS available for download, and they would all be installed using npm
    * to install a package globally (ie on your whole system): `npm install -g <packagename>`
    * to install a package locally (ie for a project/repo): 
        * first `npm init -y` from within the folder to create a package.json
        * `npm install <packagename>` which installs and saves the package as a project dependency
        * you must also require the package from the js file: `const _ = require('packagename');
* the node_modules directory is where npm saves any libraries that are required
    * it shouldn't be checked into version control ie, git
    * can be recreated anytime using `npm install`
* all project dependencies are listed in the package.json file, which allows anyone to clone and recreate your project using npm to install whatever it needs to run

### What is Node used for?
* npm is for installing things, Node is for running things
* Node is designed to 'automate the process of developing a modern JS app'
    * examples include bundling JS files into static assets, running tests, linting, checking styles
* you need knowledge of npm and Node to use frameworks like React or Angular, because they are available via npm and rely on Node
* Node allows running JS on the server! This is super important
#### the execution model for Node:
* single-threaded
* event-driven: anything in node happens in reaction to an event. Eg, a request comes in (event), then the server starts processing it. It does not have to wait for this to complete before processing the next event
* this is 'asynchronous' or non-blocking behavior
* the way node executes allows the server to handle a large number of connections at the same time
* the execution model in summary:
    1. node app passes asynchronous tasks to the event loop along with a callback
    2. the event loop manages a thread pool to keep track of and execute tasks
    3. the event loop executes each callback as tasks are completed
#### downsides
* single-threading causes some problems. To ameliorate these, blocking I/O calls should be avoided, errors should be handled correctly, and some object to the callback-based coding that JS requires. 'Native Promises' helps with these complaints

### What Kind of Apps is it best for?
* node is great for apps that require real-time interaction, eg chat or live-sharing
* also for building APIs and handling many I/O requests, and for data streaming (since you can process files while they're still being uploaded)
* express is the framework of choice for node
* advantages of node: speed, scalability, not having to switch languages between server and browser, node 'speaks JSON' (which is the most important data exchange format) so you can have the same syntax from browser, to server, to databases without reformatting

### Other Uses
* node can be used for things other than server-side language!
* use it as a scripting language to automate tasks
* can be used to build desktop apps, or write your own command line tool, among other things.

Attribution: 'What Is Node and When Should I Use It? by James Hibbard https://www.sitepoint.com/an-introduction-to-node-js/