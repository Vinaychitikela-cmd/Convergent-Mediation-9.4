The file that is linked below includes two different examples of workflow configurations that use the REST Server\_Deprecated agent:

*   `WFL_no_ssl` is setup to receive REST requests from any clients without the need for any certificate verifications on either end. Debug events are generated to display the responses from the server. No authentication is used.
    
*   `WFL_1-way_ssl` is setup to receive REST requests from clients and to respond to the client with the server certificate, by way of the server keystore. Debug events are generated to display the responses from the server. No authentication is used.
    
*   `WFL_1-way_ssl_OAuth2` is setup to receive REST requests from clients and to respond to the client with the server certificate, by way of the server keystore. Debug events are generated to display the responses from the server. OAuth 2.0 is used for authentication.
    
*   `WFL_2-way_ssl`  is setup to receive REST requests from clients and to respond to the client with the server certificate. The REST Server\_Deprecated will also request for verification of the client certification using a truststore stored on the server itself. Debug events are generated to display the responses from the server. No authentication is used.
    
*   `WFL_2-way_ssl_OAuth2` is setup to receive REST requests from clients and to respond to the client with the server certificate. The REST Server\_Deprecated will also request for verification of the client certification using a truststore stored on the server itself. Debug events are generated to display the responses from the server. OAuth 2.0 is used for authentication.
    

Example workflows: [REST\_Server\_example\_export.zip](/wiki/download/attachments/204642638/REST_Server_example_export.zip?version=1&modificationDate=1714126574291&cacheVersion=1&api=v2)

### Note!

cURL commands, third party rest client applications (e.g. Postman) or even MediationZone's own REST Client\_Deprecated agent can be utilized to send REST requests to the REST Server\_Deprecated agent.

  

### Example cURL

Example for GET

1.  no SSL
    
      
    
2.  with SSL
    
      
    

Example for POST

1.  Including content body
    
      
    
2.  With Authorization header field
    

*   Simple
    
    **Basic**
    
      
    
    **OAuth 2.0**
    
      
    

*   Multi