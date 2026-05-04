To open the GTP' LGU ReCollection agent configuration, click **Configuration** → **New Configuration**. Select **Workflow** from the **Configurations** dialog. When prompted to select workflow type, select **Realtime**. Click **Add Agent** and select **GTP LGU ReCollection** from the **Collection** tab of the **Agent Selection** dialog.

**Setting**

**Description**

Listening Port

Enter the listening port for the GTP' LGU ReCollection agent. This port must be located on the host where the Execution Context is running.

Host

Enter the IP address of the network element.

Port

Enter the server port number of the network element.

Timeout (ms)

Enter the period of time (in milliseconds) before the GTP' LGU ReCollection agent attempts to resend a failed request. If Max Attempts is reached and the timeout has expired, the agent sends a GTPRecollectionResponseUDR with the ResponseState field set to 3 (timeout).

Max Attempts

Enter the maximum number of attempts to send a request to the network element.