The HTTP/2 functions are used to exchange data over HTTP/2 as a client. However, the functions can also be used for HTTP/1.

The client functions are used to exchange data with a HTTP server. There are specific functions for GET and POST as well as functions for general HTTP requests. Either plain text or encrypted communication can be used. Basic authentication is supported, as well as the use of a keystore, and if required a truststore, for the functions with an encrypted communication channel.

noteeb9e263e9324

**Note!**

In all parameter descriptions below, "HTTP" may refer to both HTTP and HTTPS, and both HTTP/1 and HTTP/2.

**Note!**

In all parameter descriptions below, "HTTP" may refer to both HTTP and HTTPS, and both HTTP/1 and HTTP/2.

The following functions for HTTP/2 described here are:

1

httpGet
=======

This function uses the GET method to retrieve content from an HTTP server, see Response(9.4).

wide760 headers ) //Optional\]\]>

**Parameter**

**Description**

`host`

The name or IP address of the HTTP server.

`path`

The path.

**Example - Path**

`protocol`

The protocol used: HTTP/1 or HTTP/2. The default value is HTTP/1. To use HTTP/2, you must set this value to "h2".

`port`

The port number to contact the HTTP server on. Port 80 is used for HTTP connection and 443 is used for HTTPS connection by default.

`secure`

Indicates whether the data should be sent in secure mode or not.

`requestTimeout`

The number of milliseconds to wait for a response. If the value is not specifically specified, the default timeout is used. The default value is 15000 milliseconds.

`connectionTimeout`

The number of milliseconds to wait for a connection to be established. If the value is not specifically specified, the default timeout is used. The default value is 3000 milliseconds.

`username`

A username for an account on the HTTP server.

`password`

Password associated with the username.

`headers`

Custom HTTP request headers.

Returns

A response from the HTTP server. It will be `null` if any part of the communication fails.

httpPost
========

This function uses the POST method to send content to an HTTP/2 server and receives the response.

wide760 headers ) //Optional \]\]>

**Parameter**

**Description**

`host`

The name or IP address of the HTTP server. 

`path`

The path

**Example - Path**

_bytarray_`content`

The body of the request in bytearray format.

`contentType`

The MIME type of the content.

**Example - contentType**

`protocol`

The protocol used: HTTP/1 or HTTP/2. The default value is HTTP/1. To use HTTP/2, you must set this value to "h2".

`port`

The port number to contact the HTTP server on. Port 80 is used for HTTP connection and 443 is used for HTTPS connection by default.

`secure`

Indicates whether the data should be sent in secure mode or not.

`requestTimeout`

The number of milliseconds to wait for a response. If the value is not specifically specified, the default timeout is used. The default value is 15000 milliseconds.

`connectionTimeout`

The number of milliseconds to wait for a connection to be established. If the value is not specifically specified, the default timeout is used. The default value is 3000 milliseconds.

`username`

A username for an account on the HTTP server.

`password`

Password associated with the username.

`headers`

Custom HTTP request headers.

Returns

A response from the HTTP server. It will be `null` if any part of the communication fails.

httpReq
=======

This function makes an HTTP request and uses the specified method, for example GET, POST, and PUT.

wide760 headers )//Optional\]\]>

**Parameter**

**Description**

`method`

The HTTP method.

`host`

The name or IP address of the HTTP server. 

`path`

The path

**Example - Path**

`content`

The body of the request in bytearray format.

`contentType`

The MIME type of the content.

**Example - contentType**

`protocol`

The protocol used: HTTP/1 or HTTP/2. The default value is HTTP/1. To use HTTP/2, you must set this value to "h2".

`port`

The port number to contact the HTTP server on. Port 80 is used for HTTP connection and 443 is used for HTTPS connection by default.

`secure`

Indicates whether the data should be sent in secure mode or not.

`requestTimeout`

The number of milliseconds to wait for a response. If the value is not specifically specified, the default timeout is used. The default value is 15000 milliseconds.

`connectionTimeout`

The number of milliseconds to wait for a connection to be established. If the value is not specifically specified, the default timeout is used. The default value is 3000 milliseconds.

`username`

A username for an account on the HTTP server.

`password`

Password associated with the username.

`headers`

Custom HTTP request headers.

Returns

A response from the HTTP server. It will be `null` if any part of the communication fails.

httpMultipartPost
=================

This function uses the POST method to send multipart binary contents to an HTTP server and receives the response.

wide760 content, string protocol, //Optional int port, //Optional boolean secure, //Optional int requestTimeout, //Optional int connectionTimeout, //Optional string username, //Optional string password, //Optional map headers ) //Optional\]\]>

**Parameter**

**Description**

`host`

The name or IP address of the HTTP server. 

`path`

The path on the server to which we should do the POST.

_content_

The body of the the request.

_protocol_

The protocol used: HTTP/1 or HTTP/2. The default value is HTTP/1. To use HTTP/2, you must set this value to "h2".

`port`

The port to be used for the HTTP server. Port 80 is used for HTTP connection and 443 is used for HTTPS connection by default.

`secure`

Indicates whether the data should be sent in secure mode or not.

`requestTimeout`

The number of milliseconds to wait for a response. If the value is not specifically specified, the default timeout is used. The default value is 15000 milliseconds.

`connectionTimeout`

The number of milliseconds to wait for a connection to be established. If the value is not specifically specified, the default timeout is used. The default value is 3000 milliseconds.

`username`

Username for the account to be used on the HTTP server.

`password`

Password associated with the username.

`headers`

Custom HTTP request headers.

Returns

A response from the HTTP server. It will be `null` if any part of the communication fails.

notef2c7cc64735f

**Note!**

For optional parameters, you need to state null in case you supply subsequent optional parameters. If there are no subsequent parameters, you do not have to state anything.

Example

**Note!**

For optional parameters, you need to state null in case you supply subsequent optional parameters. If there are no subsequent parameters, you do not have to state anything.

Example

httpMultipartPostURL( "mypath", mybody, "myhost", 0, null, "myusername");

For information about using APL functions with TLS/SSL encryption, refer to TLS/SSL Encryption