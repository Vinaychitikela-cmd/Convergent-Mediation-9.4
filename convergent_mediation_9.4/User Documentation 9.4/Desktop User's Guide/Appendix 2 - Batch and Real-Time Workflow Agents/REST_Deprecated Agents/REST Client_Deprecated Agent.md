The REST Client\_Deprecated processing agent allows querying of any HTTP API using any of the methods specified in RFC 2616 ([https://tools.ietf.org/html/rfc2616#section-5.1.1](https://tools.ietf.org/html/rfc2616#section-5.1.1)).

The agent expects `RESTCycleUDR` types, which contain both request and response fields. The request fields of the UDR include the header, method, body, and target resource URI. After performing an HTTP query, the agent routes a `RESTCycleUDR` type that includes the original request and the response from the server. 

For further information about the UDR types used by the REST Client\_Deprecated agent, see [https://infozone.atlassian.net/wiki/x/EFP8F](https://infozone.atlassian.net/wiki/x/EFP8F).

_REST Client agent workflow_

Prerequisites
-------------

The reader of this information should be familiar with:

*   Representational state transfer (REST)
    
*   [RFC 2616](https://tools.ietf.org/html/rfc2616) - Hypertext Transfer Protocol -- HTTP/1.1
    
*   [RFC 6749](https://tools.ietf.org/html/rfc6749) - OAuth 2.0 Authorization Framework
    
*   [RFC 7617](https://tools.ietf.org/html/rfc7617) - Basic HTTP Authentication Scheme
    

* * *

falsetruefalsetruetruetruetruefalse

This section includes the following subsections: