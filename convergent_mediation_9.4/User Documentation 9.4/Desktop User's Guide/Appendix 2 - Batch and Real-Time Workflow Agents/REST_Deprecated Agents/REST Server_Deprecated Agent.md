The REST Server\_Deprecated agent allows the receiving of any HTTP requests from client applications and responds with an acknowledgment from the Analysis agent.

The agent produces the REST UDR, which contains both request and response fields. The request fields of the UDR include the header, method, body, and client resource URI. After the Analysis agent has processed the request, the REST Server\_Deprecated agent routes the REST UDR back, which includes the original request as well as the response from the server that is determined from the APL codes.

The REST Server\_Deprecated Agent can support the OAuth 2.0 protocol for authorization with the use of the Authorization Server. The Authorization Server is a service provider in MediationZone that is used to generate OAuth 2.0 access tokens. For further information on how to setup and configure the Authorization Server, see [https://infozone.atlassian.net/wiki/x/5uH9F](https://infozone.atlassian.net/wiki/x/5uH9F).

For further information about the UDR types used by the REST Server\_Deprecated agent, see [https://infozone.atlassian.net/wiki/x/pdP9F](https://infozone.atlassian.net/wiki/x/pdP9F) .

_REST Server\_Deprecated agent workflow_

Prerequisites
-------------

The reader of this information should be familiar with:

*   Representational state transfer (REST)
    
*   [RFC 2616](https://tools.ietf.org/html/rfc2616) - Hypertext Transfer Protocol -- HTTP/1.1
    
*   [RFC 6749](https://tools.ietf.org/html/rfc6749) - OAuth 2.0 Authorization Framework
    
*   [RFC 7617](https://tools.ietf.org/html/rfc7617) - Basic HTTP Authentication Scheme
    
*   [RFC 5246](https://tools.ietf.org/html/rfc5246) - Transport Layer Security (TLS) Protocol
    

* * *

falsetruefalsetruetruetruetruefalse

This section includes the following subsections: