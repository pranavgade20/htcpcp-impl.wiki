## Requirements:
* Accept a response code and gets a response string accordingly.

## How Response satisfies the Requirements:
* On creating a new Response object, either of the two constructors are called depending on the parameters.
* Inside the constructor, `getResponseString()` is called to set the response string.
* Finally, we send the Response using our `sendResponse()` function, which is then used in our main file.

## Class Fields:
### Private:
* `response_code` 
* `response_code_string` - a string variable associated with the response code
* `headers` - a map variable
* `body`

### Public:
* Two Constructors - One that takes the `response_code` as a parameter and the other which takes `response_code` and the `body` as the the parameters.
* `getResponseString()` - returns a response string associated with the code. For instance, "I'm a teapot" for 418.
* `addHeader()`
* `sendResponse()` - prints the Response 
