This section contains one example for the Data Veracity forwarding agent.

Example Workflow and Data:

[DV\_Forwarding\_Example.zip](/wiki/download/attachments/23367466/DV_Forwarding_Example.zip?version=1&modificationDate=1686821688354&cacheVersion=1&api=v2)

In this workflow example for the Data Veracity forwarding agent

_Data Veracity Forwarding workflow example_

 The workflow will collect an input file, decode it and then send it forward into the Analysis\_1 agent. The Data Veracity forwarding agent then receives the erroneous UDR (TT UDR in the example) from the Analysis agent. The Analysis agent contains the following code:

Analysis\_1

**Error!**

Should there be any existing error code associated to a particular UDR, any new error code added to the UDR will be included along with the existing code. However, the first error code associated with the UDR will be the one to be displayed on the Data Veracity Search result. To clear any existing error code, you can use the udrClearError plugin.

With this code, the Analysis agent will:

*   Send 20 UDRs to Data Veracity with the error code my\_error\_code while using the APL plugin, udrAddError.
    
*   Send subsequent UDRs will be sent to Data Veracity with the error code my\_second\_error\_code