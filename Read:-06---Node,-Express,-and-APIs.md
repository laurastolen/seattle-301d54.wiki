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


### What Kind of Apps is it best for?


### Other Uses


Attribution: 'What Is Node and When Should I Use It? by James Hibbard https://www.sitepoint.com/an-introduction-to-node-js/