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
* 
#### Viewing HTTP Requests

### Retrieving Data on Server Side
#### Examples

## Sending Files
#### The enctype Attribute

## Security Issues
#### XSS and CSRF
#### SQL Injection
#### HTTP Header Injection and Email Injection
#### Never Trust Your Users

Attribution: 'Sending Form Data', https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data