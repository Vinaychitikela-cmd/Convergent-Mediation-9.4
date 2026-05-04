The `UICycle UDR` is used for input and output to the UI Builder Agent.

The following fields are included in the `UICycle UDR`:

**Field**

**Description**

request (RequestUDR)

This field contains the request from the client application to the UI Builder agent.

response (ResponseUDR)

This field contains the response from the UI Builder agent to the client application. In the event of an internal error scenario, this field may contain the suggested response from the UI Builder agent to the client application.

error (ErrorUDR)

This field contains information related to internal processing errors.