This Web Service Requester workflow consists of the following agents:

*   TCP\_IP\_1: Collects the input data.
    
*   Analysis\_1: Creates the UDR type WSCycle\_charge and routes it to the Web Service Requester
    
*   Web Service Requester (Processing): Sends a request to a Web Service server. Once the web server replies, the Web Service Requester forwards the reply to Analysis\_2.
    
*   Analysis\_2: Receives the Web Service reply. In this example, we use this agent for output demonstration.
    

Configuring the Agents
----------------------

In the Workflow Editor, open the configuration views of both agents.

1.  In the TCP\_IP agent configuration view, set the Port to 3210.
    

note

**Note!**

This port number should not be the same one that the Web Service Provider is configured with.

**Note!**

This port number should not be the same one that the Web Service Provider is configured with.

2.  In the Analysis\_1 agent configuration view, enter the following APL code into the text pane:
    
    text
3.  To enter the UDR type, click on the  **Set To Input** button.
    
    The type bytearray appears on the UDR types list.
    
4.  In the Web Service Agent  **Configuration** tab, click on the  **Browse...** button to enter the WS profile.
    
5.  To automatically set the HTTP address, click on the  **Extract Profile Settings** button.
    

note

**Note!**

In this example the HTTP address is [http://localhost:8080/charge](http://localhost:8080/charge). This is the same address that the Web Service Provider is assigned. Using the same address both in the Provider agent as well as in the Requester agent enables the Web Service Requester workflow to act as a client of the Web Service Provider workflow.

**Note!**

In this example the HTTP address is [http://localhost:8080/charge](http://localhost:8080/charge). This is the same address that the Web Service Provider is assigned. Using the same address both in the Provider agent as well as in the Requester agent enables the Web Service Requester workflow to act as a client of the Web Service Provider workflow.

6.  In the Analysis\_2 Configuration view, enter the following APL code into the text pane:
    
    text
7.  Click on the  **Set To Input** button.
    
    bytearray will appear on the UDR types list.