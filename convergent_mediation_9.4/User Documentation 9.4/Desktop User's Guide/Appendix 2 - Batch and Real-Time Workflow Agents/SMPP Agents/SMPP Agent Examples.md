This section includes two example workflows, one featuring the SMPP Receiver agent and the other featuring the SMPP Transmitter agent.

Receiver Agent
--------------

_Receiver workflow example_

**Example - Workflow containing the SMPP Receiver agent**

The SMPP receiver agent sends DELIVER\_SM UDRs to the Analysis agent, which contains the following code:

text

With this code, the Analysis agent will:

*   Create a UDR of `DELIVER_SM_RESP` type called deliver\_sm\_resp.
    
*   Check whether the sequence number in the incoming `DELIVER_SM` UDR is even or odd.
    
*   If the sequence number is even, the `command_status` field in the deliver\_sm\_resp UDR will be set to 2, and if it is odd, the field will be set to 0.
    
*   The deliver\_sm\_resp UDR will then be routed back to the SMPP receiver agent.
    

Transmitter agent
-----------------

_Transmitter workflow example_

**Example - Workflow containing the SMPP Transmitter agent**

The TCP/IP agent sends TCP\_TI UDRs into the workflow using a decoder that defines this UDR type.

The Analysis agent contains the following code:

text

which will:

*   Import the SMPP Ultra formats
    
*   If the received UDR is of the TCP\_TI type, the UDR will be named tcp\_udr, and the `response` field in the UDR will be populated with the text "message=<contents of the message field>" in bytearray format.
    
*   Create a UDR of type SUBMIT\_SM called submit\_sm.
    
*   Create a bytearray object called sm, and populate this bytearray with the text "MESSAGE" in bytearray format with UTF-16BE encoding.
    
*   Populate the `short_message` field in the submit\_sm UDR with the new bytearray.
    
*   Set the data coding to 8, which equals the UTF-16BE encoding according to the specification.
    
*   Set the source address to 555123456 and the destination address to 555987654.
    
*   Route the submit\_sm UDR to the SMPP transmitter agent, and the tcp\_udr UDR to the TCP/IP agent.
    

The SMPP transmitter agent will then send `SUBMT_SM_RESP` UDRs back to the Analysis agent when receiving the corresponding `SUBMIT_SM_RESP` UDRs from the SMSC. The `SUBMIT_SM_RESP` UDRs contain the original `SUBMIT_SM` for which the SMSC has responded.