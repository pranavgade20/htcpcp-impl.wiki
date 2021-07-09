We start with listening for incoming requests and then pass it onto the request constructor which parses input from socket and parses text as per the HTTP Request [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616)/HTCPCP [RFC 2324](https://datatracker.ietf.org/doc/html/rfc2324) this gives us the headers additions and body 
all these are stored as state variable in request object 
