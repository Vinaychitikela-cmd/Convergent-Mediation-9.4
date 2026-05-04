To simplify the example, only one type of request UDR is accepted, and one of two types of reply UDRs is sent back. Hence, the `requestMessage` and `responseMessage` fields of the Radius UDR will be populated with any of these UDR types:

**UDR Type**

**Description**

`requestMessage`

*   `Access_Request` UDR - A login request from a supposed user which must be authenticated against a subscriber database.
    

`responseMessage`

*   `Access_Accept` UDR - Sent back in case the authentication succeeded.
    
*   `Access_Reject` UDR - Sent back in case the authentication failed.
    

The full Ultra Format Definition for the example is not shown, since it is beyond the scope of this manual to handle packet content or UFDL syntax.

Shortened Ultra Format Definition
---------------------------------

The format definition is here stored in the `Default` directory with the name `extendedRadius`.

textwide1800