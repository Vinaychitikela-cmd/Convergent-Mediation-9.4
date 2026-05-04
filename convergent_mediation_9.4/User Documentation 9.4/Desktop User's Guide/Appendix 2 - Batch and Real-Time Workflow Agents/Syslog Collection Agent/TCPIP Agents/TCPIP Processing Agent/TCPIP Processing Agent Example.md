In this example, the workflow includes a TCP/IP processing agent that forwards data to a remote host and monitors both connection statuses and responses. An APL agent is required as part of the workflow. The **Analysis\_1** agent is responsible for establishing connections, sending data to the remote host, and handling responses or error UDRs received from the TCP/IP processing agent.

Designing the Workflow
----------------------

_TCP/IP workflow that forwards data to a remote host destination_

**Agent**

**Description/purpose**

TCP\_IP\_3211

TCP/IP collector agent that routes the incoming data to the analysis agent.

Analysis\_1

Used to establish TCP/IP connections and forward data to multiple TCP destinations, and also to monitor the responses received back from them

TCP\_IP\_Forward\_3201

TCP/IP processing agents are used for the following:

*   Establish connections to remote hosts based on the configuration in the agent table or the ConnectionRequestUDR from the analysis agent.
    
*   Forward data to remote hosts based on the RequestUDR sent from the analysis agent.
    
*   Share the responses from the remote host destination with the Analysis\_1 agent for further processing or monitoring.
    

Analysis Agent Configuration
----------------------------

The Analysis Agent is configured with the following code:

Click to open1800 responses = listCreate(string); boolean initial\_requests\_sent=false; boolean more\_requests\_sent=false; map\> portToResponseIds; synchronized void recordThatInitialRequestsSent() { initial\_requests\_sent = true; } synchronized void recordThatMoreRequestsSent() { more\_requests\_sent = true; } initialize { remoteHost = udrCreate(TCPIP.RemoteHostConfig); remoteHost.host = "localhost"; remoteHost.port = 3201; remoteHost.connections\_per\_destination = 3; } void sendRequests() { debug("sending requests"); udrRoute(createReq("1", remoteHost)); udrRoute(createReq("2", remoteHost)); udrRoute(createReq("3", remoteHost)); } void sendMoreRequests() { debug("sending more requests"); udrRoute(createReq("4", remoteHost)); udrRoute(createReq("5", remoteHost)); udrRoute(createReq("6", remoteHost)); } synchronized void updateConnections(ConnectionStateUDR con) { if(con.connectionOpen) { connectionsEstablished = connectionsEstablished + 1; } } consume { //debug("input=" + input); if(instanceOf(input, ResponseUDR)) { ResponseUDR udr = (ResponseUDR)input; string res = baToStr(udr.data); updateResponses(res); } else if(instanceOf(input, ConnectionStateUDR)) { ConnectionStateUDR con = (ConnectionStateUDR)input; updateConnections(con); if(connectionsEstablished == 3) { if(!initial\_requests\_sent) { sendRequests(); } recordThatInitialRequestsSent(); } else if(connectionsEstablished == 4) { if(!more\_requests\_sent) { sendMoreRequests(); } recordThatMoreRequestsSent(); } } else { if(connectionsEstablished == 0) { // Establish connection once. ConnectionRequestUDR req = udrCreate(ConnectionRequestUDR); req.remoteHost = remoteHost; udrRoute(req); } } } synchronized TCPIP.RequestUDR createReq(string data, TCPIP.RemoteHostConfig host) { TCPIP.RequestUDR req = udrCreate(TCPIP.RequestUDR); req.remoteHost = host; strToBA(req.data, data); return req; } }\]\]>