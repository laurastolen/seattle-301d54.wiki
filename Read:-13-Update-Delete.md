# Sending Form Data
* After HTML form validation has occurred client side, we submit the form
* What happens when user submits a form, where does the data go and how do we handle it?
## Where Does The Data Go?
### Client/Server Architecture
* the web is based on the following basic client/server architecture: A client (usually browser) sends a request to the server, using HTTP protocol. The server answers the request in the same protocol.
* An HTML form is really just a convenient way to configure an HTTP request to send data to a server, allowing the user to provide info that is delivered in the HTTP request
### How to Send Data From Client Side
* the <form> element defines how data will be sent. Its attributes let you configure how the request is sent (most importantly, via _action_ and _method_ attributes)
#### The Action Attribute
* _action_ defines where data gets sent. **Its value must be a valid URL** (can be relative or absolute)
    * if not defined, the data will just be sent to the URL of the current page
    * it's possible to specify a URL that uses HTTPS protocol!
* the action value should be a file on the server that can handle the incoming data and responds appropriately
#### The Method Attribute
* _method_ defines how data is sent
* most common methods are POST and GET
* an HTTP request contains 1) a header that has global metadata about the browser's capabilities, and 2) a body that contains info for the server to process the request
#### The GET Method
* _get_ is used by the browser to ask the server to send a resource
* with a GET, the user will see the data in the URL
#### The POST Method
* _post_ is how the browser talks to the server when asking for a response that takes into account the data in the body of the HTTP request
* user does not see data in the URL
#### Viewing HTTP Requests
* HTTP requests aren't displayed to the user
* use the chrome dev tools if you want to see them
### Retrieving Data on Server Side
* regardless of HTTP method, the server receives a string that must be parsed in order to get the data, which comes as a list of key/value pairs.
    * How to access depends on the development platform you're using
#### Examples
* It's common to use a nice user-friendly framework for form handling like Django, Express, or Rails
## Sending Files
* sending files with HTML forms is special because files are considered binary data (as opposed to all other data which is text data)
* as a result, there are special requirements
#### The enctype Attribute
* _enctype_ attribute allows you to specify the value of content-type 

## Security Issues
#### XSS and CSRF
#### SQL Injection
#### HTTP Header Injection and Email Injection
#### Never Trust Your Users

Attribution: 'Sending Form Data', https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data