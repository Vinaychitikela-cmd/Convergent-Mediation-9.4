Agent Message Events
--------------------

Agent Event Descriptiontrue

No Agent Eventstrue

Debug Events
------------

Debug Event Descriptiontrue

The agent produces the following debug events:

*   **Access request with invalid passwd/secret from**  `ipaddress`
    
    Indicates an invalid password was entered or is missing for the connection.
    
*   **Accounting request with invalid signature from**  `ipaddress`
    
    Indicates the calculated sum, based on secret specified for the agent, is not equal to the secret in the incoming packet.
    
*   **Incoming invalid code**  `xx`  **from**  `ipaddress`
    
    Indicates the incoming request is not ACCESS\_REQUEST or ACCOUNTING\_REQUEST.