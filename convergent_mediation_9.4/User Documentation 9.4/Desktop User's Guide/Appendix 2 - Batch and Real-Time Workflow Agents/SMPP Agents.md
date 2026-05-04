This section describes the SMPP Receiver and Transmitter agents. These are collection and forwarding agents for real-time workflow configurations. The SMPP Transmitter agent is listed among the processing agents in Desktop, while the SMPP Receiver agent is listed among the collection agents.

SMPP Protocol
-------------

The Short Message Peer to Peer (SMPP) protocol is an open, industry standard protocol designed to provide a flexible data communications interface for the transfer of short message data between a Short Message Service Center (SMSC), or another type of Message center and an SMS application system.

SMPP Session Description
------------------------

An SMPP session between an SMSC and an ESME (External Short Message Entity) is initiated by the ESME first establishing a network connection with the SMSC and then issuing an SMPP Bind request to open an SMPP session. An ESME wishing to submit and receive messages is required to establish two network connections and two SMPP sessions (Transmitter and Receiver). During an SMPP session, an ESME may issue a series of requests to an SMSC and shall receive the appropriate responses to each request from the SMSC. Likewise, the SMSC may issue SMPP requests to the ESME, which must respond accordingly.

Prerequisites
-------------

  The user of this information must be familiar with:

*   [The SMPP protocol, version 3.4](https://infozone.atlassian.net/wiki/download/attachments/352179835/SMPP_v3_4_Issue1_2-24857.pdf?version=1&modificationDate=1728832167541&cacheVersion=1&api=v2) 
    

falsetruefalsetruetruetruetruefalse

* * *

The section has the following subsections: