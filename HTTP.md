Class
Description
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





