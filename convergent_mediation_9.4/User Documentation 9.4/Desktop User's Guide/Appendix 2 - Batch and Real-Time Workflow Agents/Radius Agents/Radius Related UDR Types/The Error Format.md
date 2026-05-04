Error UDRs can be helpful in case of troubleshooting, testing, or monitoring. Each Error UDR contains information about the errors in a UDR, and in case you have configured Error UDR, you can see the following information regarding the error:

*   reason 
    
*   source
    
*   destination
    
*   the raw request 
    
*   response
    

There can be different reasons for an erroneous message, like:

*   UDRs are too old (timed out)
    
*   Unable to decode the UDR, or,
    
*   The shared secret is not the same 
    

**Field**

**Description**

`errorCode (int)`

The error code. The reason is specified in the `errorCode` and `errorMessge`.

`errorMessage (string)`

Detailed description of the error.

`remoteIP (ipaddress)`

Source or destination IP address of the NAS depending on type of the Radius agent and the message.

`remotePort (int)`

Source or destination port used for communication with the NAS depending on the type of Radius agent and the message.

`requestMessage (bytearray)`

Byteary with raw request or null.

This field contains a request UDR. Depending on the settings on the NAS, it can be any of the following packet types:

ACCESS\_REQUEST  
ACCOUNTING\_REQUEST  
DISCONNECT\_REQUEST  
CHANGE\_OF\_AUTHORIZATION\_REQUEST 

In terms of authentication, CHAP is supported. PAP, MSCHAP and EAP are not fully supported. To use these protocols, you must configure the APL code as required. See the example below, APL code to configure authentication using CHAP.

For details on these standards, see RFC 2865 ([http://www.ietf.org/rfc/rfc2865.txt](http://www.ietf.org/rfc/rfc2865.txt)), RFC 2866 ([http://www.ietf.org/rfc/rfc2866.txt](http://www.ietf.org/rfc/rfc2866.txt)) and RFC 5176 ([http://www.ietf.org/rfc/rfc5176.txt](http://www.ietf.org/rfc/rfc5176.txt)).

An Ultra Format Definition must be designed to handle decoding of this field.

`responseMessage (bytearray)`

Byteary with raw response or null.

The field containing a response UDR. Depending on the settings on the NAS, it can be any of the following packet types:

ACCESS\_ACCEPT  
ACCESS\_REJECT  
ACCOUNTING\_RESPONSE  
DISCONNECT\_ACK  
DISCONNECT\_NAK  
CHANGE\_OF\_AUTHORIZATION\_ACK  
CHANGE\_OF\_AUTHORIZATION\_NAK 

In terms of authentication, CHAP is supported. PAP, MSCHAP and EAP are not fully supported. To use these protocols, you must configure the APL code as required. See the example below, APL code to configure authentication using CHAP.

For details on these standards, see RFC 2865 ([http://www.ietf.org/rfc/rfc2865.txt](http://www.ietf.org/rfc/rfc2865.txt)), RFC 2866 ([http://www.ietf.org/rfc/rfc2866.txt](http://www.ietf.org/rfc/rfc2866.txt)) and RFC 5176 ([http://www.ietf.org/rfc/rfc5176.txt](http://www.ietf.org/rfc/rfc5176.txt)).

An Ultra Format Definition must be designed to handle decoding of this field.