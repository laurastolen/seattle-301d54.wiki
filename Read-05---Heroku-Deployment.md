## heroku, deploying, and servers
* node.js is an open-source runtime environment that allows us to build a back-end in javascript
### how to create a server
* create a js file (let's call it `server.js`) and include the following content:
 ```javascript
var http = require("http");
http.createServer(function(request, response) {
response.writeHead(200, {"Content-Type": "text/plain"});
response.write("It's alive!");
response.end();
}).listen(3000);
```
* to check if it works, run `node server.js` in the terminal, and you can go to the URL: localhost:3000 to see your site
* you could even check it from another device by going to the URL http://<insert host IP>:3000/
* currently it's a local server. Heroku is used to turn local servers into world wide servers
### let's deploy with heroku!
* first login to heroku `heroku login`
* in your project repo, create the server.js file, and declare several variables, including `http` to get access to HTTP function from Node, `fs` allows file system interaction, `path` to handle file paths, and `mime` to determine a file's MIME type.
* We create a package.json file to install dependencies and contain project info.
* run `npm install` to create a node_modules folder and resolve dependencies
* a `send404()` function handles sending an error message when a file doesn't exist.
* a `serverWorking()` function handles all responses, determining whether to call `send404()` or a `sendPage()` otherwise to return the appropriate content
* to create the HTTP server:
```javascript
var server = http.createServer(function(request, response) {
  var filePath = false;
if (request.url == '/') {
    filePath = "public/index.html";
  } else {
    filePath = "public" + request.url;
  }
var absPath = "./" + filePath;
  serverWorking(response, absPath);
});
```
* then start the server: `var port_number = server.listen(process.env.PORT || 3000);`
(the OR operator allows Heroku to assign a port number other than 3000 to the app)
* now you can put all your content in the public folder, including index.html and CSS
* navigate to your project directory, then run `git init` to initialize a repo, and add and commit your files so far
* then run `heroku create` and heroku will generate a name for your app
* run `git push heroku master` to specify a remote branch to push to, and your app is now deployed
* to rename the app: `heroku apps:rename <newnamehere>`
* run `heroku open` and your app will open in the browser! Wowee!!
### other notes on heroku and node
* npm is installed with Node, in case you've ever wondered what it is and where it came from
* heroku deployment in summary: 
    * navigate to a git repo, then `heroku create`  (this creates a git remote called heroku that's associated with your local repo)
    * `git push heroku master` to deploy!
    * `heroku ps:scale web=1` to ensure the app is running
    * `heroku open` to open the website
* you can "define a Procfile" which means you can pick which command starts your app. Example: `web: node index.js` the first word of which indicates this refers to the HTTP routing
* default is for our apps to run on a single 'web dyno', ie, a free, lightweight container which goes to sleep after some inactivity causing a delay upon waking.
* "Heroku recognizes an app as Node.js by the existence of a package.json file in the root"!!! Heroku uses this file to install the correct node version and dependencies

Attribution: 'Node.js For Beginners. Deploy Your Blog to Heroku' by Lenny Witman https://howtonode.org/deploy-blog-to-heroku
'Getting Started on Heroku with Node.js' from https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true