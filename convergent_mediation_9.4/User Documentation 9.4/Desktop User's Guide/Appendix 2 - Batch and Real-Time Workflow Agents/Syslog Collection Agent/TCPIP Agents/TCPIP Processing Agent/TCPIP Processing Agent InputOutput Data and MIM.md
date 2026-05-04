Input/Output Data
-----------------

The Input/Output data is the type of data an agent expects and delivers.

**Direction**

**Data Types**

**Description**

Input

`ByteArrays`  
`ConnectionRequestUDR`  
`RequestUDRs`

Data types the agent expects to receive

*   When the agent receives a byte array, it will broadcast that information to all the remote host connections established via that agent.
    
*   When the agent receives ConnectionRequestUDR, it will try to establish a connection/multiple connections with the remote host config based on the connections\_per\_destination field in RemoteHostConfig UDR.
    
*   Upon receiving RequestUDR, which contains data(bytearray), it will be forwarded to the remoteHost(also part of Request UDR)
    

Output

`ConnectionStateUDRs`  
`ResponseUDRs`  
`ErrorUDRs`

Data types the agent returns

MIM
---

MIMtrue

 No MIMstrue