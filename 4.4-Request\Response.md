## Request
We start with listening for incoming requests and then pass it onto the request constructor which parses input from the socket and parses text as per the HTTP Request [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616)/HTCPCP [RFC 2324](https://datatracker.ietf.org/doc/html/rfc2324) this gives us the headers(Host, User, Accept, Accept-Language, Content-Type, and Accept-Additions) additions(milk-type,syrup-type,alcohol-type,sweetener-type, and spice-type) and body all these are stored as a state variable in the request object. 


## Response
It should accept a response_code integer and get a response string accordingly. Additionally, it will set headers and send them to the client using sockets.

On creating a new Response object, either of the two constructors is called depending on the parameters. Inside the constructor, `getResponseString()` is called to set the response string. The `getResponseString()` function works in a manner such that it returns a Response string from the response code (For instance, "I'm a teapot" from error code 418). Finally, we send the Response using our `sendresponse()` function, which is then used in the main file.