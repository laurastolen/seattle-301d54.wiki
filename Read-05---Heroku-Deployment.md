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
* in your project repo, create the server.js file, 


Attribution: https://howtonode.org/deploy-blog-to-heroku