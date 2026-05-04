The APN UDR types include the following UDRs:

*   `APNUDR`
    
*   `APNResult`
    

APNUDR
------

When the APN agent receives an `APNUDR`, it sends the message to the Apple device referenced by the `DeviceToken`.

_APNUDR fields_

The following fields are included in the `APNUDR` UDR:

**Field**

**Description**

`Body (string)`

This field contains the content of the text message to be sent.

`CustomPayload (string)`

This field contains a custom message with all the tags to be included. When populated (not set to null), it will override the contents of the `Body` and `Title` fields.

**Example - CustomPayload**

`DeviceToken (string)`

This field contains the token for the device that will receive the message.

`Title (string)`

This field contains the title of the text message to be sent.

**Example - Generated message from Body and Title fields**

APL:

Message:

APNResult
---------

Once the APN agent has sent a text message in response to an `APNUDR` UDR, it returns an `APNResult` UDR.

_APNResult UDR fields_

The following fields are included in the `APNUDR` UDR:

**Field**

**Description**

`Code (int)`

This field indicates the result of the push notification attempt, with the following result codes:

*   0 - OK
    
*   1 - Rejected
    
*   2 - Timed out
    
*   3 - Error
    

`Message (string)`

This field provides a description for each result code:

*   0 - Empty
    
*   1 - Message from Apple describing reason for rejection
    
*   2 - Timeout
    
*   3 - Content of any exception that has occurred
    

`Notification (APNUDR)`

This field contains the original `APNUDR` UDR received by the agent.