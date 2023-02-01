### Class Description
 1xx Informational 
 2xx Success
 3xx Redirection 
 4xx Client error 
 5xx Server error

Status code
200            OK                      GET and HEAD responses
201            Created                 POST responses
204            No content              PUT or PATCH responses
301            Moved permanently       URL has changed permanently, for example a domain change
304            Not Modified            For validation caching, as a response of If-None-Match or If-Modified-Since headers 
400            Bad request             For example, bad parameters sent by the client
403            Forbidden               User is not authorized to access to the resource
404            Not found               The resource does not exist
405            Method Not Allowed      The HTTP method is not accepted. For example, the TRACE method is refused by most servers
500            Internal Server Error   General error in the server

### stateless, text-based protocol
The HTTP protocol is stateless, that’s why additional tools are needed to maintain the session, like cookies or querystring parameters. It is also a text-based protocol, which makes it easier to debug but also less efficient.

### Idempotency and safety
There are two important concepts for HTTP methods: idempotency and safety. Safe methods are the ones that do not modify resources (or at least they shoudn’t), such as GET, HEAD and OPTIONS. In the other hand, idempotent methods can be called several times without different outcomes. For example, POST is not idempotent, as it creates a new resource in each call. In the other hand, PUT is idempotent, as it modifies a resource providing the newly-updated representation of the original resource, so calling it multiple times will end up with the same representation as the first call. GET, HEAD, OPTIONS, PUT and DELETE are idempotent methods.

