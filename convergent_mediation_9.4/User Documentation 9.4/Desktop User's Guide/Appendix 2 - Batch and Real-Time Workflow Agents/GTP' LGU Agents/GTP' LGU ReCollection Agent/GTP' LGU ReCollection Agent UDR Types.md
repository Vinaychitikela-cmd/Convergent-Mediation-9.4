The UDR types used by the GTP' LGU ReCollection agent can be viewed in the UDR Internal Format Browser. To open the browser, open an APL Editor, and, in the editing area, right-click and select **UDR Assistance**, see Administration and Management.

GTPRecollectionRequestUDR
-------------------------

The following fields are included in the GTPRecollectionRequestUDR format:

**Setting**

**Description**

Date (string)

This field contains the date inserted, based on your APL configuration.

HeaderInfo (int)

This field contains a header and should be set to 65.

MessageType (int)

This field contains the message type and should be set to 1.

SequenceNumbers (list<long>)

This field should contain the sequence numbers of the requested packages.

GTPRecollectionResponseUDR
--------------------------

The following fields are included in the GTPRecollectionResponseUDR format:

**Setting**

**Description**

ResponseState (int)

This field contains the state of the FTP transfer after completion:

*   1 (All requests have been fulfilled.)
    
*   2 (A requested sequence number is not available on the network element.)
    
*   3 (A request timed out.)
    
*   4 (A response from the network element is in an invalid format and cannot be decoded.)
    

SequenceNumbers (list<long>)

This field contains the sequence numbers of the requested packages.